# Architecture — CS-470 Fullstack Development II (Cloud Migration)

- **Interactive Slide Deck:** [View on Personal Site](https://uturuncuayaku.github.io/personal-gitpage-site/decks/fullstack-development.html)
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
