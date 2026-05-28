# <div align="center">📊 Radiance Sales Analytics</div>
# <div align="center">**Premium AI-Powered Intelligent Data Analytics & Forecasting Platform**</div>

<div align="center">
  <img src="https://img.shields.io/badge/Lead%20Architect-Aswin%20bharath%20S%20V-4B6BFB?style=for-the-badge&logo=github&logoColor=white" alt="Lead Architect - Aswin bharath S V" />
  <br/>
  <img src="https://img.shields.io/badge/Python_3.10+-191919?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-191919?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pandas-191919?style=flat-square&logo=pandas&logoColor=15045C" alt="Pandas" />
  <img src="https://img.shields.io/badge/SQLite-191919?style=flat-square&logo=sqlite&logoColor=003B57" alt="SQLite" />
  <img src="https://img.shields.io/badge/Google_Gemini-191919?style=flat-square&logo=google-gemini&logoColor=8E75C2" alt="Google Gemini AI" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-191919?style=flat-square&logo=tailwindcss&logoColor=38B2AC" alt="Tailwind CSS" />
</div>

---

> [!IMPORTANT]
> **Radiance Sales Analytics Platform**  
> A high-performance, responsive web application combining robust Python data science tools (`pandas`, `numpy`) with modern web frameworks (`FastAPI`) and state-of-the-art Large Language Models (`Google Gemini AI`) to deliver instant visual dashboards and conversational intelligence over arbitrary tabular sales datasets.

---

## 👨&zwj;💻 Lead Architect & Developer

<div align="center">
  <table>
    <tr>
      <td align="center" width="150">
        <img src="https://api.dicebear.com/7.x/bottts/svg?seed=Aswin" width="100" height="100" style="border-radius: 50%; background: #1f2937; padding: 5px;" alt="Aswin bharath S V" />
      </td>
      <td>
        <h3>Aswin bharath S V</h3>
        <p><strong>Lead Data Architect & Backend Engineer</strong></p>
        <p>Architected the intelligent Gemini AI natural language query interface, the secure SQLite database management layer, and dynamic CSV parsing algorithms.</p>
        <div style="display: flex; gap: 8px;">
          <a href="https://github.com"><img src="https://img.shields.io/badge/GitHub-100000?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
          <a href="https://linkedin.com"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
        </div>
      </td>
    </tr>
  </table>
</div>

---

## 🏗️ System Architecture & Workflow

Below is the conceptual flow of the Radiance Sales Analytics engine:

```mermaid
graph TD
    Client[Web Browser Client] -->|1. Uploads CSV or asks question| FastAPI_Gateway[FastAPI Server Gateway]
    
    subgraph Data Processing Pipeline
        FastAPI_Gateway -->|2. Feed tabular CSV data| Pandas_Engine[Pandas Data Science Engine]
        Pandas_Engine -->|Compute core metrics & aggregates| Metrics_Cache[In-Memory state.current_df]
        Pandas_Engine -->|Generate formatted chart metrics| Charts_Builder[Charts JSON builder]
    end

    subgraph Intelligent Assistant (Natural Language)
        FastAPI_Gateway -->|3. Query: 'What is the sum of Revenue?'| Gemini_Router[Gemini Query Router]
        Gemini_Router -->|Analyze schema & map intent| Gemini_API[Google Gemini Generative AI]
        Gemini_API -->|Returns Action JSON: column, operation| Gemini_Router
        Gemini_Router -->|Run pandas aggregation| Pandas_Engine
    end

    subgraph Authentication & Storage
        FastAPI_Gateway -->|Session verification| Session_Store[Starlette Session Middleware]
        FastAPI_Gateway -->|Login / Register credentials| SQLite_DB[(SQLite users.db)]
    end

    Charts_Builder -->|Render responsive charts| Client
    Metrics_Cache -->|Display statistics cards| Client
```

---

## 🌟 Premium Features

- **🤖 Conversational Data Agent:** Ask questions in natural language (e.g. *"What is the average sales price?"*, *"Show me the max revenue"*). Powered by Google Gemini AI, the query is instantly translated to optimized dataframe execution plans.
- **📊 Dynamic Auto-Chart Engine:** Auto-detects categorical, numeric, and date/time columns. Automatically populates:
  - Grouped Category vs Value Bar Charts (e.g. Sales by Region).
  - Categorical Split Pie Charts.
  - Interactive Over-Time Trend Line Charts.
- **⚡ Lightning-Fast CSV Ingestion:** Streamlined CSV file uploading and instantaneous in-memory dataset registration for zero-lag rendering.
- **🔒 Secure Client Gateways:** Built-in user authentication with hashed credentials stored in a SQLite relational engine, using session states.
- **🎨 Glassmorphic Interface:** Clean, premium styling with responsive, interactive dashboards, metric cards, and notification displays.

---

## 🛠️ Tech Stack & Core Libraries

- **FastAPI:** High-performance, async Python web framework for server routing.
- **Pandas:** Industry-standard data science package for handling structured tabular arrays.
- **Google Generative AI:** Interfaces with Google's state-of-the-art Generative models (e.g. `gemini-2.5-flash`) for NLP schema routing.
- **SQLite3:** Relational database engine for account persistence.
- **Jinja2:** Server-side templating engine for high-performance frontend compilation.
- **Uvicorn:** Ultra-fast ASGI server implementation for Python.

---

## ⚡ Quick Start & Development Setup

Follow these steps to run Radiance Sales Analytics on your local environment:

### 1. Environment Requirements
- Python 3.10 or higher.
- A Google Gemini API Key (obtainable from [Google AI Studio](https://aistudio.google.com/)).

### 2. Install Dependencies
Navigate to the `sales_analytics_platform` folder and install the required libraries:

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
.\venv\Scripts\activate

# Activate virtual environment (Unix/macOS)
source venv/bin/activate

# Install required dependencies
pip install -r requirements.txt
```

### 3. Configure the Environment
Create a `.env` file in the `backend/` directory:

```env
GEMINI_API_KEY=AIzaSyYourGeminiApiKeyHere
```

> [!WARNING]
> If `GEMINI_API_KEY` is not set or configured incorrectly, the AI Assistant feature will warn the client and fallback gracefully to standard mock queries.

### 4. Run the Server
Launch the FastAPI development environment:

```bash
# Start backend server
python backend/main.py
```

Open your browser and navigate to `http://127.0.0.1:8000` to start exploring the dashboard!

---

## 📑 Core REST API Route Definitions

| Method | Endpoint | Description | Authentication |
|:---|:---|:---|:---|
| `GET` | `/` | Renders Landing/Welcome template page | None |
| `GET` | `/login` | Renders Login credential page | None |
| `GET` | `/register` | Renders Account Registration page | None |
| `GET` | `/dashboard` | Renders active dashboard controller panel | Session Auth |
| `GET` | `/analytics` | Renders detailed analytics visualization panel | Session Auth |
| `POST` | `/api/login` | Authenticate credentials & write session cookie | None |
| `POST` | `/api/register`| Save new hashed user credentials to SQLite | None |
| `GET` | `/logout` | Clear session cookies & redirect to landing | None |
| `POST` | `/upload` | Accepts multipart CSV file upload and caches dataframe | None |
| `POST` | `/load-sample` | Loads pre-configured sample dataset from server files | None |
| `GET` | `/analytics-data` | Returns parsed metrics, calculations, and chart series | None |
| `POST` | `/ask` | Process natural language queries using Gemini AI | None |

---

<div align="center">
  <sub>Radiance Sales Analytics Platform. Engineered with ❤️ by <strong>Aswin bharath S V</strong>.</sub>
</div>
