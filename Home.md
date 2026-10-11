## Technical Architecture & Operational Blueprint

This document defines the production architecture for deploying an enterprise-grade AI workforce. By decoupling the reasoning loop (LangGraph Orchestrators) from the physical execution layer (MCP Servers) through a secure proxy (Tools Gateway), this design achieves strict data isolation, zero-trust security boundaries, and horizontal scalability.

---

## 1. Core Concepts & Glossary

To maintain architectural clarity, the system components are defined through strict separation of concerns:

* **Orchestrator Agent:** An independent, domain-specific state machine (built via LangGraph) managing a dedicated business workflow (e.g., HR, Finance). It evaluates intent and generates abstract tool-call tokens.
* **Model Context Protocol (MCP):** An open standard JSON-RPC 2.0 protocol that allows LLM applications to discover, read, and invoke external capabilities seamlessly.
* **MCP Client / Adapter:** The structural node embedded directly within the Orchestrator's graph execution loop. It intercepts abstract tool calls and serializes them into valid MCP network requests.
* **Tools Gateway:** A high-throughput, secure reverse-proxy layer that aggregates multiple downstream tool servers and routes incoming agent requests.
* **Policy Check:** The zero-trust validation step executed inside the Tools Gateway. It evaluates the combination of Orchestrator Identity, End-User JWT, and arguments before authorizing execution.
* **Distributed Trace Correlation ID:** A unique string header passed transitively across system boundaries to trace an asynchronous request from the user's initial prompt to the downstream database transaction.

---

## 2. Target Architecture Topology

The following diagram illustrates the decoupled execution data path. System state, permission mapping, and tool infrastructure are kept strictly independent.

┌─────────────────────────────────┐   ┌─────────────────────────────────┐
│ HR Orchestrator (LangGraph)     │   │ Finance Orchestrator (LangGraph)│
│ Manages onboarding, leaves, etc.│   │ Manages payroll, invoices, etc. │
└────────────────┬────────────────┘   └────────────────┬────────────────┘
│                                     │
└───────────────┐     ┌───────────────┘
[Tool Request JSON-RPC]
│     │
▼     ▼
┌─────────────────────────┐
│    MCP Client Hub       │ (Embedded in Orchestrators)
└────────────┬────────────┘
│
▼
┌─────────────────────────┐
│      TOOLS GATEWAY      │
│   🛡️ POLICY CHECK       │ (Validates Orchestrator ID
└────────────┬────────────┘  + End-User Permissions)
│
┌─────────────────────────┼─────────────────────────┐
▼                         ▼                         ▼
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│  HR MCP Server   │      │ Finance MCP Server│      │ General IT Server│
│ (Workday API, DB)│      │ (Stripe, Ledger) │      │ (Slack, Email)   │
└──────────────────┘      └──────────────────┘      └──────────────────┘
