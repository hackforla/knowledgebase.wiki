# Creating GitHub Pages Site with Jekyll
- [Creating a GitHub Pages site with Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll)

  - Decide which publishing source you want to use. For more information, see "Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)."
  - Navigate to the publishing source for your site. For more information, see "Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)<span style='font-size:1.09em;color:rgb(36, 41, 47)'>." For example, if you chose to publish your site from the</span> <span style='font-size:0.91em;color:rgb(36, 41, 47)'>docs</span> <span style='font-size:1.09em;color:rgb(36, 41, 47)'>folder on the default branch, create and change directories to the</span> <span style='font-size:0.91em;color:rgb(36, 41, 47)'>docs</span> <span style='font-size:1.09em;color:rgb(36, 41, 47)'>folder.</span> <span style='font-size:0.91em;color:rgb(36, 41, 47)'>$ mkdir docs</span><span style='font-size:0.91em;color:rgb(36, 41, 47)'> Creates a new folder called docs</span>


# Coding Resources

1.  [<span style='font-size:0.91em'>https://github.com/civictechindex</span>](https://github.com/civictechindex)
2.  [<span style='font-size:0.91em'>https://github.com/civictechindex/CTI-website-backend/blob/main/civictechindexadmin/data/models.py</span>](https://github.com/civictechindex/CTI-website-backend/blob/main/civictechindexadmin/data/models.py)
3.  [<span style='font-size:1.09em'>Code lab from Google</span>](https://codelabs.developers.google.com/codelabs/clasp)
4.  [<span style='font-size:1.09em'>Quick Setup for Google Clasp</span>](https://jasonjurotich.medium.com/quick-setup-for-google-clasp-fb4b8fc51f39)
5.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>npmjs / github resources</span>
    1.  [<span style='font-size:1.09em'>gatsby-source-google-docs</span>](https://github.com/cedricdelpoux/gatsby-source-google-docs/) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Over 300 non-dependabot commits, 2 branches, 80 closed issues, 4 open doc issues, 1 open code issue.Did a test on one file, set up was made a lot easier by automating processes that you would otherwise have to manually do for credentials and authorizing a Google Cloud project.</span>
        1.  [<span style='font-size:1.09em'>fork of above repo used to publish on npm</span>](https://github.com/icaraps/gatsby-source-gdocs2md) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>and</span> [<span style='font-size:1.09em'>npm</span>](https://www.npmjs.com/package/gatsby-source-gdocs2md)
        2.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>wikiGDrive:</span> [<span style='font-size:1.09em'>github</span>](https://github.com/mieweb/wikiGDrive#readme)[<span style='font-size:1.09em'>npm</span>](https://www.npmjs.com/package/@mieweb/wikigdrive) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Activity is more recent. Set up is not as automated as gatsby option. May have more tests. Looks like it outputs to google drive rather than local, which is less preferable.</span>
        3.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>@ahl389/markdoctor: converts markdown to Google Docs, so not appropriate.</span>
        4.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>@supersheets/docdown: README consists of a single line, last updated 4 years ago.</span>
        5.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>parse-google-docs-json: based on gatsby-source-gdocs2md. Has warning that it is for personal use.</span>
        6.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>google-docs-converter: limited functionality. Outputs on screen, does not write to file, only does one file at a time. Does not support Images, Tables, Centered text, Horizontal Rules (e.g.</span><span style='font-size:1.09em;color:rgb(36, 41, 47)'>), overlapping styled text (bold text inside italic, etc)</span>
6.  [<span style='font-size:1.09em'>Stack OverFlow: saving and accessing images with Apps Script</span>](https://stackoverflow.com/questions/65728423/save-the-images-from-a-google-doc-to-google-drive-google-app-script)
7.  [<span style='font-size:1.09em'>Stack Overflow: Displaying Google Drive image on a website</span>](https://stackoverflow.com/questions/15557392/how-do-i-display-images-from-google-drive-on-a-website)
8.  [<span style='font-size:1.09em'>Updating a file in GitHub repository using Octokit - Stack Overflow</span>](https://stackoverflow.com/questions/41316067/updating-a-file-in-github-repository-using-octokit)
9.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Archive</span>
    - <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Alyssa built the Apps Script as seen in this</span> [<span style='font-size:1.09em'>link</span>](https://script.google.com/home/projects/1CFED97nWJO_zVzDvrN6wUztJVZQaDFUhrSKe3BXaaHhV02X5AgqT4mRR/edit)<span style='font-size:1.09em;color:rgb(36, 41, 47)'>. Alyssa is moving off the project and @ethanstrominger is now working on it.</span>
    - [<span style='font-size:1.09em'>GoogleDoc2Html</span>](https://github.com/oazabir/GoogleDoc2Html) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>is an open source project that was used as a base in July 2022 by Ethan Strominger. It was the top hit in google. However, searching npmjs.com turned out to be much more fruitful.</span>

# Findings

1.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Read</span> [<span style='font-size:1.09em'>DR: Use an existing add on converter called Docs to Markdown</span>](https://github.com/hackforla/website/wiki/DR:-Use-an-existing-add-on-converter-called-Docs-to-Markdown) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>to learn about the add-on we were using and why we stopped using it.</span>

## <span style='font-size:1.50em;color:rgb(36, 41, 47)'>Tangential links</span>

1.  [<span style='font-size:1.09em'>Guides Tracker Project Board, with filter on the word Slack</span>](https://github.com/orgs/hackforla/projects/3?card_filter_query=slack)
2.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Most recent</span> [<span style='font-size:1.09em'>Draft of Slack Reminder Guide</span>](https://docs.google.com/document/d/1YxwE3Edz7xXPVZ156wbIaPlQj7UUssIWN-ctTqbBilE/edit#heading=h.ynbf41g36iqy) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>that the figma mockup is modeled after</span>
3.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>HackforLA.org/about page where you can see the floating menu</span> [<span style='font-size:1.09em'>https://www.hackforla.org/about/</span>](https://www.hackforla.org/about/)

## 100 Automations

1.  [<span style='font-size:1.09em'>Open a new automation proposal</span>](https://github.com/100Automations/futureautomations/issues/new/choose)
2.  [<span style='font-size:1.09em'>100Automations Guides</span>](https://100automations.org/all_guides)

## Resources Specific to This Project

1.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Folder with files needed for this issue:</span> [<span style='font-size:1.09em'>Google Docs to Markdown Converter</span>](https://drive.google.com/drive/folders/1A7fCpYTakb_3wCOv7fSM8oyN-wTkisA0)
2.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Wins to Review Folder - Ask permission from one of the HfLA Website Team's technical leads or merge team members</span>
3.  [Values for Toolkit Fields](https://docs.google.com/spreadsheets/d/1WbACQLJO4WnA7qlc74xuPrsol9-Y1YcJ8y30hu3Ty9c/edit#gid=0)
4.  [How to Set And Delete Reminders V4](https://docs.google.com/document/d/1YxwE3Edz7xXPVZ156wbIaPlQj7UUssIWN-ctTqbBilE/edit#heading=h.7e0mbl9iap1r)
5.  [<span style='font-size:1.09em'>Figma Design Link for Guide Pages Redesign</span>](https://www.figma.com/file/Jz8KoGTBIxdx9jRxBWrEsF/Guides-Team-Figma?node-id=127%3A4278)
6.  [<span style='font-size:1.09em'>Figjam flowchart</span>](https://www.figma.com/file/mczWg3oQqaBZiAl2OSV7rE/Website-Publication-Workflow)
7.  [<span style='font-size:0.95em'>DR: Use an existing add on converter called Docs to Markdown</span>](https://github.com/hackforla/website/wiki/DR:-Use-an-existing-add-on-converter-called-Docs-to-Markdown)
8. List of Tools can be found on [Admin wiki Tools](https://github.com/hackforla/admin/wiki/tools)
9. List of Program Areas can be found on [hack for LA website projects page](https://www.hackforla.org/projects/)

## Past Issues

<span style='font-size:1.09em;color:rgb(36, 41, 47)'>Past Issues (All documentation that may be useful)</span>

1.  [<span style='font-size:1.09em'>Issue #2978</span>](https://github.com/hackforla/website/issues/2978) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>- Project is currently tracked through this issue</span>
2.  [https://github.com/hackforla/website/issues/3626](https://github.com/hackforla/website/issues/3626) - drop down menu design for toolkit
3.  [<span style='font-size:1.09em'>hackforla/guides#10 (comment)</span>](https://github.com/hackforla/guides/issues/10#issuecomment-1066190743) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>- Important! Shows output from current Apps Script MD Converter</span>
4.  [<span style='font-size:1.09em'>hackforla/website#1630 (comment)</span>](https://github.com/hackforla/website/issues/1630#issuecomment-968714568) <span style='font-size:1.09em;color:rgb(36, 41, 47)'>- Documentation of Progress Made for Guide Pages Redesign (General)</span>
5.  <span style='font-size:1.09em;color:rgb(36, 41, 47)'>Credits to</span> [<span style='font-size:1.09em'>Tutorial on Google Apps Script - Markdown Converter</span>](https://www.linkedin.com/learning/google-apps-script-for-javascript-developers/welcome?autoplay=true&u=35553996)
6.  [<span style='font-size:1.09em'>DR: Use an existing add on converter called Docs to Markdown</span>](https://github.com/hackforla/website/wiki/DR:-Use-an-existing-add-on-converter-called-Docs-to-Markdown)
