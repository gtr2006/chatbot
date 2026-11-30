# AI Chat Assistant (Next.js + Groq)

A simple chatbot built with Next.js, LangChain and the Groq API.

## Setup (VS Code)

1. Install Node.js 18+ from https://nodejs.org
2. Unzip this folder and open it in VS Code (File > Open Folder).
3. Get a free API key at https://console.groq.com/keys
4. Open `.env.local` and replace the placeholder:

       GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxx

5. In the VS Code terminal (Ctrl + `):

       npm install
       npm run dev

6. Open http://localhost:3000

## Customize
- Model / personality: `src/app/api/chat/route.js`
- UI: `src/app/page.js`

Never share or commit `.env.local` (it is git-ignored).
