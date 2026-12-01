# Nova AI Workspace (Vercel Edition)

A full-stack conversational AI workspace powered by **Groq**, **LangChain**, and **FastAPI**, configured for zero-config deployment on **Vercel**.

## Project Structure
- `api/index.py`: FastAPI serverless endpoint connecting LangChain to Groq (`openai/gpt-oss-120b`).
- `public/index.html`: Custom Nova AI Workspace frontend with dark sidebar, quick prompts, and chat interface.
- `requirements.txt`: Minimal Python dependencies for Vercel serverless limits.
- `vercel.json`: URL routing rules mapping `/api/*` to FastAPI and `/` to the static HTML UI.

## Deployment
1. Push these files to a GitHub repository.
2. Import the repository into Vercel.
3. Add `GROQ_API_KEY` under **Project Settings -> Environment Variables**.
4. Click **Deploy**.
