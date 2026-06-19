# 📄 AI Job Recommender

A Streamlit application that analyzes your resume using GPT-4o and recommends real, live job openings from LinkedIn and Naukri based on your skills and experience. The app also ships with an MCP (Model Context Protocol) server, exposing the job-search functionality as tools that any MCP-compatible client can call.

---

## 🧠 How It Works

1. **Resume Upload** — User uploads a resume in PDF format via the Streamlit UI.
2. **Text Extraction** — PyMuPDF (`fitz`) extracts raw text from the uploaded PDF.
3. **AI Analysis (GPT-4o)** — The extracted resume text is sent to OpenAI in three separate calls:
   - A **summary** highlighting skills, education, and experience
   - A **skill gap analysis** identifying missing skills, certifications, and experience for better opportunities
   - A **future roadmap** suggesting skills to learn, certifications to pursue, and industry exposure to seek
4. **Keyword Extraction** — Based on the resume summary, GPT-4o generates a comma-separated list of the best job titles/keywords to search for.
5. **Live Job Search** — Using these keywords, the app queries two Apify actors in real time:
   - A **LinkedIn Jobs** scraper
   - A **Naukri Jobs** scraper (India-focused)
6. **Results Display** — Job title, company name, location, and a direct link are rendered for each result, separated into LinkedIn and Naukri sections.

---

## 🗂️ Project Structure

```
├── app.py                  # Streamlit app entry point — UI, orchestration
├── mcp_server.py            # MCP server exposing job-fetch tools (stdio transport)
├── src/
│   ├── helper.py            # PDF text extraction + OpenAI GPT-4o calls
│   └── job_api.py           # Apify client wrappers for LinkedIn & Naukri job search
├── pyproject.toml           # Project metadata and dependencies (uv-managed)
├── requirements.txt
├── uv.lock                  # Locked dependency versions
└── .python-version          # Python 3.13
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | OpenAI — `gpt-4o` |
| **PDF Parsing** | PyMuPDF (`fitz`) |
| **Job Data Source** | Apify Client — LinkedIn Jobs actor + Naukri Jobs actor |
| **Frontend** | Streamlit |
| **Tool Protocol** | MCP (Model Context Protocol) — `FastMCP`, stdio transport |
| **Package Management** | uv / pip (`pyproject.toml`, `uv.lock`) |
| **Language** | Python 3.13 |

---

## ⚙️ Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Create and Activate Virtual Environment

Using `uv` (recommended, matches `uv.lock`):
```bash
uv venv
uv sync
```

Or using standard `venv` + pip:
```bash
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key
APIFY_API_TOKEN=your_apify_api_token
```

### 4. Run the App
```bash
streamlit run app.py
```
Open `http://localhost:8501` in your browser.

---

## 🔌 MCP Server (Optional)

This project also exposes its job-search functionality as an MCP server, allowing any MCP-compatible client (e.g. Claude Desktop) to call `fetchlinkedin` and `fetchnaukri` as tools directly.

### Run the MCP Server
```bash
python mcp_server.py
```
The server communicates over **stdio** transport and exposes two tools:

| Tool | Description |
|---|---|
| `fetchlinkedin(listofkey)` | Fetches LinkedIn job listings matching the given keywords |
| `fetchnaukri(listofkey)` | Fetches Naukri job listings matching the given keywords |

### Example MCP Client Config
```json
{
  "mcpServers": {
    "job-recommender": {
      "command": "python",
      "args": ["mcp_server.py"]
    }
  }
}
```

---

## 🔑 Environment Variables Reference

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API key used for resume summarization, gap analysis, roadmap generation, and keyword extraction (GPT-4o) |
| `APIFY_API_TOKEN` | Apify API token used to run the LinkedIn and Naukri job-scraping actors |

---

## 📌 Key Features

- ✅ One-click resume analysis — summary, skill gaps, and roadmap in a single upload
- ✅ AI-generated search keywords tailored to the resume content (no manual keyword entry needed)
- ✅ Live job listings pulled directly from LinkedIn and Naukri via Apify actors (not static/cached data)
- ✅ Side-by-side display of LinkedIn and Naukri opportunities with direct apply links
- ✅ Dual interface: interactive Streamlit UI **and** a programmatic MCP server for tool-based access
- ✅ Clean separation of concerns — PDF/LLM logic in `helper.py`, job-fetching logic in `job_api.py`

---

## 📄 License

This project is for educational purposes.
