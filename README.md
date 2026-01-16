# 📄 Smart Document Q&A Assistant

An AI-powered document question-answering system using Claude AI and RAG (Retrieval-Augmented Generation) technology. Built specifically for querying equipment manuals, technical specifications, and maintenance documentation.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.31-red.svg)
![Claude](https://img.shields.io/badge/Claude-Sonnet%204-purple.svg)

## 🎯 Purpose

This project was developed to streamline access to technical documentation in industrial and service environments. It demonstrates practical applications of:

- **Generative AI**: Using Claude for natural language understanding and response generation
- **RAG Technology**: Retrieval-Augmented Generation for accurate, context-based answers
- **Document Processing**: Automated extraction and chunking of technical manuals
- **Conversational AI**: Multi-turn conversations with context retention

## ✨ Features

- 📤 **PDF Upload**: Support for equipment manuals and technical documentation
- 🤖 **AI-Powered Q&A**: Natural language queries with intelligent responses
- 🧠 **Context Retention**: Maintains conversation history for follow-up questions
- 📊 **Document Chunking**: Efficient processing of large technical documents
- 🎯 **Relevant Retrieval**: Finds and references specific document sections
- 💬 **Chat Interface**: Intuitive conversation-based interaction

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- Anthropic API key ([Get one here](https://console.anthropic.com/))

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/smart-document-qa.git
cd smart-document-qa
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

4. **Run the application**
```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

## 💡 Usage

1. **Upload a PDF**: Click "Upload equipment manual" in the sidebar
2. **Wait for Processing**: The app will extract and chunk the document
3. **Ask Questions**: Type your questions in the chat interface
4. **Get Answers**: Receive AI-powered responses with relevant context

### Example Questions

- "What are the safety procedures for maintenance?"
- "How often should inspections be performed?"
- "Explain the troubleshooting steps for motor issues"
- "What tools are required for installation?"
- "What are the technical specifications?"

## 🏗️ Architecture
┌─────────────┐
│  PDF Upload │
└──────┬──────┘
│
▼
┌─────────────────┐
│ Text Extraction │
│   (PyPDF2)      │
└──────┬──────────┘
│
▼
┌─────────────────┐
│ Text Chunking   │
│  (~2000 chars)  │
└──────┬──────────┘
│
▼
┌─────────────────┐     ┌──────────────┐
│ User Question   │────▶│  Relevance   │
└─────────────────┘     │   Scoring    │
└──────┬───────┘
│
▼
┌──────────────┐
│ Top Relevant │
│   Chunks     │
└──────┬───────┘
│
▼
┌──────────────┐
│  Claude API  │
│  (RAG Mode)  │
└──────┬───────┘
│
▼
┌──────────────┐
│   Response   │
└──────────────┘

## 🔧 Technical Details

### RAG Implementation

The application uses a simple but effective RAG approach:

1. **Document Chunking**: Splits documents into ~2000 character chunks with overlap
2. **Relevance Scoring**: Uses keyword matching to find relevant sections (can be upgraded to embeddings)
3. **Context Assembly**: Combines top-k relevant chunks as context for Claude
4. **Response Generation**: Claude generates answers based on provided context

### AI Configuration

- **Model**: Claude Sonnet 4 (`claude-sonnet-4-20250514`)
- **Max Tokens**: 1500 per response
- **System Prompt**: Optimized for technical documentation and safety-critical information
- **Context Window**: Efficiently manages conversation history

## 🎓 Skills Demonstrated

This project showcases:

- ✅ **Generative AI Integration**: Claude API implementation
- ✅ **RAG Architecture**: Document retrieval and context injection
- ✅ **Natural Language Processing**: Question understanding and response generation
- ✅ **Python Development**: Clean, modular code structure
- ✅ **UI/UX Design**: Intuitive Streamlit interface
- ✅ **Document Processing**: PDF parsing and text extraction
- ✅ **Conversation Management**: Multi-turn dialogue handling

## 🔮 Future Enhancements

- [ ] Vector embeddings for better retrieval (Chroma/FAISS)
- [ ] MCP server integration for external data sources
- [ ] Multi-document support and comparison
- [ ] Export conversation history
- [ ] Image and diagram extraction from PDFs
- [ ] Multi-language support
- [ ] Advanced analytics on query patterns

## 🤝 Use Cases

Perfect for:

- **Equipment Maintenance**: Quick access to maintenance procedures
- **Technical Support**: Instant answers from product documentation
- **Training**: Help new technicians learn from manuals
- **Compliance**: Easy reference to safety protocols
- **Troubleshooting**: Fast diagnosis using technical guides

## 📝 License

MIT License - feel free to use for learning and development

## 👤 Author

Built by Sonal Yadav as a demonstration of Generative AI and RAG technology applications in industrial IoT and service environments.

Inspired by real-world challenges in equipment maintenance and technical documentation access, particularly in building technology sectors (elevators, escalators, HVAC).

---

**Note**: This is a demonstration project. For production use, consider adding:
- User authentication
- Rate limiting
- Enhanced security measures
- Production-grade vector database
- Comprehensive error handling
- Logging and monitoring