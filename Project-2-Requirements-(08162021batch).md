# Project 2 - Angular single-page application
# Arlington .NET / Mark Moore
## Begin: September 17, 2021 
## DUE: October 1, 2021

***

You and your team will generate a unique idea for a website that offers a unique set of services and functionality. This site will leverage a 3rd-Party API to enhance the website. Ideally, >80% of the functionality/features/offerings will be created/coded by you, while <20% is implemented through a 3rd-Party API. For example, if you offer 5 features 1 of them would be provided by the external API while 4 would be unique to your site and not dependent on data supplied from the API. 
This project will have an Angular Front-End with a RESTful API Back-End. Your team will create both of these from scratch in either Visual Studio or Visual Studio Code. Your API will access the 3rd-Party API to offer some specific additional functionality. 
You will implement a CI/CD pipeline to build, test, report test coverage, and deploy your application (FE and BE) using an Azure DevOps Pipeline. You will run Static Code Analysis directly from you pipeline using SonarCloud.io. You will use an Azure Cloud Database to persist data. 
You will need to create a project proposal and submit it to your trainer for approval.

***
## ASP.NET Core REST service
* Have exception handling where appropriate
* Have logging where appropriate, especially on exceptions.
* Deploy to Azure App Service.
* Follow standard HTTP uniform interface.
* Create an 'Repository Pattern' architecture with separation of concerns between domain/business logic, data access, and API endpoints.
* Have server-side and client-side validation.
* Support filtering or pagination.
* Must make use of an external API.
* (up to +5) Implement authentication and authorization with Auth0 or Okta. You may use the built in Identity Authorization template with VS for partial credit. 
* (+5) Implement HATEOAS
* (+5) Implement custom filters or exception handlers.

## Entity Framework Core
* Use a Code-First or Model-First approach (our choice).
* Use an Azure DB to manage application state.
* All DB/network access should be async.

## Azure Pipelines
* Use Azure Pipelines to implement CI/CD.
* Build the application on PR-to-Main Trigger.
* Run all unit tests:
  * publish coverage and reporting to SonarCloud.
  * Code coverage must be at least 65% for API, at least 50% for Angular app.
    * Reliability/Security/Maintainability must be scored at least a B.

## Agile/Scrum processes
* Use a Kanban board (or equivalent) to track user stories across team efforts.
* Have Daily Team Standup meetings.


***

## IMPORTANT! - Design proposal Requirements (in order):
* Email this document to me at mark.moore@revature.com
* Doc Intro - Include names of all members of the team. As a team, choose a team leader and note who in the list of team members.
  * Include a link to your Kanban Board (or equivalent).
  * Include a link to the repo containing your application in the Batch Org.
* Section 1 - Create a detailed sales description for the project.
* Section 2 - Describe a Minimum Viable Product (MVP).
* Section 3 - List and describe the 3rd-party API that you want to use and how you will use it.
* Section 4 - List a minimum of 5 user stories.
* Section 5 - List at least 3 stretch goals.
* Section 6 - Create and paste in a screenshot of a User Interaction Model along with a link if you've designed it elsewhere.
  * https://boxesandarrows.com/interaction-modeling/
* Section 7 - The database model must be at least as complicated as p1. (e.g. Number of tables, Entity-Relationship complexity) 
* Project functionality must be at least as complex as Project 1.
* The production version of your application must be in a repo in the Batch GitHub Organization.
* Your CI/CD pipeline must be triggered by the Batch organization repo.

***

## Proposal Submission Requirements:
* Name your public P2 repo by the convention 'P2_GroupName' (eg. P2_AirlineRatingsGroup).
* Email each new version of your proposal as a .doc or .docx to 'mark.moore@revature.com' for my records. 
* The name of the document will be a concatenation of your group number, an underscore, your group name with 'Proposal' appended, and proposal version number (eg. 'G2_AirlineRatingsGroupProposal_1', or 'G4_MakeYourMemeGroupProposal_3').
* Share the link to your online and editable version of your proposal so that I can make comments and suggestions. Share this link in the .doc version that you email me.
* Also include your project proposal doc(s) at the root of your p2 repo.