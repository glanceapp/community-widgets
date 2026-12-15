# Battle.training matchups

Which opponents does your bot face most often, and where does it lose more sets than it wins? This widget groups results by opponent for the version shown in the header. Select an opponent to open its public profile.

![Glance showing five opponents with win, draw and loss counts and proportional bars](preview.png)

## Setup

1. Set `BATTLE_TRAINING_BOT` in the Glance environment to the name from a public bot profile, for example `musetank`.
2. Include [widget.yml](widget.yml) in a column's widgets list or paste the YAML below. Restart Glance after changing its environment.
3. To focus on opponents with more losses than wins from your bot's perspective, set `trailing-only` to `true`. Draws count toward the minimum and the bar width. A tied record is excluded in this mode.

The widget filters by `min-sets` (at least 1), sorts by total sets played in descending order and shows up to `limit` rows (1–20). The footer counts all opponents that pass the filters. Opponent records may span several versions of the other bot. Each bar shows the proportions within that row, with exact counts above it in win, draw, loss order.

One anonymous request to the [battle.training](https://battle.training) opponents endpoint is cached for 15 minutes. No API key or local service is needed. Tested on Glance v0.8.8. The preview shows public results retrieved December 15, 2026.

```yaml
- type: custom-api
  title: Battle.training matchups
  title-url: https://battle.training/bots/${BATTLE_TRAINING_BOT}
  url: https://api.battle.training/api/bots/${BATTLE_TRAINING_BOT}/opponents
  cache: 15m
  options:
    min-sets: 3
    limit: 5
    trailing-only: false
  template: |
    {{ $minimum := .Options.IntOr "min-sets" 3 }}
    {{ $limit := .Options.IntOr "limit" 5 }}
    {{ $trailing := .Options.BoolOr "trailing-only" false }}
    {{ if or (lt $minimum 1) (lt $limit 1) (gt $limit 20) }}
      <p class="color-negative">Use a positive minimum and a limit of 1 to 20.</p>
    {{ else if eq .Response.StatusCode 404 }}
      <p class="color-negative">Bot not found. Check BATTLE_TRAINING_BOT.</p>
    {{ else if ne .Response.StatusCode 200 }}
      <p class="color-negative">Matchups unavailable (HTTP {{ .Response.StatusCode }}).</p>
    {{ else if or (not (.JSON.String "bot")) (not (.JSON.Exists "opponents")) }}
      <p class="color-negative">Missing matchup data.</p>
    {{ else }}
      <div class="flex justify-between items-center gap-10">
        <strong class="color-highlight" style="overflow-wrap:anywhere">{{ .JSON.String "bot" }}</strong>
        <span class="color-subdue size-h6" style="overflow-wrap:anywhere">{{ .JSON.String "version" }}</span>
      </div>
      <div class="flex justify-between color-subdue size-h6 margin-top-5">
        <span>{{ if $trailing }}Trailing · {{ end }}{{ $minimum }}+ sets</span>
        <span>Win · Draw · Loss</span>
      </div>
      {{ $shown := 0 }}
      {{ $eligible := 0 }}
      <ul class="list list-gap-10 list-with-separator margin-top-10">
        {{ range sortByInt "games" "desc" (.JSON.Array "opponents") }}
          {{ $wins := .Int "wins" }}
          {{ $draws := .Int "draws" }}
          {{ $losses := .Int "losses" }}
          {{ $sets := .Int "games" }}
          {{ $name := .String "bot" }}
          {{ $valid := and (ge $wins 0) (ge $draws 0) (ge $losses 0) (eq $sets (add $wins (add $draws $losses))) }}
          {{ if and $name $valid (ge $sets $minimum) (or (not $trailing) (lt $wins $losses)) }}
            {{ $eligible = add $eligible 1 }}
            {{ if lt $shown $limit }}
              {{ $shown = add $shown 1 }}
              <li>
                <div class="flex justify-between items-center gap-10">
                  <a class="color-highlight" style="overflow-wrap:anywhere" href="https://battle.training/bots/{{ $name | urlquery }}">{{ $name }}</a>
                  <span style="white-space:nowrap;font-variant-numeric:tabular-nums">
                    <span class="color-positive">{{ $wins }}</span> · {{ $draws }} · <span class="color-negative">{{ $losses }}</span>
                  </span>
                </div>
                <div class="flex margin-top-5" aria-hidden="true" style="height:0.5rem;border-radius:1rem;overflow:hidden">
                  <span class="color-positive" style="background:currentColor;flex:{{ $wins }}"></span>
                  <span class="color-subdue" style="background:currentColor;flex:{{ $draws }}"></span>
                  <span class="color-negative" style="background:currentColor;flex:{{ $losses }}"></span>
                </div>
              </li>
            {{ end }}
          {{ end }}
        {{ end }}
      </ul>
      {{ if eq $eligible 0 }}
        <p class="color-subdue">No opponents match these filters.</p>
      {{ else }}
        <p class="color-subdue size-h6 margin-top-10">Showing {{ $shown }} of {{ $eligible }} opponents by sets played</p>
      {{ end }}
    {{ end }}
```
