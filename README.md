
# my-agent: Code Review Agent

## Overview

`my-agent` is an AI-powered code review agent that analyzes code changes in a git-tracked directory and provides actionable, high-quality feedback. It leverages Google Gemini models and custom tools for reviewing code, generating commit messages, and producing markdown documentation.

## Features
- Automated code review using advanced AI models
- Customizable review prompts and focus areas
- Git integration for detecting file changes
- Tools for commit message and markdown file generation

## Project Structure

- `index.ts`: Main entry point. Orchestrates the code review process by invoking the AI model with the system prompt and tools.
- `tools.ts`: Defines tools for interacting with the git repository, such as detecting file changes. Tools are exposed to the AI agent for use during review.
- `prompts.ts`: Contains the `SYSTEM_PROMPT` that guides the AI's review style, focus, and available tools.
- `package.json`: Project dependencies and scripts.
- `bun.lock`, `tsconfig.json`: Dependency and TypeScript configuration.

## How Components Connect

1. **index.ts** imports the system prompt from `prompts.ts` and the git tools from `tools.ts`.
2. The `codeReviewAgent` function streams review output from the AI model, using the prompt and tools.
3. The agent uses the `getFileChangesInDirectoryTool` to fetch code changes from the specified directory (default: `../my-agent`).
4. The AI model, guided by the system prompt, reviews each file and outputs feedback.
5. (If implemented) Tools for commit message and markdown file generation can be invoked by the agent as needed.

## Prerequisites
- [Bun](https://bun.sh/) (v1.2.22 or later)
- [Git](https://git-scm.com/) (for code change detection)
- Node.js (if required by dependencies)

## Installation

Clone the repository and install dependencies:

```bash
git clone <your-repo-url>
cd my-agent
bun install
```

## Running the Code Review Agent Locally

1. Make sure your code changes are present and tracked by git in the target directory (default: `../my-agent`).
2. Run the agent:

```bash
bun run index.ts
```

3. The agent will analyze code changes and stream review feedback to your terminal.

## Customization

- **Change Review Directory:** Edit the directory path in `index.ts` to target a different folder for review.
- **Modify Prompts:** Update `prompts.ts` to adjust the review style, focus areas, or available tools.
- **Add Tools:** Extend `tools.ts` to add new capabilities (e.g., commit message or markdown generation).

## Example Workflow

1. Make code changes in your project and stage them with git.
2. Run the agent as described above.
3. Review the feedback and apply suggested improvements.
4. (Optional) Use the commit message and markdown generation tools for documentation and version control.

## Troubleshooting

- Ensure you are in the correct directory and the target review directory exists.
- If you see errors about missing changes, make sure you have staged or committed code changes in git.
- For Bun or dependency issues, run `bun install` again.

## License

MIT
