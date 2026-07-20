---
name: rcx-knowledge-base
description: Build and maintain RCX's structured knowledge base of clients, partnerships, and projects from PDFs and raw text. Trigger this skill whenever the user: shares a client PDF/proposal and asks to extract/add client info; needs to document a partnership, deal, or project outcome; wants to query clients by industry/vendor/location/compliance; needs to consolidate emails/proposals into structured client records; is preparing briefings that require client context; needs to look up past deployments or partnership history; or is building case studies or success stories. This skill structures raw inputs into queryable JSON optimized for client-briefing, architecture-briefing, technical-documentation-generator, and rcx-pricing-engine. Use this skill proactively whenever the user is working with client data, deal records, project outcomes, or needs intelligence from past engagements.
---

# RCX Knowledge Base Builder

## Overview

This skill builds and maintains a centralized knowledge base for RCX that captures:
- **Clients**: Company profiles, contact info, industry, size, pain points, past solutions, current status
- **Partnerships**: Vendor relationships (Fortinet, Tenable, Infoblox), deal history, technical details, outcomes, terms
- **Projects**: Client implementations, vendor solutions used, timelines, ROI, lessons learned, success metrics

The KB is stored as structured JSON in `knowledge-base.json`, optimized for fast retrieval by other RCX skills (client-briefing, architecture-briefing, technical-documentation-generator, rcx-pricing-engine).

## When to Use This Skill

**Ingesting new information:**
- User shares a client PDF, proposal, or meeting notes
- New partnership or deal to document
- Project completion that should be recorded for future reference

**Querying for other skills:**
- Before running client-briefing, retrieve relevant client context
- Before pricing-engine, pull partnership/vendor history
- Before architecture-briefing, find past solutions for similar clients

**Maintaining the KB:**
- Deduplicating or merging client records
- Updating client status or contact info
- Adding lessons learned from completed projects

## How It Works

### Input Formats
- **PDFs**: Client proposals, RFP responses, technical documentation, meeting minutes
- **Raw text**: Email summaries, meeting notes, deal records, project outcomes
- **Structured data**: Spreadsheet exports, formatted client lists

### Processing Workflow

1. **Parse input** - Extract relevant information from PDFs/text
2. **Identify entities** - Map to clients, partnerships, or projects
3. **Structure** - Normalize into JSON schema
4. **Merge/deduplicate** - Check for existing records, merge if needed
5. **Store** - Write to `knowledge-base.json`
6. **Index** - Add to queryable fields for fast retrieval

### Knowledge Base Structure

```json
{
  "clients": [
    {
      "id": "client-001",
      "name": "Company Name",
      "industry": "Banking",
      "size": "Enterprise",
      "country": "Brazil",
      "contacts": [
        {
          "name": "Contact Name",
          "title": "CTO",
          "email": "email@company.com",
          "phone": "+55 11 XXXX-XXXX"
        }
      ],
      "pain_points": ["Network security", "Threat detection"],
      "compliance_requirements": ["LGPD", "ISO 27001"],
      "current_status": "Active",
      "notes": "Additional context",
      "last_updated": "2026-07-17"
    }
  ],
  "partnerships": [
    {
      "id": "partnership-001",
      "client_id": "client-001",
      "vendor": "Fortinet",
      "solution": "FortiGate Firewall",
      "deal_date": "2026-01-15",
      "deal_value_usd": 50000,
      "deal_value_brl": 250000,
      "status": "Implemented",
      "technical_details": "Description of deployment",
      "outcomes": "Results and metrics",
      "renewal_date": "2027-01-15",
      "notes": "Additional details",
      "last_updated": "2026-07-17"
    }
  ],
  "projects": [
    {
      "id": "project-001",
      "name": "Project Name",
      "client_id": "client-001",
      "vendors": ["Fortinet", "Tenable"],
      "start_date": "2026-01-15",
      "end_date": "2026-06-30",
      "status": "Completed",
      "objectives": ["Implement firewall", "Deploy vulnerability scanning"],
      "outcomes": "Outcomes and results",
      "roi_metrics": "Key metrics showing value",
      "lessons_learned": "What went well and what to improve",
      "success_story": true,
      "notes": "Context for future reference",
      "last_updated": "2026-07-17"
    }
  ]
}
```

## Typical Workflows

### Adding a Client from PDF

User provides a client proposal or RFP response. The skill:
1. Extracts company name, industry, contacts, requirements
2. Identifies compliance needs, pain points, current tech stack
3. Creates or updates client record
4. Reports changes and asks for confirmation

### Documenting a Partnership/Deal

User describes a new Fortinet/Tenable/Infoblox deployment. The skill:
1. Captures vendor, solution, deal value, implementation details
2. Links to client record
3. Stores technical details for future reference
4. Calculates renewal dates if applicable

### Logging Project Outcomes

User shares project completion details. The skill:
1. Records project timeline, vendors involved, deliverables
2. Captures ROI metrics and success indicators
3. Documents lessons learned
4. Marks as potential success story if metrics are strong

### Retrieving Context for Other Skills

Another skill (client-briefing, architecture-briefing) queries the KB:
```
Retrieve all clients in Banking industry + their Fortinet deployments
```

The skill returns:
```json
[
  {
    "client": "Company Name",
    "industry": "Banking",
    "fortinet_solutions": ["FortiGate", "FortiAnalyzer"],
    "deployment_date": "2026-01-15",
    "status": "Implemented"
  }
]
```

## Using This Skill with Other RCX Skills

- **client-briefing**: Pass client context retrieved from KB for threat landscape, industry risks, ROI projections
- **architecture-briefing**: Share past solution patterns and vendor configurations for similar clients
- **technical-documentation-generator**: Pull technical details from projects using Fortinet/Tenable/Infoblox
- **rcx-pricing-engine**: Retrieve partnership history and vendor deal structures for pricing scenarios

## Important Notes

- **File location**: Knowledge base stored as `knowledge-base.json` in a persistent location (user's workspace)
- **Deduplication**: Before adding a client, check for existing records by name and domain
- **Privacy**: Client data is internal RCX knowledge — not shared externally
- **Versioning**: Each update timestamps the record; older versions are not deleted but can be archived separately
- **LGPD compliance**: When storing client data, ensure compliance with Brazilian data protection regulations

## Example: Full Workflow

**User input**: "Here's a PDF from a banking client in São Paulo. They want Fortinet and vulnerability scanning."

**Skill output**:
```
✓ Extracted client: Banco Exemplo SA
✓ Industry: Banking | Size: Enterprise | Location: São Paulo, BR
✓ Contacts: CFO, CTO
✓ Pain points: Network segmentation, threat detection
✓ Compliance: LGPD, ISO 27001
✓ Linked to partnership: Fortinet FortiGate + Tenable Nessus
✓ Added to knowledge base (client-002)

Next step: Document the implementation timeline and ROI targets?
```
