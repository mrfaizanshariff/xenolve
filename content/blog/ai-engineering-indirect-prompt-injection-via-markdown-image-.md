---
title: "Indirect Prompt Injection via Markdown Image Tags: The Agent's Blind Spot"
description: "A production-grade AI Engineering deep-dive exploring: Indirect Prompt Injection via Markdown Image Tags: The Agent's Blind Spot"
author:
  name: "Mohammed Maaz"
  picture: "/maazDp.png"
tags:
  - "AI Engineering"
  - "LLMOps"
  - "System Design"
  - "Production AI"
date: "2026-12-28"
coverImage: "/blog/ai-engineering-indirect-prompt-injection-via-markd.png"
---

🚨 Production alert: We had a silent data leak and command execution vulnerability that slipped past our text-based prompt injection defenses. It wasn't a direct prompt injection; it was far more insidious.

💥 Our agent was designed to process user-submitted markdown, a common pattern. We thought we were safe with standard text sanitization. The trap? Markdown image tags [alt](url). In a notebook, this is fine. In production, when an agent's tool execution logic is triggered by parsing this markdown, it can be tricked.

🔬 The root cause: Markdown parsers can interpret javascript: URIs or even local file paths within image tags. If our agent's URL-handling logic was even slightly too eager to "help" by fetching or interpreting these URLs, it opened the door. A crafted markdown string could lead to arbitrary code execution or sensitive data exfiltration. Our agent wasn't seeing a "prompt" to inject into, but a "resource" to fetch.

🛠️ The battle-tested fix: We implemented a strict markdown sanitization pipeline. Crucially, this pipeline specifically disallows javascript: URIs and any other potentially executable URL schemes within image tags. For any URL processing triggered by markdown, we now use a sandboxed environment and maintain a strict allowlist of trusted domains.

💡 Engineer Takeaway: Never trust user-provided markdown to be just text. Treat any embedded URLs as potential attack vectors, especially when they can trigger tool execution.

💬 How are you securing your LLM agents against indirect prompt injection vectors like this?

#AIEngineering #LLMOps #ProductionAI #SystemDesign #SoftwareEngineering #MachineLearning