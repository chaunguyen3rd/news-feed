# Caching Strategy Documentation

## Multi-Tier Cache Architecture

The news feed system implements a sophisticated 5-layer caching strategy using Amazon ElastiCache for Redis to optimize different data access patterns and minimize database load.

## Cache Layer Overview

### 1. News Feed Cache
**Purpose**: Store pre-computed news feed post IDs for fast feed retrieval

**Data Structure**:
```redis
# Sorted Set for chronological ordering
Key: "feed:{user_id}"
Value: ZADD feed:user123 1642234567 post456 1642234890 post789
Score: timestamp (for ordering)
Member: post_id

# Hash for metadata
Key: "feed_meta:{user_id}"
Fields: {
  "last_updated": "2024-01-15T10:30:00Z",
  "total_posts": "150",
  "last_post_id": "post789"
}
```

**TTL**: 24 hours
**Max Size**: 1000 posts per user feed
**Eviction**: LRU (Least Recently Used)

### 2. Content Cache
**Purpose**: Store post content and metadata for fast content retrieval

#### Hot Cache
```redis
# Hash structure for post content
Key: "post:{post_id}"
Fields: {
  "user_id": "user123",
  "content": "Post content text",
  "media_urls": "[\"url1\", \"url2\"]",
  "created_at": "2024-01-15T10:30:00Z",
  "post_type": "image",
  "visibility": "public",
  "tags": "[\"#tech\", \"#aws\"]"
}
```

**TTL**: 6 hours for hot content
**Criteria**: Posts with high engagement (likes > 100, comments > 20)
**Cache Size**: 10GB per cluster node

#### Normal Cache
```redis
# Same structure as hot cache but different TTL
Key: "post:{post_id}"
```

**TTL**: 2 hours for normal content
**Criteria**: All other posts
**Cache Size**: 20GB per cluster node

### 3. Social Graph Cache
**Purpose**: Cache frequently accessed relationship data

#### Follower Cache
```redis
# Set of follower IDs
Key: "followers:{user_id}"
Value: SADD followers:user123 follower1 follower2 follower3

# Follower count
Key: "follower_count:{user_id}"
Value: "1250"
```

#### Following Cache
```redis
# Set of following IDs
Key: "following:{user_id}"
Value: SADD following:user123 following1 following2 following3

# Following count
Key: "following_count:{user_id}"
Value: "450"
```

**TTL**: 1 hour
**Update Strategy**: Write-through on relationship changes

### 4. Action Cache
**Purpose**: Store user interactions and engagement data

```redis
# User likes (Set)
Key: "user_likes:{user_id}"
Value: SADD user_likes:user123 post456 post789 post101

# Post likes (Set)
Key: "post_likes:{post_id}"
Value: SADD post_likes:post456 user123 user456 user789

# User comments
Key: "user_comments:{user_id}"
Value: SADD user_comments:user123 comment123 comment456

# Recent activity (Sorted Set)
Key: "recent_activity:{user_id}"
Value: ZADD recent_activity:user123 1642234567 "liked:post456" 1642234890 "commented:post789"
```

**TTL**: 30 minutes
**Update Strategy**: Write-behind with batch updates

### 5. Counter Cache
**Purpose**: Store aggregated counts for posts and users

```redis
# Post engagement counters (Hash)
Key: "post_counters:{post_id}"
Fields: {
  "likes": "42",
  "comments": "8",
  "shares": "3",
  "views": "1250"
}

# User counters (Hash)
Key: "user_counters:{user_id}"
Fields: {
  "posts": "150",
  "followers": "1250",
  "following": "450",
  "total_likes_received": "5420"
}

# Trending counters (Sorted Set)
Key: "trending_posts"
Value: ZADD trending_posts 42 post456 38 post789 35 post101
Score: engagement_score
```

**TTL**: 15 minutes
**Update Strategy**: Write-behind with periodic batch updates

## Cache Configuration

### ElastiCache for Redis Setup

#### Cluster Configuration
```yaml
# Production cluster configuration
cluster_mode: enabled
node_type: cache.r6g.xlarge
num_shards: 3
replicas_per_shard: 2
multi_az: true
automatic_failover: true
```

#### Memory Optimization
```redis
# Redis configuration
maxmemory-policy: allkeys-lru
maxmemory: 12gb
tcp-keepalive: 60
timeout: 300
```

#### Security Configuration
```yaml
# Security settings
auth_token: enabled
encryption_at_rest: true
encryption_in_transit: true
subnet_group: private-cache-subnet
security_groups: [cache-sg]
```

## Caching Patterns

### 1. Cache-Aside (Lazy Loading)
```python
def get_post(post_id):
    # Try cache first
    cached_post = redis.hgetall(f"post:{post_id}")
    
    if cached_post:
        return cached_post
    
    # Cache miss - fetch from database
    post = database.get_post(post_id)
    
    if post:
        # Store in cache
        redis.hmset(f"post:{post_id}", post)
        redis.expire(f"post:{post_id}", 7200)  # 2 hours TTL
    
    return post
```

### 2. Write-Through
```python
def create_post(post_data):
    # Write to database first
    post_id = database.create_post(post_data)
    
    # Immediately update cache
    redis.hmset(f"post:{post_id}", post_data)
    redis.expire(f"post:{post_id}", 7200)
    
    # Update user's post list
    redis.zadd(f"user_posts:{post_data['user_id']}", 
               {post_id: time.time()})
    
    return post_id
```

### 3. Write-Behind (Write-Back)
```python
def increment_like_count(post_id):
    # Update cache immediately
    redis.hincrby(f"post_counters:{post_id}", "likes", 1)
    
    # Queue database update for later
    update_queue.put({
        'action': 'increment_likes',
        'post_id': post_id,
        'timestamp': time.time()
    })
```

### 4. Cache Invalidation
```python
def invalidate_user_cache(user_id):
    # Invalidate related caches
    keys_to_delete = [
        f"feed:{user_id}",
        f"feed_meta:{user_id}",
        f"followers:{user_id}",
        f"following:{user_id}",
        f"user_counters:{user_id}",
        f"recent_activity:{user_id}"
    ]
    
    redis.delete(*keys_to_delete)
```

## Cache Warming Strategies

### 1. Proactive Cache Warming
```python
def warm_user_cache(user_id):
    # Pre-load frequently accessed data
    
    # Warm news feed cache
    feed_posts = get_recent_feed_posts(user_id, limit=100)
    for post in feed_posts:
        redis.zadd(f"feed:{user_id}", {post['id']: post['timestamp']})
    
    # Warm social graph cache
    followers = get_followers(user_id)
    redis.sadd(f"followers:{user_id}", *followers)
    
    # Warm content cache for user's posts
    user_posts = get_user_posts(user_id, limit=50)
    for post in user_posts:
        redis.hmset(f"post:{post['id']}", post)
```

### 2. Predictive Cache Loading
```python
def predictive_cache_loading():
    # Load trending content
    trending_posts = get_trending_posts(limit=100)
    for post in trending_posts:
        redis.hmset(f"post:{post['id']}", post)
        redis.expire(f"post:{post['id']}", 21600)  # 6 hours for trending
    
    # Load active users' data
    active_users = get_active_users(last_hours=1)
    for user_id in active_users:
        warm_user_cache(user_id)
```

## Performance Optimization

### 1. Connection Pooling
```python
import redis.connection

# Redis connection pool
redis_pool = redis.ConnectionPool(
    host='cache-cluster.abc123.cache.amazonaws.com',
    port=6379,
    max_connections=100,
    retry_on_timeout=True,
    socket_keepalive=True,
    socket_keepalive_options={}
)

redis_client = redis.Redis(connection_pool=redis_pool)
```

### 2. Pipeline Operations
```python
def batch_cache_operations(operations):
    pipe = redis_client.pipeline()
    
    for operation in operations:
        if operation['type'] == 'set':
            pipe.hmset(operation['key'], operation['data'])
        elif operation['type'] == 'get':
            pipe.hgetall(operation['key'])
        elif operation['type'] == 'increment':
            pipe.hincrby(operation['key'], operation['field'], operation['value'])
    
    return pipe.execute()
```

### 3. Compression
```python
import json
import gzip

def compress_cache_data(data):
    json_data = json.dumps(data)
    compressed = gzip.compress(json_data.encode('utf-8'))
    return compressed

def decompress_cache_data(compressed_data):
    decompressed = gzip.decompress(compressed_data)
    return json.loads(decompressed.decode('utf-8'))
```

## Monitoring and Metrics

### Key Performance Indicators
```python
# Cache hit ratio monitoring
def calculate_cache_hit_ratio():
    hits = redis.info()['keyspace_hits']
    misses = redis.info()['keyspace_misses']
    
    if hits + misses > 0:
        hit_ratio = hits / (hits + misses)
        return hit_ratio
    return 0

# Memory usage monitoring
def monitor_memory_usage():
    info = redis.info('memory')
    used_memory = info['used_memory']
    max_memory = info['maxmemory']
    
    usage_percentage = (used_memory / max_memory) * 100
    return usage_percentage
```

### CloudWatch Metrics
- **Cache Hit Ratio**: Target > 90%
- **Memory Utilization**: Target < 80%
- **CPU Utilization**: Target < 70%
- **Network I/O**: Monitor for bottlenecks
- **Evictions**: Track cache eviction patterns

### Alerting Thresholds
```yaml
alerts:
  cache_hit_ratio_low:
    threshold: 85%
    action: investigate_cache_strategy
  
  memory_usage_high:
    threshold: 85%
    action: scale_up_or_optimize
  
  high_eviction_rate:
    threshold: 1000/minute
    action: increase_cache_size
  
  connection_errors:
    threshold: 10/minute
    action: check_network_connectivity
```

## Cache Consistency

### 1. Event-Driven Invalidation
```python
def handle_post_update_event(event):
    post_id = event['post_id']
    user_id = event['user_id']
    
    # Invalidate post cache
    redis.delete(f"post:{post_id}")
    
    # Invalidate related feed caches
    followers = redis.smembers(f"followers:{user_id}")
    for follower_id in followers:
        redis.delete(f"feed:{follower_id}")
```

### 2. Cache Versioning
```python
def versioned_cache_set(key, data, version):
    versioned_key = f"{key}:v{version}"
    redis.hmset(versioned_key, data)
    redis.set(f"{key}:current_version", version)
    redis.expire(versioned_key, 3600)

def versioned_cache_get(key):
    current_version = redis.get(f"{key}:current_version")
    if current_version:
        versioned_key = f"{key}:v{current_version.decode()}"
        return redis.hgetall(versioned_key)
    return None
```

## Disaster Recovery

### 1. Multi-AZ Deployment
- **Primary Cluster**: Main cache cluster with read replicas
- **Failover**: Automatic failover to replica nodes
- **Backup**: Daily snapshots for data recovery

### 2. Cross-Region Replication
```python
def replicate_critical_cache_data():
    # Replicate user session data to backup region
    critical_keys = redis.keys("session:*")
    
    for key in critical_keys:
        data = redis.hgetall(key)
        backup_redis.hmset(key, data)
        
        ttl = redis.ttl(key)
        if ttl > 0:
            backup_redis.expire(key, ttl)
```

This comprehensive caching strategy ensures optimal performance, scalability, and reliability for the news feed system while minimizing database load and providing fast response times to users.
