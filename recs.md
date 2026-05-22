```mermaid
flowchart LR
    Client[Client Applications / Website] --> ALB[AWS ALB / Ingress]

    ALB --> RecsAPI[recommendations-api<br/>Hapi Node.js API]
    ALB --> IntentAPI[search-intent-cache-service<br/>Fastify Node.js API]

    RecsAPI --> Redis[(Redis / Valkey<br/>Response and Algorithm Cache)]
    RecsAPI --> Mongo[(MongoDB Atlas<br/>Content, Recirculation, Metrics, Embeddings)]
    RecsAPI --> Config[Spring Cloud Config<br/>Strategies, Apps, Models]
    RecsAPI --> Org[Organization GraphQL / SDK]
    RecsAPI --> Tracking[Tracking Service<br/>INTCID / Tracking URLs]

    IntentAPI --> Dynamo[(DynamoDB<br/>Search Intent Embedding Cache)]
    IntentAPI --> Mongo
    IntentAPI --> Config
    IntentAPI --> OpenAI[OpenAI Embeddings]
    IntentAPI --> Bedrock[AWS Bedrock<br/>Titan Embeddings]
    IntentAPI --> SageMaker[AWS SageMaker<br/>Custom Embedding Models]

    ContentPlatform[Content Platform / Copilot] --> Kafka[Kafka Topics<br/>Content State Events]
    ContentPlatform --> SNS[SNS]
    SNS --> SQS[SQS Queue]

    Kafka --> Consumer[search-consumer<br/>Node.js Worker]
    SQS --> Consumer

    Consumer --> Org
    Consumer --> Config
    Consumer --> Contributors[Contributor APIs]
    Consumer --> Bedrock
    Consumer --> SageMaker
    Consumer --> OpenAI
    Consumer --> Mongo

    Secrets[AWS Secrets Manager] --> RecsAPI
    Secrets --> IntentAPI
    Secrets --> Consumer

    IAM[AWS IAM / STS AssumeRole] --> RecsAPI
    IAM --> IntentAPI
    IAM --> Consumer

    RecsAPI --> Logs[Structured Logs / Splunk]
    IntentAPI --> Logs
    Consumer --> Logs

    RecsAPI --> Metrics[Datadog Metrics / Traces]
    IntentAPI --> Metrics
    Consumer --> Metrics

    subgraph EKS[AWS EKS Deployment]
        RecsAPI
        IntentAPI
        Consumer
    end
```
