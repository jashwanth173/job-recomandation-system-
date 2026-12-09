# AI Job Recommender

A Streamlit app that reads your resume (PDF), analyzes it with OpenAI, and recommends matching jobs from **LinkedIn** and **Naukri** (India). It also ships an **MCP server** so the same job-search tools can be used from MCP-compatible clients.

## Features

- **Resume upload**: extracts text from a PDF resume (PyMuPDF)
- **AI summary**: highlights skills, education and experience
- **Skill gap analysis**: missing skills, certifications and experience
- **Career roadmap**: skills to learn, certifications and industry exposure
- **Job recommendations**: AI-generated keywords drive live searches on LinkedIn and Naukri via Apify
- **MCP server**: exposes `fetchlinkedin` and `fetchnaukri` tools over stdio

## How it works

1. You upload a resume PDF.
2. The app extracts the text and asks OpenAI for a summary, skill gaps and a roadmap.
3. Click **Get Job Recommendations**. OpenAI suggests job titles and keywords from the summary.
4. The keywords are sent to Apify scrapers for LinkedIn and Naukri, and results (title, company, location, link) are displayed.

## Project structure

```
.
├── app.py             # Streamlit web app
├── mcp_server.py      # MCP server exposing the job-search tools
├── src/
│   ├── helper.py      # extract_text_from_pdf, ask_openai
│   └── job_api.py     # fetch_linkedin_jobs, fetch_naukri_jobs (Apify)
├── pyproject.toml     # project metadata and dependencies (uv)
├── requirements.txt   # pip dependencies
├── uv.lock            # locked dependency versions
└── LICENSE
```

> **Note:** `app.py` and `mcp_server.py` import from the `src/` package (`src.helper`, `src.job_api`). Make sure the `src/` folder is present in the repository.

## Requirements

- Python 3.13+
- An [OpenAI](https://platform.openai.com/) API key
- An [Apify](https://apify.com/) API token

## Setup

```bash
git clone https://github.com/jashwanth173/job-recomandation-system-.git
cd job-recomandation-system-
```

Install dependencies with **uv** (recommended):

```bash
uv sync
```

or with **pip**:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root with your keys:

```env
OPENAI_API_KEY=your_openai_key
APIFY_API_TOKEN=your_apify_token
```

(Use the variable names that `src/helper.py` and `src/job_api.py` read.)

## Run the app

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal (usually http://localhost:8501).

## Run the MCP server

```bash
python mcp_server.py
```

The server runs over stdio and registers two tools:

| Tool            | Description                      |
| --------------- | -------------------------------- |
| `fetchlinkedin` | Fetch LinkedIn jobs for keywords |
| `fetchnaukri`   | Fetch Naukri jobs for keywords   |

Example MCP client configuration:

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

## Tech stack

Streamlit · OpenAI API · PyMuPDF · Apify Client · python-dotenv · MCP (FastMCP)

## License

Licensed under the Apache License 2.0. See [LICENSE](LICENSE).
