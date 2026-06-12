# note

The short answer is: **The agent doesn't automatically know they are linked just by looking at them—you have to tell it, or Code Connect has to explicitly bridge the gap.**
When you run both servers, the AI agent sees them as two distinct toolkits:
 * **Figma MCP Server:** "I can fetch layers, styles, layout constraints, and Code Connect mappings from Figma."
 * **Your UI MCP Server:** "I can read your local codebase, pull component definitions, and inspect props."
The magic happens because **Figma Code Connect** acts as the explicit metadata link *inside* Figma, which the Figma MCP server then exposes to the agent.
Here is exactly how that connection breaks down and how the agent puts the pieces together.
## 1. The Source of Truth: Figma Code Connect
Figma Code Connect is a tool you run locally in your codebase that uploads lightweight mapping files to Figma.
You write a tiny configuration file in your codebase (in React, Swift, or Jetpack Compose) that connects a specific Figma component ID to your actual local code.
```typescript
// A local Code Connect file in your repo
import { figmadom } from "@figma/code-connect";
import { PrimaryButton } from "./components/Button";

figmadom.connect(
  "https://www.figma.com/design/...#Button-Component-ID", // Figma ID
  {
    props: { variant: figmadom.string("Type") },
    example: ({ variant }) => <PrimaryButton intent={variant} /> // Local Code
  }
);

```
When you run figma-agent publish, this mapping is uploaded to Figma's servers and attached to that component's **Dev Mode** data.
## 2. How the Agent Discovers the Link
Because Code Connect has pushed that metadata up to Figma, the **Figma MCP Server** can now read it. The connection flow works step-by-step like this:
### Step A: The Agent Inspects the Design
You point the agent to a Figma frame. The agent uses the Figma MCP server to inspect the layer node.
### Step B: The Agent Finds the Code Connect Payload
When the agent requests the details of that component via the Figma MCP server, the server doesn't just return raw vectors or colors. It returns the **Dev Mode properties**, which now include the Code Connect snippet you uploaded.
The agent reads a payload that looks fundamentally like this:
```json
{
  "nodeId": "123:456",
  "name": "Button",
  "codeConnect": {
    "linkedComponent": "PrimaryButton",
    "importPath": "./components/Button",
    "template": "<PrimaryButton intent=\"{{Type}}\" />"
  }
}

```
### Step C: The Agent Uses Your UI MCP Server to Verify
Now the agent has a clue: *"Figma says this layer maps to PrimaryButton from ./components/Button."* This is where your **UI MCP Server** comes into play. The agent switches toolsets and calls your local server:
 1. *"Hey UI Server, open ./components/Button and show me the implementation of PrimaryButton."*
 2. Your UI server returns the actual TypeScript/React file, exposing all the available props, types, and internal logic.
 3. The agent cross-references the two: it takes the design token values from Figma and correctly maps them to the real, strict TypeScript props it just read from your local file.
## Summary of Roles
Think of it as a three-part puzzle:
| Component | What it does |
|---|---|
| **Figma Code Connect** | **The Bridge:** Uploads a map saying *"Figma Component X = Code Component Y"*. |
| **Figma MCP Server** | **The Reader:** Hands that map (and the visual design data) over to the AI Agent. |
| **Your UI MCP Server** | **The Executor:** Allows the Agent to inspect, read, and write the actual local files matching that map. |
By using both, the agent doesn't have to guess or hallucinate how to translate a design into code. It reads the explicit link created by Code Connect, verifies the exact technical specifications via your local MCP server, and generates perfect, integrated code.
