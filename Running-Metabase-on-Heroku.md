## Known Issues

### ERROR: Heroku Database Exceeded 10,000 Rows

The Hobby-dev plan has a limit of 10,000 rows. The easiest way to stay under this limit is to clean up `query_execution` and `task_history`. See this [link](https://github.com/metabase/metabase/issues/11802#issuecomment-774995447).

Connect to the database:

```bash
cd reading-quantified-metabase
heroku pg:psql
```

When connected to the database:

```sql
\d

TRUNCATE query_execution;
TRUNCATE task_history;
```

## References

* [Running Metabase on Heroku](https://www.metabase.com/docs/latest/operations-guide/running-metabase-on-heroku.html)