# repo-endtoend-etl

A professional, modular Data Engineering ETL pipeline designed in Visual Studio Code. This project generates synthetic user data using Faker, cleans and transforms the dataset using Pandas, and loads the output into a PostgreSQL database running inside a Docker container.

## Docker commands
```
docker compose up -d
docker compose down
```

## Project Structure

```text
data-engineering-etl/
├── config/
│   └── settings.py             # Database connection parameters & SQLAlchemy engine
├── dags/
│   └── etl_dag.py              # Dags for the procees
├── src/
│   ├── extract/
│   │   └── generator.py        # Generates fake user data with Faker
│   ├── transform/
│   │   └── clean_data.py       # Data cleaning, formatting & feature engineering
│   └── load/
│       └── postgres_loader.py  # Loads transformed DataFrames to PostgreSQL
├── sql/
│   ├── create_tables.sql       # DDL schema definitions
│   └── analytical_queries.sql  # Sample analytical SQL queries
├── tests/
│   ├── test_connection.py
│   ├── test_extract.py         # Unit tests for extract generator
│   └── test_transform.py       # Unit tests for transform logic
├── .env                        # Template environment variables file
├── .gitignore                  # Keeps secrets, cache, and virtual environment out of Git
├── docker-compose.yml          # PostgreSQL database container configuration
├── main.py                     # Pipeline orchestrator / entry point
└── requirements.txt            # Project dependencies