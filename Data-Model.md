
# Query Tables
This is a list of all criteria that will be associated with an asset so that you can query by the criteria.  

In Postgres, the query tables will have a "name" field which uniquely identifies the table and no other no-system columns, unless otherwise indicated.

Terminology:
- 1-M means that an asset group can have only one value for that criteria (for example, there can only be one review status of an asset group).
- M-M means that an asset group can have multiple values for that criteria (for example, an asset group can be relevant to multiple practice areas)

| 1-M or M-M | Query Criteria | Notes |
|------------|----------------|-------|
| M-M | Practice Area ||