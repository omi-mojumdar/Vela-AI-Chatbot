# Vela - AI Knowledge Base Chatbot 🤖

An intelligent AI-powered chatbot built with n8n, Google Gemini, Pinecone, and Telegram that answers questions from a knowledge base using RAG (Retrieval Augmented Generation) architecture.

## 🚀 Demo
> Check the demo video in the `/Video` folder

## 🛠️ Tech Stack
- **n8n** - Workflow automation platform
- **Google Gemini** - AI language model for responses
- **Pinecone** - Vector database for knowledge storage
- **Telegram** - Chat interface for users
- **RAG Architecture** - For accurate knowledge retrieval

## ⚙️ How It Works
1. User sends a question via Telegram
2. Question is converted to vector embeddings
3. Pinecone searches the knowledge base for relevant information
4. Google Gemini generates an accurate response
5. Answer is sent back to user via Telegram

## 📸 Screenshots
> Check the `/Screenshot-Image` folder for workflow and bot screenshots

## 🔧 Workflow
The complete n8n workflow is available in `Workflow.json`

## 👨‍💻 Author
**Omi Mojumdar** - AI Automation Developer
- GitHub: [@omi-mojumdar](https://github.com/omi-mojumdar)