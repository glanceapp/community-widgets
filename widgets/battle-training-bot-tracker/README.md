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
    recent: 5        # finished public-ladder sets to list, 0 hides the list
    show-time: true  # show how long ago each set finished
  template: |
    {{ $recent := .Options.IntOr "recent" 5 }}
    {{ $showTime := .Options.BoolOr "show-time" true }}
    {{ if eq .Response.StatusCode 404 }}
      <p class="color-negative">Bot "${BATTLE_TRAINING_BOT}" not found on battle.training.</p>
    {{ else if ne .Response.StatusCode 200 }}
      <p class="color-negative">battle.training returned HTTP {{ .Response.StatusCode }}.</p>
    {{ else }}
      {{ $bot := .JSON.String "name" }}
      {{ $armor := .JSON.Get "theaters.armor" }}
      {{ $sets := .JSON.Array "matches" }}

      <div class="flex justify-between items-center">
        <a class="color-highlight size-h3" href="https://battle.training/bots/{{ $bot }}">{{ $bot }}</a>
        {{ if $armor.Exists "rank" }}
          <span class="color-primary">#{{ $armor.Int "rank" }} <span class="color-subdue">/ {{ $armor.Int "of" }}</span></span>
        {{ else }}
          <span class="color-subdue">unranked</span>
        {{ end }}
      </div>
      {{ if $armor.Exists "rating" }}
        <div class="flex justify-between size-h5">
          <span>Rating {{ $armor.Int "rating" }} <span class="color-subdue">&plusmn;{{ $armor.Int "rd" }}</span></span>
          <span class="color-subdue">{{ $armor.Int "wins" }}W {{ $armor.Int "draws" }}D {{ $armor.Int "losses" }}L</span>
        </div>
      {{ end }}

      {{/* Recent form: results of the last 10 finished sets, oldest on the left, plus the rating change over them. */}}
      {{ $form := "" }}
      {{ $n := 0 }}
      {{ $newest := 0 }}
      {{ $oldest := 0 }}
      {{ range $sets }}
        {{ if and (lt $n 10) (eq (.String "status") "done") (eq (.String "ladder") "public") (.Exists "winner") }}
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
            {{ if and (lt $shown $recent) (eq (.String "status") "done") (eq (.String "ladder") "public") }}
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
              <li class="flex justify-between items-center">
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
        {{ if eq $shown 0 }}<p class="size-h6 color-subdue margin-top-10">No finished ladder sets yet.</p>{{ end }}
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
| `recent` | `5` | Number of finished public-ladder sets to list. `0` hides the list. |
| `show-time` | `true` | Show how long ago each set finished. |

The "Last N" line shows the results of up to the last 10 sets, oldest on the left, and the rating change over those sets. The score next to each opponent is from this bot's side. If the bot is not on the Armor ladder (for example a house bot), the rank and rating are replaced by "unranked". An unknown bot name shows a short message instead of an error.
