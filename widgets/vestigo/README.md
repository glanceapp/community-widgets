![](preview.png)

A dashboard card for [Vestigo](https://charleschuckcharlie.com/vestigo), a self-hosted game tracker that collects play time from Steam, Xbox, PlayStation, Nintendo and more. It shows:

- hours played today, in the last 7 days and this year, and your current streak of days played
- the last 7 days as bars, with Vestigo's one-line summary of the week
- the game you're playing now (or the one you played most this week), with Vestigo's finish estimate when it has one
- the other games you've played lately, with their total hours and when you last played them

It reads one request, `GET /api/v1/glance`, which Vestigo keeps small for widgets. A read-only token is enough, and the widget never changes anything in Vestigo.

```yaml
- type: custom-api
  title: Vestigo
  title-url: ${VESTIGO_URL}
  url: ${VESTIGO_URL}/api/v1/glance
  headers:
    Accept: application/json
    Authorization: Bearer ${VESTIGO_TOKEN}
  cache: 10m
  options:
    game-count: 4
  template: |
    {{ define "vestigo-hours" }}{{ if lt . 600 }}{{ printf "%.1f" (div (toFloat .) 60) }}{{ else }}{{ formatNumber (toInt (add (div (toFloat .) 60) 0.5)) }}{{ end }}h{{ end }}

    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Vestigo answered {{ .Response.Status }}. Check VESTIGO_URL and VESTIGO_TOKEN.</p>
    {{ else }}
      <div class="flex justify-between text-center">
        <div>
          <div class="color-highlight size-h3">{{ template "vestigo-hours" (.JSON.Int "today.minutes") }}</div>
          <div class="size-h6 uppercase">Today</div>
        </div>
        <div>
          <div class="color-highlight size-h3">{{ template "vestigo-hours" (.JSON.Int "week.minutes") }}</div>
          <div class="size-h6 uppercase">7 days</div>
        </div>
        <div>
          <div class="color-highlight size-h3">{{ .JSON.Int "streak.current" }}d</div>
          <div class="size-h6 uppercase">Streak</div>
        </div>
        <div>
          <div class="color-highlight size-h3">{{ template "vestigo-hours" (.JSON.Int "year.minutes") }}</div>
          <div class="size-h6 uppercase">{{ .JSON.Int "year.year" }}</div>
        </div>
      </div>

      {{ $most := 1 }}
      {{ range .JSON.Array "week.days" }}{{ if gt (.Int "minutes") $most }}{{ $most = .Int "minutes" }}{{ end }}{{ end }}
      <div class="flex gap-5 margin-top-15">
        {{ range .JSON.Array "week.days" }}
          <div class="flex-1 text-center" title="{{ .String "day" }}: {{ template "vestigo-hours" (.Int "minutes") }}">
            <div class="flex items-end" style="height: 3.5rem;">
              <div style="width: 100%; height: {{ printf "%.0f" (div (mul (toFloat (.Int "minutes")) 100) (toFloat $most)) }}%; min-height: 2px; border-radius: 3px; background: var(--color-primary);"></div>
            </div>
            <div class="size-h6 color-subdue margin-top-5">{{ .String "day" | parseTime "DateOnly" | formatTime "Mon" }}</div>
          </div>
        {{ end }}
      </div>
      {{ if .JSON.String "week.text" }}
        <p class="size-h6 color-subdue margin-top-10">{{ .JSON.String "week.text" }}</p>
      {{ end }}

      {{ if .JSON.Exists "playing.title" }}
        <div class="flex gap-15 items-center margin-top-15">
          <div class="shrink-0" style="width: 4rem; aspect-ratio: 3 / 4; overflow: hidden; border-radius: var(--border-radius); background: var(--color-widget-background-highlight);">
            {{ if .JSON.String "playing.cover" }}
              <img src="{{ .JSON.String "playing.cover" }}" alt="" loading="lazy" onerror="this.remove()" style="display: block; width: 100%; height: 100%; object-fit: cover;">
            {{ end }}
          </div>
          <div class="min-width-0">
            <div class="size-h6 uppercase color-subdue">{{ if .JSON.Bool "playing.live" }}Playing now{{ else }}Most played this week{{ end }}</div>
            <div class="size-h3 color-highlight text-truncate">{{ .JSON.String "playing.title" }}</div>
            <div class="size-h6">{{ template "vestigo-hours" (.JSON.Int "playing.week_minutes") }} in the last 7 days</div>
            {{ if .JSON.Exists "playing.forecast.text" }}
              <div class="size-h6 color-subdue">{{ .JSON.String "playing.forecast.text" }}</div>
            {{ end }}
          </div>
        </div>
      {{ end }}

      {{ $count := .Options.IntOr "game-count" 4 }}
      {{ $playing := .JSON.Int "playing.game_id" }}
      {{ $shown := 0 }}
      {{ $today := .JSON.String "day" }}
      <ul class="list list-gap-10 margin-top-15">
        {{ range .JSON.Array "games" }}
          {{ if and (lt $shown $count) (ne (.Int "game_id") $playing) }}
            {{ $shown = add $shown 1 }}
            <li class="flex gap-10 items-center">
              <div class="shrink-0" style="width: 2.4rem; aspect-ratio: 3 / 4; overflow: hidden; border-radius: var(--border-radius); background: var(--color-widget-background-highlight);">
                {{ if .String "cover" }}
                  <img src="{{ .String "cover" }}" alt="" loading="lazy" onerror="this.remove()" style="display: block; width: 100%; height: 100%; object-fit: cover;">
                {{ end }}
              </div>
              <div class="min-width-0 grow">
                <div class="color-highlight text-truncate">{{ .String "title" }}</div>
                <div class="size-h6 color-subdue">{{ template "vestigo-hours" (.Int "total_minutes") }} total</div>
              </div>
              {{ if eq (.String "last_day") $today }}
                <div class="size-h6 color-subdue shrink-0">today</div>
              {{ else }}
                <div class="size-h6 color-subdue shrink-0" {{ .String "last_day" | parseLocalTime "DateOnly" | toRelativeTime }}></div>
              {{ end }}
            </li>
          {{ end }}
        {{ end }}
      </ul>
    {{ end }}
```

## Environment variables

- `VESTIGO_URL` - The address of your Vestigo server, without a trailing slash, e.g. `http://192.168.1.10:7720` or `https://vestigo.example.com`.
- `VESTIGO_TOKEN` - An API token. In Vestigo, open **Settings**, then **API tokens & TV**, choose **New token** and turn on **Read only**. If your Vestigo has no password, any value works.

## Options

- `game-count` - How many recently played games to list under the current game (default `4`).

## Notes

- Needs Vestigo 1.0 or later running as a server. Vestigo's phone-only mode has no server for Glance to read.
- Covers come from the stores and IGDB, so the browser showing Glance needs internet access to load them. A game without a cover, or whose cover doesn't load, gets an empty tile so the list stays lined up.
- It works in both small and full columns.
