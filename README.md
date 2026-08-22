# AI Assistant Chatbot

## Overview
A real-time AI assistant built using Python, FastAPI,
WebSockets and OpenAI API.

## Features
- Real-time conversational interaction
- WebSocket-based communication
- OpenAI API integration
- Asynchronous request handling

## Tech Stack
Python
FastAPI
WebSockets
OpenAI API
HTML/CSS/JavaScript

## Architecture
User → Frontend → WebSocket → FastAPI → OpenAI API → Response

1. Prerequisites
   - Python version
   - OpenAI API key

2. Installation
   git clone ...
   cd real-time-ai-assistant
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt

3. Environment Setup
   Create .env
   OPENAI_API_KEY=your_key_here

4. Run
   uvicorn main:app --reload

5. Open
   http://127.0.0.1:8000

## Project Challenges
- Real-time bidirectional communication
- API integration
- Async request handling
- Environment variable management

## Future Improvements
- Conversation persistence
- Authentication
- Streaming responses
- Better error handling
