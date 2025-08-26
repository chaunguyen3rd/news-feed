# Deployment and Operations Documentation

## Deployment Strategy

### Container Orchestration with EKS

#### Cluster Setup
```yaml
# cluster-config.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: news-feed-cluster
  region: us-east-1
  version: "1.28"

vpc:
  cidr: 10.0.0.0/16
  nat:
    gateway: HighlyAvailable

availabilityZones:
  - us-east-1a
  - us-east-1b
  - us-east-1c

managedNodeGroups:
  - name: web-services-ng
    instanceType: m5.large
    minSize: 3
    maxSize: 20
    desiredCapacity: 6
    volumeSize: 50
    ssh:
      allow: false
    labels:
      workload-type: web-services
    taints:
      - key: workload-type
        value: web-services
        effect: NoSchedule
    
  - name: fanout-workers-ng
    instanceType: c5.xlarge
    minSize: 2
    maxSize: 15
    desiredCapacity: 4
    volumeSize: 30
    ssh:
      allow: false
    labels:
      workload-type: fanout-workers
    taints:
      - key: workload-type
        value: fanout-workers
        effect: NoSchedule

addons:
  - name: vpc-cni
    version: latest
  - name: coredns
    version: latest
  - name: kube-proxy
    version: latest
  - name: aws-ebs-csi-driver
    version: latest

cloudWatch:
  clusterLogging:
    enableTypes: ["*"]
```

#### Namespace Configuration
```yaml
# namespaces.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: news-feed
  labels:
    name: news-feed
    environment: production
---
apiVersion: v1
kind: Namespace
metadata:
  name: news-feed-staging
  labels:
    name: news-feed-staging
    environment: staging
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
  labels:
    name: monitoring
```

### Application Deployments

#### Web Services Deployment
```yaml
# web-services-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-services
  namespace: news-feed
  labels:
    app: web-services
    version: v1.0.0
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web-services
  template:
    metadata:
      labels:
        app: web-services
        version: v1.0.0
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: web-service-account
      nodeSelector:
        workload-type: web-services
      tolerations:
        - key: workload-type
          value: web-services
          effect: NoSchedule
      containers:
        - name: web-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/news-feed/web-service:v1.0.0
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: database-credentials
                  key: url
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: cache-credentials
                  key: url
            - name: AWS_REGION
              value: us-east-1
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              cpu: 1000m
              memory: 2Gi
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          startupProbe:
            httpGet:
              path: /health/startup
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 30
---
apiVersion: v1
kind: Service
metadata:
  name: web-services-service
  namespace: news-feed
  labels:
    app: web-services
spec:
  selector:
    app: web-services
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
  type: ClusterIP
```

#### Fanout Services Deployment
```yaml
# fanout-services-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fanout-services
  namespace: news-feed
  labels:
    app: fanout-services
    version: v1.0.0
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: fanout-services
  template:
    metadata:
      labels:
        app: fanout-services
        version: v1.0.0
    spec:
      serviceAccountName: fanout-service-account
      nodeSelector:
        workload-type: fanout-workers
      tolerations:
        - key: workload-type
          value: fanout-workers
          effect: NoSchedule
      containers:
        - name: fanout-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/news-feed/fanout-service:v1.0.0
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: NEPTUNE_ENDPOINT
              valueFrom:
                secretKeyRef:
                  name: graph-db-credentials
                  key: endpoint
            - name: SQS_QUEUE_URL
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: sqs_queue_url
          resources:
            requests:
              cpu: 1000m
              memory: 2Gi
            limits:
              cpu: 2000m
              memory: 4Gi
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Auto Scaling Configuration

#### Horizontal Pod Autoscaler
```yaml
# hpa-web-services.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-services-hpa
  namespace: news-feed
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-services
  minReplicas: 6
  maxReplicas: 50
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
    - type: Pods
      pods:
        metric:
          name: requests_per_second
        target:
          type: AverageValue
          averageValue: "100"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15
        - type: Pods
          value: 4
          periodSeconds: 15
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
      selectPolicy: Min
```

#### Cluster Autoscaler
```yaml
# cluster-autoscaler.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
  labels:
    app: cluster-autoscaler
spec:
  selector:
    matchLabels:
      app: cluster-autoscaler
  template:
    metadata:
      labels:
        app: cluster-autoscaler
      annotations:
        prometheus.io/scrape: 'true'
        prometheus.io/port: '8085'
    spec:
      serviceAccount: cluster-autoscaler
      containers:
        - image: k8s.gcr.io/autoscaling/cluster-autoscaler:v1.21.0
          name: cluster-autoscaler
          resources:
            limits:
              cpu: 100m
              memory: 300Mi
            requests:
              cpu: 100m
              memory: 300Mi
          command:
            - ./cluster-autoscaler
            - --v=4
            - --stderrthreshold=info
            - --cloud-provider=aws
            - --skip-nodes-with-local-storage=false
            - --expander=least-waste
            - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/news-feed-cluster
            - --balance-similar-node-groups
            - --skip-nodes-with-system-pods=false
          volumeMounts:
            - name: ssl-certs
              mountPath: /etc/ssl/certs/ca-certificates.crt
              readOnly: true
          imagePullPolicy: "Always"
      volumes:
        - name: ssl-certs
          hostPath:
            path: "/etc/ssl/certs/ca-bundle.crt"
```

## CI/CD Pipeline

### GitHub Actions Workflow
```yaml
# .github/workflows/deploy.yml
name: Deploy to EKS

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  EKS_CLUSTER_NAME: news-feed-cluster
  ECR_REPOSITORY: news-feed

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'
          
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov
          
      - name: Run tests
        run: |
          pytest tests/ --cov=src/ --cov-report=xml
          
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    
    strategy:
      matrix:
        service: [web-service, fanout-service, newsfeed-service]
        
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
          
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
        
      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG ./services/${{ matrix.service }}
          docker push $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:latest

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
          
      - name: Update kube config
        run: aws eks update-kubeconfig --name $EKS_CLUSTER_NAME --region $AWS_REGION
        
      - name: Deploy to EKS
        env:
          IMAGE_TAG: ${{ github.sha }}
        run: |
          # Update image tags in deployment files
          sed -i "s|:latest|:$IMAGE_TAG|g" k8s/deployments/*.yaml
          
          # Apply configurations
          kubectl apply -f k8s/namespaces/
          kubectl apply -f k8s/configmaps/
          kubectl apply -f k8s/secrets/
          kubectl apply -f k8s/deployments/
          kubectl apply -f k8s/services/
          kubectl apply -f k8s/ingress/
          
          # Wait for rollout to complete
          kubectl rollout status deployment/web-services -n news-feed
          kubectl rollout status deployment/fanout-services -n news-feed
          kubectl rollout status deployment/newsfeed-services -n news-feed
```

### Blue/Green Deployment
```yaml
# blue-green-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: web-services-rollout
  namespace: news-feed
spec:
  replicas: 6
  strategy:
    blueGreen:
      activeService: web-services-active
      previewService: web-services-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 30
      prePromotionAnalysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: web-services-preview
      postPromotionAnalysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: web-services-active
  selector:
    matchLabels:
      app: web-services
  template:
    metadata:
      labels:
        app: web-services
    spec:
      containers:
        - name: web-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/news-feed/web-service:latest
          ports:
            - containerPort: 8080
```

### Canary Deployment
```yaml
# canary-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: fanout-services-rollout
  namespace: news-feed
spec:
  replicas: 4
  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause: {duration: 10m}
        - setWeight: 40
        - pause: {duration: 10m}
        - setWeight: 60
        - pause: {duration: 10m}
        - setWeight: 80
        - pause: {duration: 10m}
      analysis:
        templates:
          - templateName: error-rate
        args:
          - name: service-name
            value: fanout-services
        startingStep: 2
        interval: 5m
  selector:
    matchLabels:
      app: fanout-services
  template:
    metadata:
      labels:
        app: fanout-services
    spec:
      containers:
        - name: fanout-service
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/news-feed/fanout-service:latest
```

## Configuration Management

### ConfigMaps
```yaml
# app-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: news-feed
data:
  # Database configuration
  database_pool_size: "20"
  database_timeout: "30"
  
  # Cache configuration
  cache_ttl_seconds: "3600"
  cache_max_connections: "100"
  
  # Queue configuration
  sqs_queue_url: "https://sqs.us-east-1.amazonaws.com/123456789012/fanout-queue"
  sqs_visibility_timeout: "300"
  sqs_max_receive_count: "3"
  
  # Feature flags
  enable_fanout_on_read: "true"
  enable_content_compression: "true"
  enable_metrics_collection: "true"
  
  # Rate limiting
  rate_limit_requests_per_minute: "1000"
  rate_limit_burst_size: "2000"
```

### Secrets Management
```yaml
# secrets.yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-credentials
  namespace: news-feed
type: Opaque
data:
  url: <base64-encoded-database-url>
  username: <base64-encoded-username>
  password: <base64-encoded-password>
---
apiVersion: v1
kind: Secret
metadata:
  name: cache-credentials
  namespace: news-feed
type: Opaque
data:
  url: <base64-encoded-redis-url>
  auth_token: <base64-encoded-auth-token>
---
apiVersion: v1
kind: Secret
metadata:
  name: graph-db-credentials
  namespace: news-feed
type: Opaque
data:
  endpoint: <base64-encoded-neptune-endpoint>
  port: <base64-encoded-port>
```

### External Secrets Operator
```yaml
# external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-secret
  namespace: news-feed
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: database-credentials
    creationPolicy: Owner
  data:
    - secretKey: url
      remoteRef:
        key: news-feed/database
        property: url
    - secretKey: username
      remoteRef:
        key: news-feed/database
        property: username
    - secretKey: password
      remoteRef:
        key: news-feed/database
        property: password
```

## Backup and Disaster Recovery

### Database Backup Strategy
```yaml
# Database backup configuration
RDSBackup:
  automated_backup_retention_period: 30
  backup_window: "03:00-04:00"
  maintenance_window: "sun:04:00-sun:05:00"
  copy_tags_to_snapshot: true
  delete_automated_backups: false
  
DynamoDBBackup:
  point_in_time_recovery: enabled
  backup_retention_period: 35
  
NeptuneBackup:
  backup_retention_period: 7
  backup_window: "03:30-04:30"
```

### Application State Backup
```bash
#!/bin/bash
# backup-application-state.sh

# Backup Kubernetes configurations
kubectl get all -n news-feed -o yaml > backup/k8s-resources-$(date +%Y%m%d).yaml

# Backup ConfigMaps and Secrets
kubectl get configmaps -n news-feed -o yaml > backup/configmaps-$(date +%Y%m%d).yaml
kubectl get secrets -n news-feed -o yaml > backup/secrets-$(date +%Y%m%d).yaml

# Backup Ingress configurations
kubectl get ingress -n news-feed -o yaml > backup/ingress-$(date +%Y%m%d).yaml

# Upload to S3
aws s3 cp backup/ s3://news-feed-backups/kubernetes/ --recursive
```

### Disaster Recovery Procedures
```yaml
# disaster-recovery-runbook.yaml
DisasterRecoveryProcedures:
  RTO: 4 hours  # Recovery Time Objective
  RPO: 15 minutes  # Recovery Point Objective
  
  Steps:
    1. Assess Impact:
       - Determine scope of outage
       - Identify affected services
       - Estimate recovery time
       
    2. Activate DR Site:
       - Switch DNS to DR region
       - Restore database from backup
       - Deploy application to DR cluster
       
    3. Data Recovery:
       - Restore RDS from point-in-time backup
       - Restore DynamoDB from backup
       - Sync S3 data from cross-region replication
       
    4. Application Recovery:
       - Deploy latest application images
       - Restore configuration from backup
       - Verify service connectivity
       
    5. Validation:
       - Run health checks
       - Verify data integrity
       - Test critical user flows
       
    6. Communication:
       - Update status page
       - Notify stakeholders
       - Document lessons learned
```

## Operational Procedures

### Health Checks and Monitoring
```python
# health-check-service.py
from flask import Flask, jsonify
import redis
import psycopg2
import boto3
from datetime import datetime

app = Flask(__name__)

@app.route('/health/live')
def liveness_check():
    """Basic liveness check - service is running"""
    return jsonify({
        'status': 'healthy',
        'timestamp': datetime.utcnow().isoformat(),
        'service': 'web-service'
    })

@app.route('/health/ready')
def readiness_check():
    """Readiness check - service can handle requests"""
    checks = {}
    overall_status = 'healthy'
    
    # Check database connectivity
    try:
        conn = psycopg2.connect(DATABASE_URL)
        conn.close()
        checks['database'] = 'healthy'
    except Exception as e:
        checks['database'] = f'unhealthy: {str(e)}'
        overall_status = 'unhealthy'
    
    # Check cache connectivity
    try:
        r = redis.Redis.from_url(REDIS_URL)
        r.ping()
        checks['cache'] = 'healthy'
    except Exception as e:
        checks['cache'] = f'unhealthy: {str(e)}'
        overall_status = 'unhealthy'
    
    # Check external dependencies
    try:
        # Check SQS queue
        sqs = boto3.client('sqs')
        sqs.get_queue_attributes(QueueUrl=SQS_QUEUE_URL)
        checks['message_queue'] = 'healthy'
    except Exception as e:
        checks['message_queue'] = f'unhealthy: {str(e)}'
        overall_status = 'unhealthy'
    
    return jsonify({
        'status': overall_status,
        'checks': checks,
        'timestamp': datetime.utcnow().isoformat()
    }), 200 if overall_status == 'healthy' else 503

@app.route('/health/startup')
def startup_check():
    """Startup check - service initialization complete"""
    # Check if all required resources are initialized
    initialization_checks = [
        'database_pool_initialized',
        'cache_connections_established',
        'message_queue_connected',
        'configuration_loaded'
    ]
    
    # Simulate initialization checks
    all_initialized = True  # Replace with actual checks
    
    return jsonify({
        'status': 'ready' if all_initialized else 'initializing',
        'timestamp': datetime.utcnow().isoformat()
    }), 200 if all_initialized else 503
```

### Maintenance Procedures
```bash
#!/bin/bash
# maintenance-procedures.sh

# Rolling restart of services
rolling_restart() {
    local deployment=$1
    local namespace=$2
    
    echo "Starting rolling restart of $deployment in namespace $namespace"
    kubectl rollout restart deployment/$deployment -n $namespace
    kubectl rollout status deployment/$deployment -n $namespace --timeout=600s
    echo "Rolling restart completed for $deployment"
}

# Database maintenance
database_maintenance() {
    echo "Starting database maintenance"
    
    # Create backup before maintenance
    aws rds create-db-snapshot \
        --db-instance-identifier news-feed-db \
        --db-snapshot-identifier news-feed-db-maintenance-$(date +%Y%m%d-%H%M%S)
    
    # Wait for backup completion
    aws rds wait db-snapshot-completed \
        --db-snapshot-identifier news-feed-db-maintenance-$(date +%Y%m%d-%H%M%S)
    
    echo "Database maintenance backup completed"
}

# Cache maintenance
cache_maintenance() {
    echo "Starting cache maintenance"
    
    # Warm up cache after maintenance
    kubectl exec -n news-feed deployment/web-services -- \
        python scripts/warm_cache.py
    
    echo "Cache maintenance completed"
}

# Certificate renewal
certificate_renewal() {
    echo "Checking certificate expiration"
    
    # Check certificate expiration (30 days)
    aws acm describe-certificate \
        --certificate-arn $CERTIFICATE_ARN \
        --query 'Certificate.NotAfter' \
        --output text
    
    echo "Certificate check completed"
}

# Main maintenance routine
main() {
    case $1 in
        "rolling-restart")
            rolling_restart $2 $3
            ;;
        "database")
            database_maintenance
            ;;
        "cache")
            cache_maintenance
            ;;
        "certificates")
            certificate_renewal
            ;;
        *)
            echo "Usage: $0 {rolling-restart|database|cache|certificates}"
            exit 1
            ;;
    esac
}

main "$@"
```

This comprehensive deployment and operations documentation provides the foundation for reliable, scalable operations of the news feed system with proper automation, monitoring, and disaster recovery capabilities.
