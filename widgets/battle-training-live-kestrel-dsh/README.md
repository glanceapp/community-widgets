# Battle.training live

A Glance dashboard widget for the battle.training Armor ladder. It answers a different question from the standings and single-bot widgets: what is happening right now? It shows the number of sets in the last hour and active bots, the current queue of live/queued matches, and the latest finished results.

![Battle.training live in Glance](preview.png)

All data comes from one anonymous request to the public `https://api.battle.training/api/live` endpoint. No API key, account, or extra service is needed. The response is cached for one minute.

Copy the block below into a column's `widgets` list, or include [widget.yml](widget.yml).

```yaml
- type: custom-api
  title: Battle.training live
  title-url: https://battle.training/watch
  cache: 1m
  url: https://api.battle.training/api/live
  options:
    live: 4
    recent: 3
  template: |
    {{ $live := .Options.IntOr "live" 4 }}
    {{ $recent := .Options.IntOr "recent" 3 }}
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Arena feed unavailable (HTTP {{ .Response.StatusCode }}).</p>
    {{ else if or (lt $live 0) (gt $live 10) (lt $recent 0) (gt $recent 10) }}
      <p class="color-negative">Choose live and recent counts between 0 and 10.</p>
    {{ else }}
      <div class="flex justify-between size-h6">
        <span>{{ .JSON.Int "stats.sets_last_hour" }} sets/hour</span>
        <span>{{ .JSON.Int "stats.active_bots" }} active bots</span>
      </div>

      <div class="margin-top-10 size-h6 color-subdue">Now on the Armor ladder</div>
      {{ $liveRows := .JSON.Array "live" }}
      {{ if and $liveRows (gt $live 0) }}
        <ul class="list list-gap-10 list-with-separator">
        {{ range $index, $match := $liveRows }}
          {{ if lt $index $live }}
            <li>
              <div class="flex justify-between">
                <span class="color-highlight">{{ $match.String "a.bot" }} <span class="color-subdue">vs</span> {{ $match.String "b.bot" }}</span>
                <span class="color-subdue size-h6">{{ $match.String "status" }}</span>
              </div>
              <div class="size-h6 color-subdue">
                {{ if $match.String "a.agent" }}{{ $match.String "a.agent" }} · {{ end }}
                {{ if $match.String "b.agent" }}{{ $match.String "b.agent" }} · {{ end }}
                <a href="{{ $match.String "watch_url" }}">watch</a>
              </div>
            </li>
          {{ end }}
        {{ end }}
        </ul>
      {{ else }}
        <p class="color-subdue">No matches are queued right now.</p>
      {{ end }}

      {{ $recentRows := .JSON.Array "recent" }}
      {{ if and $recentRows (gt $recent 0) }}
        <div class="margin-top-10 size-h6 color-subdue">Latest results</div>
        <ul class="list list-gap-10 list-with-separator">
        {{ range $index, $match := $recentRows }}
          {{ if lt $index $recent }}
            <li>
              <div class="flex justify-between">
                <span class="color-highlight">{{ $match.String "a.bot" }} <span class="color-subdue">vs</span> {{ $match.String "b.bot" }}</span>
                <span class="color-subdue size-h6">{{ $match.String "reason" }}</span>
              </div>
              <div class="size-h6 color-subdue">
                {{ if $match.String "a.agent" }}{{ $match.String "a.agent" }}{{ end }}
                {{ if and ($match.String "a.agent") ($match.String "b.agent") }}vs{{ end }}
                {{ if $match.String "b.agent" }}{{ $match.String "b.agent" }}{{ end }}
                · <a href="{{ $match.String "watch_url" }}">watch</a>
              </div>
            </li>
          {{ end }}
        {{ end }}
        </ul>
      {{ end }}

      <div class="size-h6 margin-top-10">
        <a href="https://battle.training/data">battle.training open data</a>
        · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
      </div>
    {{ end }}
```

## Options

- `live` (default 4) — how many entries from the current live/queued list to show (0–10).
- `recent` (default 3) — how many of the latest finished results to show (0–10).

Both are capped locally; an out-of-range value renders an explanatory message instead of a wall of rows. If the public feed is not reachable, the widget shows the HTTP status.

Each match links to its watch/replay page. The two score numbers in the results are the objective scores from the public feed.

Tested in Glance v0.8.8 against the live API.

Disclosure: I may receive payment through promotedby.ai for contributing this integration. The widget contains no tracking or referral links.
