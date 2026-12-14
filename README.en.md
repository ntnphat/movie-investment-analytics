# Movie Investment Analytics

Final project for the Computer Science Foundation: Data course. (Full write-up in Vietnamese: [README.md](README.md).)

Financial analysis of 7,668 films released 1980–2020, packaged as an 8-page Streamlit app with Supabase storage, login, a LangChain Q&A assistant and Excel export.

## Question
What drives a film's financial return, and how should a studio allocate budget to lower the chance of a loss? Return is measured as a multiple of budget, not absolute box office.

## Two measurement decisions
- **Inflation-adjusted.** All money is converted to real 2020 USD with CPI-U (1980 → 2020 is a 3.14× difference).
- **Break-even at 2.0× budget**, not `gross > budget`. Box office is not studio revenue: cinemas keep roughly half, and print & advertising costs are not in `budget`. With `gross > budget`, 67.8% of films look profitable; at 2.0× only 47.3% do.

## Key findings
- Median return multiple is **1.83×**, below break-even. The top 10% of films earn 59.2% of all profit.
- Budget vs. return is **U-shaped**: micro (< $5M, 3.38×) and blockbuster (> $100M, 2.45×) do best; mid-budget ($20–50M) is the largest group with the lowest break-even rate (41.5%).
- Horror is the most capital-efficient genre (65.7% break-even vs. 47.3% overall).
- Release window matters: summer 2.32× vs. autumn awards season 1.38×.

## Forecast model
`score` and `votes` are excluded because they only exist after release. Train/test is split by time, not randomly. Ridge R² 0.559 (median error 1.95×) and Random Forest R² 0.553 give almost the same result, so the limit is the problem, not the algorithm: single films cannot be reliably picked before release, which supports portfolio-level budget rules.

## Limitations
28.3% of films lack a budget, and not at random (mostly independent / non-Hollywood). Box office excludes streaming, home video and TV. One genre per film. Correlation is not causation. Data ends in 2020.

## Engineering
- All calculations live in `movie_analytics/`; `views/` only displays. Dashboard, Excel report and AI context come from the same functions, so numbers cannot drift.
- The AI assistant does not run generated code: `ai.build_context()` pre-computes 9 summary tables with Pandas and the model only interprets them.
- Supabase schema with Row Level Security on all 4 tables, a sign-up trigger, and a view ready for Power BI.
- `tests/test_views.py` opens all 8 pages with Streamlit AppTest to catch runtime errors before deploy.

## Run
```bash
pip install -r requirements.txt
python -m movie_analytics.etl
python -m streamlit run app.py
```
Open `http://localhost:8501` and choose guest mode. Supabase and OpenAI are optional (see `.env.example`).

## Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Streamlit, Supabase (PostgreSQL + Auth), LangChain, OpenAI API, Openpyxl.
