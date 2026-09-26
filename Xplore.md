### Project Pitch
Think paper.io but with real life location data. Xplore is a progressive web app where users record trips they go on (categorized: walk, run, bike, drive, etc), to gain territory. Users can join groups, and steal territory, and have time based competitions.

### Main Challenges
- How to request location data
- When to start recording location data
- How often to request location data
- How to connect and map saved location data
- Time based convex hull algorithms

### Roles Responsibilities
| Name | Role | Description |
|------|-------|-------------|
| Josh | Project Manager | Writes the weekly status report. Organizes team meetings and guides important decisions. Helps keep project on schedule |
| Bryce | Chief Architect | Makes decisions about tech stack and code architecture. Leads development where needed. Takes notes during meetings |
| Jocelyn | Head of QA | Manages and enforces code creation and approval processes |
| Mark | DevOps Specialist | Sets up CI/CD pipelines, infrastructure resources, and distributes environment variables | 
| Abbie | UI/UX Designer | Creates mockups and guides frontend deliverables to match |

## Team Structure

```mermaid
flowchart TD
    A["Josh<br/>Project Manager"]
    B["Bryce<br/>Chief Architect"]

    A --> C["Jocelyn<br/>Head of QA"]
    B --> C

    A --> D["Mark<br/>DevOps Specialist"]
    B --> D

    A --> E["Abbie<br/>UI/UX Designer"]
    B --> E
```

### Teams
| Frontend | Backend |
|----------|---------|
| Josh     | Jocelyn |
| Abbie    | Mark    |

*Bryce: tbd based on project architecture*

### To Do (9/21/26)
- Bryce: Build test PWA app
- Mark: Explore database options for geo location storage *and* comparison
- Josh: Org Chart
- Abbie: App mockups
- Jocelyn: Pull request and code management processes (create an organization)

### GitHub
Mark: `mbird13`
Josh: `joshuahala`
Jocelyn: `jocelynperucca`
Abbie: `abbie-barton`
Bryce: `bolasson`

[Status Report 1](https://docs.google.com/spreadsheets/d/1svMC-euiYOx1ALTnjW0c9t3UTMV3cbbg/edit?gid=1478107227#gid=1478107227)