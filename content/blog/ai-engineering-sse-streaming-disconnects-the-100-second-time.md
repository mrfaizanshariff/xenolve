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
date: "2026-12-25"
coverImage: "/blog/ai-engineering-sse-streaming-disconnects-the-100-s.png"
---

🚨 Production Alert: Our LLM streaming app went dark. Not a crash, not an error log, just… silence. Users reported abrupt disconnects mid-response. Panic ensued.

💥 We built it like the tutorials: Server-Sent Events (SSE) streaming LLM tokens. Worked perfectly in dev. But in production, behind AWS ALB and Cloudflare? It was a ticking time bomb.

🔬 The culprit: Cloud proxies have idle timeouts (often ~100s). SSE streams can have quiet moments between tokens. The proxy, seeing no activity, silently closes the connection. Our LLM server never knew. The client just got cut off.

🛠️ The fix: A simple SSE heartbeat. Our LLM server now sends a special `event: heartbeat\ndata: {}\n\n` every 30 seconds. This keeps the connection alive, preventing proxy timeouts. The client is trained to ignore these.

💡 Engineer Takeaway: Never assume long-lived connections are truly long-lived in production. Always account for infrastructure timeouts.

💬 How are you keeping your LLM SSE streams alive in production?

#AIEngineering #LLMOps #ProductionAI #SystemDesign #SoftwareEngineering #MachineLearning