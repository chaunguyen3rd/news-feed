# Networking and Security Documentation

## Network Architecture

### Amazon VPC (Virtual Private Cloud)

#### VPC Configuration
```yaml
VPC:
  CIDR: 10.0.0.0/16
  EnableDnsHostnames: true
  EnableDnsSupport: true
  Tenancy: default
  
Availability Zones: 3 (us-east-1a, us-east-1b, us-east-1c)
```

#### Subnet Design
```yaml
Public Subnets:
  - Name: public-subnet-1a
    CIDR: 10.0.1.0/24
    AZ: us-east-1a
    Purpose: Load balancers, NAT gateways
    
  - Name: public-subnet-1b
    CIDR: 10.0.2.0/24
    AZ: us-east-1b
    Purpose: Load balancers, NAT gateways
    
  - Name: public-subnet-1c
    CIDR: 10.0.3.0/24
    AZ: us-east-1c
    Purpose: Load balancers, NAT gateways

Private Subnets:
  - Name: private-app-subnet-1a
    CIDR: 10.0.11.0/24
    AZ: us-east-1a
    Purpose: EKS worker nodes, application services
    
  - Name: private-app-subnet-1b
    CIDR: 10.0.12.0/24
    AZ: us-east-1b
    Purpose: EKS worker nodes, application services
    
  - Name: private-app-subnet-1c
    CIDR: 10.0.13.0/24
    AZ: us-east-1c
    Purpose: EKS worker nodes, application services

Database Subnets:
  - Name: private-db-subnet-1a
    CIDR: 10.0.21.0/24
    AZ: us-east-1a
    Purpose: RDS, ElastiCache, Neptune
    
  - Name: private-db-subnet-1b
    CIDR: 10.0.22.0/24
    AZ: us-east-1b
    Purpose: RDS, ElastiCache, Neptune
    
  - Name: private-db-subnet-1c
    CIDR: 10.0.23.0/24
    AZ: us-east-1c
    Purpose: RDS, ElastiCache, Neptune
```

### Internet Gateway and NAT Gateways

#### Internet Gateway
```yaml
InternetGateway:
  Name: news-feed-igw
  AttachedTo: news-feed-vpc
  Purpose: Internet access for public subnets
```

#### NAT Gateways
```yaml
NAT Gateways:
  - Name: nat-gateway-1a
    Subnet: public-subnet-1a
    ElasticIP: allocated
    Purpose: Outbound internet for private-app-subnet-1a
    
  - Name: nat-gateway-1b
    Subnet: public-subnet-1b
    ElasticIP: allocated
    Purpose: Outbound internet for private-app-subnet-1b
    
  - Name: nat-gateway-1c
    Subnet: public-subnet-1c
    ElasticIP: allocated
    Purpose: Outbound internet for private-app-subnet-1c
```

### Route Tables

#### Public Route Table
```yaml
PublicRouteTable:
  Routes:
    - Destination: 0.0.0.0/0
      Target: InternetGateway
    - Destination: 10.0.0.0/16
      Target: Local
  AssociatedSubnets:
    - public-subnet-1a
    - public-subnet-1b
    - public-subnet-1c
```

#### Private Route Tables
```yaml
PrivateRouteTable1A:
  Routes:
    - Destination: 0.0.0.0/0
      Target: nat-gateway-1a
    - Destination: 10.0.0.0/16
      Target: Local
  AssociatedSubnets:
    - private-app-subnet-1a
    - private-db-subnet-1a

PrivateRouteTable1B:
  Routes:
    - Destination: 0.0.0.0/0
      Target: nat-gateway-1b
    - Destination: 10.0.0.0/16
      Target: Local
  AssociatedSubnets:
    - private-app-subnet-1b
    - private-db-subnet-1b

PrivateRouteTable1C:
  Routes:
    - Destination: 0.0.0.0/0
      Target: nat-gateway-1c
    - Destination: 10.0.0.0/16
      Target: Local
  AssociatedSubnets:
    - private-app-subnet-1c
    - private-db-subnet-1c
```

## Load Balancing

### Application Load Balancer (ALB)

#### Configuration
```yaml
ApplicationLoadBalancer:
  Name: news-feed-alb
  Scheme: internet-facing
  Type: application
  IpAddressType: ipv4
  Subnets:
    - public-subnet-1a
    - public-subnet-1b
    - public-subnet-1c
  SecurityGroups:
    - alb-security-group
```

#### Target Groups
```yaml
TargetGroups:
  - Name: web-services-tg
    Protocol: HTTP
    Port: 80
    VPC: news-feed-vpc
    HealthCheck:
      Protocol: HTTP
      Path: /health
      HealthyThreshold: 2
      UnhealthyThreshold: 3
      Timeout: 5
      Interval: 30
    Targets: EKS worker nodes
    
  - Name: api-services-tg
    Protocol: HTTP
    Port: 8080
    VPC: news-feed-vpc
    HealthCheck:
      Protocol: HTTP
      Path: /api/health
      HealthyThreshold: 2
      UnhealthyThreshold: 3
      Timeout: 5
      Interval: 30
    Targets: EKS worker nodes
```

#### Listener Rules
```yaml
Listeners:
  - Port: 443
    Protocol: HTTPS
    SSL Certificate: ACM certificate
    Rules:
      - Condition: path-pattern /api/*
        Action: forward to api-services-tg
      - Condition: default
        Action: forward to web-services-tg
        
  - Port: 80
    Protocol: HTTP
    Rules:
      - Condition: default
        Action: redirect to HTTPS
```

### API Gateway

#### Configuration
```yaml
APIGateway:
  Name: news-feed-api
  Type: REST
  EndpointType: REGIONAL
  
Resources:
  /posts:
    Methods: [GET, POST, PUT, DELETE]
    Authorization: AWS_IAM
    
  /feed:
    Methods: [GET]
    Authorization: AWS_IAM
    
  /users:
    Methods: [GET, PUT]
    Authorization: AWS_IAM
```

#### Rate Limiting
```yaml
UsagePlans:
  - Name: standard-plan
    Throttle:
      BurstLimit: 2000
      RateLimit: 1000
    Quota:
      Limit: 100000
      Period: DAY
      
  - Name: premium-plan
    Throttle:
      BurstLimit: 5000
      RateLimit: 2500
    Quota:
      Limit: 1000000
      Period: DAY
```

## Content Delivery Network

### Amazon CloudFront

#### Distribution Configuration
```yaml
CloudFrontDistribution:
  Origins:
    - DomainName: news-feed-alb-123456789.us-east-1.elb.amazonaws.com
      Id: ALB-Origin
      CustomOriginConfig:
        HTTPPort: 80
        HTTPSPort: 443
        OriginProtocolPolicy: https-only
        
    - DomainName: news-feed-media.s3.amazonaws.com
      Id: S3-Origin
      S3OriginConfig:
        OriginAccessIdentity: cloudfront-oai
        
  DefaultCacheBehavior:
    TargetOriginId: ALB-Origin
    ViewerProtocolPolicy: redirect-to-https
    CachePolicyId: managed-caching-optimized
    
  CacheBehaviors:
    - PathPattern: /media/*
      TargetOriginId: S3-Origin
      ViewerProtocolPolicy: https-only
      CachePolicyId: managed-caching-optimized-for-uncompressed-objects
      TTL:
        DefaultTTL: 86400  # 24 hours
        MaxTTL: 31536000   # 1 year
```

#### Edge Locations
- **Global Distribution**: 400+ edge locations worldwide
- **Regional Caches**: 13 regional edge caches
- **Custom Headers**: Add custom headers for origin identification

## Security Architecture

### AWS WAF (Web Application Firewall)

#### Rule Groups
```yaml
WAFRuleGroups:
  - Name: AWSManagedRulesCommonRuleSet
    Priority: 1
    Rules:
      - GenericRFI_QUERYARGUMENTS
      - GenericRFI_BODY
      - SizeRestrictions_QUERYSTRING
      - SizeRestrictions_Cookie
      - SizeRestrictions_BODY
      
  - Name: AWSManagedRulesKnownBadInputsRuleSet
    Priority: 2
    Rules:
      - Host_localhost_HEADER
      - PROPFIND_METHOD
      - ExploitablePaths_URIPATH
      
  - Name: CustomRateLimitRuleSet
    Priority: 3
    Rules:
      - RateLimitRule:
          Limit: 2000
          Window: 300  # 5 minutes
          Action: BLOCK
```

#### Custom Rules
```yaml
CustomRules:
  - Name: BlockSuspiciousUserAgents
    Priority: 10
    Statement:
      ByteMatchStatement:
        SearchString: "bot|crawler|spider"
        FieldToMatch:
          SingleHeader:
            Name: user-agent
    Action: BLOCK
    
  - Name: GeoBlocking
    Priority: 20
    Statement:
      GeoMatchStatement:
        CountryCodes: ["CN", "RU", "KP"]  # Example blocked countries
    Action: BLOCK
```

### Security Groups

#### ALB Security Group
```yaml
ALBSecurityGroup:
  Name: alb-security-group
  InboundRules:
    - Protocol: TCP
      Port: 443
      Source: 0.0.0.0/0
      Description: HTTPS from internet
      
    - Protocol: TCP
      Port: 80
      Source: 0.0.0.0/0
      Description: HTTP from internet (redirect to HTTPS)
      
  OutboundRules:
    - Protocol: TCP
      Port: 80
      Destination: eks-worker-sg
      Description: HTTP to EKS workers
      
    - Protocol: TCP
      Port: 8080
      Destination: eks-worker-sg
      Description: API traffic to EKS workers
```

#### EKS Worker Security Group
```yaml
EKSWorkerSecurityGroup:
  Name: eks-worker-security-group
  InboundRules:
    - Protocol: TCP
      Port: 80
      Source: alb-security-group
      Description: HTTP from ALB
      
    - Protocol: TCP
      Port: 8080
      Source: alb-security-group
      Description: API traffic from ALB
      
    - Protocol: TCP
      Port: 443
      Source: eks-control-plane-sg
      Description: HTTPS from EKS control plane
      
    - Protocol: ALL
      Source: self
      Description: Inter-pod communication
      
  OutboundRules:
    - Protocol: TCP
      Port: 5432
      Destination: database-sg
      Description: PostgreSQL to RDS
      
    - Protocol: TCP
      Port: 6379
      Destination: cache-sg
      Description: Redis to ElastiCache
      
    - Protocol: TCP
      Port: 8182
      Destination: graph-db-sg
      Description: Gremlin to Neptune
      
    - Protocol: TCP
      Port: 443
      Destination: 0.0.0.0/0
      Description: HTTPS outbound
```

#### Database Security Group
```yaml
DatabaseSecurityGroup:
  Name: database-security-group
  InboundRules:
    - Protocol: TCP
      Port: 5432
      Source: eks-worker-sg
      Description: PostgreSQL from EKS workers
      
    - Protocol: TCP
      Port: 6379
      Source: eks-worker-sg
      Description: Redis from EKS workers
      
    - Protocol: TCP
      Port: 8182
      Source: eks-worker-sg
      Description: Neptune from EKS workers
      
  OutboundRules: []  # No outbound rules needed
```

### Identity and Access Management (IAM)

#### EKS Service Roles
```yaml
EKSClusterRole:
  RoleName: EKSClusterRole
  AssumeRolePolicyDocument:
    Version: '2012-10-17'
    Statement:
      - Effect: Allow
        Principal:
          Service: eks.amazonaws.com
        Action: sts:AssumeRole
  ManagedPolicyArns:
    - arn:aws:iam::aws:policy/AmazonEKSClusterPolicy

EKSNodeGroupRole:
  RoleName: EKSNodeGroupRole
  AssumeRolePolicyDocument:
    Version: '2012-10-17'
    Statement:
      - Effect: Allow
        Principal:
          Service: ec2.amazonaws.com
        Action: sts:AssumeRole
  ManagedPolicyArns:
    - arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
    - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
    - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
```

#### Application Service Roles
```yaml
WebServiceRole:
  RoleName: WebServiceRole
  AssumeRolePolicyDocument:
    Version: '2012-10-17'
    Statement:
      - Effect: Allow
        Principal:
          Service: eks.amazonaws.com
        Action: sts:AssumeRole
        Condition:
          StringEquals:
            'aws:RequestedRegion': 'us-east-1'
  Policies:
    - PolicyName: S3MediaAccess
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Action:
              - s3:GetObject
              - s3:PutObject
              - s3:DeleteObject
            Resource: 
              - arn:aws:s3:::news-feed-media/*
              
    - PolicyName: DynamoDBAccess
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Action:
              - dynamodb:GetItem
              - dynamodb:PutItem
              - dynamodb:UpdateItem
              - dynamodb:DeleteItem
              - dynamodb:Query
              - dynamodb:Scan
            Resource:
              - arn:aws:dynamodb:us-east-1:*:table/Posts
              - arn:aws:dynamodb:us-east-1:*:table/NewsFeeds
```

### Kubernetes RBAC

#### Service Accounts
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web-service-account
  namespace: news-feed
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::ACCOUNT:role/WebServiceRole
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: news-feed
  name: web-service-role
rules:
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: web-service-binding
  namespace: news-feed
subjects:
- kind: ServiceAccount
  name: web-service-account
  namespace: news-feed
roleRef:
  kind: Role
  name: web-service-role
  apiGroup: rbac.authorization.k8s.io
```

### Network Policies

#### Pod-to-Pod Communication
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-service-network-policy
  namespace: news-feed
spec:
  podSelector:
    matchLabels:
      app: web-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: fanout-service
    ports:
    - protocol: TCP
      port: 8080
  - to: []  # Allow all outbound for external services
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 5432
    - protocol: TCP
      port: 6379
```

## SSL/TLS Configuration

### Certificate Management
```yaml
ACMCertificate:
  DomainName: api.newsfeed.com
  SubjectAlternativeNames:
    - "*.newsfeed.com"
    - newsfeed.com
  ValidationMethod: DNS
  
CertificateValidation:
  Type: DNS
  HostedZoneId: Z123456789
```

### TLS Policies
```yaml
TLSPolicy:
  MinimumProtocolVersion: TLSv1.2
  CipherSuites:
    - ECDHE-RSA-AES128-GCM-SHA256
    - ECDHE-RSA-AES256-GCM-SHA384
    - ECDHE-RSA-AES128-SHA256
    - ECDHE-RSA-AES256-SHA384
  PreferServerCipherSuites: true
```

## Monitoring and Logging

### VPC Flow Logs
```yaml
VPCFlowLogs:
  ResourceType: VPC
  ResourceId: vpc-12345678
  TrafficType: ALL
  LogDestinationType: cloud-watch-logs
  LogGroupName: /aws/vpc/flowlogs
  DeliverLogsPermissionArn: arn:aws:iam::ACCOUNT:role/flowlogsRole
```

### Security Monitoring
```yaml
SecurityMonitoring:
  GuardDuty:
    Enabled: true
    FindingPublishingFrequency: FIFTEEN_MINUTES
    
  SecurityHub:
    Enabled: true
    Standards:
      - AWS Foundational Security Standard
      - CIS AWS Foundations Benchmark
      
  Config:
    Enabled: true
    Rules:
      - s3-bucket-public-access-prohibited
      - ec2-security-group-attached-to-eni
      - rds-storage-encrypted
```

This comprehensive networking and security architecture provides multiple layers of protection while ensuring high availability, scalability, and performance for the news feed system.
