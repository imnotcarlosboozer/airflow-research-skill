---
name: research-company
description: Research a company and generate a comprehensive markdown report using Exa web search. Use when the user asks to research a company, generate a company report, or provides a company name/URL to analyze.
version: 1.0.0
---

# Company Research Assistant

Research a company and generate a comprehensive markdown report using Exa web search.

## Input
The user has provided: {{args}}

This could be:
- Company name (e.g., "Cherre" or "Anthropic")
- Website URL (e.g., "https://cherre.com")
- LinkedIn URL (e.g., "https://linkedin.com/company/cherre")

## Task Steps

### 1. Identify Company
Extract the company name from the input:
- **LinkedIn URL**: Use `mcp__exa__crawling_exa` to get the page content and extract company name
- **Website URL**: Use `mcp__exa__crawling_exa` or parse from domain
- **Company name**: Use directly

### 2. Load Research Prompts
Read all `.md` files from `~/research-assistant/prompts/` in alphabetical order:
- Extract title (first line with `#`)
- Extract prompt content
- Replace `{COMPANY_NAME}` placeholder with actual company name

### 3. Execute Research
For each prompt, use Exa tools to research:
- `mcp__exa__company_research_exa` - Company overview and info
- `mcp__exa__web_search_exa` - General web search
- `mcp__exa__web_search_advanced_exa` - Advanced search with filters
- `mcp__exa__get_code_context_exa` - For technical stack research

Follow each prompt's specific instructions and formatting rules.

### 4. Generate Report
Create markdown report:
```markdown
# Company Research Report: [Company Name]

**Generated**: [YYYY-MM-DD HH:MM:SS]

---

## [Section 1 Title]
[Research findings]

---

## [Section 2 Title]
[Research findings]

---
```

### 5. Save Report
Save to `~/research-assistant/outputs/[company_lowercase]_research_[YYYYMMDD].md`

### 6. Apollo Integration (Optional)
After saving, ask: **"Would you like to push this research to Apollo?"**

If yes:
- Check if `APOLLO_API_KEY` is set
- Run: `python ~/research-assistant/apollo_integration.py "[Company Name]" --research-file [report_path]`
- Report success or errors

## Important
- Use ONLY Exa MCP tools - no external API calls
- Be thorough - search multiple sources per prompt
- Follow formatting rules in prompts (e.g., mark as **(VERIFIED)**)
- Include dates for all news/events
- Make report ready for Salesforce/Apollo

---

**Begin research for:** {{args}}
