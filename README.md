# My Skills

Personal Claude Code skills collection.

## Skills

| Skill | Description | Command |
|-------|-------------|---------|
| Literature Review | Conduct a systematic literature review on academic topics | `/literature-review [topic]` |
| Deep Research | Research a topic in depth using web and academic sources | `/deep-research [topic]` |
| Fact Check | Verify a specific claim with evidence from web and papers | `/fact-check [claim]` |
| Research Coordinator | Coordinate complex research tasks with multiple workflows | `/research-coordinator [request]` |
| PPT Generator | Generate professional PowerPoint presentations from markdown | `/ppt-generator [topic]` |

## Usage

Add this repo to CC Switch to install these skills across all your projects.

## MCP Server Setup

The **PPT Generator** skill requires the `@botrun/mcp-ppt-generator` MCP server.

### Install

```bash
npm install -g @botrun/mcp-ppt-generator
```

### Configure for a new project

Since Claude Code configures MCP servers per-project, run this in each project where you want to use it:

```bash
claude mcp add ppt-generator \
  -e "PPT_TEMPLATE_DIR=./ppt_templates" \
  -e "PPT_OUTPUT_DIR=./ppt_output" \
  -- node "C:/Users/asus/AppData/Roaming/npm/node_modules/@botrun/mcp-ppt-generator/dist/index.js"
```

Or copy `.mcp.json.example` from this repo to your project root as `.mcp.json`.
