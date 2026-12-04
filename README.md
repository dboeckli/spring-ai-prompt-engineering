# Introduction to Spring AI

[![Maven Build](https://github.com/dboeckli/spring-ai-prompt-engineering/actions/workflows/maven-build.yml/badge.svg)](https://github.com/dboeckli/spring-ai-prompt-engineering/actions/workflows/maven-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_spring-ai-prompt-engineering&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=dboeckli_spring-ai-prompt-engineering)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_spring-ai-prompt-engineering&metric=coverage)](https://sonarcloud.io/summary/new_code?id=dboeckli_spring-ai-prompt-engineering)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_spring-ai-prompt-engineering&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_spring-ai-prompt-engineering)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_spring-ai-prompt-engineering&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_spring-ai-prompt-engineering)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_spring-ai-prompt-engineering&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_spring-ai-prompt-engineering)

This repository contains source code examples for Spring AI.
This project uses private Docker repositories and GitHub, requiring specific deployment configurations for secure access and management

Application runs on port 8080/30080

## Architecture Overview

```mermaid
graph LR
    Client(["💻 Client\nBrowser / REST Client"])

    subgraph App ["Spring Boot App :8080\nK8s NodePort :30080"]
        direction TB
        Controllers["REST Controllers\n/api/chat · /api/question\n/api/review · /api/inference\n/api/making-the-model-think\n/api/enumerate-instructions"]
        Services["Prompt Services\nChatClientService · OpenAIService\nReviewService · InferenceService\nMakingTheModelThinkService\nGiveClearInstructionsService"]
        SpringAI["Spring AI\nChatClient / ChatModel"]
        Actuator["Actuator & OpenTelemetry\nhealth · metrics · traces"]

        Controllers --> Services
        Services --> SpringAI
    end

    subgraph External ["External Services"]
        DeepSeek["DeepSeek API\ndeepseek-coder"]
    end

    Client <-->|"HTTP / JSON"| Controllers
    SpringAI <-->|"HTTPS (DEEPSEEK_API_KEY)"| DeepSeek
```

## AI Test Prompts

A collection of AI test prompts can be found in the [AI-Test.md](AI-Test.md) file. These prompts were developed by Mathew Berman to test and evaluate the capabilities of different
AI models.

## 1. OpenAI Platform and Monitoring

### 1.1 Important URLs

- Main Platform: https://platform.deepseek.com/
- API Usage and Consumption: https://platform.deepseek.com/account/usage
- Billing Details: https://platform.deepseek.com/account/billing
- API Keys: https://platform.deepseek.com/api_keys

Off-Peak Discounts：DeepSeek-V3 with 50% off and DeepSeek-R1 with 75% off at off-peak hours (16:30-00:30 UTC daily).
Check here: https://api-docs.deepseek.com/quick_start/pricing/

### 1.2 Monitoring Information

#### Usage Dashboard

- Current consumption
- Historical usage
- Model-specific breakdown
- Cost estimates

#### Billing Dashboard

- Current balance
- Payment history
- Subscription details
- Usage limits

### 1.3 API Key Configuration

The Openai key (DEEPSEEK_API_KEY) has been placed as environment variable in:

* Junit
* Maven
* Spring Boot Runner and Unit Tests: run PowerShell script set-openapi-key-as-env.ps1.run.xml via intellij run config.
  This script sets the environment variables by creating and using the file:
  File: [.run/.deepseekapi-key-env](.run/.deepseekapi-key-env)

For local development you need to set:
Set the DEEPSEEK_API_KEY in Windows Credentials as Generic Credential:

- Internet or network address: DEEPSEEK_API_KEY
- Username: DEEPSEEK_API_KEY
- Password: key from keypass

## Deployment with Helm

Be aware that we are using a different namespace here (not default).

To run maven filtering for destination target/helm

```bash
mvn clean install -DskipTests 
```

Go to the directory where the tgz file has been created after 'mvn install'

```powershell
cd target/helm/repo
```

unpack

```powershell
$file = Get-ChildItem -Filter *.tgz | Select-Object -First 1
tar -xvf $file.Name
```

install

```powershell
$APPLICATION_NAME = Get-ChildItem -Directory | Where-Object { $_.LastWriteTime -ge $file.LastWriteTime } | Select-Object -ExpandProperty Name
helm upgrade --install $APPLICATION_NAME ./$APPLICATION_NAME --namespace spring-ai-prompt-engineering --create-namespace --wait --timeout 8m --debug --render-subchart-notes
```

show logs

```powershell
kubectl get pods -l app.kubernetes.io/name=$APPLICATION_NAME -n spring-ai-prompt-engineering
```

replace $POD with pods from the command above

```powershell
kubectl logs $POD -n spring-ai-prompt-engineering --all-containers
```

test

```powershell
helm test $APPLICATION_NAME --namespace spring-ai-prompt-engineering --logs
```

uninstall

```powershell
helm uninstall $APPLICATION_NAME --namespace spring-ai-prompt-engineering
```

delete all

```powershell
kubectl delete all --all -n spring-ai-prompt-engineering
```

create busybox sidecar

```powershell
kubectl run busybox-test --rm -it --image=busybox:1.36 --namespace=spring-ai-prompt-engineering --command -- sh
```

You can use the actuator rest call to verify via port 30080

## Sandbox

Development in an isolated Docker sandbox via [opencode-sandbox-kit](https://codeberg.org/dboeckli/opencode-sandbox-kit).
Prerequisites: `sbx` CLI, secrets (`sbx secret set github` + `sbx secret set github-maven`), IntelliJ-MCP registration
(`sbx mcp add idea --url http://localhost:64342/stream --skip-ssrf-check`).

Start (PowerShell) — multiline, with `--static-mcp idea,k8s,docker` and a **read-only host Maven cache**
(no re-download of cached dependencies):

```powershell
sbx run docker.io/domboeckli/sbx-opencode:latest `
    --skills=off `
    --static-mcp idea,k8s,docker `
    . `
    "C:\development\maven-repo:ro"
```

> **Sandbox quirk:** Before any `./mvnw` in the sandbox run `export npm_config_bin_links=false` (Spotless/prettier otherwise fails with EPERM on the mounted workspace). Beware: the integration test `InferenceServiceIT.testingForAnger` is flaky (LLM classification).

## Credits

Many thanks to **John Thompson** ([@springframeworkguru](https://github.com/springframeworkguru), [springframework.guru](https://springframework.guru))
for his excellent Spring Framework / Spring Boot courses on Udemy.
