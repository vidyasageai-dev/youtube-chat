## 📽️ Chat with YouTube Videos 

### 🎓 FREE Step-by-Step Tutorial 

### Features

- Input a YouTube video URL
- Ask questions about the content of the video
- Get accurate answers using RAG and the selected LLM

## Limitations

- YouTube Shorts are not supported (API limitation)
- Only works with videos that have subtitles/captions
- Private or restricted videos won't work

### How to get Started?


2. Install the required dependencies:

```bash
pip install -r requirements.txt
```
3. Get your DeepSeek API Key

- Sign up for a [DeepSeek account](https://platform.deepseek.com/) and obtain your API key.

4. Install Ollama for local embeddings

- Download and install Ollama from [ollama.ai](https://ollama.ai/)
- Run `ollama pull nomic-embed-text` to download the embedding model

4. Run the Streamlit App
```bash
streamlit run chat_youtube.py
```

## Prerequisites

- **DeepSeek API Key**: For AI chat responses
- **Ollama**: For local text embeddings (free, no API key needed)

### Installing Ollama (Windows)

1. Download Ollama from [ollama.ai](https://ollama.ai/download/windows)
2. Install and run Ollama
3. Open command prompt and run:
   ```bash
   ollama pull nomic-embed-text
   ```
4. The embedding model will be downloaded locally

### Getting DeepSeek API Key

1. Visit [DeepSeek Platform](https://platform.deepseek.com/)
2. Sign up for an account
3. Generate an API key
4. Copy the key for use in the app
