# 🏏 IPL NLP-to-SQL Chatbot

**AI-powered cricket analytics using SQL, Python, DuckDB and Gemini 2.5 Flash.**

## Overview

This project converts natural-language IPL questions into executable SQL queries using a YAML semantic model. DuckDB executes validated queries and Pandas displays the results in Google Colab. SQL is the core analytics language.


## System Architecture

![System Architecture](./assets/architecture.png)

## How it works

1. The user enters an IPL question in plain English.
2. Python supplies the YAML schema and business rules to Gemini.
3. Gemini generates a DuckDB-compatible SQL query.
4. The backend checks that the query is a single SELECT statement.
5. DuckDB executes the query against the four IPL tables using a read-only connection.
6. Pandas displays the returned rows in Google Colab.

## Technology stack

| Technology | Role |
|---|---|
| SQL | Querying, filtering, aggregation and joins |
| Python | Backend orchestration |
| DuckDB | SQL database engine |
| Gemini 2.5 Flash | Natural-language-to-SQL generation |
| YAML | Schema, relationships and business rules |
| Pandas | Tabular results |
| Google Colab | Development environment |

## Dataset

| Table | Records |
|---|---:|
| BALL_BY_BALL | 278,205 |
| IPL_MATCH | 1,169 |
| PLAYER_INFO | 772 |
| TEAMS | 16 |
| **Total** | **280,162** |

## Features

- Schema-aware SQL generation from English questions.
- Single SELECT statement validation and read-only database execution.
- External database access disabled in the query connection.
- Automated query execution and tabular results.
- API credentials stored in Colab Secrets.

## Project screenshots

### 1. Match and player counts

The notebook returned 1,169 matches and 772 players.

![Match and player counts](assets/match-player-counts.png)

### 2. Season winner

The notebook returned Chennai Super Kings for 2023. The generated query uses the highest match ID in the season; this assumes match IDs identify the final in chronological order and should be validated for other seasons.

![Season winner](assets/season-winner.png)

### 3. Top five teams by match wins

The generated SQL uses COUNT, WHERE, GROUP BY, ORDER BY and LIMIT. Results reflect the project dataset, not live IPL statistics.

```sql
SELECT MATCH_WINNER AS team_name, COUNT(*) AS match_wins
FROM IPL_MATCH
WHERE MATCH_WINNER IS NOT NULL
GROUP BY MATCH_WINNER
ORDER BY match_wins DESC
LIMIT 5;
```

![Team wins](assets/team-wins.png)

## Running the project

1. Open `NLP2SQL_DuckDB.ipynb` in Google Colab.
2. Install the dependencies listed in `requirements.txt`.
3. Place the four CSV files, original YAML semantic model and prepared `ipl_database.duckdb` in `MyDrive/IPL_Project`, or adjust the notebook paths to your own location. The current notebook expects a prebuilt database; it does not rebuild it automatically.
4. Add your Gemini API key to Colab Secrets using the exact secret name referenced in the notebook and enable notebook access.
5. Run the cells in order and call `chatbot_main()` with an IPL question.

Never commit API keys. Dataset redistribution is subject to the original dataset permissions.

## Database migration

The original Snowflake implementation was migrated to DuckDB to remove reliance on a cloud database subscription while preserving SQL-based analytics.

## Project status and future work

The notebook backend is functional, with sample results shown above. Planned improvements include a Streamlit frontend, reproducible database initialization, broader SQL accuracy tests and additional deployment security checks.
