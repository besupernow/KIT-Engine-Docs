> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Terminology

- Write "KIT Engine" in titles and the first time you mention it on a page. Write "KIT" after that. It's always in capitals.
- The name stands for "Kittens Improved This Engine". The old name was FUR. Only use it in the changelog.
- Call it "an independently maintained modified fork of Unreal Engine". Keep that notice in the banner, on the home page and on the license page.
- Use "style sheet" for UMG styling and "shading style" for rendering. They're different systems.
- Use "Luau" for the mod language, not "Lua".

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Write for someone who knows Unreal but is new to KIT
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Say whether each feature is working, being tested, in progress or planned. Never describe a plan as finished.
- Label design mockups as mockups. Replace them with real screenshots when there's a build to capture.
- Don't use AI-made pictures as finished art.
- Don't name bugs, numbers or benchmarks that haven't been confirmed.
- Don't publish private details about people who work on KIT.
