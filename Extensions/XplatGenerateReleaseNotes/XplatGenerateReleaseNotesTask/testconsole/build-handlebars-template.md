# Notes for build 
**Build Number**: {{buildDetails.id}}
**Build Trigger PR Number**: {{lookup buildDetails.triggerInfo 'pr.number'}} 


# DEBUG
Aantal workItems = {{workItems.length}}

{{#forEach workItems}}
* {{this.id}} — {{lookup this.fields "System.WorkItemType"}} — {{lookup this.fields "System.Title"}}
{{/forEach}}


## Nieuwe functionaliteiten

# User Stories test 2
{{#forEach workItems}}
  {{#if (eq (lookup this.fields "System.WorkItemType") "User Story")}}
    {{#if isFirst}}## Associated Work Items (User Stories){{/if}}

* **{{this.id}}**  {{lookup this.fields "System.Title"}}
  - **WIT** {{lookup this.fields "System.WorkItemType"}}
  - **Tags** {{lookup this.fields "System.Tags"}}
  - **Summary** {{lookup this.fields "Custom.SummaryForReleaseNotes"}}
  {{/if}}
{{/forEach}}

# Bugs test 2
{{#forEach workItems}}
  {{#if (eq (lookup this.fields "System.WorkItemType") "Bug")}}
    {{#if isFirst}}## Associated Work Items (Bugs){{/if}}

* **{{this.id}}**  {{lookup this.fields "System.Title"}}
  - **WIT** {{lookup this.fields "System.WorkItemType"}}
  - **Tags** {{lookup this.fields "System.Tags"}}
  {{/if}}
{{/forEach}}