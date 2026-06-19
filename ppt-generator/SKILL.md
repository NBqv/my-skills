---
name: ppt-generator
description: Generate professional PowerPoint presentations from markdown content using templates and MCP tools.
argument-hint: [presentation topic or markdown content]
allowed-tools: Bash, Read, Glob, Grep, Write
---

Generate a PowerPoint presentation for "$ARGUMENTS" using the `mcp__ppt-generator__*` MCP tools.

## Workflow

### 1. Plan the Presentation

First, understand the topic and plan the slide structure:
- Identify the audience and purpose
- Outline key sections and flow
- Determine slide count (typically 8-15 slides for a standard presentation)

### 2. Write the Markdown

Create a markdown file with the presentation content following this format:

```markdown
# Main Title
Subtitle or tagline

---

## Slide Title
- Bullet point 1
- Bullet point 2
- Bullet point 3

---

## Two Column Slide
:::left
Left column content
- Item A
- Item B
:::
:::right
Right column content
- Item C
- Item D
:::
```

- Use `---` to separate slides
- `# Title` → title slide
- `## Title` → content slide title
- `-` items → bullet points
- `<!-- layout: xxx -->` → specify layout (title/section/content/two_column)
- `:::left` / `:::right` → two-column layout

### 3. Generate the PPT

Use the MCP tool to convert markdown to PPTX:

```
Use `mcp__ppt-generator__markdown_to_pptx` with:
- markdown_file: path to your .md file
- template: "professional" or "clean" (or external template name)
- filename: output file name
```

### 4. Review and Iterate

- Check the generated output in the output directory
- Refine the markdown and regenerate as needed

## Tips

- Start with an outline before writing full slide content
- Keep slides focused: one main idea per slide
- Use bullet points, not paragraphs
- For external templates, first use `mcp__ppt-generator__analyze_template` to understand the template structure
- Use `mcp__ppt-generator__slides_to_pptx` for advanced replacement with custom templates

## MCP Server Setup

This skill requires the `@botrun/mcp-ppt-generator` MCP server to be configured in your project:

```json
{
  "mcpServers": {
    "ppt-generator": {
      "type": "stdio",
      "command": "node",
      "args": ["C:/Users/asus/AppData/Roaming/npm/node_modules/@botrun/mcp-ppt-generator/dist/index.js"],
      "env": {
        "PPT_TEMPLATE_DIR": "./ppt_templates",
        "PPT_OUTPUT_DIR": "./ppt_output"
      }
    }
  }
}
```
