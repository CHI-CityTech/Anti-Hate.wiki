Welcome to the Anti-Hate wiki!

We use this wiki for detailed documentaiton about the organization, management, and other structured manuals.

# Anti-Hate
Project Management for the City Tech contribution to the CUNY Anti-Hate campaign

The three-year CUNY Anti-Hate Initiative confronts hate in the United States. Each year focuses on a different target population
* 2023-24 Asian-American, Pacific Islander, and Jewish communities
* 2024-25 Hispanic and African-American communities
* 2025-26 Islamic and LGBTQ communities

In the 2023-24 academic year a variety of initiatives were launched and executed.  This information is mostly codified at the [Anti-Hate Web site](https://sites.google.com/view/citytech-ccsd/home).
   
Focusing this year on African-American and Hispanic culture we hope to break chains of stereotyping, prejudice, and violence through multi-disciplinary actions.  This Project is to organize the maigerial and administrative components of this initiative.  It will include resource allocation, scheduling, and personal assignments.


# CHI / Anti-Hate Repository Specification

## Overview

This specification provides a structured approach for organizing and managing the **Anti-Hate Initiative** within the **CHI** GitHub Organization. The repository is designed to facilitate clear tracking of tasks, maintain organized documentation, and coordinate outreach, logistics, and advertising efforts for the April 2024 event.

## Repository Structure

The **Anti-Hate** repository will be organized as follows:

```plaintext
anti-hate/
├── README.md # This document
├── docs/
│   ├── Outreach_Guide.md
│   ├── Event_Planning_Guide.md
│   ├── Security_Plan.md
├── advertising/
│   ├── social_media_graphics/
│   ├── posters/
│   ├── timelines/
├── outreach/
│   ├── department_outreach.md
│   ├── community_outreach.md
├── event_planning/
│   ├── venue_requirements.md
│   ├── AV_needs.md
│   ├── logistics_timeline.md
├── media_and_av/
│   ├── AV_specs.md
│   ├── streaming_requirements.md
└── sub_projects/
    ├── sub_project_template/               # Template for creating new sub-projects
    ├── project_1/                          # Example of a sub-project directory
    │   ├── README.md                       # Overview and specific goals
    │   ├── docs/
    │   ├── resources/
    │   └── planning/
    ├── project_2/
    └── project_n/

```
### Sub-Project Structure (Template)
Each sub-project folder under /sub_projects will follow a standardized structure to ensure consistency across different projects. A sub_project_template folder can be used to duplicate and initialize new sub-projects.

```plaintext
sub_project_template/
├── README.md                     # Overview, goals, and outcome type (performance, exhibition, etc.)
├── docs/
│   ├── Research_Notes.md          # Project-specific research and references
│   ├── Task_Guide.md              # Guide for managing tasks within this sub-project
├── resources/
│   ├── media_assets/              # Visual, audio, or media resources specific to the project
│   ├── technical_specs.md         # Technical requirements unique to this project
└── planning/
    ├── timelines/                 # Project timeline, important dates
    ├── task_lists/                # Lists of tasks and deliverables
    └── logs/                      # Meeting logs and progress notes
```

### File Descriptions

- **README.md**: (This document) Provides an overview of the initiative, links to key sections, and a quick summary of responsibilities.
- **docs/**: Contains all core planning documents, including:
  - **Outreach_Guide.md**: Detailed guide for department and community outreach, including contact details.
  - **Event_Planning_Guide.md**: Comprehensive event planning steps, with timelines and responsible teams.
  - **Security_Plan.md**: Guidelines for public safety, crowd control, and emergency protocols.
- **advertising/**: Houses advertising assets and schedules.
- **outreach/**: Documentation related to engagement with departments, external partners, and community groups.
- **event_planning/**: Contains logistical details for venue setup, AV needs, and task timelines.
- **media_and_av/**: Technical specifications and setup requirements for media and AV support.

## Project Boards

Three GitHub Projects will be created within the repository for focused task tracking across Event Planning, Outreach, and Advertising. Each project will use **To Do**, **In Progress**, **Review**, and **Completed** columns to monitor task status.  
This repository also houses organizational material for each Sub-Project, which can consist of many different exhibitions, publications, performances, or other material that relate to the proposal and that CHI will manage.

### Project 1: Event Planning & Logistics

#### Purpose
To coordinate event space, technical setups, and security.

#### Columns
- **To Do**: Tasks awaiting assignment or scheduling.
- **In Progress**: Tasks actively being worked on.
- **Review**: Tasks under review before completion.
- **Completed**: Tasks fully executed and finalized.

#### Key Tasks
- **Stakeholders Meeting**: Scheduling, agenda, and participant coordination.
- **Venue Booking**: Securing and preparing the event space.
- **AV Setup**: Coordinating with Media Services for AV requirements.
- **Security Plan**: Establishing protocols with Public Safety.

---

### Project 2: Outreach & Engagement

#### Purpose
To manage outreach to departments, community groups, and potential partners.

#### Columns
- **Target Outreach**: Identified groups or individuals for engagement.
- **Contact Made**: Initial contact established; follow-up in progress.
- **Follow-Up**: Additional communications and confirmations.
- **Confirmed Participation**: Confirmed commitments for participation or support.

#### Key Tasks
- **HSI Group Outreach**: Engagement with Melanie Villatoro.
- **AFR Group Outreach**: Engagement with Renata Ferdinand.
- **Departmental Outreach**: Presentations to COMD, ENT, and other departments.
- **Community Partner Engagement**: Collaboration with external partners like Dan Wong and Anita Geraldo.

---

### Project 3: Advertising & Promotion

#### Purpose
To develop and track advertising and promotional materials.

#### Columns
- **Ideation**: Conceptualizing promotional themes and materials.
- **Design**: In-progress designs for posters, social media, and video content.
- **Approval**: Review phase for final materials.
- **Scheduled**: Ready for release based on the promotional timeline.
- **Published**: All approved materials that have been distributed.

#### Key Tasks
- **Design Posters and Graphics**: Create assets for print and digital.
- **Social Media Campaign**: Schedule a series of posts targeting HSI, AFR, and broader communities.
- **Communications Coordination**: Ensure alignment with the campus Communications team.

---

## Issues and Labels

To enhance tracking and task assignment, each task will be created as an **Issue** in the repository and linked to its corresponding Project. Use the following labels:

- **Priority**:
  - `high-priority`
  - `medium-priority`
  - `low-priority`

- **Area**:
  - `logistics`
  - `outreach`
  - `advertising`
  - `security`

- **Status**:
  - `needs-review`
  - `in-progress`
  - `completed`

- **Team**:
  - `admin`
  - `media`
  - `outreach`
  - `security`

---

## Documentation Guidelines

### README.md
The **README.md** file will provide a high-level summary of the Anti-Hate Initiative, including:

- Overview of the initiative
- Event goals and key contacts
- Links to **docs/** files for detailed guidance

### Core Documents (in /docs/)
1. **Outreach_Guide.md**: Step-by-step outreach plan, including scripts, templates, and contact lists.
2. **Event_Planning_Guide.md**: Detailed timeline and instructions for managing logistics.
3. **Security_Plan.md**: Comprehensive safety protocols, emergency contacts, and risk management guidelines.

Each document should be updated as new information becomes available, with team members assigned to document maintenance.

---

This specification will guide the efficient setup, tracking, and documentation within the Anti-Hate repository, ensuring clarity and smooth collaboration.


