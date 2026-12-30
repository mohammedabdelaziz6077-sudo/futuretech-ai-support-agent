# FutureTech Academy - AI Customer Support Agent
Telegram bot that answers customers in Arabic using n8n, Supabase Vector Store,
Ollama embeddings and gpt-oss-120b (Groq).

## Workflows
1. Load Data: OneDrive Excel -> embeddings -> Supabase
2. Telegram Bot: Telegram -> AI Agent (memory + search tool) -> reply

## Setup
Run setup.sql in Supabase, import the two JSON files into n8n,
then add your own credentials.
