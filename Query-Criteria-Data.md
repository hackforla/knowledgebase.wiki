# Asset Category
- Name
- Values: doc, spreadsheet, diagram
# Asset Type
- Foreign key to Asset Category
- Name
Values:
     - Google Doc/doc
     - html/doc
     - rtf/doc
     - Microsoft Word/doc
     - pdf/doc
     - csv/spreadsheet
     - excel/spreadsheet
     - Numbers/spreadsheet
     - Google Sheet/spreadsheet
     - Diagram/figma
     - Diagram/Miro

# Asset Group
- Name
- Description
??
# Asset
- Foreign key to asset group
- Name

# Practice Area
- Name
- sourced from people depot.  
- See [spreadsheet](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/edit#gid=815241861) and [Toolkit page](https://www.hackforla.org/toolkit) includes Development, Project Management, Design, Professional Development.
- Values:
  - Development
  - Project Management
  - Design
  - Professional Development

# Tool Category
- Name
- Values: Language, Framework/Library, Documentation, Other

# Tools 
- Foreign key to tool category
- Name

# Phase
- Name
- Values: DRAFT,IN REVIEW,COMPLETED

# Organization

# User / Contributor
- Keep name as user
- Same fields as people depot
- Two ways of determining the list:
  - for list of contributors when associating a user as a contributor for an asset group or asset (API not required), this should include all users

