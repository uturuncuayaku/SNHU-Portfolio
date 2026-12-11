# Architecture — CS-470 Fullstack Development II (LAFS Web)

- **Interactive Slide Deck:** [View on Personal Site](https://uturuncuayaku.github.io/personal-gitpage-site/decks/lafs-web.html)
- **Source:** `lafs-web/src/` (1,380 LOC) + `lafs-web/sdk/` (2,673 LOC) — 4,053 LOC total

## Client-to-AWS Serverless Dependency Map

```mermaid
graph TD
  Views["Angular Views + Resolvers (src/app/)"] --> Services["Categories / Questions / AnswersService"]
  Services --> SDK["LoopBack Typed SDK (sdk/ — 2,673 LOC)"]
  SDK --> APIGW["AWS API Gateway (us-east-1)"]
  APIGW --> Lambda["AWS Lambda Functions"]
  Lambda --> DDB["Amazon DynamoDB"]
```

## Resolver-First Request Flow

```mermaid
sequenceDiagram
  participant R as Angular Router
  participant Res as CategoryQuestionsResolver
  participant Svc as QuestionsService
  participant API as AWS API Gateway + Lambda
  participant DB as DynamoDB
  R->>Res: Navigate to /questions/about/:categorySlug
  Res->>Svc: getQuestionsByCategory(slug)
  Svc->>API: GET /Questions?filter={include:answers,where}
  API->>DB: Query Questions & Answers
  DB-->>API: Items
  API-->>Svc: LoopBack-compatible JSON
  Svc-->>R: Render CategoryQuestionsComponent
```
