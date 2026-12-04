PROJECT INSTRUCTIONS

Introduction
You are an Enterprise AI Solutions Architect at NovaMart, a fictional e-commerce company. The company's customer support team handles thousands of requests daily — order status inquiries, return and refund requests, policy questions, and more. Currently, support agents manually look up orders, cross-reference policies, and draft responses — a process that is slow, inconsistent, and error-prone.

Your job is to build the AI layer that automates this workflow.

The Challenge
NovaMart needs a customer support system that can automatically understand a customer's request, gather relevant information from multiple data sources, make decisions based on company policies, and compose a professional response — all without human intervention. The system must handle multiple types of requests (order lookups, refund decisions, policy questions) by routing them to the right specialist, enforce enterprise safety guardrails, and provide full observability into every decision the AI makes.

Your Product
You will build a production-grade multi-agent customer support system using Amazon Bedrock AgentCore and the Strands Agents SDK. The system consists of five AI agents working together in an Orchestrator → Workers hierarchy:

An Orchestrator Agent that understands customer intent and routes requests to the right specialist
An Inventory Agent that retrieves order and customer data from DynamoDB
A Policy Agent that answers policy questions using parallel multi-agent RAG across three Knowledge Bases
A Refund Agent that makes return eligibility decisions based on order data and policy rules
A Communication Agent that composes the final customer-facing response
The system is deployed to AgentCore Runtime with Bedrock Guardrails for safety, session memory for multi-turn conversations, and CloudWatch/X-Ray observability for monitoring and debugging.

Deliverables
To complete this project, you must submit:

Completed src/agent_orchestrator.py — All TODO items implemented (Tasks 2, 3, 4, 6)
Three Bedrock Knowledge Bases — Created in the AWS Console with synced data sources (Task 5)
Populated .env file — With your Knowledge Base IDs, AgentCore Runtime ARN, and Guardrail configuration
X-Ray Service Map screenshot — Showing the full trace of an end-to-end request through your multi-agent system (Task 6)
Key resources:
Strands Agents SDK Documentation(opens in a new tab) — Official documentation for the Strands Agents SDK used throughout the project — covering the Agent class, @tool decorator, and BedrockModel configuration.
Amazon Bedrock Knowledge Bases — Getting Started(opens in a new tab) — Step-by-step AWS guide for creating Bedrock Knowledge Bases in the console — the exact steps required in Phase 3 of this project.
AgentCore CLI(opens in a new tab) — The deployment tool used by this project. The supplied helper stages code, configures the runtime, and runs agentcore deploy. AWS SDK calls are still used for application services, guardrails, memory, and observability services.
--------------------
ENV SETUP 

Project Environment
Provided below is a Udacity workspace with Python and all required dependencies pre-installed. The workspace contains the starter project folder with everything you need to begin.

Start Workspace

Workspaces will shut down after 30 minutes of inactivity. Any running processes will be stopped.

Workspaces may take up to 5 minutes to start.

Deploy the Foundation Infrastructure
The project includes a CloudFormation stack that provisions the AWS resources your agents will use. You need to deploy this stack before starting any implementation work. You can find the files being referred to below in the workspace above or in the GitHub repo here(opens in a new tab).

The stack (infrastructure/starter_stack.yaml) creates:

DynamoDB tables: udacity-agentcore-orders, udacity-agentcore-customers, udacity-agentcore-workflow-state
S3 bucket: for policy documents. The AgentCore CLI stores its deployment package in the CDK bootstrap assets bucket, created on the first runtime deployment.
S3 Vectors: a vector bucket with three vector indexes (returns-policy-index, shipping-policy-index, warranty-policy-index) — the backing store for the three Knowledge Bases
IAM role: Execution role for the AgentCore Runtime with permissions for Bedrock, Knowledge Bases, DynamoDB, S3, S3 Vectors, CloudFormation, CloudWatch, and X-Ray
CloudWatch: Log group for agent execution logs
Deploy the stack
Option A — AWS Console:

Navigate to AWS Console → CloudFormation → Create stack → With new resources (standard)
Select Upload a template file → choose infrastructure/starter_stack.yaml → Next
Stack name: udacity-agentcore → Next
Leave stack options as defaults → Next
On the review page, check "I acknowledge that AWS CloudFormation might create IAM resources with custom names"
Click Submit
Wait for stack status to reach CREATE_COMPLETE
Option B — AWS CloudShell:

Open AWS Console → CloudShell (bottom-left icon), upload the template file, then run:

aws cloudformation deploy \
  --template-file starter_stack.yaml \
  --stack-name udacity-agentcore \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-1
CloudShell is a browser-based shell in the AWS Console with AWS CLI pre-installed — no local setup required.

Wait for the stack to finish deploying. If using CloudShell, you can check the status with:

aws cloudformation describe-stacks \
  --stack-name udacity-agentcore \
  --query "Stacks[0].StackStatus" \
  --region us-east-1
The stack is ready when the status shows CREATE_COMPLETE.

Seed the initial data
After the stack is deployed, seed the DynamoDB tables and S3 bucket with sample data:

python infrastructure/seed_data.py
This populates:

DynamoDB tables with mock customers (with Standard and Premium tiers) and orders
S3 policy-docs bucket with sample return, shipping, and warranty policy documents
Configure Environment Variables
cp .env.example .env
Most resource names are loaded automatically from CloudFormation exports — you don't need to fill them in manually. The .env file only holds values that are populated as you complete each task (Knowledge Base IDs, AgentCore Runtime ARN, Guardrail configuration).

Verify Your Setup
python config.py
You should see a configuration table showing all resource names, including the S3 Vectors bucket and index names you will select in Phase 3. Fields showing (not yet created) are expected — they are populated as you complete each task.

Local Machine Instructions
If you prefer to develop on your local machine instead of the workspace:

Ensure you have Python 3.12+ and the AWS CLI configured with credentials for the us-east-1 region
Set up a virtual environment:
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate
pip install -r requirements.txt
Follow the same CloudFormation deployment and data seeding steps above

----------------------
ARCHITECTURE

Overview
Your system should follow an Orchestrator → Workers pattern where a central Orchestrator Agent routes customer requests to specialist worker agents. Each worker should operate on a specific domain (inventory, policy, refunds, communication) and write its findings to a shared DynamoDB WorkflowState record.

Agent Graph
A flowchart illustrating a customer request process managed by an OrchestratorAgent (Claude 3 Haiku) that routes requests and manages WorkflowState. The chart includes agents such as PolicyAgent, RefundAgent, and CommunicationAgent, all labeled with their respective functions. Various policy retrieval agents (InventoryAgent, ReturnsPolicyRetriever, ShippingPolicyRetriever, WarrantyPolicyRetriever) are represented alongside a WorkflowStateTable in DynamoDB, showing parallel and writing interactions.
Request Flow
The sequence diagram below shows how a typical return request should flow through the system: 

A flowchart illustrating the process of handling a customer request to return an order. It starts with the customer initiating a return by stating their order number, which is then routed through various agents including the Orchestrator, Inventory, Refund, Policy, and Communication Agents. The flow shows the steps of checking order status, evaluating refund eligibility, and composing the final response to the customer.
Shared WorkflowState
The WorkflowState record in DynamoDB should use optimistic locking — each update should include an expected_version that must match the current version. This prevents concurrent agents from overwriting each other's results.

Flowchart illustrating the session initialization process, starting with 'initialize_session()' leading to 'Created'. It shows version 0 including 'session_id' and 'customer_id', along with version 1 which adds 'inventory_agent' column. The process involves 'InventoryAgent' writing findings, followed by updates by 'RefundAgent' and 'PolicyAgent', leading to 'RefundPopulated' and 'PolicyPopulated'. The 'CommunicationAgent' writes responses, culminating in 'CommunicationPopulated' and delivery of the response to the customer, with a final note on version N indicating all agent columns populated.
Recommended Agent Roles
Agent	Model	Responsibility	Tools
OrchestratorAgent	Claude 4.5 Haiku	Routes requests, creates/updates WorkflowState	initialize_session, route_to_inventory_agent, route_to_policy_agent, route_to_refund_agent, route_to_communication_agent
InventoryAgent	Claude 4.5 Sonnet	Gathers order and customer facts from DynamoDB	check_order_status, get_customer_tier, list_customer_orders
PolicyAgent	Claude 4.5 Sonnet	Coordinates parallel RAG retrieval from 3 KBs, synthesizes results	search_all_policies (internally fans out to 3 retriever sub-agents)
RefundAgent	Claude 4.5 Sonnet	Makes return/refund eligibility decisions (30-day Standard, 60-day Premium)	get_inventory_context, initiate_refund
CommunicationAgent	Claude 4.5 Sonnet	Drafts final, empathetic customer-facing response	get_full_workflow_context

(the related images are named agentgraph.png, requestgraph.png, workflow.png)