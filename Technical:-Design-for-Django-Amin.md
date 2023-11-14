# Populate Data from People Depot
## Populating Non-Sensitive Data from People Depot
### Method 1 - Script
- [ ] Copy script from People Depot
- [ ] Create a script data/migrations/00<xx>_<modelClassName>_data with above content
### Method 2 - Read Data from People Depot
- [ ] Create script that reads data
      - retrieves PD data using non-secured API
      - loop through data to populate class
## Populating Users or other sensitive tables
- [ ] PD
  - [ ] Create a single sign on account in PD
  - [ ] Create variables for user name and password in PD
- [ ] Populate PD user with name=SPECIAL ACCOUNT, email=fake@fake.com
- [ ] Get token See https://www.freecodecamp.org/news/how-to-use-jwt-and-django-rest-framework-to-get-tokens/
- [ ] Add env variables for username and password that has admin privileges or KB-Admin
- [ ] Create script
 