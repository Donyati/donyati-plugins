---
name: donyati-ask
description: Ask a Donyati platform expert agent a question — auto-routes to Oracle, SAP, OneStream, Microsoft, Workday, Salesforce, Snowflake, Databricks, Informatica, Stibo, AWS, GCP, Tagetik, Anaplan, BlackLine, Planful, Prophix, or any other covered platform
---

# /donyati-ask — Ask an Expert

Use the `consult` MCP tool from the `expert-agents` server to ask a platform expert agent a question.

## Usage

```
/donyati-ask <question>
```

## Examples

```
/donyati-ask What are the best practices for Planning data integration with Snowflake?
/donyati-ask How does OneStream handle intercompany eliminations?
/donyati-ask Best Anaplan vs Workday Adaptive comparison criteria for FP&A?
/donyati-ask Compare SAP BPC vs Oracle FCC for financial consolidation
```

## How It Works

1. Your question is sent to the Expert Agents API at `expert-agents.donyati.com`
2. The platform is auto-detected from keywords (or you can specify: `platform: oracle-epm`)
3. The relevant expert agent loads its knowledge base
4. An LLM generates a response grounded in Donyati's proprietary knowledge

## Supported Platforms

`oracle-epm`, `oracle-erp`, `oracle-integration`, `oracleai`, `sap`, `onestream`, `microsoft`, `microsoftai`, `workday`, `workdayai`, `salesforce`, `salesforceai`, `snowflake`, `snowflakeai`, `databricks`, `databricksai`, `informatica`, `stibo`, `aws`, `gcp`, `tagetik`, `anaplan`, `blackline`, `blacklineai`, `planful`, `prophix`, `finario`, `sapai` (SAP Business AI: Joule, BTP AI Core, Generative AI Hub; companion of `sap`), `onestreamai` (SensibleAI, Solution Exchange; companion of `onestream`), `oracle-analytics` (OAC, Fusion Data Intelligence, Analytics Publisher, OTBI), `boomi` (AtomSphere iPaaS, EPM and ERP connectors), `netsuite` (NetSuite ERP, SuiteCloud, EPM integration), `analytics-bi` (Power BI and Fabric, Tableau, Looker), `change-management` (Donyati practice agent, Change Management / process and adoption support), `cloud-assurance` (Donyati practice agent, EPM Cloud Assurance 2.0 product, patch validation and monitoring), `ai-governance` (Donyati practice agent, AI program, standards, delivery controls, evaluation), `technology-roadmap` (Donyati practice agent, application rationalization method, TIME, roadmap), `donyati-products` (Donyati practice agent, product catalogue, accelerators, fit and positioning)

Run `/donyati-platforms` to see the live list with article counts.

`change-management`, `cloud-assurance`, `ai-governance`, `technology-roadmap`, `donyati-products`, `organizational-effectiveness`, `financial-accounting` (practice) and `security-compliance` (security) are Donyati knowledge agents and do not appear in `/donyati-platforms` (vendor platforms only); see `/donyati-agents` under Donyati.

## Industry lens

Add an industry overlay to frame the answer in that vertical's vocabulary and standards:

```
/donyati-ask How do carriers handle reinsurance eliminations in FCC? — industry: insurance
/donyati-ask Demand planning options for CPG — platform: anaplan, industry: retail
```

Run `/donyati-agents` to see the available industry slugs.

## Donyati practice agents

Donyati practice agents — firm specialties with their own curated corpus, such as Change
Management — are asked with `platform: <slug>` exactly like a product. `/donyati-agents`
(`list_agents`) lists them under Donyati.

```
/donyati-ask How do we handle change fatigue on a lean FP&A team — platform: change-management
/donyati-ask What does Cloud Assurance check after the monthly Planning patch? — platform: cloud-assurance
/donyati-ask Which AI tools are approved for client work and where is that written? — platform: ai-governance
/donyati-ask How does Donyati score applications with TIME? — platform: technology-roadmap
/donyati-ask Which Boomi connector loads data into FCC? — platform: boomi
/donyati-ask Which Donyati product fits a mid-market FCC client that wants close automation? — platform: donyati-products
/donyati-ask Is our SOC 2 Type II report current, and what period did it cover? — platform: security-compliance
```

## Working on a client

`/donyati-ask` answers generically unless you tell it which client you are on. When the
question is about a specific engagement:

1. Call `list_organizations` (or run `/donyati-clients`) and take the `organizationId`.
2. Optionally call `list_projects` for that org and take the `projectId`.
3. Pass `organizationId` (and `projectId`) to `consult`.

The answer is then grounded in that client's confirmed knowledge and their engagement wiki —
the same context a web user gets in Chat. Never guess an id: the tool refuses an organization
you are not granted, and you get a refusal instead of an answer.

```
/donyati-ask What did we agree on for the FCC close calendar? — client: Acme Manufacturing
```
