# DarGlobal & Wasalt AI Real Estate Chatbot

An AI-powered real estate chatbot that combines publicly available information from **DarGlobal** and **Wasalt** to answer questions about real estate developments, property listings, locations, prices, and property features.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from a prepared knowledge base and generate context-aware responses using a Large Language Model (LLM).

## Live Application

**Try the chatbot here:**

[https://darglobal-wasalt-ai-chatbot-hwta.onrender.com](https://darglobal-wasalt-ai-chatbot-hwta.onrender.com)

**GitHub Repository:**

[https://github.com/nikhilramini/darglobal-wasalt-ai-chatbot](https://github.com/nikhilramini/darglobal-wasalt-ai-chatbot)

> Note: The application is hosted on Render's free tier. The service may become inactive after periods of inactivity, so the first request can take some time to load. Resource limitations may also occasionally affect availability.

---

## Project Overview

The goal of this project is to build an intelligent real estate assistant capable of understanding natural-language questions and retrieving relevant information from two real estate platforms:

- **DarGlobal:** Real estate developments, luxury residential projects, company information, and brand partnerships.
- **Wasalt:** Property listings, including villas, locations, prices, bedroom counts, and other available property details.

Instead of manually browsing multiple pages, users can ask questions in conversational language and receive answers based on the information available in the chatbot's knowledge base.

## Key Features

### 1. Real Estate Knowledge Retrieval
- Retrieves information about DarGlobal projects and company details.
- Answers questions about brand partnerships and real estate developments.
- Uses stored source information to provide relevant context.

### 2. Intelligent Property Search
- Search for properties by location.
- Filter properties by minimum or maximum price.
- Search by exact or minimum bedroom count.
- Combine multiple filters in a single query.
- Handle searches with no matching properties.

### 3. Natural Language Conversations
Users can ask questions naturally without needing to know database query syntax or predefined commands.

### 4. Retrieval-Augmented Generation (RAG)
- Retrieves relevant information from the local knowledge base.
- Passes retrieved context to the language model.
- Generates responses grounded in the available information.

### 5. AI Model Integration
Uses the OpenRouter API to access a free LLM model:

`baidu/ernie-5.5-flash-preview:free`

### 6. Containerization and Deployment
- Docker-based application packaging.
- Cloud deployment using Render.
- Environment-based configuration for API credentials.

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| LLM Integration | OpenRouter API |
| Language Model | ERNIE 5.5 Flash Preview (Free) |
| RAG Framework | Custom Python RAG pipeline |
| Vector Database | ChromaDB |
| Embeddings | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Data Collection | Requests, BeautifulSoup, Selenium, Trafilatura |
| Containerization | Docker |
| Deployment | Render |
| Version Control | Git and GitHub |

---

## System Architecture

The chatbot follows a Retrieval-Augmented Generation workflow.

```text
       Public Real Estate Websites
          /                 \
     DarGlobal             Wasalt
          \                 /
           \               /
          Data Collection
                 |
          Data Processing
                 |
          Knowledge Base
                 |
             ChromaDB
                 |
        User's Natural-Language
              Question
                 |
        Information Retrieval
                 |
        Relevant Context
                 |
          OpenRouter API
                 |
          ERNIE LLM Model
                 |
        Generated Response
                 |
          Streamlit Chat UI
```

### How It Works

1. **Data Collection:** Publicly available information is collected from DarGlobal and Wasalt.
2. **Data Processing:** The collected information is cleaned, structured, and prepared for retrieval.
3. **Knowledge Base:** Processed information is stored in the project's local data and ChromaDB knowledge base.
4. **User Query:** A user submits a natural-language question through the Streamlit interface.
5. **Information Retrieval:** The application retrieves relevant information from the knowledge base and applies property filters where appropriate.
6. **LLM Processing:** Relevant context is passed to the OpenRouter-hosted language model.
7. **Response Generation:** The chatbot generates a response and displays it to the user.

---

## Example Queries

Try asking the chatbot:

**Property Search**
- Show me villas for sale in Riyadh under SAR 2 million.
- Find properties in Al-Rimal with exactly four bedrooms.
- Show me villas in Riyadh with at least five bedrooms.
- Show me villas under SAR 3 million with at least five bedrooms.
- Find properties in Al-Rimal, Riyadh.

**DarGlobal Information**
- Tell me about DarGlobal.
- What are DarGlobal's brand partnerships?
- Tell me about DarGlobal's luxury real estate developments.

**Combined Search**
- Find villas in Riyadh under SAR 2 million with at least five bedrooms.

---

## Project Structure

```text
DARGLOBAL-Chatbot/
│
├── app.py                  # Streamlit application and chat interface
├── rag_chatbot.py          # RAG pipeline and chatbot functionality
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker configuration
├── .dockerignore           # Files excluded from Docker build
├── .gitignore              # Files excluded from Git
│
├── data/                   # Collected and processed data
│
├── chroma_db/              # ChromaDB persistent vector storage
│
└── README.md               # Project documentation
```

---

## Run the Project Locally

### Prerequisites

Make sure you have the following installed:

- Python 3.10 or later
- Git
- Docker (optional, for containerized execution)
- OpenRouter API key

### 1. Clone the Repository

```bash
git clone https://github.com/nikhilramini/darglobal-wasalt-ai-chatbot.git

cd darglobal-wasalt-ai-chatbot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=baidu/ernie-5.5-flash-preview:free
```

Replace the placeholder with your own OpenRouter API key.

Never commit your `.env` file or expose your API key publicly.

### 5. Run the Application

```bash
streamlit run app.py
```

Open the local application at:

`http://localhost:8501`

---

## Run with Docker

### Build the Docker Image

```bash
docker build -t darglobal-chatbot .
```

### Start the Container

```bash
docker run -p 8501:8501 --env-file .env darglobal-chatbot
```

Open:

`http://localhost:8501`

---

## Deployment

The application is deployed using **Render** with Docker.

Deployment configuration includes:

- GitHub repository integration.
- Docker-based build and deployment.
- OpenRouter API credentials configured as environment variables.
- Streamlit server configured to listen on Render's assigned port.

Live application:

https://darglobal-wasalt-ai-chatbot-hwta.onrender.com

---

## Data and Project Limitations

- The chatbot uses a collected dataset rather than a continuously synchronized real estate database.
- Property prices and availability may change after data collection.
- Responses depend on the information available in the knowledge base.
- Missing property details are not guaranteed to be available.
- The free OpenRouter model may have usage limits or temporary availability issues.
- Render's free hosting resources are limited, and memory constraints can affect application availability and response times.
- The application is a demonstration project and should not be treated as a live property transaction or booking platform.

---

## Future Improvements

- Expand the property dataset and automate periodic data updates.
- Improve retrieval accuracy and response grounding.
- Add more advanced property comparison capabilities.
- Introduce additional real estate filters and search options.
- Optimize application memory consumption for low-resource hosting.
- Add source references and direct property links to responses.
- Explore multilingual support.

---

## Author

**Nikhil Sai Ramini**

GitHub: [nikhilramini](https://github.com/nikhilramini)

---

*Built as an applied AI project demonstrating web data collection, Retrieval-Augmented Generation, LLM integration, natural-language property search, Docker containerization, and cloud deployment.*
