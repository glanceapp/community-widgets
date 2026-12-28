# SupaBird scheduled posts

Your next scheduled [SupaBird](https://supabird.io) posts: time, networks and the first line of each. Read-only: the widget only lists posts, it never posts, schedules or changes anything.

![](preview.png)

```yaml
- type: custom-api
  title: SupaBird scheduled posts
  title-url: https://x.supabird.io
  cache: 10m
  url: https://api.supabird.io/v1/posts/scheduled?limit=100
  headers:
    Authorization: Bearer ${SUPABIRD_API_KEY}
    Accept: application/json
  template: |
    {{ $status := .Response.StatusCode }}
    {{ if eq $status 401 }}
      <p class="color-negative">SupaBird did not accept the API key. Check SUPABIRD_API_KEY.</p>
    {{ else if eq $status 402 }}
      <p class="color-negative">The SupaBird API needs a Pro or trial account.</p>
    {{ else if eq $status 429 }}
      <p class="color-subdue">SupaBird rate limit reached. It will try again later.</p>
    {{ else if ne $status 200 }}
      <p class="color-negative">SupaBird is unavailable (HTTP {{ $status }}).</p>
    {{ else if eq (len (.JSON.Array "data")) 0 }}
      <p class="color-subdue">Nothing is scheduled.</p>
    {{ else }}
      <ul class="list list-gap-14 collapsible-container" data-collapse-after="5">
      {{ range sortByString "scheduled_at" "asc" (.JSON.Array "data") }}
        {{ $at := parseTime "rfc3339" (.String "scheduled_at") }}
        {{ $text := findMatch "^[^\r\n]*" (trimSpace (.String "text")) }}
        <li>
          <div class="flex justify-between gap-10 size-h6">
            <div class="shrink-0">
              {{ if .String "scheduled_at" }}
                <span class="color-primary" {{ toRelativeTime $at }}></span>
                <span class="color-subdue">· {{ $at.Local.Format "Mon 2 Jan 15:04" }}</span>
              {{ else }}
                <span class="color-subdue">No time set</span>
              {{ end }}
            </div>
            <div class="color-subdue text-truncate">
              {{- range $i, $n := .Array "networks" }}{{ if $i }}, {{ end }}
                {{- $name := $n.String "" }}
                {{- if eq $name "x" }}X{{ else if eq $name "linkedin" }}LinkedIn{{ else if eq $name "threads" }}Threads{{ else if eq $name "bluesky" }}Bluesky{{ else if eq $name "instagram" }}Instagram{{ else if eq $name "tiktok" }}TikTok{{ else if eq $name "facebook" }}Facebook{{ else }}{{ $name }}{{ end }}
              {{- end -}}
            </div>
          </div>
          <div class="color-highlight text-truncate">{{ if $text }}{{ $text }}{{ else }}(no text){{ end }}</div>
          {{ if or (eq (.String "kind") "repost") (eq (.String "status") "scheduled_not_confirmed") (.String "social_set.name") }}
            <div class="size-h6 color-subdue text-truncate">
              {{- if .String "social_set.name" }}{{ .String "social_set.name" }} {{ end }}
              {{- if eq (.String "kind") "repost" }}· repost {{ end }}
              {{- if eq (.String "status") "scheduled_not_confirmed" }}· not confirmed in SupaBird{{ end -}}
            </div>
          {{ end }}
        </li>
      {{ end }}
      </ul>
      {{ if .JSON.Bool "has_more" }}
        <p class="size-h6 color-subdue margin-top-10">Only your 100 most recently created posts are read.</p>
      {{ end }}
    {{ end }}
```

## Environment variables

- `SUPABIRD_API_KEY` - create it in SupaBird under [Profile → API & Apps](https://x.supabird.io/dashboard?tab=account&view=api)

SupaBird is a paid app with a free trial; there is no free plan. The API needs a Pro or trial account.

## Notes

- Times are shown in the timezone of the Glance process. In Docker, set `TZ` (for example `TZ=Europe/Berlin`), otherwise they are in UTC.
- With several social sets, every set's posts are listed with the set's name. To show one set, add `&social_set=NAME` to the end of `url`.
- The widget reads up to 100 scheduled posts, shows 5 and folds the rest.
