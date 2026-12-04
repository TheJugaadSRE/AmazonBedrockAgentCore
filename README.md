# Amazon Bedrock AgentCore Workshop

<p align="center">
  <strong>THE JUGAAD WORLD</strong><br/>
  <em>Hands-on Cloud, AI & Engineering</em><br/>
  Presented by <strong>@TheJugaadSRE</strong>
</p>

# Build an AI Agent and its Agent Harness with Amazon Bedrock AgentCore

A practical, step-by-step workshop to understand the foundations of an agent application, create a Python Campus Assistant, configure its AgentCore Runtime, deploy it from Amazon EC2, and invoke it in the cloud.

> [!IMPORTANT]
> **What this lab currently builds:** a Python application with a deterministic, hardcoded response. It demonstrates the application entry point and the configure → deploy → invoke workflow. It does **not** currently call an LLM, perform model reasoning, select tools, or use persistent memory. Treat this as the first deployment milestone; model-powered behavior can be added as a follow-on exercise.

---

## Mission

**Build an AI Agent and its Agent Harness with Amazon Bedrock AgentCore:** create a Python Campus Assistant, understand its agent harness, configure the runtime and invocation setup, deploy from EC2, and invoke it in the cloud.

## Learning outcomes

By the end of the lab, you should be able to:

- Explain the difference between a basic request/response chatbot and an agent-style application.
- Identify common agent building blocks: model, instructions, tools, state or memory, and an execution environment.
- Explain the roles of Amazon Bedrock and Amazon Bedrock AgentCore at a high level.
- Describe what this workshop means by an **agent harness**.
- Prepare a Python project and virtual environment on EC2.
- Configure and deploy an AgentCore Runtime with the Python Starter Toolkit workflow.
- Invoke the deployed application and inspect its response.
- Find runtime logs and identify useful troubleshooting signals.

## Companion workshop materials

Use this README as the written, command-by-command reference. For easier understanding, also refer to the companion **PowerPoint workshop deck** and the **illustrated Word walkthrough** distributed with this workshop. The deck provides the visual overview of the architecture and deployment lifecycle; the Word guide provides a screenshot-led walkthrough of EC2 setup, IAM, toolkit configuration, deployment, invocation, and log verification. These materials are designed to be read alongside this README.

### Download the workshop files

- [Gaming Edition PowerPoint deck](./Workshop%20Material/The_Jugaad_World_Amazon_Bedrock_AgentCore_Workshop_Gaming_Edition.pptx)
- [Illustrated Word walkthrough](./Workshop%20Material/Amazon%20Bedrock%20AgentCore%20-%20Hardcoded%20Agent%20Response%20Workshop.docx)

Both files are stored in the `Workshop Material/` folder.

## 1. Concepts before the lab

### Chatbot and agent: a useful mental model

A simple chatbot typically receives a message and returns a response. An agent-style application is designed to work toward a task: it may interpret instructions, decide what action to take, use tools, observe results, and continue until it can respond or finish the task.

This is a simplified teaching model, not a strict definition. Not every application described as an agent implements every capability.

### Common building blocks of an agent

| Building block | Purpose |
|---|---|
| Model | Interprets input and can generate responses or decisions |
| Instructions | Describe the agent's role, goals, and constraints |
| Tools | Let the application interact with APIs, systems, or data |
| State / memory | Carries relevant information across steps or interactions |
| Runtime / orchestration | Hosts and coordinates the application's execution |

### Amazon Bedrock and Amazon Bedrock AgentCore

- **Amazon Bedrock** provides access to foundation models and capabilities used to build generative AI applications.
- **Amazon Bedrock AgentCore** provides services and capabilities for building, deploying, and operating agents. This workshop focuses on deploying and invoking an application through **AgentCore Runtime**.

The sample in this lab does not invoke a Bedrock foundation model yet. The name of the workshop introduces the platform and runtime workflow; it should not be mistaken for proof that the sample already performs LLM inference.

### What “agent harness” means in this workshop

“Agent harness” is used as an architectural teaching term for the surrounding application and execution scaffolding that makes an agent application usable: its entry point, request handling, configuration, runtime, deployment, invocation, and (in a fuller system) connections to models, tools, and state.

It is **not** the name of a separate AgentCore managed service. The current sample demonstrates a small runtime-compatible application and its deployment path, not a complete autonomous agent loop.

## 2. Lab architecture

```text
 Workshop participant
         |
         | SSH / PuTTY
         v
   Amazon EC2 Linux
   - Python environment
   - Application source
   - Starter Toolkit CLI
         |
         | configure / deploy
         v
 Amazon Bedrock AgentCore
       Runtime
         |
         | invoke
         v
   Campus Assistant
  (Python entry point)
         |
         v
  JSON response to caller

 Diagnostics: CloudWatch logs
 (when log delivery is configured)
```

EC2 is the development and deployment environment. The deployed AgentCore Runtime is the cloud execution environment that receives invocations.

## 3. Prerequisites

### Required

- An AWS account and a region where the required AgentCore features are available.
- An EC2 Linux environment or equivalent Linux shell.
- SSH access. Windows users may use PuTTY; macOS/Linux users may use a terminal.
- Python 3 and `pip`.
- AWS CLI.
- An IAM identity permitted to perform the deployment workflow.
- An IAM execution role for the deployed runtime.
- Internet access from the environment to install the required packages.

### Recommended for the instructor

- Test the complete setup in the exact AWS account and region before the workshop.
- Check EC2 access, IAM permissions, service availability, quotas, and cleanup steps.
- Decide whether participants use individual AWS accounts, individual sandbox roles, or a controlled instructor-managed environment.
- Keep a working fallback environment ready in case a participant's account lacks permissions.
- Never paste AWS secret access keys into source code, slides, screenshots, or a public repository.

## 4. IAM: deployment identity versus execution role

There are two different identities in this workflow:

1. **Deployment identity:** the IAM user or role whose credentials are configured in the terminal and used to run AWS and AgentCore deployment commands.
2. **AgentCore execution role:** the IAM role that the deployed runtime assumes when it needs to access AWS services while handling requests.

When configuring the runtime, supply the **execution role ARN**. Do not supply an IAM user's ARN as the runtime execution role.

Use least privilege: grant only the permissions needed for the workshop. The exact permissions depend on the CLI version, deployment path, logging configuration, and resources enabled. Review the current AWS documentation and your organization's policies rather than copying a broad administrator policy into a student account.

Useful identity checks:

```bash
aws sts get-caller-identity
aws configure get region
```

The first command shows which AWS identity the CLI is using. The second prints the configured default region, if one is set.

---

# Hands-on: deploy the Campus Assistant

> [!NOTE]
> The commands in this section describe the **Python AgentCore Starter Toolkit** workflow used for this workshop. The toolkit may display a deprecation notice and recommend a newer AgentCore CLI. That is a CLI/tooling change; do not interpret the notice as saying AgentCore Runtime itself is deprecated. CLI commands can differ by installed version, so follow the output of the version installed in your lab and avoid mixing instructions from different CLI generations.

## Step 1 — Connect to EC2

Connect to your Linux EC2 instance using SSH or PuTTY.

Verify Python and pip:

```bash
python3 --version
pip3 --version
```

If these commands are unavailable, install Python 3 and pip using the package manager for your EC2 Linux distribution. Package names and installation commands vary by distribution.

## Step 2 — Create a project folder

```bash
mkdir campus-agent-lab
cd campus-agent-lab
```

## Step 3 — Create and activate a virtual environment

```bash
python3 -m venv bedrock-env
source bedrock-env/bin/activate
```

When activated, the environment name should appear in your shell prompt. Keep the environment active for the remaining Python commands.

## Step 4 — Install the packages

```bash
python -m pip install --upgrade pip
pip install bedrock-agentcore bedrock-agentcore-starter-toolkit
```

Confirm that the toolkit command is available:

```bash
agentcore --help
```

## Step 5 — Create the Campus Assistant application

Create a file named `my_agent.py` in the project directory:

```python
from bedrock_agentcore import BedrockAgentCoreApp

app = BedrockAgentCoreApp()


@app.entrypoint
def invoke(payload):
    prompt = payload.get("prompt", "Hello!")

    return {
        "agent": "Campus Assistant",
        "message": f"Hello! You asked: {prompt}",
        "status": "success"
    }


if __name__ == "__main__":
    app.run()
```

### Read the code

- `BedrockAgentCoreApp()` creates the application wrapper provided by the SDK.
- `@app.entrypoint` marks the function that receives an invocation payload.
- `payload` is the input sent by the caller.
- The function returns a Python dictionary that becomes the response.
- The message is assembled from the supplied prompt. No model is called in this sample.

## Step 6 — Test locally (optional)

Start the application:

```bash
python my_agent.py
```

In a second terminal on the same instance, send a test request to the local development endpoint:

```bash
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Where is the computer science department?"}'
```

The expected response should contain the Campus Assistant name, the prompt you sent, and a success status. If your installed SDK version uses a different local port or endpoint behavior, use the startup output and documentation for that installed version.

Stop the local process with `Ctrl+C` when finished.

## Step 7 — Configure the AgentCore project

Run the configuration command, substituting your own runtime execution role ARN:

```bash
agentcore configure --entrypoint my_agent.py --name campus-assistant --execution-role arn:aws:iam::<AWS_ACCOUNT_ID>:role/<AGENTCORE_EXECUTION_ROLE>
```

Replace:

- `<AWS_ACCOUNT_ID>` with your AWS account ID.
- `<AGENTCORE_EXECUTION_ROLE>` with the name of the IAM role created for runtime execution.

The Starter Toolkit may ask additional interactive questions and create or update configuration files. Review the values carefully, especially the AWS region, runtime name, entry point, and execution role. The role ARN must refer to an IAM **role**, not an IAM user.

## Step 8 — Deploy the runtime

For the Starter Toolkit version used in this workshop, deployment was performed with:

```bash
agentcore launch
```

Some toolkit versions or workflows may expose a `deploy` command instead. Check `agentcore --help` and use the deployment command supported by the installed version. Follow the CLI output and wait for the deployment operation to report its result.

Do not share deployment output publicly if it contains account-specific identifiers or other information you consider sensitive.

## Step 9 — Check runtime status

```bash
agentcore status
```

Confirm that the runtime is present and inspect the status/details returned by the tool. A successful deployment does not automatically mean every optional observability destination is configured.

## Step 10 — Invoke the deployed application

Send a JSON payload:

```bash
agentcore invoke '{"prompt":"Hello Campus Assistant!"}'
```

The response should include:

- `agent`: `Campus Assistant`
- `message`: a greeting containing the prompt
- `status`: `success`

This verifies the invocation path for the deterministic sample. It does not verify LLM inference.

## Step 11 — Inspect logs and troubleshoot

Use the AgentCore/CloudWatch log information shown by your deployment and runtime configuration. If you know the relevant CloudWatch log group, you can inspect recent entries with:

```bash
aws logs tail <LOG_GROUP_NAME> --since 1h
```

Replace `<LOG_GROUP_NAME>` with the actual log group name. Log-group naming and delivery depend on the configuration and toolkit version.

### Troubleshooting checklist

| Symptom | What to check |
|---|---|
| `agentcore` command not found | Confirm the virtual environment is active and the Starter Toolkit installation completed |
| AWS identity/credentials error | Run `aws sts get-caller-identity`; confirm the intended profile or role is active |
| Wrong region | Check `aws configure get region` and the project configuration |
| Access denied during deployment | Check the deployment identity's permissions and the target service/resource permissions |
| Runtime execution-role error | Confirm the configured ARN is an IAM role ARN and the role trust relationship and permissions are suitable |
| Invocation fails | Check deployment status, runtime details, request JSON, and runtime logs |
| Optional tracing/log-delivery warning | Review the required observability destination and permissions; deployment success alone does not prove trace delivery is working |

A warning about optional tracing or log delivery may not stop deployment, but it can mean that observability data is not being delivered as expected. Verify the relevant destination and permissions before relying on those traces.

## Step 12 — Clean up

After the workshop, remove the runtime and any supporting resources created for the lab when they are no longer needed. Use the cleanup/deregister commands supported by your installed AgentCore CLI version and verify the resources in the AWS Console.

Also review and remove, where applicable:

- The EC2 instance, if it was created only for the workshop.
- Temporary IAM roles and policies created only for the lab.
- Supporting S3 buckets or deployment artifacts, if created by your workflow.
- CloudWatch log groups, if no longer needed and retention requirements allow deletion.

Do not delete shared or pre-existing resources. Confirm the resource owner before cleanup.

---

## 5. Extend the lab: from runtime demo to a model-powered agent

After the basic deployment works, consider these follow-on exercises:

1. **Add model inference:** call a foundation model through Amazon Bedrock using an appropriate model ID, region, request schema, and IAM permissions.
2. **Add instructions:** define a campus-assistant role and clear boundaries for its answers.
3. **Add a tool:** connect a safe read-only campus information function or API.
4. **Add state:** preserve relevant conversation context where appropriate.
5. **Improve observability:** configure and verify logs, traces, and useful operational signals.
6. **Add evaluation:** create test prompts and expected outcomes to assess answer quality and tool behavior.

These are extension ideas; they are not implemented by the hardcoded starter application above. Model access, model request formats, IAM permissions, and service availability must be verified for the chosen account and region.

## 6. Workshop challenge

Change the response so the Campus Assistant recognizes at least three campus-related intents, for example:

- “Where is the library?”
- “What are the cafeteria timings?”
- “How do I contact the placement cell?”

For the first exercise, simple Python conditional logic is enough. Then discuss how you would replace hardcoded answers with a model and trusted campus data source.

## 7. Key takeaways

- A Python application entry point is only one part of an agent solution.
- The harness and runtime provide the surrounding execution path.
- Deployment identity and runtime execution role serve different purposes.
- A successful deployment and invocation prove that the basic runtime path works; they do not, by themselves, prove that an LLM, tools, memory, or tracing are configured.
- Build a small working slice first, verify it, and extend it deliberately.

---

## About the creator

**Shobhit Verma**  
SRE & Platform Engineering | Cloud, AI Agents & Observability | Developer Advocate

Sharing practical engineering knowledge through **The Jugaad World** and **@TheJugaadSRE**.

- GitHub: [TheJugaadSRE](https://github.com/TheJugaadSRE)
- Workshop repository: [AmazonBedrockAgentCore](https://github.com/TheJugaadSRE/AmazonBedrockAgentCore)

---

<p align="center">
  <strong>THE JUGAAD WORLD</strong><br/>
  Learn by building. Understand by experimenting. Share what you learn.
</p>
