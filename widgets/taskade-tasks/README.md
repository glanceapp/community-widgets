![](preview.png)

```yaml
- type: custom-api
  title: Taskade Tasks
  title-url: https://www.taskade.com/d/${TASKADE_PROJECT_ID}
  cache: 5m
  url: https://www.taskade.com/api/v1/projects/${TASKADE_PROJECT_ID}/tasks
  parameters:
    limit: 1000
  headers:
    Authorization: Bearer ${TASKADE_TOKEN}
    Accept: application/json
  template: |
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Could not load tasks: {{ .Response.Status }}</p>
    {{ else }}
      {{/* $chain holds the ids from the project root to the current row, each after a ">" */}}
      {{ $chain := printf ">%s" (.JSON.String "items.0.id") }}
      {{ $open := 0 }}
      <ul class="list list-gap-10 collapsible-container" data-collapse-after="7">
        {{ range .JSON.Array "items" }}
          {{ if .Exists "parentId" }}
            {{ $parent := replaceMatches (printf "^(.*>%s).*$" (.String "parentId")) "$1" $chain }}
            {{ $chain = printf "%s>%s" $parent (.String "id") }}
            {{ if and (not (.Bool "completed")) (ne (trimSpace (.String "text")) "") }}
              {{ $open = add $open 1 }}
              {{ $depth := sub (len (replaceMatches "[^>]" "" $chain)) 2 }}
              <li class="flex items-center gap-10" style="padding-left: {{ mul $depth 2 }}rem;">
                <span class="color-subdue shrink-0" style="width: 1.4rem; height: 1.4rem; border: 2px solid currentColor; border-radius: 50%;"></span>
                <a class="color-highlight" href="https://www.taskade.com/d/${TASKADE_PROJECT_ID}" target="_blank" rel="noreferrer">{{ .String "text" }}</a>
              </li>
            {{ end }}
          {{ end }}
        {{ end }}
      </ul>
      {{ if .JSON.Bool "hasMore" }}
        <p class="color-subdue size-h6 margin-top-10">Open tasks from the first 1000 rows</p>
      {{ else if eq $open 0 }}
        <p class="color-subdue">No open tasks</p>
      {{ end }}
    {{ end }}
```

## Environment Variables

- `TASKADE_TOKEN` - Your Taskade personal access token (it starts with `tskdp_`). Create one in [Taskade Settings > API](https://www.taskade.com/settings/api).
- `TASKADE_PROJECT_ID` - The id of the project to show. It is the part after `/d/` in the project URL, for example `https://www.taskade.com/d/<project-id>`.

## Features

- Lists the open tasks of one Taskade project
- Hides completed tasks, blank rows and the project title
- Indents subtasks by their depth in the project tree
- Click a task or the widget title to open the project in Taskade
- Collapsible list (shows the first 7 tasks, click to expand)

## Setup

1. Create a personal access token in [Taskade Settings > API](https://www.taskade.com/settings/api)
2. Open the project in Taskade and copy the id after `/d/` in its URL
3. Add both values to your Glance .env:
   ```
   TASKADE_TOKEN=your-token-here
   TASKADE_PROJECT_ID=your-project-id
   ```
4. Add this widget to your Glance dashboard configuration, and set `title` to the name of your project if you like

## Notes

- The widget refreshes every 5 minutes. The Taskade API allows 40 requests per 60 seconds for each IP address, so keep `cache` at 1m or more
- The widget makes one request to the Taskade REST API v1 (`GET /api/v1/projects/{projectId}/tasks`) and reads the first 1000 rows of the project. If the project has more rows, the widget says so. See the [API documentation](https://www.taskade.com/api/documentation/v1)
- The request runs on the Glance server, so the token is not sent to the browser
