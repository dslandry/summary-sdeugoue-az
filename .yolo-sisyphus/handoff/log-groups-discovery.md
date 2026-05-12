# Transduction Workflows - CloudWatch Log Groups Discovery

**Account:** 140023396519 | **Region:** us-east-1 | **Date:** 2026-05-11

## Key Log Group Categories

### 1. ECS Container Insights (Workflow Worker Metrics)
| Log Group | StoredBytes |
|-----------|-------------|
| `/aws/ecs/containerinsights/prod-aws-service-ECSCluster7D463CD4-FFpbn5su2B6a/performance` | 404 MB |

**Services running in ECS cluster:**
- `secops-risk-aws-beat-service`
- `secops-risk-aws-worker-service`
- `corpsec-metrics-service`
- `outreach-beat-service`
- `cirt-worker-service`
- (and more per-tenant worker/beat services)

### 2. EventBridge Pipes (Workflow Event Routing)
| Log Group | StoredBytes |
|-----------|-------------|
| `/aws/eventbridge/pipes/sauron` | 3.8 GB |
| `/aws/eventbridge/pipes/outbound_ticket` | 340 MB |
| `/aws/eventbridge/pipes/ontology` | 105 MB |
| `/aws/eventbridge/pipes/maps` | 15 MB |
| `/aws/eventbridge/pipes/retrofit` | 31 KB |
| `/aws/eventbridge/pipes/sim` | 0 |

### 3. Lambda - Scan Queue Workers (Workflow Execution)
Per-tenant scan-queue lambdas process workflow tasks. Pattern: `prod-{TENANT}-scan-queue-docker-lambda`

| Tenant | StoredBytes (docker) |
|--------|---------------------|
| cloudsec | 58 MB |
| cloudops-resp-eng | 57 MB |
| aws-infrasec | 57 MB |
| aws-security-embargo | 57 MB |
| corpsec | 57 MB |
| epoxy | 57 MB |
| err | 57 MB |
| ord | 57 MB |
| outreach | 57 MB |
| sdo-ops | 57 MB |
| secops-risk-aws | 57 MB |
| secops-risk-corp | 57 MB |
| secops-risk-private | 57 MB |
| cirt | 48 MB |
| assets-opres | 40 MB |
| leip | 34 MB |
| appsec-vof | 57 MB |
| cloudsec-genai-abuse | 14 MB |

### 4. Lambda - Monitoring (Workflow Health)
Pattern: `prod-{TENANT}-monitoring-docker-lambda` (~76 MB each)

### 5. Lambda - Replay (Workflow Retry)
Pattern: `prod-{TENANT}-replay-docker-lambda` (small, <1 MB typically)

### 6. Lambda Insights (Cross-cutting)
| `/aws/lambda-insights` | 20 GB |

### 7. API Gateway
| `prod-aws-api-prodApiGateway...` | (access logs) |
| `/aws/lambda/prod-api-docker-lambda` | 5 MB |

### 8. Other Notable
| `/aws/lambda/prod-aws-code_review-sns-ingestor-lambda` | 5.6 MB |
| `/aws/lambda/prod-aws-fraud-sns-ingestor-lambda` | 43 KB |

---

## Sample Log Formats

### Scan Queue Lambda (Workflow Execution)
```json
{
  "timestamp": "2026-01-16T01:48:17Z",
  "level": "INFO",
  "message": "Override settings for pynamo not available /etc/pynamodb/global_default_settings.py",
  "logger": "pynamodb.settings",
  "requestId": ""
}
```

### ECS Container Insights (Performance Metrics)
```json
{
  "Version": "0",
  "Type": "Service",
  "ServiceName": "secops-risk-aws-worker-service",
  "ClusterName": "prod-aws-service-ECSCluster7D463CD4-FFpbn5su2B6a",
  "Timestamp": 1778430720000,
  "DesiredTaskCount": 1,
  "RunningTaskCount": 1,
  "PendingTaskCount": 0,
  "DeploymentCount": 1,
  "CloudWatchMetrics": [{"Namespace": "ECS/ContainerInsights", ...}]
}
```

### EventBridge Pipes (Event Routing)
```json
{
  "resourceArn": "arn:aws:pipes:us-east-1:140023396519:pipe/sauroneventbridgepi-FGgSY17mvNgq",
  "timestamp": 1750781512034,
  "executionId": "28502008-1b85-408f-a98e-91d8f3c71728",
  "messageType": "ExecutionStarted",
  "logLevel": "INFO"
}
```

---

## Summary

- **Total log groups:** ~200+ (many are CDK LogRetention utility lambdas with 0 bytes)
- **Workflow execution data:** Found in `prod-{TENANT}-scan-queue-docker-lambda` log groups
- **Worker services:** Running in ECS cluster, monitored via Container Insights
- **Event routing:** EventBridge Pipes (sauron is the largest at 3.8 GB)
- **Architecture:** Multi-tenant, per-tenant lambdas for scan-queue, monitoring, replay, and event-router
