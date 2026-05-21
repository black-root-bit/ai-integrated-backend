# ai-integrated-backend
Spring Boot backend with OpenAI GPT integration — chatbot, summarization, sentiment analysis
# 🤖 ai-integrated-backend

> Spring Boot backend with OpenAI GPT integration — AI-powered features: content generation, sentiment analysis, chatbot API, text summarization.

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-6DB33F?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-412991?style=flat-square&logo=openai)](https://openai.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql)](https://postgresql.org)

**Features:** OpenAI GPT-4 integration via Spring AI · Streaming chat completions · Conversation history with context window · Content generation API · Sentiment analysis endpoint · Text summarization · Prompt template management · Token usage tracking & cost monitoring · Rate limiting per user

**Key Endpoints:**
```
POST  /api/v1/ai/chat                  # Chat completion
POST  /api/v1/ai/chat/stream           # Streaming response (SSE)
POST  /api/v1/ai/summarize             # Summarize text
POST  /api/v1/ai/sentiment             # Analyze sentiment
POST  /api/v1/ai/generate-content      # Content generation
GET   /api/v1/ai/conversations/{id}    # Conversation history
GET   /api/v1/ai/usage                 # Token usage stats [ADMIN]
```

**GitHub Topics:** `java` `spring-boot` `openai` `gpt` `artificial-intelligence` `spring-ai` `rest-api` `postgresql` `docker`
