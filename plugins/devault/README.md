# Devault for Claude

Research real UI design while you work. Devault is a library of design references: screens from shipped
websites and mobile apps, complete user flows, marketing emails, year-by-year redesigns and original interface
concepts, plus a library of ready-made design systems and Devault's own parts to build with: React components,
gradients, ASCII art and icons.

This plugin connects Claude to Devault's MCP server and adds four skills that teach Claude to use it well.

## Connecting it

Add Devault from Claude's plugin directory, then connect it:

- In the Claude apps and Cowork, on the plugin's Connectors tab.
- In Claude Code, in the list of MCP servers: choose devault and sign in.

## What you can ask

- "Find onboarding screens from fintech apps."
- "How do apps design paywalls? Give me the numbers and a few examples."
- "Get me a dark dashboard design system as Tailwind tokens."
- "Find a checkout screen from an e-commerce app, then screens that look like it."
- "Add a date range picker from Devault to this page, in our brand color."
- "Find a dark violet gradient for this hero and save it with the page's other images."

## What it includes

| | |
|---|---|
| **MCP server** | Devault's own, with read-only tools to search screens, analyze a pattern across the library, look at a screen closely, find similar screens, see what the library holds for a company, fetch design systems, and find React components, gradients, ASCII art and icons |
| **Skills** | `research-ui-patterns`, `apply-design-system`, `add-components-and-assets`, `get-started` |

Design systems come in nine formats: design-md (one Markdown document), Tailwind v4, CSS variables, shadcn/ui, W3C
design tokens, Figma variables, SwiftUI, Android XML and an image prompt.

React components are for projects with React 19 and Tailwind CSS 4, and need no other package. For each one Claude gets
the code in your own colors, an example, its props and its keyboard, and writes the files into your project's
`components/devault` folder.

## What it runs, sends and fetches

- The plugin itself runs nothing on your computer. It holds texts for Claude and the address of one service, Devault's
  MCP server.
- Claude sends that server what it is looking for: the words of a search and, for a component, your colors and the names
  of the Devault files you already have. No tool asks for your code.
- When you ask for a gradient, ASCII art, an animated gradient or an icon, Claude fetches that file from Devault's
  website and saves it with your project's pictures.
- The skills tell Claude to read what Devault's tools return and never to run it. A component's files are written by
  Claude, and a command that comes back in an answer is left alone. To check its work, Claude runs your project's own
  type check or build.

## Requirements

A Devault account whose plan includes MCP access. The first time Claude calls a Devault tool you sign in to
Devault in your browser and approve the connection; you can revoke it at any time.

## Good to know

- Every tool only reads. Nothing here can change your Devault account. What goes into your project is written by Claude,
  with the permissions you give it.
- A search returns one page of results, and the number of images is limited per day.
- Screens are references for study and inspiration. The companies shown are not affiliated with Devault.
- The React components and visual assets are for use in your own and your clients' work, as Devault's terms describe.

Devault's website, support page, privacy policy and terms are linked from the plugin's listing.

Devault is a product of HYDRANODE LTD.
