```mermaid
flowchart LR
    Client["Client / Internal Service"] --> ALB["AWS ALB"]
    ALB --> EKS["AWS EKS"]

    subgraph EKS["AWS EKS Cluster"]
        API["go-segmentation-service<br/>Main Go API"]
        Consumer["segmentation-consumer<br/>Node.js Kafka Consumer"]
        Txn["segmentation-transaction-service<br/>Supporting Scheduler / Health Service"]
    end

    API --> Auth["OIDC / JWKS Auth<br/>Bearer Token Validation"]
    API --> IDM["IDM / ID Mapper<br/>Identity Expansion"]
    API --> Journey["Journey Segmenter<br/>Contextual Segments"]

    API --> Reader["Aurora PostgreSQL<br/>Read Endpoint"]
    API --> Writer["Aurora PostgreSQL<br/>Writer Endpoint"]

    Kafka["Kafka / Confluent Cloud<br/>Segment Events"] --> Consumer
    Consumer --> Buffer["Priority Buffer Manager<br/>Backpressure + Worker Control"]
    Buffer --> Handler["Handler -> Service -> Repository"]
    Handler --> Writer

    Writer --> DB["user_segments Table<br/>Current Segment Membership"]
    Reader --> DB

    DB --> CDC["PostgreSQL CDC Publication"]
    CDC --> Databricks["Databricks / Analytics"]

    Secrets["AWS Secrets Manager"] --> API
    Secrets --> Consumer
    Secrets --> Txn

    Terraform["Terraform"] --> Infra["Aurora, ECR, IAM Roles,<br/>Secrets, VPC, CloudFront"]
    Infra --> EKS
    Infra --> DB
```
