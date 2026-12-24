---
title: "SSE Streaming Disconnects: The 100-Second Timeout Trap Behind Cloud Proxies"
description: "A production-grade AI Engineering deep-dive exploring: SSE Streaming Disconnects: The 100-Second Timeout Trap Behind Cloud Proxies"
author:
  name: "Mohammed Maaz"
  picture: "/maazDp.png"
tags:
  - "AI Engineering"
  - "LLMOps"
  - "System Design"
  - "Production AI"
date: "2026-12-24"
coverImage: "/blog/ai-engineering-sse-streaming-disconnects-the-100-s.png"
---

🚨 Production Alert: Users reporting incomplete LLM responses, often around the 100-second mark. Not LLM latency, not network flakiness. Something far more insidious.

💥 We built beautiful streaming LLM apps with Server-Sent Events (SSE). Tutorials work, prototypes sing. Then, production hits. Users get half a story, then silence. The common culprit? Mistaking LLM generation pauses for connection death.

🔬 The trap: Cloud proxies (AWS ALB, Cloudflare, etc.) have default HTTP idle timeouts, often 60-120 seconds. SSE is a persistent stream. If your LLM takes a breath between tokens, or the stream has natural gaps, the proxy thinks the connection is dead and poof – it's gone. Your LLM is still cooking, but the pipe is cut.

🛠️ The fix: Implement a heartbeat. Your LLM backend needs to periodically send a special, non-data SSE event. Think `event: heartbeat\ndata: {}\n\n` every 30-45 seconds. This keeps the proxy happy, the connection alive, and ensures your full streaming response reaches the user.

💡 Rule of thumb: Assume all long-lived connections behind cloud infrastructure have hidden idle timeouts. Proactively manage them.

💬 How are you keeping your SSE streams alive in production? Share your strategies!

#AIEngineering #LLMOps #ProductionAI #SystemDesign #SoftwareEngineering #MachineLearning