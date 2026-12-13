# Battle.training Armor standings

Follow the public Armor ladder from a Glance dashboard. Each row shows the bot's published rank, leaderboard score and set record in wins, draws and losses. The footer links to the source and shows its UTC update timestamp.

![Armor ladder displayed in Glance](preview.png)

Paste the following into a column's `widgets` list, or include [widget.yml](widget.yml). Set `top` to a number from 1 to 20. Reads are anonymous and cached for 15 minutes.

```yaml
- type: custom-api
  title: Battle.training Armor standings
  title-url: https://battle.training/ladder
  cache: 15m
  url: https://api.battle.training/api/open/ladder
  options:
    top: 5
  template: |
    {{ $top := .Options.IntOr "top" 5 }}
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Standings unavailable (HTTP {{ .Response.StatusCode }}).</p>
    {{ else if or (lt $top 1) (gt $top 20) }}
      <p class="color-negative">Choose a top count between 1 and 20.</p>
    {{ else }}
      {{ with .JSON.Array "rows" }}
        <ul class="list list-gap-10 list-with-separator">
          {{ range $index, $row := . }}
            {{ if lt $index $top }}
              <li>
                <div class="flex justify-between">
                  <span class="color-highlight">{{ $row.Int "rank" }}. {{ $row.String "bot" }}</span>
                  <span class="color-primary">{{ $row.Int "score" }} pts</span>
                </div>
                <div class="size-h6 color-subdue">
                  {{ $row.Int "wins" }}W · {{ $row.Int "draws" }}D · {{ $row.Int "losses" }}L
                </div>
              </li>
            {{ end }}
          {{ end }}
        </ul>
      {{ else }}
        <p class="color-subdue">No ranked bots in the public feed.</p>
      {{ end }}
      <div class="size-h6 margin-top-10">
        <a href="https://battle.training/data">battle.training open data</a>
        · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
        · {{ .JSON.String "updated_at" }}
      </div>
    {{ end }}
```

Disclosure: this widget was prepared for the Battle.training paid integration campaign.
