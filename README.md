# Customer Data Pipeline with Slowly Changing Dimensions (Logstash, Snowflake, dbt)

An ELT pipeline that loads customer records into Snowflake with Logstash, then uses dbt to build
**Slowly Changing Dimension (SCD)** tables that keep customer history in different ways.

## What it does

1. **Generate data:** a Python script (Faker) creates 10,000 realistic, synthetic customer records
   (`sample_customer_data.csv`), with fields such as segment, city, income, and credit score.
2. **Ingest with Logstash:** `logstash.conf` reads the CSV, drops the header, parses 22 columns,
   converts numeric types, removes metadata fields, and inserts the rows into the Snowflake table
   `raw_customers` over JDBC in batches of 100.
3. **Transform with dbt in Snowflake:**
   - **SCD Type 1:** overwrites old values, so the table always shows the latest version of each customer.
   - **SCD Type 2:** keeps full history, with a new row for each change to a customer.
   - **SCD Type 3:** keeps the current and previous value for key fields (customer segment, city,
     annual income), using `ROW_NUMBER()` to rank each customer's records by load time.
   - A staging view (`stg_raw_customers`) feeds all three models, and dbt data tests check the results.
   - One `dbt run` builds all models in about 5.5 seconds (1,000 customers per SCD table).

## Tools

Python (Faker) · Logstash (CSV input, JDBC output) · Snowflake · dbt · SQL

## Project files

| File | Purpose |
| --- | --- |
| `Python_Script_File_Generation.txt` | Script that generates the synthetic customer CSV |
| `sample_customer_data.csv` | 10,000 synthetic customer records (no real people) |
| `logstash.conf` | Logstash pipeline: CSV in, Snowflake out |
| `Snippets.docx` | dbt model code for SCD Type 1 and Type 3, setup notes, and screenshots of the dbt run and SCD3 results |

## How to run

1. **Create the Snowflake objects:** a warehouse `CUSTOMER_WAREHOUSE`, database `customer_data`,
   schema `raw_schema`, and table `raw_customers` with the 22 columns in the CSV.
2. **Download** the Snowflake JDBC driver (`.jar`).
3. **Set your connection details as environment variables** (never put passwords in the file):

   ```bash
   export SNOWFLAKE_ACCOUNT=your_account_id
   export SNOWFLAKE_USER=your_username
   export SNOWFLAKE_PASSWORD=your_password
   export SNOWFLAKE_JDBC_JAR=/path/to/snowflake-jdbc.jar
   ```

4. **Run Logstash** (update the CSV `path` in `logstash.conf` first):

   ```bash
   bin/logstash -f logstash.conf
   ```

5. **Run dbt** to build the SCD tables:

   ```bash
   dbt run
   ```

## What I learned

- How SCD Types 1, 2, and 3 trade off simplicity against keeping history.
- Using window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`) to find current and previous records.
- Loading data in batches with Logstash and keeping credentials out of source control.
