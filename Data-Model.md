# Asset, Asset Groups, Categories, Types
- Asset Groups 1-M => Assets
- Asset Category 1-M => Asset Type 1-M => Assets

# User / Contributor and Organization
- User M-M => Org

# Query Criteria
Terminology:
- 1-M means that an asset group can have only one value for that criteria (for example, there can only be one review status of an asset group).
- M-M means that an asset group can have multiple values for that criteria (for example, an asset group can be relevant to multiple practice areas)

| 1-M or M-M | Query Criteria | Notes |
|------------|----------------|-------|
| M-M | Practice Area ||
| M-M | Topic Area ||
| M-M | Phase ||
| M-M | User / Contributor | Currently called "Author" in admin app.  In addition to name, it will have many other details about the contributor.  A role needs to be specified for the contributor associated with the asset |
| M-M | Tool ||
| 1-M | Primary Tool  ||
