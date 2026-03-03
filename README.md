# Research Agent Plugin

A comprehensive Claude Code plugin that generates detailed markdown reports about companies using custom research prompts and deep research capabilities.

## Installation

### Option 1: Install from GitHub
```bash
claude plugin install research-agent@github:imnotcarlosboozer/airflow-research-skill
```

### Option 2: Install Locally
```bash
git clone https://github.com/imnotcarlosboozer/airflow-research-skill.git
cd airflow-research-skill
# Copy to Claude plugins directory
cp -r . ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/research-agent/
```

After installation, restart Claude Code or start a new session.

## Features

- **Automated Research**: Generate comprehensive company reports using AI-powered web search
- **Custom Prompts**: Use your own research templates with placeholders
- **Multiple Sources**: Leverages Exa's MCP tools for deep research
- **Structured Output**: Generates well-formatted markdown reports
- **Flexible Input**: Accepts company names, URLs, LinkedIn profiles, or domains

## Usage

```bash
/research-agent <company-name-or-url>
```

### Examples

```bash
# Research by company name
/research-agent Stripe

# Research by website URL
/research-agent https://stripe.com

# Research by LinkedIn profile
/research-agent https://linkedin.com/company/stripe

# Research by domain
/research-agent stripe.com
```

## How It Works

### 1. Setup & Company Identification
- Automatically extracts company name from various input formats
- Creates necessary directories if they don't exist
- Loads custom research prompts or uses defaults

### 2. Custom Research Prompts
The plugin reads markdown files from `~/research-agent/prompts/` containing research instructions. Prompts support `{COMPANY_NAME}` placeholders.

**Default prompts include:**
- **Airflow Mission Criticality**: Assesses if Apache Airflow is mission-critical for the company
- **Recent News & Strategy**: Analyzes corporate strategy and news from the past 12 months
- **Technology Stack & Hiring**: Examines tech infrastructure and hiring patterns

### 3. Deep Research Execution
Uses multiple Exa MCP tools:
- `mcp__exa__deep_researcher_start` - Complex, multi-faceted research
- `mcp__exa__web_search_exa` - General web searches
- `mcp__exa__company_research_exa` - Company-specific information
- `mcp__exa__web_search_advanced_exa` - Advanced searches with filters
- `mcp__exa__get_code_context_exa` - Technical stack research

### 4. Report Generation
Generates a structured markdown report with:
- Company overview
- Sections for each custom prompt
- Verified information with dates
- Research methodology notes

### 5. Output
Reports are saved to `~/research-agent/outputs/` with timestamped filenames:
```
stripe_research_20260303_143022.md
```

## Creating Custom Prompts

Create `.md` files in `~/research-agent/prompts/` with any name (numbered files like `01_prompt.md` will be processed in order):

```markdown
# Your Section Title

Research {COMPANY_NAME}'s specific aspect you want to analyze.

**Instructions**:
- Specific research areas
- Output requirements
- Formatting rules

**Output Format**:
- How to structure the findings
```

The `{COMPANY_NAME}` placeholder will be automatically replaced with the actual company name.

## Example Report Structure

```markdown
# Company Research Report: Stripe

**Generated**: 2026-03-03 14:30:22
**Company**: Stripe
**Website**: https://stripe.com

---

## Apache Airflow Mission Criticality Assessment

Grade: B
Criticality: Medium

Stripe uses batch processing for financial reconciliation...

---

## Recent News and Strategy Analysis

**Q1 2026 Product Launches** (2026-02-15):
- Launched Stripe Tax v2 **(VERIFIED)**
- Partnership with Shopify announced **(VERIFIED)**

---

## Technology Stack and Hiring Patterns

**Known Technologies**:
- Data orchestration: Apache Airflow (High confidence)
- Cloud: AWS, GCP (Verified)
- Languages: Ruby, Python, JavaScript

**Hiring Trends**:
- 15 data engineer roles posted in last 90 days
- Focus on real-time infrastructure and ML

---

## Research Methodology

This report was generated using 3 custom research prompts...
```

## Optional: Apollo.io Integration

After generating a report, you can push research to Apollo.io:

1. Set your Apollo API key:
```bash
export APOLLO_API_KEY="your-api-key"
```

2. Run the integration script:
```bash
python ~/research-agent/apollo_integration.py "Company Name" --research-file ~/research-agent/outputs/company_research_*.md
```

## Prerequisites

### Required
- Claude Code installed
- Exa MCP server configured in Claude settings

### Optional
- Apollo.io API key (for CRM integration)
- Python 3.7+ (for Apollo integration)

## Configuration

The plugin uses these directories:
- `~/research-agent/prompts/` - Custom research prompt templates
- `~/research-agent/outputs/` - Generated research reports

Both directories are created automatically on first use.

## Tips

- **Be Specific**: More detailed prompts yield better research results
- **Verify Information**: Review findings marked with **(VERIFIED)** for accuracy
- **Iterate**: Refine your custom prompts based on report quality
- **Date Sensitivity**: Include date requirements in prompts for time-sensitive research
- **Multiple Queries**: Complex research automatically uses multiple search strategies

## Error Handling

The plugin gracefully handles:
- Missing or inaccessible company information
- API rate limits and timeouts
- Invalid URLs or company names
- Missing directories (creates them automatically)
- Failed research queries (continues with other prompts)

## Notes

- Research quality depends on publicly available information
- Some companies may have limited online presence
- Reports may take 1-3 minutes to generate depending on prompt complexity
- All research is read-only and uses public data sources

## Future Enhancements

Potential additions:
- Competitor analysis mode
- Financial data integration
- Social media sentiment analysis
- Export to PDF/JSON formats
- Batch processing for multiple companies
- Integration with other CRM systems

## License

MIT License - See LICENSE file for details

## Support

For issues, feature requests, or contributions:
- GitHub: https://github.com/imnotcarlosboozer/airflow-research-skill/issues
- Documentation: See EXAMPLES.md for detailed use cases

---

**Built for Claude Code** | Powered by Exa MCP Tools
