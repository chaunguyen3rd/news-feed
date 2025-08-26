# Compute Services Documentation

## Amazon EKS (Elastic Kubernetes Service)

### Overview
Amazon EKS is the core compute platform hosting all microservices in containerized pods. It provides managed Kubernetes control plane with high availability and security.

### Configuration
- **Kubernetes Version**: 1.28+
- **Node Groups**: Managed node groups across multiple AZs
- **Instance Types**: m5.large, m5.xlarge for general workloads
- **Scaling**: Horizontal Pod Autoscaler (HPA) and Cluster Autoscaler

### Key Features
- **Managed Control Plane**: AWS manages Kubernetes masters
- **Multi-AZ Deployment**: High availability across availability zones
- **IAM Integration**: Native AWS IAM for authentication and authorization
- **VPC Native Networking**: AWS VPC CNI for pod networking

## Web Services (EKS Pods)

### Purpose
Handle incoming HTTP requests from users, process API calls, and coordinate with other services.

### Specifications
- **Replicas**: 3 pods minimum for high availability
- **Resources**: 
  - CPU: 500m request, 1000m limit
  - Memory: 1Gi request, 2Gi limit
- **Auto Scaling**: Based on CPU utilization (70% threshold)

### Responsibilities
- **Request Routing**: Direct requests to appropriate services
- **Authentication**: Validate user tokens with Cognito
- **Rate Limiting**: Prevent abuse and ensure fair usage
- **Input Validation**: Sanitize and validate user inputs
- **Response Formatting**: Format responses for client consumption

### API Endpoints
```
POST /api/v1/posts          # Create new post
GET  /api/v1/feed           # Retrieve user's news feed
GET  /api/v1/posts/{id}     # Get specific post
PUT  /api/v1/posts/{id}     # Update post
DELETE /api/v1/posts/{id}   # Delete post
POST /api/v1/posts/{id}/like # Like/unlike post
```

### Health Checks
- **Liveness Probe**: `/health/live` endpoint
- **Readiness Probe**: `/health/ready` endpoint
- **Startup Probe**: `/health/startup` endpoint

## Fanout Services (EKS Pods)

### Purpose
Handle the distribution of posts to followers' feeds using the hybrid fanout strategy.

### Specifications
- **Replicas**: 2 pods for redundancy
- **Resources**:
  - CPU: 1000m request, 2000m limit
  - Memory: 2Gi request, 4Gi limit
- **Auto Scaling**: Based on queue depth and CPU utilization

### Fanout Strategy Implementation

#### Fanout on Write (Push Model)
```python
def fanout_on_write(post_id, user_id):
    # Get followers from Neptune
    followers = get_followers(user_id)
    
    # Filter based on user settings
    active_followers = filter_active_followers(followers)
    
    # For users with < 1000 followers
    if len(active_followers) < 1000:
        # Direct cache updates
        for follower in active_followers:
            update_news_feed_cache(follower, post_id)
    else:
        # Queue for batch processing
        send_to_fanout_queue(post_id, active_followers)
```

#### Fanout on Read (Pull Model)
```python
def fanout_on_read(user_id):
    # For celebrity users or on-demand requests
    following = get_following(user_id)
    recent_posts = get_recent_posts(following, limit=100)
    
    # Rank and filter posts
    ranked_posts = rank_posts(recent_posts, user_id)
    
    # Cache the result
    cache_news_feed(user_id, ranked_posts)
    return ranked_posts
```

### Integration Points
- **Neptune Graph DB**: Query follower/following relationships
- **SNS/SQS**: Send messages to fanout workers
- **ElastiCache**: Update news feed caches
- **DynamoDB**: Store post metadata

## News Feed Services (EKS Pods)

### Purpose
Retrieve and assemble personalized news feeds for users with content hydration.

### Specifications
- **Replicas**: 2 pods for load distribution
- **Resources**:
  - CPU: 750m request, 1500m limit
  - Memory: 1.5Gi request, 3Gi limit
- **Auto Scaling**: Based on request rate and response time

### Feed Assembly Process
```python
def get_news_feed(user_id, page_size=20, cursor=None):
    # 1. Get post IDs from news feed cache
    post_ids = get_cached_feed_ids(user_id, page_size, cursor)
    
    # 2. Hydrate posts with full content
    posts = []
    for post_id in post_ids:
        # Get post content from cache
        post_content = get_post_from_cache(post_id)
        
        # Get user info from cache
        user_info = get_user_from_cache(post_content.user_id)
        
        # Get interaction counts
        counts = get_interaction_counts(post_id)
        
        # Assemble full post object
        full_post = assemble_post(post_content, user_info, counts)
        posts.append(full_post)
    
    return paginated_response(posts, cursor)
```

### Cache Interaction
- **News Feed Cache**: Primary source for post IDs
- **Content Cache**: Post content and metadata
- **Social Graph Cache**: User relationships
- **Action Cache**: User interactions (likes, shares)
- **Counter Cache**: Aggregated counts

## Fanout Workers (EKS Pods)

### Purpose
Process messages from SQS queues to update news feed caches asynchronously.

### Specifications
- **Replicas**: 3 pods for parallel processing
- **Resources**:
  - CPU: 500m request, 1000m limit
  - Memory: 1Gi request, 2Gi limit
- **Auto Scaling**: Based on SQS queue depth

### Worker Process
```python
def process_fanout_message(message):
    post_id = message['post_id']
    follower_ids = message['follower_ids']
    
    # Batch update news feed caches
    batch_size = 100
    for i in range(0, len(follower_ids), batch_size):
        batch = follower_ids[i:i + batch_size]
        
        # Update news feed cache for batch
        update_news_feed_cache_batch(batch, post_id)
        
        # Update content cache
        update_content_cache(post_id)
        
        # Update counters
        increment_post_counter(post_id, 'fanout_count', len(batch))
```

### Message Processing
- **SQS Integration**: Long polling for efficient message consumption
- **Batch Processing**: Process multiple followers per message
- **Error Handling**: Dead letter queue for failed messages
- **Idempotency**: Handle duplicate messages gracefully

## Auto Scaling Configuration

### Horizontal Pod Autoscaler (HPA)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-services-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-services
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Cluster Autoscaler
- **Node Scaling**: Automatically add/remove EC2 instances
- **Instance Types**: Multiple instance types for cost optimization
- **Spot Instances**: Use spot instances for cost-effective scaling

## Container Management

### Amazon ECR (Elastic Container Registry)
- **Image Storage**: Secure, scalable container image registry
- **Image Scanning**: Vulnerability scanning for security
- **Lifecycle Policies**: Automatic cleanup of old images
- **Cross-Region Replication**: Multi-region image availability

### AWS Fargate Integration
- **Serverless Containers**: Optional for specific workloads
- **Use Cases**: Batch jobs, periodic tasks, development environments
- **Cost Optimization**: Pay only for actual resource usage

## Monitoring and Logging

### Container Insights
- **Pod Metrics**: CPU, memory, network, disk utilization
- **Cluster Metrics**: Node health, resource allocation
- **Application Metrics**: Custom metrics from applications

### Logging Strategy
- **Structured Logging**: JSON format for better parsing
- **Log Aggregation**: CloudWatch Logs for centralized logging
- **Log Retention**: Configurable retention periods

### Alerting
- **Resource Alerts**: High CPU, memory, or disk usage
- **Application Alerts**: High error rates, slow response times
- **Infrastructure Alerts**: Node failures, pod crashes

This compute architecture provides a robust, scalable foundation for the news feed system with proper resource management, auto-scaling, and monitoring capabilities.
