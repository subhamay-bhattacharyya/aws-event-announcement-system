# Event Announcement System using SNS, Lambda and API Gateway

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya/aws-event-announcement-system?label=Release)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-Python%20%7C%20YAML-blue)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya/aws-event-announcement-system)](https://github.com/subhamay-bhattacharyya/aws-event-announcement-system/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/3170225318822965fa169a1dcecd9e1a/raw/aws-event-management-system.json)](https://gist.github.com/subhamay-bhattacharyya/3170225318822965fa169a1dcecd9e1a)

This repository contains nested CloudFormation templates for deploying S3 buckets with security best practices and optional policy enforcement.

---

## Overview

An automated receipt processing pipeline that ingests receipt images/PDFs, extracts structured data using ML, and stores results with email notifications. Built entirely with Infrastructure-as-Code using CloudFormation nested stacks for modularity and reusability across environments.

---

## Architecture

``` mermaid
flowchart LR
    Visitor["👤 Visitor"] -->|HTTPS| CloudFront["🌐 CloudFront (OAC)"]
    CloudFront --> WebsiteBucket["📦 Website S3 Bucket"]

    Client["👤 API Client"] -->|HTTPS| Domain["🔗 api.aws-projects.site"]

    subgraph AWS["AWS Cloud"]
        Domain --> Stage["🚪 API Gateway REST API<br/>v1 stage"]
        Stage -->|"POST /subscribe"| SubLambda["⚙️ SNS Subscription Lambda"]
        Stage -->|"POST /create-event"| CreateLambda["⚙️ Event Creation Lambda"]
        CreateLambda -->|"Publish announcement"| SNS["📣 SNS Topic"]
        SubLambda -->|"Manage subscriptions"| SNS
        SubLambda -.->|"Logs"| SubLogs["📝 CloudWatch Log Group"]
        CreateLambda -.->|"Logs"| CreateLogs["📝 CloudWatch Log Group"]
    end

    style Visitor fill:#e1f5ff
    style Client fill:#e1f5ff
    style CloudFront fill:#fff3e0
    style WebsiteBucket fill:#fff3e0
    style Stage fill:#f3e5f5
    style SubLambda fill:#f3e5f5
    style CreateLambda fill:#f3e5f5
    style SNS fill:#fce4ec
```

### Components

1. **Website:** a versioned, encrypted S3 bucket serves the static site through a CloudFront distribution that uses Origin Access Control.
2. **Event announcements:** `POST /create-event` on the REST API invokes the Event Creation Lambda, which publishes to the SNS topic.
3. **Subscriptions:** `POST /subscribe` invokes the SNS Subscription Lambda, which manages subscriptions to the topic.
4. **API:** the REST API is deployed to the `v1` stage and served from the custom domain `api.aws-projects.site`, with an ACM certificate and a Route 53 record.
5. **Permissions:** each Lambda has its own IAM execution role, scoped to its log group, the SNS topic, and the Lambda basic execution policy.
6. **Logging:** each Lambda writes to its own CloudWatch log group.

The Lambda code is still placeholder boilerplate, so the flows above describe what the templates wire together, not the business logic.

---

## Features & Status

| Component | Purpose | Status |
| --- | --- | --- |
| **Website S3 Bucket** | Versioned, encrypted bucket that hosts the static site | ✅ Template written |
| **CloudFront Distribution** | Serves the website over HTTPS with Origin Access Control | ✅ Template written |
| **SNS Topic** | Carries event announcements | ✅ Template written |
| **Event Creation Lambda** | Handles `POST /create-event` and publishes announcements | 🚧 Placeholder code |
| **SNS Subscription Lambda** | Handles `POST /subscribe` and manages topic subscriptions | 🚧 Placeholder code |
| **Lambda IAM Roles** | Per-function execution roles scoped to their log group, SNS topic, and KMS key | ✅ Template written |
| **CloudWatch Log Groups** | Per-function logs with retention | ✅ Template written |
| **REST API** | Events API with the `subscribe` and `create-event` methods | ✅ Template written |
| **Deployment Stage** | `v1` stage for the REST API | ✅ Template written |
| **Custom Domain** | `api.aws-projects.site` with an ACM certificate and Route 53 record | ✅ Template written |

Nothing has been validated with `aws cloudformation validate-template` or deployed yet. The Lambda functions run boilerplate code until the business logic is added.

---

## Project Structure

``` text
.
├── .claude/
│   └── .skills/                     # Custom skills (contribution, github-ci-workflow, package-json, readme-md)
├── .devcontainer/
│   └── devcontainer.json            # Dev container setup
├── .env/
│   └── environments.yaml            # Environment configuration
├── .github/
│   ├── workflows/
│   │   ├── ci.yaml                  # Template validation & deployment
│   │   ├── claude.yaml              # Claude Code integration
│   │   ├── claude-code-review.yaml  # Claude Code review
│   │   ├── create-branch.yaml       # Issue-based branch automation
│   │   ├── deploy.yaml              # CloudFormation stack deployment
│   │   ├── deploy-lambda.yaml       # Lambda build and deployment
│   │   ├── delete.yaml              # CloudFormation stack deletion
│   │   ├── notify.yaml              # Slack notifications
│   │   └── setup-environments.yaml  # AWS environment setup
│   ├── ISSUE_TEMPLATE/              # Bug report and feature request templates
│   ├── CODEOWNERS                   # Repository ownership
│   ├── dependabot.yaml              # Dependency updates
│   └── PULL_REQUEST_TEMPLATE.md     # PR template
├── cloudformation/
│   ├── template.yaml                # Root CloudFormation stack
│   ├── parameters.json              # Stack parameters
│   └── stack-config.json            # Stack configuration
├── lambda/
│   └── receipt-processor/
│       ├── lambda.py                # Lambda handler
│       ├── requirements.txt         # Python dependencies
│       └── structured_logging/      # Structured logging package
├── scripts/
│   └── plugins/                     # Semantic-release plugins
├── .gitattributes                   # Git attribute settings
├── .gitignore                       # Git ignore rules
├── CLAUDE.md                        # Project guidelines
├── CONTRIBUTING.md                  # Contribution guidelines
├── CHANGELOG.md                     # Version history
├── PROGRESS.md                      # Implementation tracking
├── CODE_OF_CONDUCT.md               # Code of conduct
├── LICENSE                          # MIT License
└── README.md                        # This file
```

---

## Key Features

### Infrastructure as Code

- Nested CloudFormation stack pattern for modularity
- Parameter-driven multi-environment configuration
- Deterministic resource naming (ProjectName-Environment-AccountId-Region)

### Security Best Practices

- S3 versioning and public access blocking
- KMS encryption for S3 and DynamoDB
- DynamoDB point-in-time recovery
- IAM least-privilege access patterns

### CI/CD & Automation

- GitHub Actions validation and deployment
- AWS OIDC keyless authentication
- Semantic versioning with conventional commits
- Automated CloudFormation template validation

---

## Next Steps

1. Validate every template with `aws cloudformation validate-template` and `cfn-lint`.
2. Confirm the nested templates in the templates bucket match the versions this stack references. The IAM role template on `main` differs from the one on the feature branch, and the stack needs the feature-branch version.
3. Replace the placeholder Lambda code with the event creation and subscription logic, and set the `S3Bucket` and `S3Key` inputs so the functions deploy real code.
4. Decide how subscribers are notified when an announcement is published, such as email or SMS endpoints on the SNS topic.
5. Deploy to `devl` and check the custom domain certificate validation, the Route 53 record, and the `v1` invoke URL.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Credits

This project is an implementation of Lucy Wang's **Zero to Cloud Intermediate AWS Cloud Projects: Complete Step-by-step Guide** project, **[Build an Event Announcement System using SNS, Lambda and API Gateway](https://learn.zerotocloud.co/courses/2755948/lectures/60504279)**.

---

## License

MIT