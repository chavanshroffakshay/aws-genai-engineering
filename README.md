# aws-genai-engineering

Production GenAI patterns on AWS — using Amazon Bedrock, IRSA, and event-driven architectures to build AI capabilities into real engineering workflows.

This is the repo I'd point a hiring manager to first. It shows what I'm building right now: GenAI as a *tool* in the DevOps stack — for log triage, infrastructure code review, and customer-facing assistants — not GenAI as a demo.

---

## Architecture

![Architecture](docs/architecture.png)

Two architectural patterns recur across this repo:

1. **Event-driven inference** — events from S3, CloudWatch, or webhooks trigger Lambda functions that call Bedrock, parse responses, and post results to downstream systems (Slack, ticketing, dashboards). Stateless, serverless, scales to zero.
2. **Agentic infrastructure** — Bedrock Agents with Knowledge Bases for retrieval, deployed on EKS with IRSA-scoped IAM permissions. Used when conversation state and multi-step reasoning matter.

Security across both: IAM Roles for Service Accounts (IRSA) so pods get short-lived credentials, no static access keys; Bedrock model access gated through least-privilege IAM; observability via CloudWatch for both infrastructure and model invocation metrics.

---

## What's inside

| Folder | Description |
|---|---|
| [`01-bedrock-customer-assistant`](./01-bedrock-customer-assistant) | End-to-end AI customer service platform on EKS. Bedrock Agents + Knowledge Bases, ALB ingress with SSL, IRSA, HPA autoscaling, blue/green CI/CD. Built around a banking customer-service scenario (FinanceFirst). |
| [`02-ai-terraform-modules`](./02-ai-terraform-modules) | AI-enabled data modernization infrastructure provisioned through reusable Terraform modules. Bedrock + supporting data services (S3, Glue, Lambda) wired up as modules with variables for repeatable deployments. |
| [`03-intelligent-log-analyzer`](./03-intelligent-log-analyzer) | Serverless pipeline: CloudWatch logs → S3 → Lambda → Bedrock → Slack. Summarizes anomalies and posts actionable incident summaries to on-call channels. Cuts triage time on routine alerts. |
| [`04-ai-terraform-reviewer`](./04-ai-terraform-reviewer) | GitHub Actions workflow that runs on every Terraform PR. Lambda + Bedrock review the diff for IAM over-permissions, missing tags, and obvious cost risks before merge. |
| [`05-lab-debug-assistant`](./05-lab-debug-assistant) | Bedrock + Lambda backend that reads a learner's lab environment state and suggests fixes. API Gateway in front, Cognito for auth. |

---

## Tech stack

- **AWS GenAI:** Amazon Bedrock (foundation models, Agents, Knowledge Bases), SageMaker
- **AWS Compute:** EKS, Lambda, API Gateway, ECS
- **AWS Security:** IRSA, IAM, Cognito, KMS
- **Observability:** CloudWatch (logs, metrics, alarms), CloudWatch Insights for Bedrock invocation metrics
- **IaC:** Terraform (with reusable modules)
- **CI/CD:** GitHub Actions, blue/green deployment via ALB target groups
- **Languages:** Python (Boto3, LangChain), HCL

---

## Key concepts demonstrated

- Bedrock model invocation patterns — synchronous Lambda, async via Step Functions, streaming via WebSocket
- Knowledge Base ingestion: S3-backed sources, embedding strategies, metadata filtering
- IRSA over hardcoded credentials — pods authenticate via OIDC, get short-lived STS credentials
- HPA on Bedrock-fronting services using request-rate metrics, not CPU
- CI/CD that includes accuracy regression tests for AI responses, not just unit tests
- Cost guardrails — token-budget Lambda layer, per-tenant quotas, model selection by workload

---

## How to run

Each subfolder has self-contained instructions. To start with the highest-impact demo:

```bash
cd 03-intelligent-log-analyzer
terraform init && terraform apply
# Drop a sample log file into the configured S3 bucket
aws s3 cp samples/sample-error.log s3://your-bucket/raw/
# Watch the Slack channel for the summary
```

> **Bedrock access:** You need to enable model access in your AWS account before any of this works. Go to Bedrock console → Model access → Request access for at least Claude 3 Haiku and Titan Embeddings.
>
> **Cost note:** Bedrock charges per token. The included Lambdas have token-budget guards but watch CloudWatch billing alarms during testing.

---

## Lessons learned / production considerations

- **Don't trust the model's confidence:** I had to add explicit "if you're not sure, say so" prompting plus structured-output validation in the Log Analyzer because the first version confidently summarized errors that didn't actually exist in the input. Hallucination on infra alerts is worse than no alert.
- **Knowledge Base chunking strategy matters more than the model:** Switching from default chunking to semantic chunking on the customer-assistant KB cut wrong-answer rate noticeably. Spend time on ingestion before swapping models.
- **IRSA is non-negotiable:** Early prototypes used Lambda env vars for credentials. As soon as multiple services needed Bedrock access, this became unmanageable. IRSA scales; static keys don't.
- **Cost runs away faster than compute:** A misconfigured retry loop on a Bedrock call can burn through real money in minutes — much faster than EC2. Every Bedrock-calling Lambda in this repo has explicit retry caps and dead-letter queues.
- **Eval is harder than the build:** "Did the model do the right thing" isn't a unit test. The CI/CD here runs a small held-out evaluation set on every change to prompts or models, with a regression threshold that fails the pipeline. Without this, prompt changes silently degrade quality.
- **Latency budgets are tight:** Foundation model calls easily run 1–3 seconds. For interactive UIs, streaming responses or smaller/distilled models matter more than absolute accuracy.

---

## Cleanup

```bash
# Per-folder, always run in reverse order
terraform destroy
# Then disable Bedrock model access if you're done experimenting
```

EKS-based subfolders (01, 02) need their LoadBalancer Services deleted before `terraform destroy` or you'll leave ELBs behind.

---

## Related

- [aws-devops-platform](https://github.com/akshaychavan/aws-devops-platform) — the CI/CD foundation these AI services deploy on
- [aws-microservices-eks](https://github.com/akshaychavan/aws-microservices-eks) — patterns for the EKS layer
