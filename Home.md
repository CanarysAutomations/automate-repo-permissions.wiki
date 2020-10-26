# Automate Repository access to GitHub Teams

Using this tool, users can provide GitHub Teams access to repositories with varying access levels. The tool with the help of few inputs will 

- Give teams bulk access to the mapped repositories based on the inputs in the excel file

With each release, the updated exe file will be available 

## Existing Challenges and how the tool can overcome

- During bulk migration to github, we might need to give the respective team access to every migrated repo. 
- When the repo count crosses more than 100, the process can become tedious.

### Overcoming the Challenges

- With an excel file which has the repository names and teams and permissions mapped out, the process can be completed in one shot.
- All tool needs is the GitHub PAT token and the source directory of the excel file 

## GitHub REST API

The endpoints used in the tool are GitHub's Rest API v3. A series of endpoints are made available by GitHub to alter resources like repositories, teams, projects and make organization level changes. For further reading on the GitHub's REST API please [click here](https://docs.github.com/en/free-pro-team@latest/rest/overview)

## Prerequisites

- only existing teams in the organization will be considered
- Admin access to the organization for creating the repositories
- Excel File with Team Names, Repository and permissions
- GitHub PAT Token must be authorized to access the required organization

### Usage

- [Repository to Teams Access](https://github.com/CanarysAutomations/automate-repository-team-access/wiki/Repository-Teams-Access)
