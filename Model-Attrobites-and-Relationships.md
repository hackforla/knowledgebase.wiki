
# Asset, Asset Groups, Categories, Type Relationships
- Asset Groups (Name, Description) --< Assets
- Asset Category (Name) --< Asset Type (Name) ---< Assets

# User / Contributor and Organization
- User >--< Org (Name)t 

# Asset Groups and Related Tables
Asset Groups have the following fields in addition to the M-M data
- Description - Display
- Internal Source - Display if value provided
- External Source - Display if value provided
- Asset Group >--< Practice Area (Name)
- Asset Group >--< Topic Area (Name)
- Asset Group >--< Tool (Name)


# Assets and Related Query Criteria
Asset >-- Asset Group
Asset >-- Usability
- Active (T/F) - Internal
- Published (T/F) - InternalThe following tabes have an M-M relationship with assets:
- Google ID - Internal
- Title - Display
- Description - Display
- Slug - Internal
- Published (T/F)? - Internal
- Contributor(s) - Display
- Asset >--< User /Contributor
- Asset >--< Phase (Name)
