# Autonomous Financial Analyst

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sj-ux-ea/autonomous_financial_analyst/blob/main/autonomous-financial-analyst.ipynb)

I'm Shubhra, an enterprise architect. This project starts with a plain LLM prompt and turns it into an agent that decides what evidence it needs, collects it with tools and then gives an investment view. The answer rests on tool results and documents, not only on what the model already knows.

```mermaid
flowchart TD
  Q[Question] --> A[Agent]
  A -->|needs evidence| T[Tools]
  T --> A
  A -->|done| O[Recommendation]
  T --- T1[Stock price]
  T --- T2[Stock history]
  T --- T3[News search]
  T --- T4[Sentiment]
  T --- T5[Private documents, RAG]
```

It is a learning project, not investment advice.

## Run it

1. Open `autonomous-financial-analyst.ipynb` in Google Colab.
2. In your Google Drive, create `Colab Notebooks/GL Project2/`.
3. Save a `config.json` there. Never commit this file. It holds your own keys and base URL. The Tavily key is for the news search:

   ```json
   {"API_KEY": "your-key", "OPENAI_API_BASE": "your-base-url", "TAVILY_API_KEY": "your-tavily-key"}
   ```

4. Put `Companies-AI-Initiatives.zip` in the same folder, and unzip a copy there too. The notebook reads both.
5. Run the cells from the top.

## Files

| File | What it is |
|---|---|
| `autonomous-financial-analyst.ipynb` | The notebook, with the outputs from my own run |
| `Companies-AI-Initiatives.zip` | Course PDFs on the AI plans of the five companies |

## Author

Shubhra Jain, enterprise architect. [LinkedIn](https://www.linkedin.com/in/shubhra-jain-ea/)

## Credit

This was a graded project in the Agentic AI programme run by Johns Hopkins University with Great Learning. The notebook includes their starter code and the data files are theirs. My work is the completed exercises, the added code and the write-up. It is shared here to show my skills, not for commercial use.
