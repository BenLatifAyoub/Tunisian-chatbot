# 🇹🇳 Tounsi Chat — Tunisian Dialect Chatbot (Azure)

> A ChatGPT-like web app that speaks **Tunisian dialect**, can **call tools** (weather, Google search/web scraping), and **self-improves** via an Azure MLOps pipeline.

---

## ✨ Features

- 🗣️ **Tunisian dialect** replies (Darija) — “ahla, labes 3lik?”
- 🧰 **Function calling** (tools):
  - Weather (Open-Meteo or OpenWeather)
  - Google Search (SerpAPI/Bing) + simple web scraping
- 🖥️ **ChatGPT-style UI**:
  - Prompt input
  - New chat button
  - Chat history sidebar (no auth for now)
- 🧪 **MLOps loop** (later): collect chats → curate → LoRA/QLoRA fine-tune → deploy
