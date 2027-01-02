# aws-environment-deploy

**Sample repository** for managing code outside Terraform (ECS services, ECS scheduled tasks, scripts) in AWS environments

> **Note**: This is a template/example project. Customize configurations for your production use.

<!-- omit in toc -->
## Table of Contents
- [aws-environment-deploy](#aws-environment-deploy)
  - [Project Structure](#project-structure)
  - [Quick Start](#quick-start)
    - [Prerequisites](#prerequisites)
    - [AWS Resources Expected by the Samples](#aws-resources-expected-by-the-samples)
    - [Deploy ECS Service](#deploy-ecs-service)
    - [Deploy Lambda](#deploy-lambda)
    - [Naming Convention (Required)](#naming-convention-required)
  - [Creating a New ECS Service](#creating-a-new-ecs-service)
    - [1. Copy Service Directory](#1-copy-service-directory)
    - [2. Edit base.jsonnet](#2-edit-basejsonnet)
    - [3. Customize Environment Settings](#3-customize-environment-settings)
    - [4. Register in registry.jsonnet](#4-register-in-registryjsonnet)
  - [Creating a New ECS Scheduled Task](#creating-a-new-ecs-scheduled-task)
    - [1. Copy Task Directory](#1-copy-task-directory)
    - [2. Edit base.jsonnet](#2-edit-basejsonnet-1)
    - [3. Configure Schedule in env/{env}.jsonnet](#3-configure-schedule-in-envenvjsonnet)
    - [4. Deploy Scheduled Task](#4-deploy-scheduled-task)
  - [Creating a New Lambda Function](#creating-a-new-lambda-function)
    - [1. Add Function to template.yaml](#1-add-function-to-templateyaml)
    - [2. Update samconfig.toml](#2-update-samconfigtoml)
    - [Naming Convention (Lambda)](#naming-convention-lambda)
    - [Parameters and Operational Notes](#parameters-and-operational-notes)
  - [Configuration Reference](#configuration-reference)
    - [Environment Variables](#environment-variables)
    - [Resource Settings](#resource-settings)
  - [Utility Scripts](#utility-scripts)
  - [Devcontainer](#devcontainer)
  - [Security](#security)
    - [Secrets Manager Integration](#secrets-manager-integration)
    - [IAM Roles](#iam-roles)
  - [Troubleshooting](#troubleshooting)
    - [Deployment Fails](#deployment-fails)
    - [Secrets Manager Errors](#secrets-manager-errors)
  - [Related Documentation](#related-documentation)

## Project Structure

```
.
├── .github/workflows/      # CI workflows; example/ holds templates to copy (not run from there)
├── ecs/                    # ECS configuration (Jsonnet + ecspresso)
│   ├── config.jsonnet      # Global settings
│   ├── registry.jsonnet    # Service/task registry
│   ├── templates/          # Shared templates
│   ├── ecs-service/        # ECS service definitions
│   └── ecs-scheduled-task/ # Scheduled task definitions
├── lambda/                 # Lambda configuration (SAM)
│   ├── cmd/                # Go function sources (one directory per function)
│   ├── template.yaml       # SAM template
│   ├── samconfig.toml      # SAM CLI per-environment config
│   ├── Makefile            # Build/deploy shortcuts
│   └── .cfnlintrc          # CloudFormation linter config
├── env/                    # Devcontainer image, lifecycle scripts and example configs
└── scripts/                # Deploy & operation scripts
    ├── terraform/          # Terraform-related scripts
    ├── go/                 # Go build & validation scripts
    ├── db/                 # Database (SchemaSpy) scripts
    ├── nodejs/             # Node.js validation scripts
    ├── python/             # Python validation scripts
    ├── shell-script/       # Shell script validation
    └── lib/                # Common libraries
```

## Quick Start

### Prerequisites

```bash
# Required tools
aws-cli >= 2.0
ecspresso >= 2.0
ecschedule        # For ECS scheduled task deployment
jsonnet >= 0.20
jq >= 1.6
sam-cli >= 1.0    # For Lambda SAM deployment
go >= 1.27        # For Lambda build
zip               # For Lambda build
docker            # For upload_ecr.sh (image build and push)
```

### AWS Resources Expected by the Samples

The sample ECS configuration refers to resources that this repository does not create. `<env>` is the `-e` value and `<account-id>` is the current AWS account. Change `ecs/config.jsonnet` or the `env/base.jsonnet` files to match your account.

| Resource              | Expected by the sample                                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Terraform state       | `s3://base-terraform-state-<account-id>/terraform-application.tfstate` with `module.vpc` (3 private subnets) and `module.security_group_ecs` |
| ECS clusters          | `<env>-backend-cluster` (service; needs the `FARGATE` and `FARGATE_SPOT` capacity providers), `<env>-recommend-cluster` (scheduled task)     |
| Task role             | `<env>-ecs-batch-role`                                                                                                                       |
| Task execution roles  | `<env>-backend-ecs-task-execution-role` (service), `<env>-recommend-batch-ecs-task-execution-role` (scheduled task)                          |
| EventBridge rule role | `<env>-recommend-batch-st-cw-role`                                                                                                           |
| ECR repositories      | Named after the directory (`test-server`, `test-batch`), image tag `latest`                                                                  |
| Secret (service only) | `<env>/db/credentials` with a `password` key                                                                                                 |

The sample task definitions run on ARM64 (`ecs/config.jsonnet`), but `upload_ecr.sh` builds for `linux/amd64` by default. Pass `-p linux/arm64` when you build an image for them:

```bash
./scripts/terraform/aws/upload_ecr.sh -p linux/arm64 -f path/to/Dockerfile -c path/to/context test-server
```

### Deploy ECS Service

```bash
# Verify
./scripts/terraform/aws/deploy_ecs_service.sh \
  -p ecs/ecs-service/test-server \
  -e dev \
  verify

# Deploy
./scripts/terraform/aws/deploy_ecs_service.sh \
  -p ecs/ecs-service/test-server \
  -e dev \
  deploy
```

The `destroy` action of the same script deletes the service (`ecspresso destroy`).

### Deploy Lambda

`deploy_sam.sh deploy` does not build the Go binaries. Run `make -C lambda build` (or `validate`, which builds first) before it, so that the zip files under `lambda/outputs/` are current.

```bash
# Build and validate template
./scripts/terraform/aws/deploy_sam.sh \
  -p lambda \
  -e dev \
  validate

# Deploy
./scripts/terraform/aws/deploy_sam.sh \
  -p lambda \
  -e dev \
  deploy

# Delete stack
./scripts/terraform/aws/deploy_sam.sh \
  -p lambda \
  -e dev \
  delete
```

Or use the Makefile directly:

```bash
cd lambda
make validate STAGE=dev
make deploy STAGE=dev
make delete STAGE=dev
make local-invoke FUNCTION=TestHelloFunction STAGE=dev  # build and run one function locally
```

The stack enables API Gateway access and execution logging but does not create the account-level IAM role that API Gateway uses to write to CloudWatch Logs. Before the first deploy, set that role ([`cloudWatchRoleArn`](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html#set-up-access-logging-permissions)) once in each AWS account and region.

The API requires an API key. After a deploy, the `CurlExample` stack output shows how to fetch the key and call `/hello`.

### Naming Convention (Required)

For both ECS services and scheduled tasks, these three names must be identical:

- Directory name under `ecs/ecs-service/` or `ecs/ecs-scheduled-task/`
- Key name in `ecs/registry.jsonnet`
- `NAME` value passed to Jsonnet/ecspresso (deployment scripts derive this from directory name)

Example: `ecs/ecs-service/test-server` -> registry key `'test-server'` -> `NAME=test-server`

If they do not match, deployment scripts fail to resolve `registry.services[name][env]` or `registry.scheduled_tasks[name][env]`.

## Creating a New ECS Service

### 1. Copy Service Directory

```bash
cp -r ecs/ecs-service/test-server ecs/ecs-service/your-service
```

### 2. Edit base.jsonnet

```jsonnet
local name = std.extVar('NAME');

{
  base: {
    name: name,
    cluster: config.helpers.buildName(prefix, 'your-cluster'),
    service: {
      container_port: 8080,
    },
    task: {
      container_definitions: {
        image_repository: '%s.dkr.ecr.%s.amazonaws.com/%s' % [accountId, region, name],
        // ...
      },
    },
  },
}
```

### 3. Customize Environment Settings

```jsonnet
// env/prd.jsonnet
local base = import 'base.jsonnet';

base {
  base+: {
    task+: {
      cpu: '2048',
      memory: '4096',
      container_definitions+: {
        image_tag: 'v1.0.0',  // Explicit version for production
      },
    },
  },
  auto_scaling+: {
    max_capacity: 20,
    min_capacity: 2,
  },
}
```

### 4. Register in registry.jsonnet

```jsonnet
services: {
  'your-service': {
    dev: import './ecs-service/your-service/env/dev.jsonnet',
    prd: import './ecs-service/your-service/env/prd.jsonnet',
  },
}
```

Note: the service key (`'your-service'`) must match the directory name (`ecs/ecs-service/your-service`).

## Creating a New ECS Scheduled Task

### 1. Copy Task Directory

```bash
cp -r ecs/ecs-scheduled-task/test-batch ecs/ecs-scheduled-task/your-batch
```

### 2. Edit base.jsonnet

```jsonnet
local name = std.extVar('NAME');

{
  base: {
    name: name,
    cluster: config.helpers.buildName(prefix, 'recommend-cluster'),
    rules: {
      // ...
    },
    task: {
      container_definitions: {
        image_repository: '%s.dkr.ecr.%s.amazonaws.com/%s' % [accountId, region, name],
        command: ['python', 'batch.py'],
        // ...
      },
    },
  },
}
```

### 3. Configure Schedule in env/{env}.jsonnet

```jsonnet
// env/dev.jsonnet
local base = import 'base.jsonnet';

base {
  base+: {
    rules+: {
      schedule_expression: 'cron(0 2 * * ? *)',  // Daily at 2:00 AM UTC
    },
  },
}
```

### 4. Deploy Scheduled Task

Before you run these commands, register the task under `scheduled_tasks` in `ecs/registry.jsonnet`, with one `env/<env>.jsonnet` import per environment:

```jsonnet
scheduled_tasks: {
  'your-batch': {
    dev: import './ecs-scheduled-task/your-batch/env/dev.jsonnet',
    prd: import './ecs-scheduled-task/your-batch/env/prd.jsonnet',
  },
}
```

```bash
# Verify
./scripts/terraform/aws/deploy_ecs_scheduled_task.sh \
  -p ecs/ecs-scheduled-task/your-batch \
  -e dev \
  diff

# Deploy
./scripts/terraform/aws/deploy_ecs_scheduled_task.sh \
  -p ecs/ecs-scheduled-task/your-batch \
  -e dev \
  apply

# Manual trigger
./scripts/terraform/aws/deploy_ecs_scheduled_task.sh \
  -p ecs/ecs-scheduled-task/your-batch \
  -e dev \
  run -n dev-your-batch
```

Note: the scheduled task key (`'your-batch'`) must match the directory name (`ecs/ecs-scheduled-task/your-batch`).

The sample `ecschedule.jsonnet` sets no `trackingId`, so a rule removed from the configuration is not deleted by `apply` (the script logs a warning). To have removed rules detected and deleted, add a `trackingId` that is unique per task directory to `ecschedule.jsonnet`.

## Creating a New Lambda Function

Lambda functions are deployed using [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/). Configuration lives under `lambda/`.

### 1. Add Function to template.yaml

Create `lambda/cmd/your-function/main.go`. The build packages each directory that holds a `main.go` into `outputs/lambda/go_<directory name>.zip`, so directory names must be unique.

Add the function resource and its log group (which applies `LogRetentionInDays`) directly to `lambda/template.yaml` under `Resources`:

```yaml
  YourFunctionLogGroup:
    Type: AWS::Logs::LogGroup
    DeletionPolicy: Retain
    UpdateReplacePolicy: Retain
    Properties:
      LogGroupName: !Sub "/aws/lambda/${Stage}-${ServiceName}-your-function-lambda"
      RetentionInDays: !Ref LogRetentionInDays

  YourFunction:
    Type: AWS::Serverless::Function
    DependsOn: YourFunctionLogGroup
    Properties:
      FunctionName: !Sub "${Stage}-${ServiceName}-your-function-lambda"
      Description: Your Lambda function
      CodeUri: outputs/lambda/go_your-function.zip
      MemorySize: 128
      Timeout: 30
      Role: !If [CreateRole, !GetAtt LambdaExecutionRole.Arn, !Ref ExistingLambdaRoleArn]
      VpcConfig: !If
        - HasVpc
        - SubnetIds: !Ref VpcSubnetIds
          SecurityGroupIds: !Ref VpcSecurityGroupIds
        - !Ref AWS::NoValue
      Events:
        YourFunctionApiEvent:
          Type: Api
          Properties:
            RestApiId: !Ref Api
            Path: /your-endpoint
            Method: GET
```

### 2. Update samconfig.toml

Update `lambda/samconfig.toml` if environment-specific parameters need changes.

### Naming Convention (Lambda)

- Stack name: `${Stage}-${ServiceName}` (e.g., `dev-test-service`)
- Function name: `${Stage}-${ServiceName}-${function_name_suffix}` (e.g., `dev-test-service-test-hello-lambda`)
- API Gateway: `${Stage}-${ServiceName}-api`
- IAM Role: `${Stage}-${ServiceName}-lambda-role` (when auto-created)

`Stage` and `ServiceName` are defined in `samconfig.toml` per environment.

### Parameters and Operational Notes

Set parameters in `parameter_overrides` of `lambda/samconfig.toml`; `lambda/template.yaml` lists all of them with their defaults.

| Parameter                                                               | Note                                                                                                                                                                                                                                                 |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ExistingLambdaRoleArn`                                                 | Empty creates the Lambda and Scheduler roles. When set, neither role is created, so `ExistingSchedulerRoleArn` must be set too. The `stg` and `prd` entries hold a placeholder Lambda role ARN and no Scheduler role ARN; set both before deploying. |
| `VpcSubnetIds`, `VpcSecurityGroupIds`                                   | Empty runs the functions outside a VPC. The created Lambda role has no VPC permissions; add `arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole` to `AdditionalPolicyArns`.                                                        |
| `ApiGatewayDataTraceEnabled`                                            | Logs full request and response bodies. Default `false`; `samconfig.toml` enables it for `dev` only.                                                                                                                                                  |
| `CustomDomainEnabled`, `CustomDomainName`, `CustomDomainCertificateArn` | With `EndpointType=EDGE` the ACM certificate must be in `us-east-1`.                                                                                                                                                                                 |
| `WafAclArn`                                                             | Empty skips the WAF association.                                                                                                                                                                                                                     |

- `samconfig.toml` defines `dev`, `stg` and `prd` (there is no `qa` entry).
- `samconfig.toml` turns confirmation off for every environment (`no_confirm_changeset` for deploy, `no_prompts` for delete), so `deploy` and `delete` run without asking.
- The two sample schedules are deployed with `State: DISABLED`.
- Function log groups are retained when the stack is deleted. Delete them (or import them) before creating a stack with the same name again.
- The stack manages the API Gateway execution log group (`API-Gateway-Execution-Logs_<api id>/<stage>`). If a stack deployed earlier already has that group, the update fails with "already exists": import the group into the stack, or delete it (its logs are lost), then deploy.

## Configuration Reference

### Environment Variables

These are Jsonnet external variables (`-V` / `--ext-str`). The deploy scripts set them.

| Variable     | Required | Default | Description                       |
| ------------ | -------- | ------- | --------------------------------- |
| `ENV`        | ✓        | -       | Environment name (dev/qa/stg/prd) |
| `NAME`       | ✓        | -       | Service or task directory name    |
| `ACCOUNT_ID` | ✓        | -       | AWS Account ID                    |
| `AWS_REGION` | ✓        | -       | AWS Region                        |

### Resource Settings

```jsonnet
// CPU/Memory (Fargate)
task: {
  cpu: '1024',     // 1 vCPU
  memory: '3072',  // 3 GB
}

// Auto Scaling
auto_scaling: {
  min_capacity: 1,
  max_capacity: 10,
  policies: [
    { predefined_metric_type: 'ECSServiceAverageCPUUtilization', target_value: 75.0 },
  ],
}
```

`deploy_ecs_service.sh` passes only `min_capacity` and `max_capacity` to ecspresso. No script applies `policies`; create the scaling policies separately (for example with Terraform). The script also skips the deploy when `ecspresso diff` reports no change, so a change to the capacity values alone is not applied (see [Troubleshooting](docs/troubleshooting.md)).

## Utility Scripts

Run a script with `-h` for its options.

| Script                                                   | Purpose                                                                 |
| -------------------------------------------------------- | ----------------------------------------------------------------------- |
| `scripts/terraform/aws/init_state.sh`                    | Create the S3 bucket for Terraform state                                |
| `scripts/terraform/aws/init_sops_kms.sh`                 | Create or update the KMS key used by SOPS                               |
| `scripts/terraform/aws/upload_ecr.sh`                    | Build (or reuse) a Docker image and push it to ECR                      |
| `scripts/terraform/aws/get_vpc_info.sh`                  | List resources in a VPC                                                 |
| `scripts/terraform/aws/get_ecs_container_sights.sh`      | Print ECS task definition families for Terraform variables              |
| `scripts/terraform/aws/get_sqs_dlq_info.sh`              | Print SQS dead letter queues for Terraform variables                    |
| `scripts/terraform/aws/generate_architecture_diagram.sh` | Generate an architecture diagram from AWS CLI results                   |
| `scripts/terraform/aws/delete_quicksight_namespace.sh`   | Delete all QuickSight namespaces in the account (try `--dry-run` first) |
| `scripts/db/run_schemaspy.sh`                            | Generate database schema documentation through a bastion host           |

`run_schemaspy.sh` needs `aws`, `jq`, `java`, `curl` and the [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) for the port forwarding. `scripts/db/install_schemaspy.sh` installs Java, Graphviz, SchemaSpy and the JDBC drivers.

## Devcontainer

Example configurations are under `env/example/.devcontainer/vscode/` and `env/example/.devcontainer/cursor/` (`devcontainer.default.json` and `minimal*` variants). Copy one to `.devcontainer/devcontainer.json`; each variable is described by a comment in the file. When the container is created, the Claude Code plugins listed in `env/common/claude_plugins.txt` are installed.

The container does not mount your host's AWS, GitHub CLI or Git settings. Its `~/.aws`, `~/.config/gh` and `~/.gitconfig` come from the git-ignored `env/common/tmp/` directory, which starts empty on a fresh clone, so sign in and configure Git inside the container (or put the files there).

The examples mount the host Docker socket and set `CLAUDE_DEFAULT_PERMISSION_MODE` to `auto`, so open only trusted repositories and branches. Set it to `default` to be prompted again. See [the devcontainer rules](env/example/.devcontainer/CLAUDE.md).

## Security

### Secrets Manager Integration

```jsonnet
secrets: [
  {
    name: 'DB_PASSWORD',
    valueFrom: config.helpers.buildSecretsManager(
      region, accountId, 'dev/db/credentials:password::'
    ),
  },
]
```

### IAM Roles

- **Task Role**: AWS permissions used by containers
- **Execution Role**: Permissions for ECS agent (ECR pull, CloudWatch Logs, etc.)

## Troubleshooting

### Deployment Fails

```bash
# Verify configuration
ecspresso verify --config ecspresso.jsonnet \
  --ext-str ENV=dev \
  --ext-str NAME=your-service \
  --ext-str ACCOUNT_ID=123456789012 \
  --ext-str AWS_REGION=ap-northeast-1

# Check diff
ecspresso diff --config ecspresso.jsonnet \
  --ext-str ENV=dev \
  --ext-str NAME=your-service \
  --ext-str ACCOUNT_ID=123456789012 \
  --ext-str AWS_REGION=ap-northeast-1
```

### Secrets Manager Errors

```bash
# Check secret exists
aws secretsmanager describe-secret --secret-id dev/db/credentials

# Verify Execution Role permissions (role name of the sample service)
aws iam list-attached-role-policies --role-name dev-backend-ecs-task-execution-role
aws iam list-role-policies --role-name dev-backend-ecs-task-execution-role
```

## Related Documentation

- [Specification](docs/specification.md) - Normative rules for configuration and implementation decisions
- [Troubleshooting Guide](docs/troubleshooting.md) - Common issues and solutions
- [Monitoring & Observability](docs/monitoring.md) - CloudWatch, X-Ray, and alerting
- [Performance Optimization](docs/performance.md) - Optimization strategies and best practices
- [Improvements Summary](docs/improvements.md) - Changes and enhancements made to the project
- [ecspresso](https://github.com/kayac/ecspresso)
- [Jsonnet](https://jsonnet.org/)
- [AWS ECS](https://docs.aws.amazon.com/ecs/)
