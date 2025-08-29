# 📚 Study Helper Chatbot

A simple, interactive chatbot web app built with Streamlit and Groq LLM, designed to help students understand study concepts in easy-to-understand language.

## Features
- Chat interface for asking study questions
- Uses Groq LLM (openai/gpt-oss-120b) for generating responses
- Remembers chat history during the session
- Explains concepts in concise, student-friendly language

## Getting Started

### Prerequisites
- Python 3.8+
- [Streamlit](https://streamlit.io/)
- [groq](https://pypi.org/project/groq/)
- [python-dotenv](https://pypi.org/project/python-dotenv/)

### Installation
1. **Clone the repository**
   ```powershell
   git clone <your-repo-url>
   cd "Project for internship"
   ```
2. **Install dependencies**
   ```powershell
   pip install -r requirements.txt
   ```
   Or, manually install:
   ```powershell
   pip install streamlit groq python-dotenv
   ```
3. **Set up environment variables**
   - Create a `.env` file in the project root:
     ```env
     GROQ_API_KEY=your_groq_api_key_here
     ```

### Running the App
```powershell
streamlit run app.py
```

The app will open in your browser. Ask any study question and get a simple explanation!

## Project Structure
```
app.py              # Main Streamlit app
main.py             # (Optional/unused)
pyproject.toml      # Project metadata
uv.lock             # Dependency lock file
README.md           # Project documentation
```

## Environment Variables
- `GROQ_API_KEY`: Your API key for Groq LLM. Required for the chatbot to function.

## License
MIT License

---
*Made with ❤️ using Streamlit and Groq LLM*
