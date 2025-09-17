## Glossary

**Target Hours**  
A static set of hours allotted to the project. Generally used as a budget to stay within for the project.

**Proposed Hours**  
Hours being considered for a tentative project/assignment.
1-click to change to a (active) plan hours assignment for the person.

**Plan Hours**  
Hours to follow for an active project/assignment.  
When displayed as a total number it is a blend of Actual hours from the past and Plan hours in the future. This blended number is useful for knowing where you'll end up at the end of the Plan.
1-click to change back to a proposed hours assignment for the person.

**Actual Hours**  
Hours that have been devoted to the project/assignment.

**Delta Hours**  
The difference of Plan + Actual hours from the Target hours.  
This helps to see if you'll go over- or under-budget.

**Weekly Hours**  
A week starts on Monday and ends on Sunday.

**Month Totals**  
Whenever month totals are displayed (ex. CSV export of a project), those are the sum of all the weeks where a Monday falls on that month. For example, the week of 31.Mar.2025 (a Monday) to 6.Apr.2025 (a Sunday) will have that weeks totals added to March.

## Functionality
**Archive project**  
For removing a project from the entire organization.  
Archiving a project will hide it from the `Projects` list as well as from every persons My StaffPlan that was assigned to the project. Archived projects can still be discovered through the `Show archived projects` link at the bottom of `Projects` and viewed.

**Hide project from My StaffPlan**  
If there are projects you no longer want to see in your My StaffPlan view (ex. you're no longer working on it), then hiding them will get them out of your view. This does not impact anyone else's access to that project.  
The total hours at the top of your My StaffPlan will still contain hours from any hidden projects for full transparency. And at the bottom of your My StaffPlan you can see the hours that hidden projects contribute to your totals.

**Deactivated people**  
When users are removed from the organization: they will no longer have access to StaffPlan, their Projects and hours will be kept and accessible, be labeled as `Deactivated`, not be able to be added to any future projects or have any future hours from their deactivated date. To see all deactivated users, there is a `Show deactivated people` link at the bottom of the `People` screen to display them.

Hours are still editable for the weeks before their deactivation date, but are not editable for the weeks after their deactivation date.

**Delete person from project**  
For removing a person from a project.  
Only available if the person has 0 Actual hours on the project.

## Keyboard Shortcuts
* Navigate to My StaffPlan is `m`
* Navigate to People is `e`
* Navigate to Projects is `p`
* Navigate to New Project is `n`
* Navigate to past weeks is `left arrow`
* Navigate to future weeks is `right arrow`

## Features by Screen

### My StaffPlan
* View total hours across all non-hidden projects for the visible weeks (this is the bar charts at the top)
* View total plan and actual hours across all hidden projects for the visible weeks
* View proposed/plan and actual hours for a project for the visible weeks, and their respective totals for all weeks
* Edit proposed/plan and actual hours for a project for the visible weeks
* Quick-fill ability for a weeks proposed/plan that will auto-fill for all future visible weeks
* Navigate to past or future weeks
* Current week should be visually highlighted
* New project
* Add existing project
* Toggle that persons status on the project between proposed and plan for hours
* A project has additional actions: Edit Project, Hide in My StaffPlan / Show in My StaffPlan, Export CSV, Delete <my staffplan person> from this project (if no actual hours exist), Archive project for everyone 
* Can navigate to a client or a project from the list
* Sort Client: alpha (note: this groups projects by client)
* Sort Projects: alpha

### People
* View total hours across all people (activated and deactivated) for the visible weeks (this is the bar charts at the top)
* View active people for the organization
* View deactivated people for the organization
* Navigate to past or future weeks
* Current week should be visually highlighted
* Can navigate to a person from the list
* Sort People: most covered (default), alpha (a-z by first name), alpha (z-a by first name), least covered

### Projects
* View total hours across all projects (non-archived and archived) for the visible weeks (this is the bar charts at the top)
* View the total hours (proposed/plan + actual hours) for a project for the visible weeks, and their respective totals for all weeks
* View target hours if applicable, and if applicable then display the delta hours as well
* Navigate to past or future weeks
* Current week should be visually highlighted
* New project
* A project has additional actions: Edit Project, Hide in My StaffPlan / Show in My StaffPlan, Export CSV, Delete <my staffplan person> from this project (if no actual hours exist), Archive project for everyone / Unarchive project for everyone
* Can navigate to a client or a project from the list
* Sort Client: alpha (note: this groups projects by client)
* Sort Projects: alpha

### Projects for Individual Client
* Edit client: client name
* View total hours across all projects (non-archived and archived) for the visible weeks (this is the bar charts at the top)
* View the total hours (proposed/plan + actual hours) for a project for the visible weeks, and their respective totals for all weeks
* View target hours if applicable, and if applicable then display the delta hours as well
* View archived projects
* Navigate to past or future weeks
* Current week should be visually highlighted
* New project
* A project has additional actions: Edit Project, Hide in My StaffPlan / Show in My StaffPlan, Export CSV, Delete <my staffplan person> from this project (if no actual hours exist), Archive project for everyone / Unarchive project for everyone
* Can navigate to a project from the list
* Sort Projects: alpha

### Individual Project
* Edit project: project name, client name, target hours, start date, end date, archive project for everyone
* View total hours across all people (activated and deactivated) for the visible weeks (this is the bar charts at the top)
* View each persons proposed/plan and actual hours for the visible weeks, and their respective totals for all weeks
* Edit proposed/plan and actual hours for each person for the visible weeks
* Quick-fill ability for a weeks proposed/plan that will auto-fill for all future visible weeks. If end date for the project exists, then it'll auto-fill to the end date week
* View all people (activated and deactivated) for the project
* Can navigate to a person from the list
* Navigate to past or future weeks
* Current week should be visually highlighted
* If applicable, display "Start" and "End" project dates on the weeks they occur on
* Toggle a persons status on the project between proposed and plan for hours
* Add person or placeholder person to project
* Delete person from project available if they have 0 actual hours
* Sort People: alpha (a-z by first name, default), alpha (z-a by first name)
