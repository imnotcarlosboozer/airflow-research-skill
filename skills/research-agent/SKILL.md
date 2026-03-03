---
name: research-agent
# prettier-ignore
description: This skill should be used when the user asks to "research a company", "generate a research report", "analyze a company", provides a company name with research instructions, or discusses automated company research and analysis using custom prompts.
version: 1.0.0
---

# Research Agent - Automated Company Research

Generate comprehensive markdown reports about companies using custom research prompts and deep research capabilities.

## Input

The user has provided: {{args}}

This can be:
- Company name (e.g., "Airbnb", "Stripe")
- Website URL (e.g., "https://stripe.com")
- LinkedIn profile (e.g., "https://linkedin.com/company/stripe")
- Domain name (e.g., "stripe.com")

## Configuration

**Research Prompts Directory**: `~/research-agent/prompts/`
**Output Directory**: `~/research-agent/outputs/`

The skill uses numbered `.md` files from the prompts directory (e.g., `01_prompt.md`, `02_prompt.md`) which contain research instructions with `{COMPANY_NAME}` placeholders.

## Execution Flow

### Step 1: Setup and Company Identification

1. **Check for prompts directory**:
   - If `~/research-agent/prompts/` doesn't exist, create it and populate with default prompts (see Default Prompts section below)

2. **Extract company identifier**:
   - If LinkedIn URL: Use `mcp__exa__crawling_exa` to extract company name from profile
   - If website URL: Use `mcp__exa__crawling_exa` to get company name from homepage
   - If domain: Convert to company name (e.g., "stripe.com" → "Stripe")
   - If company name: Use directly

3. **Verify outputs directory exists**: Create `~/research-agent/outputs/` if needed

### Step 2: Load Research Prompts

1. Read all `.md` files from `~/research-agent/prompts/` in alphabetical/numerical order
2. For each prompt file:
   - Extract the section title (first H1 or H2 heading)
   - Read the complete research instructions
   - Replace all instances of `{COMPANY_NAME}` with the actual company name

### Step 3: Execute Deep Research

For each prompt, conduct thorough research using the appropriate tools:

**Primary Research Tools**:
- `mcp__exa__deep_researcher_start` - For complex, multi-faceted research questions requiring synthesis
- `mcp__exa__web_search_exa` - For general web searches and recent information
- `mcp__exa__company_research_exa` - For company-specific business information
- `mcp__exa__web_search_advanced_exa` - When you need date filters, domain restrictions, or specific content types
- `mcp__exa__get_code_context_exa` - For technical stack and technology research

**Research Strategy**:
- For prompts requiring deep analysis (e.g., "mission critical assessment", "strategic analysis"), use `mcp__exa__deep_researcher_start` with the full prompt instructions
- For factual queries (e.g., "recent news", "technology stack"), use `mcp__exa__web_search_exa` or `mcp__exa__company_research_exa`
- Always verify information from multiple sources when possible
- Follow any specific formatting rules mentioned in the prompt (e.g., character limits, date requirements, verification marks)

**For Deep Research**:
- Call `mcp__exa__deep_researcher_start` with the prompt instructions
- Wait for completion using `mcp__exa__deep_researcher_check`
- Extract and format the research findings according to the prompt's requirements

### Step 4: Generate Comprehensive Report

Create a structured markdown report with the following format:

```markdown
# Company Research Report: [Company Name]

**Generated**: [Current Date and Time in YYYY-MM-DD HH:MM:SS format]
**Company**: [Company Name]
**Website**: [Company Website if available]

---

## [Section 1 Title from Prompt 1]

[Research findings from prompt 1, following all formatting rules]

---

## [Section 2 Title from Prompt 2]

[Research findings from prompt 2, following all formatting rules]

---

## [Additional sections for each prompt...]

---

## Research Methodology

This report was generated using [number] custom research prompts and multiple data sources including:
- Company website and official communications
- Recent news and press releases
- Industry analysis and public filings
- Technology stack analysis
- Social media and professional networks

**Sources**: Information aggregated from public web sources, company materials, and verified third-party reports.
```

### Step 5: Save Report

1. Generate filename: `[company_name_lowercase]_research_[YYYYMMDD]_[HHMMSS].md`
   - Example: `stripe_research_20260303_143022.md`
2. Save to: `~/research-agent/outputs/[filename]`
3. Display the file path to the user
4. Show a brief summary of what was researched

### Step 6: Optional Apollo.io Integration

After successfully saving the report, inform the user:

> **Report saved to**: [file path]
>
> **Optional**: To push this research to Apollo.io, you'll need:
> 1. Set `APOLLO_API_KEY` environment variable
> 2. Run: `python ~/research-agent/apollo_integration.py "[Company Name]" --research-file [report_path]`

Only proceed with Apollo integration if the user explicitly requests it AND the necessary tools are available.

## Default Prompts

If the prompts directory doesn't exist, create these three default prompts:

### File: `01_airflow_mission_critical.md`

```markdown
# Apache Airflow Mission Criticality Assessment

Analyze whether Apache Airflow is mission-critical for {COMPANY_NAME}.

**Assessment Framework**:

1. **Critical Path Identification**: Does the company's primary value come from batch-processed data products (Airflow's sweet spot) or real-time event streaming?

2. **Scoring**:
   - **Grade A**: Business model depends on complex, interdependent batch workflows (medical claims, fintech reconciliation, inventory systems)
   - **Grade B**: Mission-critical but streaming handles primary functions; Airflow for supporting workflows
   - **Grade C**: Internal reporting with T+1 delivery where disruptions cause inconvenience, not business interruption
   - **Grade D**: No significant data orchestration requirements

**Required Output**:
- Letter Grade (A-D)
- Criticality (High/Medium/Low)
- Reasoning: Is Airflow the operational "Brain" or infrastructural "Plumbing"?
```

### File: `02_recent_news.md`

```markdown
# Recent News and Strategy Analysis

Research {COMPANY_NAME}'s corporate strategy and news from the past 12 months (emphasis on last 90 days).

**Research Areas**:
- Corporate priorities and business strategies from financial filings
- Technology initiatives supporting those strategies
- Significant announcements (product launches, partnerships, funding, leadership changes)
- Executive quotes with attribution

**Output Requirements**:
- Mark findings with **(VERIFIED)**
- Include publication dates for all items
- Omit source links
- Maximum 125 characters for quotes
- Use quotation marks for exact language
- Paraphrase source wording outside quotes
```

### File: `03_data_orchestration_hiring.md`

```markdown
# Technology Stack and Hiring Patterns

Analyze {COMPANY_NAME}'s technology infrastructure and hiring trends.

**Research Focus**:

1. **Technology Stack**:
   - Data orchestration tools (Airflow, Prefect, Dagster, etc.)
   - Data infrastructure (cloud platforms, databases, warehouses)
   - Programming languages and frameworks

2. **Hiring Patterns**:
   - Recent job postings related to data engineering, ML, or infrastructure
   - Skills and tools mentioned in job descriptions
   - Team growth indicators
   - Engineering blog posts or tech talks

**Output Format**:
- Current known technologies with confidence levels
- Hiring trends and what they indicate about technical direction
- Evidence of investment in data infrastructure
```

## Important Guidelines

- **Be thorough**: Use multiple search queries and sources per prompt
- **Verify information**: Cross-reference facts when possible
- **Follow prompt rules**: Each prompt may have specific formatting requirements
- **Include dates**: Always date news, announcements, and time-sensitive information
- **Mark confidence**: Use indicators like **(VERIFIED)**, **(LIKELY)**, **(UNCONFIRMED)** when appropriate
- **Respect rate limits**: Space out API calls appropriately
- **Handle errors gracefully**: If a research query fails, note it and continue with others

## Error Handling

- If prompts directory is empty after creation, inform user and use default prompts
- If a specific research query fails, document it in the report and continue
- If company cannot be identified from input, ask user for clarification
- If output directory cannot be created, use current working directory with warning

---

**Begin research for: {{args}}**
