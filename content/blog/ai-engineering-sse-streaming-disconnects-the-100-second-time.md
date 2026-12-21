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
date: "2026-12-21"
coverImage: "/blog/ai-engineering-sse-streaming-disconnects-the-100-s.png"
---

🚨 Production Alert: Our LLM streaming app was randomly dropping connections. Users reported "AI failed" errors, but logs showed nothing. Chaos.

💥 We built a slick SSE streaming experience, just like the tutorials. It worked perfectly in dev. Then, under load, it started failing silently. The problem? The "standard" SSE setup is naive.

🔬 The trap: Cloud proxies (ALB, Cloudflare, Nginx) have default idle timeouts, often around 60-100 seconds. If your LLM takes a bit longer to generate the next token, the proxy thinks the connection is dead and cuts it. Your client sees a broken stream, not a proxy timeout.

🛠️ The fix: We implemented a simple SSE heartbeat. The backend periodically sends a special `event: heartbeat\ndata: {}\n\n` comment. This keeps the proxy's idle timer reset. The client just ignores these heartbeats. Crucial: ensure your client-side SSE handler can gracefully ignore these.

💡 Engineer Takeaway: Never assume your LLM stream is a direct client-to-server connection. Always account for intermediary network infrastructure and its timeouts.

💬 How are you keeping your LLM SSE streams alive in production? What other proxy gotchas have you hit?

#AIEngineering #LLMOps #ProductionAI #SystemDesign #SoftwareEngineering #MachineLearning