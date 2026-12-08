# Checkmate widget

This widget allows you to show your [Checkmate](https://checkmate.so) sensors on your dashboard.

![Checkmate widget preview](./screenshot.png)

### Required environment variable:
- `CHECKMATE_URL` = Your Checkmate server URL (without trailing /)
- `CHECKMATE_STATUS_PAGE` = The name of your status page

```yaml
- type: custom-api
  title: Checkmate
  title-url: ${CHECKMATE_URL}
  url: ${CHECKMATE_URL}/api/v1/status-page/${CHECKMATE_STATUS_PAGE}
  parameters:
    type: uptime
    range: latest
  cache: 2m
  template: |
    {{ if not (.JSON.Exists "data.monitors") }}
    <p class="color-negative">Error reading response</p>
    {{ else if eq (len (.JSON.Array "data.monitors")) 0 }}
    <p>No monitors found</p>
    {{ else }}

    <ul class="dynamic-columns list-gap-8">
      {{ range .JSON.Array "data.monitors" }}
      {{ $id := .String "id" }}
      {{ $status := .String "status" }}
      {{ $checks := .Array "recentChecks" }}
      <div class="flex items-center gap-12">
        <a class="size-title-dynamic color-highlight text-truncate block grow" href="${CHECKMATE_URL}/uptime/{{ $id }}"
          target="_blank" rel="noreferrer">
          {{ .String "name" }} </a>

        {{ if eq $status "up" }}
          {{ if gt (len $checks) 0 }}
            {{ $latest := index (sortByTime "createdAt" "rfc3339" "desc" $checks) 0 }}
            {{ if $latest.Exists "responseTime" }}<div>{{ $latest.Int "responseTime" }}ms</div>{{ end }}
          {{ end }}
          <div class="monitor-site-status-icon-compact" title="OK">
            <svg fill="var(--color-positive)" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
              <path fill-rule="evenodd"
                d="M10 18a8 8 0 1 0 0-16 8 8 0 0 0 0 16Zm3.857-9.809a.75.75 0 0 0-1.214-.882l-3.483 4.79-1.88-1.88a.75.75 0 1 0-1.06 1.061l2.5 2.5a.75.75 0 0 0 1.137-.089l4-5.5Z"
                clip-rule="evenodd"></path>
            </svg>
          </div>
        {{ else if or (eq $status "down") (eq $status "breached") }}
          <div><span class="color-negative">{{ if eq $status "breached" }}BREACHED{{ else }}DOWN{{ end }}</span></div>
          <div class="monitor-site-status-icon-compact" title="{{ $status }}">
            <svg fill="var(--color-negative)" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
              <path fill-rule="evenodd"
                d="M8.485 2.495c.673-1.167 2.357-1.167 3.03 0l6.28 10.875c.673 1.167-.17 2.625-1.516 2.625H3.72c-1.347 0-2.189-1.458-1.515-2.625L8.485 2.495ZM10 5a.75.75 0 0 1 .75.75v3.5a.75.75 0 0 1-1.5 0v-3.5A.75.75 0 0 1 10 5Zm0 9a1 1 0 1 0 0-2 1 1 0 0 0 0 2Z"
                clip-rule="evenodd"></path>
            </svg>
          </div>
        {{ else }}
          <div><span class="color-subdue">{{ if $status }}{{ $status }}{{ else }}No data{{ end }}</span></div>
          <div class="monitor-site-status-icon-compact" title="{{ if $status }}{{ $status }}{{ else }}No data available{{ end }}">
            <svg fill="var(--color-text-subdue)" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20">
              <path d="M10 18a8 8 0 1 1 0-16 8 8 0 0 1 0 16zm0-2a6 6 0 1 0 0-12 6 6 0 0 0 0 12zm-.75-8a.75.75 0 0 1 1.5 0v3a.75.75 0 0 1-1.5 0V8zm.75 5a1 1 0 1 1 0 2 1 1 0 0 1 0-2z"/>
            </svg>
          </div>
        {{ end }}
      </div>
      {{ end }}
    </ul>
    {{ end }}

```