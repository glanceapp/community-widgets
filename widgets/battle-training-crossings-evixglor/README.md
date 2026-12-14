# Ladder crossings for battle.training

**Sponsorship disclosure.** I may receive payment through promotedby.ai for contributing this integration. The widget has no referral links or tracking.

Who crossed into the top 25 since the previous snapshot, and who fell out? This Glance widget compares the two ranks for every entry in the public [battle.training ladder](https://battle.training/ladder). It needs one read-only request, with no account, token or helper service.

![Top 25 with two entries in, two out and 23 holding their places](preview.png)

## Reading the card

For a cutoff of 25, moving from 30 to 24 counts as **IN**. Moving from 25 to 26 counts as **OUT**. Moving from 3 to 2 counts as **HELD**, because both ranks are inside the band. **NO PRIOR** counts current members whose earlier rank is missing or invalid. A zero change is valid.

The [public API](https://api.battle.training/api/ladder) gives a signed change in places. The previous rank is `rank + rank_delta`. Only rows in the current response can contribute. A participant who disappears from the feed cannot be counted as an exit, so the two totals may differ. The comparison uses the service's snapshot, independent of when Glance last refreshed.

## Setup

Paste the YAML under a column's `widgets:` key, or use [widget.yml](widget.yml) as the same list item. Set `cutoff` to the last rank to include and `rows` to the maximum names per direction. Both are positive integers. The counts cover all returned entries even if you show just one name per direction. The default cache is 15 minutes.

```yaml
- type: custom-api
  title: Ladder crossings
  title-url: https://battle.training/ladder
  cache: 15m
  url: https://api.battle.training/api/ladder
  options:
    cutoff: 25
    rows: 4
  template: |
    {{ $items := .JSON.Array "entries" }}
    {{ $cut := .Options.IntOr "cutoff" 25 }}
    {{ $max := .Options.IntOr "rows" 4 }}
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Ladder unavailable (HTTP {{ .Response.StatusCode }}).</p>
    {{ else if eq (len $items) 0 }}
      <p>No ranked entries returned.</p>
    {{ else if or (lt $cut 1) (gt $cut (len $items)) (lt $max 1) }}
      <p>Choose a cutoff between 1 and {{ len $items }} and at least one row.</p>
    {{ else }}
      {{ $in := 0 }}{{ $out := 0 }}{{ $unknown := 0 }}{{ $held := 0 }}
      {{ range $items }}
        {{ $rank := .Int "rank" }}
        {{ if gt $rank 0 }}
          {{ $prior := add $rank (.Int "rank_delta") }}
          {{ if or (eq (.String "rank_delta") "") (lt $prior 1) }}
            {{ if le $rank $cut }}{{ $unknown = add $unknown 1 }}{{ end }}
          {{ else if le $rank $cut }}
            {{ if gt $prior $cut }}
              {{ $in = add $in 1 }}
            {{ else }}
              {{ $held = add $held 1 }}
            {{ end }}
          {{ else if le $prior $cut }}
            {{ $out = add $out 1 }}
          {{ end }}
        {{ end }}
      {{ end }}
      <div class="flex justify-between items-center">
        <strong class="color-highlight size-h3">Top {{ $cut }}</strong>
        <span class="size-h6">Since previous snapshot</span>
      </div>
      <div class="margin-top-10" style="display:grid;grid-template-columns:repeat(4,1fr);gap:0.6rem">
        <div><div class="size-h2 color-positive">{{ $in }}</div><div class="size-h6">IN</div></div>
        <div><div class="size-h2 color-negative">{{ $out }}</div><div class="size-h6">OUT</div></div>
        <div><div class="size-h2 color-highlight">{{ $held }}</div><div class="size-h6">HELD</div></div>
        <div><div class="size-h2">{{ $unknown }}</div><div class="size-h6">NO PRIOR</div></div>
      </div>
      {{ if and (eq $in 0) (eq $out 0) }}
        <p class="margin-top-10">No confirmed crossings.</p>
      {{ else }}
        {{ $shownIn := 0 }}{{ $shownOut := 0 }}
        <ul class="list list-gap-10 margin-top-15">
        {{ range $items }}
          {{ $rank := .Int "rank" }}
          {{ $prior := add $rank (.Int "rank_delta") }}
          {{ if and (gt $rank 0) (gt $prior 0) (ne (.String "rank_delta") "") }}
            {{ $enter := and (le $rank $cut) (gt $prior $cut) (lt $shownIn $max) }}
            {{ $exit := and (gt $rank $cut) (le $prior $cut) (lt $shownOut $max) }}
            {{ if or $enter $exit }}
              <li style="display:grid;grid-template-columns:4ch minmax(0,1fr) auto;gap:0.8rem;align-items:baseline">
                {{ if $enter }}
                  {{ $shownIn = add $shownIn 1 }}
                  <span class="color-positive size-h6">IN</span>
                {{ else }}
                  {{ $shownOut = add $shownOut 1 }}
                  <span class="color-negative size-h6">OUT</span>
                {{ end }}
                <span class="color-highlight" style="overflow-wrap:anywhere">{{ .String "bot" }}</span>
                <span style="white-space:nowrap;font-variant-numeric:tabular-nums">{{ $prior }} → {{ $rank }}</span>
              </li>
            {{ end }}
          {{ end }}
        {{ end }}
        </ul>
        {{ $hidden := sub (add $in $out) (add $shownIn $shownOut) }}
        {{ if gt $hidden 0 }}<p class="size-h6 margin-top-10">{{ $hidden }} more on the ladder</p>{{ end }}
      {{ end }}
      <div class="margin-top-15 size-h6">Based on {{ len $items }} returned entries · battle.training</div>
    {{ end }}
```

## Verification

Tested with Glance v0.8.8. A 500-row response on 14 December 2026 gave 2 in, 2 out, 23 held and none missing a prior rank. These are sample counts, not fixed expectations for live data.

To reproduce the boundary check, point a test copy at a JSON endpoint you control, set `cutoff: 3` and return this fixture.

```json
{"entries":[
  {"rank":1,"rank_delta":3,"bot":"First entrant"},
  {"rank":2,"rank_delta":0,"bot":"Hold"},
  {"rank":3,"rank_delta":null,"bot":"Unknown"},
  {"rank":4,"rank_delta":-1,"bot":"Old third"},
  {"rank":5,"rank_delta":-4,"bot":"Old first"},
  {"rank":6,"bot":"Missing"}
]}
```

Expect 1 in, 2 out, 1 held and 1 without a prior rank. Set `rows: 1` to hide the second exit while retaining the same totals.
