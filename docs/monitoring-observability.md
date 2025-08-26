# Monitoring and Observability Documentation

## Monitoring Strategy Overview

The news feed system implements comprehensive monitoring and observability using AWS native services and industry best practices to ensure system reliability, performance optimization, and proactive issue detection.

## Amazon CloudWatch

### Metrics Collection

#### Application Metrics
```yaml
CustomMetrics:
  - MetricName: PostCreationRate
    Namespace: NewsFeed/Application
    Dimensions:
      - Name: Service
        Value: WebService
    Unit: Count/Second
    
  - MetricName: FeedRetrievalLatency
    Namespace: NewsFeed/Application
    Dimensions:
      - Name: Service
        Value: NewsFeedService
    Unit: Milliseconds
    
  - MetricName: FanoutProcessingTime
    Namespace: NewsFeed/Application
    Dimensions:
      - Name: Service
        Value: FanoutService
    Unit: Milliseconds
    
  - MetricName: CacheHitRatio
    Namespace: NewsFeed/Cache
    Dimensions:
      - Name: CacheLayer
        Value: NewsFeedCache
    Unit: Percent
```

#### Infrastructure Metrics
```yaml
EKSMetrics:
  - cluster_cpu_utilization
  - cluster_memory_utilization
  - cluster_network_rx_bytes
  - cluster_network_tx_bytes
  - pod_cpu_utilization
  - pod_memory_utilization
  - pod_network_rx_bytes
  - pod_network_tx_bytes

DatabaseMetrics:
  RDS:
    - CPUUtilization
    - DatabaseConnections
    - ReadLatency
    - WriteLatency
    - ReadIOPS
    - WriteIOPS
    - FreeableMemory
    
  DynamoDB:
    - ConsumedReadCapacityUnits
    - ConsumedWriteCapacityUnits
    - ThrottledRequests
    - SystemErrors
    - UserErrors
    
  ElastiCache:
    - CPUUtilization
    - NetworkBytesIn
    - NetworkBytesOut
    - CacheHits
    - CacheMisses
    - Evictions
```

### CloudWatch Dashboards

#### Executive Dashboard
```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["NewsFeed/Application", "ActiveUsers", {"stat": "Sum"}],
          ["NewsFeed/Application", "PostsCreated", {"stat": "Sum"}],
          ["NewsFeed/Application", "FeedViews", {"stat": "Sum"}]
        ],
        "period": 300,
        "stat": "Sum",
        "region": "us-east-1",
        "title": "Key Business Metrics"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ApplicationELB", "ResponseTime", "LoadBalancer", "news-feed-alb"],
          ["NewsFeed/Application", "FeedRetrievalLatency", "Service", "NewsFeedService"]
        ],
        "period": 300,
        "stat": "Average",
        "region": "us-east-1",
        "title": "Response Time Metrics"
      }
    }
  ]
}
```

#### Technical Dashboard
```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/EKS", "cluster_cpu_utilization", "ClusterName", "news-feed-cluster"],
          ["AWS/EKS", "cluster_memory_utilization", "ClusterName", "news-feed-cluster"]
        ],
        "period": 300,
        "stat": "Average",
        "region": "us-east-1",
        "title": "EKS Cluster Resource Utilization"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ElastiCache", "CacheHitRatio", "CacheClusterId", "news-feed-cache"],
          ["AWS/ElastiCache", "CPUUtilization", "CacheClusterId", "news-feed-cache"]
        ],
        "period": 300,
        "stat": "Average",
        "region": "us-east-1",
        "title": "Cache Performance"
      }
    }
  ]
}
```

### CloudWatch Alarms

#### Critical Alarms
```yaml
CriticalAlarms:
  - AlarmName: HighErrorRate
    MetricName: 4XXError
    Namespace: AWS/ApplicationELB
    Statistic: Sum
    Period: 300
    EvaluationPeriods: 2
    Threshold: 100
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - arn:aws:sns:us-east-1:ACCOUNT:critical-alerts
      
  - AlarmName: DatabaseConnectionsHigh
    MetricName: DatabaseConnections
    Namespace: AWS/RDS
    Statistic: Average
    Period: 300
    EvaluationPeriods: 2
    Threshold: 80
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - arn:aws:sns:us-east-1:ACCOUNT:critical-alerts
      
  - AlarmName: CacheHitRatioLow
    MetricName: CacheHitRatio
    Namespace: NewsFeed/Cache
    Statistic: Average
    Period: 300
    EvaluationPeriods: 3
    Threshold: 85
    ComparisonOperator: LessThanThreshold
    AlarmActions:
      - arn:aws:sns:us-east-1:ACCOUNT:performance-alerts
```

#### Warning Alarms
```yaml
WarningAlarms:
  - AlarmName: HighResponseTime
    MetricName: TargetResponseTime
    Namespace: AWS/ApplicationELB
    Statistic: Average
    Period: 300
    EvaluationPeriods: 3
    Threshold: 2000
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - arn:aws:sns:us-east-1:ACCOUNT:performance-alerts
      
  - AlarmName: EKSCPUHigh
    MetricName: cluster_cpu_utilization
    Namespace: AWS/EKS
    Statistic: Average
    Period: 300
    EvaluationPeriods: 2
    Threshold: 75
    ComparisonOperator: GreaterThanThreshold
    AlarmActions:
      - arn:aws:sns:us-east-1:ACCOUNT:capacity-alerts
```

## AWS X-Ray Distributed Tracing

### Service Map Configuration
```python
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.core import patch_all

# Patch AWS SDK calls
patch_all()

@xray_recorder.capture('create_post')
def create_post(post_data):
    # Create subsegment for database operation
    subsegment = xray_recorder.begin_subsegment('database_insert')
    try:
        post_id = database.insert_post(post_data)
        subsegment.put_metadata('post_id', post_id)
    except Exception as e:
        subsegment.add_exception(e)
        raise
    finally:
        xray_recorder.end_subsegment()
    
    # Create subsegment for fanout operation
    subsegment = xray_recorder.begin_subsegment('fanout_trigger')
    try:
        fanout_service.trigger_fanout(post_id, post_data['user_id'])
    except Exception as e:
        subsegment.add_exception(e)
        raise
    finally:
        xray_recorder.end_subsegment()
    
    return post_id
```

### Trace Analysis
```python
# Custom trace annotations
@xray_recorder.capture('get_news_feed')
def get_news_feed(user_id, page_size=20):
    # Add annotations for filtering
    xray_recorder.put_annotation('user_id', user_id)
    xray_recorder.put_annotation('page_size', page_size)
    
    # Add metadata for debugging
    xray_recorder.put_metadata('request_timestamp', time.time())
    
    # Trace cache operations
    with xray_recorder.in_subsegment('cache_lookup'):
        cached_feed = cache.get_user_feed(user_id)
        
    if cached_feed:
        xray_recorder.put_annotation('cache_hit', True)
        return cached_feed
    else:
        xray_recorder.put_annotation('cache_hit', False)
        # Continue with database lookup...
```

### Performance Insights
```yaml
XRayInsights:
  - ServiceName: WebService
    Metrics:
      - ResponseTime
      - ErrorRate
      - Throughput
    Filters:
      - annotation.cache_hit = true
      - annotation.cache_hit = false
      
  - ServiceName: FanoutService
    Metrics:
      - ProcessingTime
      - FollowerCount
      - BatchSize
    Filters:
      - annotation.fanout_type = "push"
      - annotation.fanout_type = "pull"
```

## Container Insights

### EKS Monitoring
```yaml
ContainerInsights:
  ClusterName: news-feed-cluster
  Namespace: news-feed
  
  PodMetrics:
    - pod_cpu_utilization
    - pod_memory_utilization
    - pod_network_rx_bytes
    - pod_network_tx_bytes
    - pod_number_of_container_restarts
    
  ServiceMetrics:
    - service_number_of_running_pods
    - service_cpu_utilization
    - service_memory_utilization
    
  NodeMetrics:
    - node_cpu_utilization
    - node_memory_utilization
    - node_network_total_bytes
    - node_filesystem_utilization
```

### Custom Application Metrics
```python
import boto3
from datetime import datetime

cloudwatch = boto3.client('cloudwatch')

def publish_custom_metric(metric_name, value, unit='Count', dimensions=None):
    """Publish custom metrics to CloudWatch"""
    
    metric_data = {
        'MetricName': metric_name,
        'Value': value,
        'Unit': unit,
        'Timestamp': datetime.utcnow()
    }
    
    if dimensions:
        metric_data['Dimensions'] = dimensions
    
    cloudwatch.put_metric_data(
        Namespace='NewsFeed/Application',
        MetricData=[metric_data]
    )

# Usage examples
def track_post_creation():
    publish_custom_metric('PostsCreated', 1, 'Count', [
        {'Name': 'Service', 'Value': 'WebService'},
        {'Name': 'PostType', 'Value': 'image'}
    ])

def track_feed_retrieval_latency(latency_ms):
    publish_custom_metric('FeedRetrievalLatency', latency_ms, 'Milliseconds', [
        {'Name': 'Service', 'Value': 'NewsFeedService'}
    ])

def track_cache_performance(hit_ratio):
    publish_custom_metric('CacheHitRatio', hit_ratio, 'Percent', [
        {'Name': 'CacheLayer', 'Value': 'NewsFeedCache'}
    ])
```

## Logging Strategy

### Structured Logging
```python
import json
import logging
from datetime import datetime

class StructuredLogger:
    def __init__(self, service_name):
        self.service_name = service_name
        self.logger = logging.getLogger(service_name)
        
    def log(self, level, message, **kwargs):
        log_entry = {
            'timestamp': datetime.utcnow().isoformat(),
            'service': self.service_name,
            'level': level,
            'message': message,
            **kwargs
        }
        
        self.logger.log(getattr(logging, level.upper()), json.dumps(log_entry))

# Usage
logger = StructuredLogger('web-service')

def create_post_handler(request):
    user_id = request.get('user_id')
    
    logger.log('info', 'Post creation started', 
               user_id=user_id, 
               request_id=request.get('request_id'))
    
    try:
        post_id = create_post(request.get('post_data'))
        
        logger.log('info', 'Post created successfully',
                   user_id=user_id,
                   post_id=post_id,
                   request_id=request.get('request_id'))
        
        return {'status': 'success', 'post_id': post_id}
        
    except Exception as e:
        logger.log('error', 'Post creation failed',
                   user_id=user_id,
                   error=str(e),
                   request_id=request.get('request_id'))
        raise
```

### Log Aggregation
```yaml
LogGroups:
  - LogGroupName: /aws/eks/news-feed-cluster/cluster
    RetentionInDays: 30
    
  - LogGroupName: /aws/containerinsights/news-feed-cluster/application
    RetentionInDays: 14
    
  - LogGroupName: /aws/lambda/fanout-service
    RetentionInDays: 14
    
  - LogGroupName: /aws/rds/instance/news-feed-db/error
    RetentionInDays: 7

LogStreams:
  - LogStreamName: web-service-{pod-id}
    LogGroupName: /aws/containerinsights/news-feed-cluster/application
    
  - LogStreamName: fanout-service-{pod-id}
    LogGroupName: /aws/containerinsights/news-feed-cluster/application
```

### Log Insights Queries
```sql
-- Top error messages
fields @timestamp, service, message, error
| filter level = "error"
| stats count() by error
| sort count desc
| limit 10

-- Response time analysis
fields @timestamp, service, response_time
| filter service = "web-service"
| stats avg(response_time), max(response_time), min(response_time) by bin(5m)

-- User activity patterns
fields @timestamp, user_id, action
| filter action in ["post_created", "feed_viewed", "post_liked"]
| stats count() by user_id, action
| sort count desc
| limit 20

-- Cache performance analysis
fields @timestamp, cache_layer, hit_ratio
| filter cache_layer = "NewsFeedCache"
| stats avg(hit_ratio) by bin(1h)
```

## Alerting and Notification

### SNS Topics
```yaml
SNSTopics:
  - TopicName: critical-alerts
    DisplayName: Critical System Alerts
    Subscriptions:
      - Protocol: email
        Endpoint: oncall@company.com
      - Protocol: sms
        Endpoint: +1234567890
      - Protocol: https
        Endpoint: https://hooks.slack.com/services/xxx/yyy/zzz
        
  - TopicName: performance-alerts
    DisplayName: Performance Alerts
    Subscriptions:
      - Protocol: email
        Endpoint: devops@company.com
      - Protocol: https
        Endpoint: https://hooks.slack.com/services/xxx/yyy/zzz
        
  - TopicName: capacity-alerts
    DisplayName: Capacity Planning Alerts
    Subscriptions:
      - Protocol: email
        Endpoint: capacity@company.com
```

### Alert Escalation
```python
import boto3
from datetime import datetime, timedelta

def escalate_alert(alarm_name, alarm_state):
    """Escalate alerts based on duration and severity"""
    
    if alarm_state == 'ALARM':
        # Check if alarm has been active for more than 15 minutes
        alarm_history = cloudwatch.describe_alarm_history(
            AlarmName=alarm_name,
            MaxRecords=10
        )
        
        # Calculate alarm duration
        alarm_start = None
        for history in alarm_history['AlarmHistoryItems']:
            if history['HistoryItemType'] == 'StateUpdate':
                if 'ALARM' in history['HistorySummary']:
                    alarm_start = history['Timestamp']
                    break
        
        if alarm_start:
            duration = datetime.utcnow() - alarm_start.replace(tzinfo=None)
            
            if duration > timedelta(minutes=15):
                # Escalate to management
                sns.publish(
                    TopicArn='arn:aws:sns:us-east-1:ACCOUNT:management-alerts',
                    Subject=f'ESCALATED: {alarm_name}',
                    Message=f'Alarm {alarm_name} has been active for {duration}'
                )
```

## Business Intelligence and Analytics

### Custom Dashboards
```python
def create_business_dashboard():
    """Create business intelligence dashboard"""
    
    dashboard_body = {
        "widgets": [
            {
                "type": "metric",
                "properties": {
                    "metrics": [
                        ["NewsFeed/Business", "DailyActiveUsers"],
                        ["NewsFeed/Business", "MonthlyActiveUsers"],
                        ["NewsFeed/Business", "NewUserRegistrations"]
                    ],
                    "period": 86400,  # 24 hours
                    "stat": "Sum",
                    "region": "us-east-1",
                    "title": "User Engagement Metrics"
                }
            },
            {
                "type": "metric",
                "properties": {
                    "metrics": [
                        ["NewsFeed/Business", "PostsPerUser"],
                        ["NewsFeed/Business", "LikesPerPost"],
                        ["NewsFeed/Business", "CommentsPerPost"]
                    ],
                    "period": 3600,  # 1 hour
                    "stat": "Average",
                    "region": "us-east-1",
                    "title": "Content Engagement"
                }
            }
        ]
    }
    
    cloudwatch.put_dashboard(
        DashboardName='NewsFeed-Business-Metrics',
        DashboardBody=json.dumps(dashboard_body)
    )
```

### Performance Baselines
```yaml
PerformanceBaselines:
  ResponseTime:
    Target: 200ms
    Warning: 500ms
    Critical: 1000ms
    
  Throughput:
    Target: 1000 requests/second
    Warning: 800 requests/second
    Critical: 500 requests/second
    
  ErrorRate:
    Target: 0.1%
    Warning: 1%
    Critical: 5%
    
  CacheHitRatio:
    Target: 95%
    Warning: 90%
    Critical: 85%
```

## Incident Response

### Runbooks
```yaml
Runbooks:
  - Name: HighErrorRate
    Trigger: 4XX/5XX error rate > 5%
    Steps:
      1. Check ALB target group health
      2. Verify EKS pod status
      3. Check application logs for errors
      4. Scale up pods if needed
      5. Rollback deployment if recent
      
  - Name: DatabaseConnectionsHigh
    Trigger: RDS connections > 80% of max
    Steps:
      1. Check for long-running queries
      2. Verify connection pool settings
      3. Scale up RDS instance if needed
      4. Implement connection throttling
      
  - Name: CachePerformanceDegraded
    Trigger: Cache hit ratio < 85%
    Steps:
      1. Check cache memory utilization
      2. Verify cache eviction patterns
      3. Analyze cache key distribution
      4. Scale up cache cluster if needed
```

This comprehensive monitoring and observability strategy ensures proactive issue detection, rapid incident response, and continuous performance optimization for the news feed system.
