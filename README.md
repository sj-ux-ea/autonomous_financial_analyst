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

You need your own OpenAI API key. Mine is not in this repo, and the notebook gives an `AuthenticationError` without a valid one. OpenAI charges your account for what you use.

1. Create a key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys). For the news search, create one at [tavily.com](https://tavily.com) too.
2. Put your keys in a file called `config.json`:

   ```json
   {"API_KEY": "your-openai-key", "OPENAI_API_BASE": "https://api.openai.com/v1", "TAVILY_API_KEY": "your-tavily-key"}
   ```

3. Save the file in your own Google Drive, in `Colab Notebooks/GL Project2/`. Never share or commit it.
4. Click **Open in Colab** at the top of this page.
5. Put `Companies-AI-Initiatives.zip` in the same Drive folder, and unzip a copy there too. The notebook reads both.
6. Run the cells from the top. Allow access to your Drive when Colab asks.

## Files

| File | What it is |
|---|---|
| `autonomous-financial-analyst.ipynb` | The notebook, with the outputs from my own run |
| `Companies-AI-Initiatives.zip` | Course PDFs on the AI plans of the five companies |

## Author

Shubhra Jain, enterprise architect. [LinkedIn](https://www.linkedin.com/in/shubhra-jain-ea/)

## Credit

This was a graded project in the Agentic AI programme run by Johns Hopkins University with Great Learning. The notebook includes their starter code and the data files are theirs. My work is the completed exercises, the added code and the write-up. It is shared here to show my skills, not for commercial use.
