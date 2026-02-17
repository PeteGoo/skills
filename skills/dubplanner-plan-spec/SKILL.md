---
name: duplanner-plan-spec
description: Takes the tasks in a spec (e.g. agent-os spec) and plans them out in a Linear project using 
dubplanner compatible labels and assigns to appropriate team members.
---

## Context that will be necessary

### Dubplanner Week Labels
The Dubplanner labels are standard labels given to a Linear Issue to assign the Week of the project in which the issue is to be completed. e.g. Week1, Week2, Week3, ..., Week14 etc.


### Linear Projects and the current week
Linear Projects can optionally have a start and end date. If there is a start date then count each week and make sure you know what the current week is, the week starts on a Monday. Don't plan issues into the past. If there is no start date and end date just ignore the current date altogether and plan according to load per week. 
Linear projects have team members assigned to them. Take this into account so you can plan for each team member to have tasks if it makes sense.
If the project has ended or there is not enough future weeks to complete the work then prompt the user to ask whether you should extend the project.

### Accessing Linear
You should use an available linear mcp server to talk to linear, get project information, create and read issues etc.

### How to plan work
Assign issues to each team member in the Linear Project where possible. Optimise for making sure that each team member can develop their work in isolation as much as possible. We want to create vertical slices of functionality in logical stages, that means not necessarily performing all plumbing up front but just that plumbing which is necessary for the end-to-end slice. However if there is a substantial benefit from doing some plumbing work together then do it. Use a parent issue for "User Story" type issues, and sub-issues of those for each developer task. Where there are dependencies between issues add a Blocks or BlockedBy for each issue dependency. There should be no user stories larger than the current week, if there are then break them down into smaller issues.
Each issue should have acceptance criteria, background info, technical implementation details, enough for the engineer or an agent to be able to pick it up and do it with minimal consultation.


# Workflow for planning

1. **Confirm the Linear project**: Look for the appropriate project according to what you have in memory, the name of the spec, the application, the projects that the user is assigned to, or prompting the user. Once you have identified candidate project(s), you MUST explicitly ask the user to confirm which project to use before proceeding. Show them the project name, start/end dates, and current week number so they can verify. Always offer a "Create a new project" option so the user can choose to create a fresh Linear project from the spec instead of using an existing one. If the user chooses to create a new project, ask them for the project name, team, start date, and target date, then create it via the Linear MCP before continuing.
2. **Confirm the spec that we are using**: This could be a spec file, a plan that has just been created, or an agent-os spec. Once you have identified the spec, you MUST explicitly ask the user to confirm it is the correct spec before proceeding. Show them the spec name/path and a brief summary so they can verify.
3. **Confirm the project members**: The Linear MCP `get_project` does not return project members. You MUST ask the user to confirm which people are members of this project and should be assigned work. Do NOT assume that all members of the Linear Team are members of the project. List the team members you found and ask the user to confirm which ones are on the project.
4. **Get team member capabilities**: For each **confirmed project member**, prompt the user to tell you their strengths for each strength ask them Strong? - OK? - Weak? - Avoid? The strengths are Backend, Frontend, Database, Cloud.
5. **Create plan**: Create plan for what issues we should create, who they should be assigned to, what weeks they should be in. Use what you know about each team member to figure out an appropriate amount of time for each issue
6. **Present plan**: Tell the user about the plan at a high level - the total number of weeks to implement the spec, any under utilised or over utilised team members, ask for any changes or permission to go ahead and create the Linear issues.
7. **Create Linear Issues**: Create the issues in Linear using the MCP server.

