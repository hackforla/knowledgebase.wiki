# Assets
Note: Current model only has gdoc which is equivalent of assets.  Some columns in gdoc will go to asset group and some to asset.

- Asset Group 
  - M-M Assets
    - 1-1 Actual content asset URL (google doc, PDF, etc).  URL must be unique across assets.  Not stored in a separate table.
    - 1-1 Google ID for documents to be generated on website.  URL can be derived from Google ID.
  
# Query Criteria Tables
This is a list of all criteria that will be associated with an asset group so that you can query by the criteria.  

In Postgres, the query tables will have a "name" field which uniquely identifies the table and no other no-system columns, unless otherwise indicated.

Terminology:
- 1-M means that an asset group can have only one value for that criteria (for example, there can only be one review status of an asset group).
- M-M means that an asset group can have multiple values for that criteria (for example, an asset group can be relevant to multiple practice areas)

| 1-M or M-M | Query Criteria | Notes |
|------------|----------------|-------|
| M-M | Practice Area ||
| M-M | Program Area ||
| M-M | Phase (Review Status?) ||
| M-M | Programming Language? | Not maintained in admin app.  Will be derived from Git? |
| M-M | Contributor | Currently called "Author" in admin app.  In addition to name, it will have many other details about the contributor.  A role needs to be specified for the contributor associated with the asset |
| M-M | Tool ||
| 1-M | Primary Tool ||