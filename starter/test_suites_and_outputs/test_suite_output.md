(venv) PS C:\Users\Admin\Desktop\AWS Project 3\starter> python tests/test_agent.py all

───────────────────────────────────────────────────────
  Task 2 - Multi-Agent Orchestration
───────────────────────────────────────────────────────
  ✓ PASS [+5pts] build_inventory_agent() returns an Agent object
  ✓ PASS [+5pts] InventoryAgent has 3 tools (3 found)
  ✓ PASS [+5pts] build_policy_agent() returns an Agent object
  ✓ PASS [+5pts] PolicyAgent has 1 tool (1 found)
  ✓ PASS [+5pts] build_orchestrator_agent() returns an Agent object
  ✓ PASS [+5pts] OrchestratorAgent has 5 routing tools (5 found)
  ✓ PASS [+5pts] OrchestratorAgent uses config.ORCHESTRATOR_MODEL_ID (Claude Haiku 4.5 - correct for routing)
  ✓ PASS [+5pts] Worker agents use config.WORKER_MODEL_ID (Claude Sonnet 4.5 - correct for reasoning)
  ✓ PASS [+0pts] build_policy_agent() runs the retrievers with ThreadPoolExecutor

───────────────────────────────────────────────────────
  Task 3 - AgentCore Deployment + Guardrails
───────────────────────────────────────────────────────
  ✓ PASS [+5pts] Guardrail 'udacity-agentcore-guardrail' exists in Bedrock
  ✓ PASS [+5pts] Guardrail content, PII, topic and word policies match the specification
  ✓ PASS [+3pts] Guardrail version 1 is published and READY
  ✓ PASS [+7pts] AgentCore Runtime is READY (PUBLIC / HTTP) with guardrail + KB environment variables

───────────────────────────────────────────────────────
  Task 4 - Memory
───────────────────────────────────────────────────────
  ✓ PASS [+5pts] AgentCore Memory udacity_agentcore_memory-G6etVM5iK4 is ACTIVE
  ✓ PASS [+5pts] Memory uses the SESSION_SUMMARY (summaryMemoryStrategy) strategy
  ✓ PASS [+5pts] Memory eventExpiryDuration is 7 days

───────────────────────────────────────────────────────
  Task 5 - Bedrock Knowledge Bases
───────────────────────────────────────────────────────
  ✓ PASS [+5pts] RETURNS_KB_ID is set in environment (UA1J5CTBEO)
  ✓ PASS [+0pts] Returns Knowledge Base is ACTIVE
  ✓ PASS [+0pts] Returns KB uses amazon.titan-embed-text-v2:0
  ✓ PASS [+0pts] Returns KB data source has a completed sync
  ✓ PASS [+5pts] SHIPPING_KB_ID is set in environment (6O7PVXAJ0D)
  ✓ PASS [+0pts] Shipping Knowledge Base is ACTIVE
  ✓ PASS [+0pts] Shipping KB uses amazon.titan-embed-text-v2:0
  ✓ PASS [+0pts] Shipping KB data source has a completed sync
  ✓ PASS [+5pts] WARRANTY_KB_ID is set in environment (LAJUUWID1Z)
  ✓ PASS [+0pts] Warranty Knowledge Base is ACTIVE
  ✓ PASS [+0pts] Warranty KB uses amazon.titan-embed-text-v2:0
  ✓ PASS [+0pts] Warranty KB data source has a completed sync
  ✓ PASS [+5pts] All three Knowledge Bases return passages for a policy question
    [PARALLEL RETRIEVAL - START]  Spawning 3 sub-agents concurrently via ThreadPoolExecutor
    ──────────────────────────────────────────────────────
    +-- [SUB-AGENT 01]  ReturnsRetriever   KB-ID: UA1J5CTBEO
    +-- [SUB-AGENT 02]  ShippingRetriever  KB-ID: 6O7PVXAJ0D
    +-- [SUB-AGENT 03]  WarrantyRetriever  KB-ID: LAJUUWID1Z
    Retrieving in parallel... (sub-agent output suppressed - clean results printed sequentially after [END])        
I'll retrieve the warranty policy informationI'll retrieve the returns about return windows for premium customers and warranty duration.
Tool #1: retrieve_warranty_policy

Tool #1: retrieve_shipping_policy
 policy information about premium customers' return window and warranty details.
Tool #1: retrieve_returns_policy

Tool #2: retrieve_warranty_policy

Tool #2: retrieve_shipping_policy
BasedBasedBased on the retrieved policy information:

**Premium Customer Return Window:** 60 on the warranty policy information retrieved:

**Return Window for Premium Customers:**
- Premium customers have an on the returns policy information:

**Premium Customer Return Window:**
- **60 days** from delivery (compared days (extended return window)

**Warranty for Premium Customers:** 3 years on electronics

For **extended 60-day return window**

**Warranty Duration:**
- **Premium customers receive a 3-year warranty on all electronics to 30 days for standard customers)

**Warranty:**
- **3-year warranty on electronics** for Premium comparison, Standard tier customers receive a 30-day return window 
and 1-year warranty on electronics. Premium**
- For standard products (non-electronics), all customers (compared to 1-year for standard customers)

**Premium Tier Requirements:**
To qualify for Premium status tier status is achieved by spending $500+ in a calendar year OR placing 20+ orders in 
a calendar year. NovaMart products come with a 1-year limited warranty against manufacturing defects
- Standard tier customers receive a 2-year warranty on electronics

To, customers must either:
- Spend $500+ in a calendar year, OR
- Place 20+ orders in a calendar year

Premium customers are automatically upgraded when they meet these th qualify for Premium tier status, customers need to either spend $500+ in a calendar year OR place 20+ orders in a calendarresholds and receive additional benefits 
including free expedited shipping, priority customer support (4- year. Premium customers are automatically upgraded 
when they meet these thresholds.hour response time), early access to sales, and a dedicated account manager for orders over $500.    ──────────────────────────────────────────────────────
    [PARALLEL RETRIEVAL - END]  All 3 KBs responded  Elapsed: 7.1s

    [SUB-AGENT 01]  ReturnsRetriever   KB: UA1J5CTBEO
      | Based on the returns policy information:
      | **Premium Customer Return Window:**
      | - **60 days** from delivery (compared to 30 days for standard customers)
      | **Warranty:**
      | - **3-year warranty on electronics** for Premium customers (compared to 1-year for standard customers)      
      | **Premium Tier Requirements:**
      | To qualify for Premium status, customers must either:
      | - Spend $500+ in a calendar year, OR
      | - Place 20+ orders in a calendar year
      | Premium customers are automatically upgraded when they meet these thresholds and receive additional benefits including free expedited shipping, priority customer support (4-hour response time), early access to sales, and a dedicated account manager for orders over $500.

    [SUB-AGENT 02]  ShippingRetriever  KB: 6O7PVXAJ0D
      | Based on the retrieved policy information:
      | **Premium Customer Return Window:** 60 days (extended return window)
      | **Warranty for Premium Customers:** 3 years on electronics
      | For comparison, Standard tier customers receive a 30-day return window and 1-year warranty on electronics. Premium tier status is achieved by spending $500+ in a calendar year OR placing 20+ orders in a calendar year.       

    [SUB-AGENT 03]  WarrantyRetriever  KB: LAJUUWID1Z
      | Based on the warranty policy information retrieved:
      | **Return Window for Premium Customers:**
      | - Premium customers have an **extended 60-day return window**
      | **Warranty Duration:**
      | - **Premium customers receive a 3-year warranty on all electronics**
      | - For standard products (non-electronics), all NovaMart products come with a 1-year limited warranty against manufacturing defects
      | - Standard tier customers receive a 2-year warranty on electronics
      | To qualify for Premium tier status, customers need to either spend $500+ in a calendar year OR place 20+ orders in a calendar year. Premium customers are automatically upgraded when they meet these thresholds.
  ✓ PASS [+5pts] search_all_policies() returned combined results from the three retrievers (7.1s)

───────────────────────────────────────────────────────
  Task 6 - Observability
───────────────────────────────────────────────────────
  ✓ PASS [+10pts] CloudWatch logging enabled at INFO level → /aws/bedrock/agentcore/udacity-agentcore
  ℹ INFO latest agent log stream: local/DESKTOP-PU7C8FT/2026-12-04/42e992f1 (4 min ago)
  ✓ PASS [+10pts] X-Ray tracing enabled: 100% sampling, Transaction Search → CloudWatch Logs (ACTIVE)
  ℹ INFO 3 NovaMart trace(s) received by X-Ray in the last 6 hours - open CloudWatch → X-Ray traces → Service map for the screenshot

═══════════════════════════════════════════════════════
  Score: 120/120 pts (100%)
═══════════════════════════════════════════════════════

  🎉 Perfect score! All tasks complete.

(venv) PS C:\Users\Admin\Desktop\AWS Project 3\starter> 