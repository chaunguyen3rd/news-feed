# Database Architecture Documentation

## Database Layer Overview

The news feed system employs a polyglot persistence approach, using different database technologies optimized for specific data patterns and access requirements.

## Amazon Neptune - Graph Database

### Purpose
Manages social relationships and friend connections, optimized for graph traversal queries.

### Use Cases
- **Friend Relationships**: Store and query follower/following connections
- **Friend Recommendations**: Suggest new connections based on mutual friends
- **Social Graph Analytics**: Analyze network effects and influence patterns
- **Privacy Settings**: Manage complex relationship-based permissions

### Data Model
```gremlin
// Vertex Types
User: {
  id: string,
  username: string,
  created_at: timestamp,
  status: enum(active, inactive, suspended)
}

// Edge Types
FOLLOWS: {
  created_at: timestamp,
  status: enum(active, muted, blocked),
  notification_enabled: boolean
}

FRIENDS: {
  created_at: timestamp,
  status: enum(pending, accepted, declined),
  initiated_by: string
}
```

### Key Queries
```gremlin
// Get all followers of a user
g.V().has('User', 'id', userId)
  .in('FOLLOWS')
  .has('status', 'active')
  .valueMap()

// Get mutual friends
g.V().has('User', 'id', user1Id)
  .out('FRIENDS')
  .where(
    __.in('FRIENDS')
      .has('User', 'id', user2Id)
  )
  .valueMap()

// Friend recommendations (friends of friends)
g.V().has('User', 'id', userId)
  .out('FRIENDS')
  .out('FRIENDS')
  .where(
    __.not(
      __.in('FRIENDS')
        .has('User', 'id', userId)
    )
  )
  .groupCount()
  .order(local)
  .by(values, desc)
```

### Configuration
- **Instance Type**: db.r5.large for production
- **Multi-AZ**: Enabled for high availability
- **Backup**: Automated backups with 7-day retention
- **Monitoring**: CloudWatch metrics and Neptune-specific monitoring

### Performance Optimization
- **Read Replicas**: Up to 15 read replicas for read scaling
- **Connection Pooling**: Manage connections efficiently
- **Query Optimization**: Index frequently accessed properties
- **Bulk Loading**: Use Neptune Bulk Loader for large datasets

## Amazon RDS - Relational Database

### User Database (PostgreSQL)

#### Purpose
Stores user profile information, authentication data, and account settings.

#### Schema Design
```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    bio TEXT,
    profile_image_url VARCHAR(500),
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    status user_status DEFAULT 'active'
);

-- User settings table
CREATE TABLE user_settings (
    user_id UUID PRIMARY KEY REFERENCES users(id),
    privacy_level privacy_level DEFAULT 'public',
    email_notifications BOOLEAN DEFAULT TRUE,
    push_notifications BOOLEAN DEFAULT TRUE,
    feed_algorithm feed_algorithm DEFAULT 'chronological',
    language VARCHAR(10) DEFAULT 'en',
    timezone VARCHAR(50) DEFAULT 'UTC',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User sessions table
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    session_token VARCHAR(255) UNIQUE NOT NULL,
    device_info JSONB,
    ip_address INET,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    last_activity TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Indexes
```sql
-- Performance indexes
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_user_sessions_token ON user_sessions(session_token);
CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_expires ON user_sessions(expires_at);
```

### Post Database (PostgreSQL)

#### Purpose
Stores post metadata, content, and basic interaction data.

#### Schema Design
```sql
-- Posts table
CREATE TABLE posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    content TEXT NOT NULL,
    media_urls JSONB,
    post_type post_type DEFAULT 'text',
    visibility visibility_level DEFAULT 'public',
    location JSONB,
    tags TEXT[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    status post_status DEFAULT 'published'
);

-- Post interactions table
CREATE TABLE post_interactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id),
    user_id UUID NOT NULL REFERENCES users(id),
    interaction_type interaction_type NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(post_id, user_id, interaction_type)
);

-- Comments table
CREATE TABLE comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES posts(id),
    user_id UUID NOT NULL REFERENCES users(id),
    parent_comment_id UUID REFERENCES comments(id),
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);
```

#### Indexes
```sql
-- Performance indexes
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_post_interactions_post_id ON post_interactions(post_id);
CREATE INDEX idx_post_interactions_user_id ON post_interactions(user_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_comment_id);
```

### RDS Configuration
- **Engine**: PostgreSQL 15.x
- **Instance Class**: db.r5.xlarge for production
- **Multi-AZ**: Enabled for high availability
- **Read Replicas**: 2-3 read replicas for read scaling
- **Backup**: Automated backups with 30-day retention
- **Encryption**: Encryption at rest and in transit

## Amazon DynamoDB - NoSQL Database

### Posts Table

#### Purpose
High-performance storage for post content with fast read/write access patterns.

#### Table Design
```json
{
  "TableName": "Posts",
  "KeySchema": [
    {
      "AttributeName": "post_id",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "post_id",
      "AttributeType": "S"
    },
    {
      "AttributeName": "user_id",
      "AttributeType": "S"
    },
    {
      "AttributeName": "created_at",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "UserPostsIndex",
      "KeySchema": [
        {
          "AttributeName": "user_id",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "created_at",
          "KeyType": "RANGE"
        }
      ]
    }
  ]
}
```

#### Item Structure
```json
{
  "post_id": "post_123456789",
  "user_id": "user_987654321",
  "content": "This is a sample post content",
  "media_urls": ["https://s3.amazonaws.com/bucket/image1.jpg"],
  "post_type": "image",
  "visibility": "public",
  "tags": ["#technology", "#aws"],
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "city": "San Francisco"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z",
  "like_count": 42,
  "comment_count": 8,
  "share_count": 3,
  "ttl": 1735689000
}
```

### News Feeds Table

#### Purpose
Store pre-computed news feed data for fast retrieval.

#### Table Design
```json
{
  "TableName": "NewsFeeds",
  "KeySchema": [
    {
      "AttributeName": "user_id",
      "KeyType": "HASH"
    },
    {
      "AttributeName": "feed_timestamp",
      "KeyType": "RANGE"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "user_id",
      "AttributeType": "S"
    },
    {
      "AttributeName": "feed_timestamp",
      "AttributeType": "S"
    }
  ]
}
```

#### Item Structure
```json
{
  "user_id": "user_987654321",
  "feed_timestamp": "2024-01-15T10:30:00Z#post_123456789",
  "post_id": "post_123456789",
  "author_id": "user_111222333",
  "post_type": "image",
  "relevance_score": 0.85,
  "created_at": "2024-01-15T10:30:00Z",
  "ttl": 1735689000
}
```

### DynamoDB Configuration
- **Billing Mode**: On-demand for variable workloads
- **Auto Scaling**: Enabled for provisioned capacity if needed
- **Global Tables**: Multi-region replication for global users
- **Point-in-Time Recovery**: Enabled for data protection
- **Encryption**: Server-side encryption with AWS managed keys

### Access Patterns
```python
# Get user's news feed (paginated)
def get_news_feed(user_id, limit=20, last_key=None):
    response = dynamodb.query(
        TableName='NewsFeeds',
        KeyConditionExpression='user_id = :user_id',
        ExpressionAttributeValues={
            ':user_id': user_id
        },
        ScanIndexForward=False,  # Descending order
        Limit=limit,
        ExclusiveStartKey=last_key
    )
    return response

# Get user's posts
def get_user_posts(user_id, limit=20, last_key=None):
    response = dynamodb.query(
        TableName='Posts',
        IndexName='UserPostsIndex',
        KeyConditionExpression='user_id = :user_id',
        ExpressionAttributeValues={
            ':user_id': user_id
        },
        ScanIndexForward=False,
        Limit=limit,
        ExclusiveStartKey=last_key
    )
    return response
```

## Data Consistency Strategy

### Eventual Consistency
- **DynamoDB**: Eventually consistent reads for better performance
- **Cache Updates**: Asynchronous cache invalidation
- **Cross-Service**: Event-driven consistency between services

### Strong Consistency
- **RDS Transactions**: ACID properties for critical operations
- **User Authentication**: Immediate consistency for security
- **Financial Operations**: Strong consistency for billing/payments

## Backup and Recovery

### Automated Backups
- **RDS**: Automated backups with point-in-time recovery
- **DynamoDB**: Continuous backups with point-in-time recovery
- **Neptune**: Automated backups with 7-day retention

### Cross-Region Replication
- **DynamoDB Global Tables**: Multi-region active-active replication
- **RDS Cross-Region**: Read replicas in different regions
- **S3 Cross-Region**: Media file replication

### Disaster Recovery
- **RTO Target**: 4 hours for full service restoration
- **RPO Target**: 15 minutes maximum data loss
- **Failover Strategy**: Automated failover for critical services

## Performance Monitoring

### Database Metrics
- **Connection Pool Usage**: Monitor connection efficiency
- **Query Performance**: Slow query identification and optimization
- **Resource Utilization**: CPU, memory, and I/O monitoring

### Cost Optimization
- **Reserved Instances**: Long-term cost savings for predictable workloads
- **Right-sizing**: Regular review of instance sizes
- **Data Lifecycle**: Automated archival of old data

This database architecture provides a robust, scalable foundation that can handle the complex data requirements of a modern social media platform while maintaining high performance and availability.
