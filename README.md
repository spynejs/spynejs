# SpyneJS

SpyneJS is a behavior-first frontend framework and structure built around a **View–Behavior–Logic (VBL) architecture**.
VBL mirrors the natural language structure used to describe applications: what exists (View), when things happen (Behavior), and why decisions are made (Logic).

---
## Core
- **[spyne](https://github.com/spynejs/spyne)**  
  The SpyneJS framework runtime
- **[spyne-cli](https://github.com/spynejs/spyne-cli)**  
  Application scaffolding and structured generation of ViewStream, Channel, and SpyneTrait modules
---
## AI & Knowledge Layer
- **[grammar](https://github.com/spynejs/grammar)**  
  The SpyneJS Generative Grammar (`@spynejs/grammar`, formerly `@spynejs/kb`) — the rules an AI
  agent reads to write well-formed SpyneJS code: operation cards, construction records, a mental
  model, and task trees that route an agent to only what the task needs.
  `AGENTS.md` is the entry point and takes precedence over the model's prior knowledge of the framework.
  Ships inside every application template and is read from `node_modules`, so agents work from the
  current release, not stale training data.
  Versioned with framework releases and measured against a public multi-model benchmark:
  [benchmark-protocol](https://github.com/relevantcontext/benchmark-protocol)
---
## CMS & Authoring
- **[@spynejs/cms](https://github.com/spynejs/cms)**  
  CMS runtime plugin for structured JSON authoring inside SpyneJS applications
- **[@spynejs/cms-adapter](https://github.com/spynejs/cms-adapter)**  
  Local development adapter for safe, deterministic JSON persistence
---
## Design Systems & Theming
- **[design.spynejs.com](https://design.spynejs.com)**  
  The SpyneJS design system: token-based primitives for spacing, typography, color, layout, and
  component-level controls, so visual changes stay compatible with AI-assisted generation and
  long-lived applications. Developers can theme and customize applications without breaking their
  structure.<br/>
  Template: [application-shell](https://github.com/spynejs/application-shell)
- **[templates.spynejs.com](https://templates.spynejs.com)**  
  One application shell drawn by interchangeable themes. The pages, navigation and components are
  written once under neutral names and tokens, and a theme supplies the values and styles, so a
  design system can be applied without rewriting the application. The default theme is based on
  Carbon (the open design system from IBM); more themes are being added.<br/>
  Template: [application-shell-templates](https://github.com/spynejs/application-shell-templates)
- **[material.spynejs.com](https://material.spynejs.com)**  
  Material Design 3 (the open design system from Google) rebuilt as SpyneJS components and ported
  to VBL. Developers can build Material Design applications using generated code; many components
  are available now, more are being added.<br/>
  Template: [application-shell-material](https://github.com/spynejs/application-shell-material)
---
## Developer Tools & Plugins
- **[spyne-plugin-console](https://github.com/spynejs/spyne-plugin-console)**  
  Live visualization of channel streams and outputs for inspecting, creating, and capturing application behavior
- **[plugin-starter](https://github.com/spynejs/plugin-starter)**  
  Starter template for building SpyneJS plugins
---
## Documentation & Resources
- **[Documentation](https://spynejs.com)**
- **[Design System](https://design.spynejs.com)**
- **[AI & Architecture Rationale](https://spynejs.ai)**
