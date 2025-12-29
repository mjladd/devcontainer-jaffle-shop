# dbt Jaffle Shop

A containerized version of the [Jaffle Shop dbt project](https://github.com/dbt-labs/jaffle_shop) by dbt Labs. This project uses a devcontainer for a portable development environment that connects to your own PostgreSQL instance.

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Access to a PostgreSQL database

## Quick Start

### 1. Configure your database connection

Copy the example environment file and fill in your PostgreSQL credentials:

```bash
cp .env.example .env
```

Edit `.env` with your database connection details:

```
DB_HOST=your-postgres-host.example.com
DB_PORT=5432
DB_NAME=your_database_name
DB_USER=your_username
DB_PASSWORD=your_password
DB_SCHEMA=public
```

### 2. Open in devcontainer

1. Open this folder in VS Code
2. When prompted, click "Reopen in Container" (or run the command `Dev Containers: Reopen in Container`)
3. Wait for the container to build and initialize

### 3. Verify your connection

Once inside the devcontainer, test your database connection:

```bash
dbt debug
```

You should see "All checks passed!" if everything is configured correctly.

## Working Through the Jaffle Shop Project

### Project Structure

```
jaffle_shop/
├── models/
│   ├── staging/           # Staging models (views)
│   │   ├── stg_customers.sql
│   │   ├── stg_orders.sql
│   │   └── stg_payments.sql
│   ├── customers.sql      # Final customer model (table)
│   └── orders.sql         # Final orders model (table)
├── seeds/                 # Sample CSV data
│   ├── raw_customers.csv
│   ├── raw_orders.csv
│   └── raw_payments.csv
└── profiles/              # dbt connection profiles
```

### Step 1: Load seed data

Seeds are CSV files that dbt loads into your database as tables. Load the sample data:

```bash
dbt seed
```

This creates three tables: `raw_customers`, `raw_orders`, and `raw_payments`.

### Step 2: Run the models

Build the staging views and final tables:

```bash
dbt run
```

This creates:
- **Staging views**: `stg_customers`, `stg_orders`, `stg_payments`
- **Final tables**: `customers`, `orders`

### Step 3: Test the models

Run the data tests defined in the schema files:

```bash
dbt test
```

### Step 4: Generate documentation

Generate and serve the dbt documentation site:

```bash
dbt docs generate
dbt docs serve
```

Open the provided URL to explore the data lineage and model documentation.

### Run everything at once

To run seeds, models, and tests in one command:

```bash
dbt build
```

## Exploring the Models

### Staging Models

The staging layer cleans and renames columns from the raw data:

- `stg_customers` - Customer dimension from raw_customers
- `stg_orders` - Order facts from raw_orders
- `stg_payments` - Payment facts from raw_payments

### Final Models

- **customers** - Customer summary with lifetime order counts and amounts
- **orders** - Orders enriched with payment information by method

## Connecting to Your Database

You can use `psql` from within the devcontainer to query your data:

```bash
psql -h $DB_HOST -U $DB_USER -d $DB_NAME
```

Example queries:

```sql
-- View customer lifetime value
SELECT * FROM customers ORDER BY lifetime_value DESC LIMIT 10;

-- View orders with payment breakdown
SELECT * FROM orders LIMIT 10;
```

## Useful dbt Commands

| Command | Description |
|---------|-------------|
| `dbt debug` | Test database connection |
| `dbt seed` | Load CSV files to database |
| `dbt run` | Run all models |
| `dbt test` | Run all tests |
| `dbt build` | Run seeds, models, and tests |
| `dbt docs generate` | Generate documentation |
| `dbt docs serve` | Serve documentation locally |
| `dbt run --select customers` | Run a specific model |
| `dbt run --select staging.*` | Run all staging models |

## Troubleshooting

### Connection refused

Ensure your PostgreSQL instance is accessible from Docker. If running postgres locally, you may need to:
- Use `host.docker.internal` as the host on macOS/Windows
- Configure `pg_hba.conf` to allow connections from Docker networks

### Permission denied

Verify your database user has CREATE permissions on the target schema.

### Environment variables not loading

Ensure your `.env` file exists in the project root before opening the devcontainer.
