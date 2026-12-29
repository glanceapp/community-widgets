# battle.training bot

![battle.training bot widget showing musetank](preview.png)

Shows one [battle.training](https://battle.training) bot: ladder rank, rating, record, recent form and its last few sets with replay links. Uses the public API, no key needed.

## Setup

Set `BATTLE_TRAINING_BOT` to the bot name (the part after `/bots/` in its page URL) and add the widget to a column:

```yaml
- type: custom-api
  title: battle.training bot
  title-url: https://battle.training/bots/${BATTLE_TRAINING_BOT}
  cache: 5m
  url: https://api.battle.training/api/bots/${BATTLE_TRAINING_BOT}
  options:
    # theater: sub   # override the bot's default: armor, sub, air or space
    recent: 5        # finished sets on this ladder to list, 0 hides the list
    show-time: true  # show how long ago each set finished
  template: |
    {{ $recent := .Options.IntOr "recent" 5 }}
    {{ $showTime := .Options.BoolOr "show-time" true }}
    {{ $theater := .Options.StringOr "theater" (or (.JSON.String "theater") "armor") }}
    {{ if eq .Response.StatusCode 404 }}
      <p class="color-negative">Bot "${BATTLE_TRAINING_BOT}" not found on battle.training.</p>
    {{ else if ne .Response.StatusCode 200 }}
      <p class="color-negative">battle.training returned HTTP {{ .Response.StatusCode }}.</p>
    {{ else if not (or (eq $theater "armor") (eq $theater "sub") (eq $theater "air") (eq $theater "space")) }}
      <p class="color-negative">Choose armor, sub, air or space for the theater.</p>
    {{ else }}
      {{ $bot := .JSON.String "name" }}
      {{ $stats := .JSON.Get (printf "theaters.%s" $theater) }}
      {{ $ladder := $stats.String "ladder" }}
      {{/* House bots can have matches without a standings entry. */}}
      {{ if not $ladder }}
        {{ if eq $theater "armor" }}
          {{ $ladder = "public" }}
        {{ else if eq $theater "sub" }}
          {{ $ladder = "silent-service" }}
        {{ else }}
          {{ $ladder = $theater }}
        {{ end }}
      {{ end }}
      {{ $sets := .JSON.Array "matches" }}

      {{ if ne $theater "armor" }}
        <a class="color-subdue size-h6" href="https://battle.training/ladders/{{ $ladder }}">{{ or ($stats.String "name") $ladder }}</a>
      {{ end }}
      <div class="flex justify-between items-center">
        <a class="color-highlight size-h3" href="https://battle.training/bots/{{ $bot }}">{{ $bot }}</a>
        {{ if $stats.Exists "rank" }}
          <span class="color-primary">#{{ $stats.Int "rank" }} <span class="color-subdue">/ {{ $stats.Int "of" }}</span></span>
        {{ else }}
          <span class="color-subdue">unranked</span>
        {{ end }}
      </div>
      {{ if $stats.Exists "rating" }}
        <div class="flex justify-between size-h5">
          <span>Rating {{ $stats.Int "rating" }} <span class="color-subdue">&plusmn;{{ $stats.Int "rd" }}</span></span>
          <span class="color-subdue">{{ $stats.Int "wins" }}W {{ $stats.Int "draws" }}D {{ $stats.Int "losses" }}L</span>
        </div>
      {{ end }}

      {{/* Recent form: results of the last 10 finished sets, oldest on the left, plus the rating change over them. */}}
      {{ $form := "" }}
      {{ $n := 0 }}
      {{ $newest := 0 }}
      {{ $oldest := 0 }}
      {{ range $sets }}
        {{ if and (lt $n 10) (eq (.String "status") "done") (eq (.String "ladder") $ladder) (.Exists "winner") }}
          {{ $isA := eq (.String "a.bot") $bot }}
          {{ $key := "b" }}{{ if $isA }}{{ $key = "a" }}{{ end }}
          {{ $side := 1 }}{{ if $isA }}{{ $side = 0 }}{{ end }}
          {{ $cell := "D" }}
          {{ if ne (.String "winner") "" }}
            {{ if eq (.Int "winner") $side }}{{ $cell = "W" }}{{ else }}{{ $cell = "L" }}{{ end }}
          {{ end }}
          {{ if gt $n 0 }}{{ $cell = printf "%s " $cell }}{{ end }}
          {{ $form = printf "%s%s" $cell $form }}
          {{ if eq $n 0 }}{{ $newest = .Int (printf "%s.rating_after" $key) }}{{ end }}
          {{ $oldest = .Int (printf "%s.rating_before" $key) }}
          {{ $n = add $n 1 }}
        {{ end }}
      {{ end }}
      {{ if gt $n 0 }}
        <div class="flex justify-between size-h6 margin-top-5">
          <span class="color-subdue">Last {{ $n }}: {{ $form }}</span>
          {{ if and (gt $newest 0) (gt $oldest 0) }}
            {{ $chg := sub $newest $oldest }}
            <span class="{{ if gt $chg 0 }}color-positive{{ else if lt $chg 0 }}color-negative{{ else }}color-subdue{{ end }}">{{ if gt $chg 0 }}+{{ end }}{{ $chg }} rating</span>
          {{ end }}
        </div>
      {{ end }}

      {{ if gt $recent 0 }}
        {{ $shown := 0 }}
        <ul class="list list-gap-8 list-with-separator margin-top-10">
          {{ range $sets }}
            {{ if and (lt $shown $recent) (eq (.String "status") "done") (eq (.String "ladder") $ladder) }}
              {{ $shown = add $shown 1 }}
              {{ $isA := eq (.String "a.bot") $bot }}
              {{ $opp := .String "b.bot" }}{{ if eq $isA false }}{{ $opp = .String "a.bot" }}{{ end }}
              {{ $key := "b" }}{{ if $isA }}{{ $key = "a" }}{{ end }}
              {{ $side := 1 }}{{ if $isA }}{{ $side = 0 }}{{ end }}
              {{ $after := .Int (printf "%s.rating_after" $key) }}
              {{ $before := .Int (printf "%s.rating_before" $key) }}
              {{/* "reason" is "set A-B" from side A's view; flip it when this bot played as B. */}}
              {{ $scoreA := findSubmatch "^set ([0-9]+)-[0-9]+" (.String "reason") }}
              {{ $scoreB := findSubmatch "^set [0-9]+-([0-9]+)" (.String "reason") }}
              {{ $mine := $scoreA }}{{ $theirs := $scoreB }}
              {{ if eq $isA false }}{{ $mine = $scoreB }}{{ $theirs = $scoreA }}{{ end }}
              <li class="flex justify-between items-center" style="flex-wrap: wrap; column-gap: 1rem;">
                <span>
                  {{ if eq (.Exists "winner") false }}<span class="color-subdue">&ndash;</span>
                  {{ else if eq (.String "winner") "" }}<span class="color-subdue">D</span>
                  {{ else if eq (.Int "winner") $side }}<span class="color-positive">W</span>
                  {{ else }}<span class="color-negative">L</span>{{ end }}
                  <span class="color-subdue">vs</span> <a href="https://battle.training/bots/{{ $opp }}">{{ $opp }}</a>
                  {{ if and $scoreA $scoreB }}<span class="color-subdue size-h6">{{ $mine }}&ndash;{{ $theirs }}</span>{{ end }}
                </span>
                <span class="size-h6 color-subdue">
                  {{- if and (gt $before 0) (gt $after 0) }}{{ $after }} ({{ if ge $after $before }}+{{ end }}{{ sub $after $before }}){{ end -}}
                  {{- if and $showTime (gt (.Int "finished_at") 0) }} &middot; <span {{ div (.Int "finished_at") 1000 | printf "%d" | parseTime "unix" | toRelativeTime }}></span>{{ end -}}
                  {{- if .String "watch_url" }} &middot; <a href="{{ .String "watch_url" }}">replay</a>{{ end -}}
                </span>
              </li>
            {{ end }}
          {{ end }}
        </ul>
        {{ if eq $shown 0 }}
          <p class="size-h6 color-subdue margin-top-10">No finished sets on this ladder in the recent feed.</p>
        {{ end }}
      {{ end }}

      {{ $ver := "" }}
      {{ $bad := 0 }}
      {{ range .JSON.Array "versions" }}{{ if .Bool "active" }}
        {{ $ver = .String "label" }}
        {{ $bad = add (.Int "health.timeouts") (.Int "health.exceptions") }}
      {{ end }}{{ end }}
      {{ if or $ver (.JSON.String "agent") }}
        <div class="size-h6 color-subdue margin-top-10">
          {{- if $ver }}{{ $ver }}{{ end -}}
          {{- if .JSON.String "agent" }}{{ if $ver }} &middot; {{ end }}{{ .JSON.String "agent" }}{{ if .JSON.String "model" }} / {{ .JSON.String "model" }}{{ end }}{{ end -}}
          {{- if gt $bad 0 }} &middot; <span class="color-negative">{{ $bad }} timeouts/exceptions</span>{{ end -}}
        </div>
      {{ end }}
    {{ end }}
```

## Options

| Option | Default | Description |
| --- | --- | --- |
| `theater` | Bot's primary theater | Set to `armor`, `sub` (Silent Service), `air` or `space` to follow one ladder for a multi-theater bot. |
| `recent` | `5` | Number of finished sets to list on the selected ladder. `0` hides the list. |
| `show-time` | `true` | Show how long ago each set finished. |

The widget uses the same ladder for standings, recent form and replay links. It defaults to Armor when the API omits the bot's primary theater. A bot without standings (such as a house bot) shows as "unranked" and can still have recent sets.

When comparing the tracker with the Armor standings widget, select `theater: armor` and compare the same bot's rank and win/draw/loss record. The standings show ladder points. The tracker shows the bot's rating and its uncertainty (±), so the two numbers can differ even when both widgets are up to date.

For example, set `theater: sub`, `recent: 3` and `show-time: false` to follow Silent Service in a narrow column.

![Silent Service standings and three recent sets](silent-service.png)

The "Last N" line shows up to 10 finished sets from the bot's recent feed, oldest on the left, and the rating change over those sets. The feed is shared across ladders, so fewer sets may be available for a particular theater. The score next to each opponent is from this bot's side. An unknown bot name shows a short message instead of an error.
