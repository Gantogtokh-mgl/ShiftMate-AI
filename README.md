# PROJECT TITLE

TODO: 2-3 lines about the topic and main features.

## Runtime environment
- PostgreSQL 16
- TODO: language and version (e.g., Python 3.12)

## How to run
1. Create the schema:
   ```
   psql -d DB_NAME -f sql/schema.sql
   ```
2. Load the initial data:
   ```
   psql -d DB_NAME -f sql/seed.sql
   ```
3. Set up the connection settings (leave nothing secret in git):
   ```
   cp .env.example .env
   ```
   Then open `.env` and fill in the values.
4. Run the program:
   ```
   TODO: e.g., pip install -r src/requirements.txt && python src/main.py
   ```

## Demo situations
1. **Normal run and result verification**: TODO (command, then the SQL used to check the result)
2. **Concurrent transactions**: TODO (how to run two sessions at once)
3. **Invalid input**: TODO (what to type and what error is expected)
4. **Interruption during execution and rollback**: TODO (how to interrupt, then how to check the data)

## Demo video
TODO: https://youtu.be/VIDEO
