![](preview.png)

A widget that shows how much people talked about one coin or one stock yesterday, and whether that was more than usual. You get yesterday's mentions, how many times the usual that is, the latest mood score (0 is very bearish, 100 is very bullish), and a small chart of the last two weeks. When yesterday was at least double a normal day, the number turns to the primary color.

The data is daily, so there is no point in refreshing more than a few times a day. It comes from the [AssetFeed](https://assetfeed.com) API, which needs a key. How to get one: https://assetfeed.com/market-data/api

```yaml
- type: custom-api
  title: AssetFeed mentions
  cache: 6h
  url: https://api.assetfeed.com/api/v2/get_chart_data?class=crypto&identifier=bitcoin&kind=mentions&days=30
  headers:
    X-Api-Token: ${ASSETFEED_API_KEY}
    Accept: application/json
  subrequests:
    mood:
      url: https://api.assetfeed.com/api/v2/get_chart_data?class=crypto&identifier=bitcoin&kind=index&days=30
      headers:
        X-Api-Token: ${ASSETFEED_API_KEY}
        Accept: application/json
  template: |
    {{ $series := .JSON.Array "data.series" }}
    {{ $n := len $series }}
    {{ if lt $n 6 }}
      <div class="color-subdue">Not enough data for this asset yet</div>
    {{ else }}
      {{ $done := sub $n 1 }}
      {{ $start := 0 }}
      {{ if gt $done 14 }}{{ $start = sub $done 14 }}{{ end }}
      {{ $max := 1 }}
      {{ $sum := 0 }}
      {{ $count := 0 }}
      {{ $yesterday := 0 }}
      {{ range $i, $p := $series }}
        {{ if lt $i $done }}
          {{ $v := $p.Int "value" }}
          {{ if ge $i $start }}
            {{ if gt $v $max }}{{ $max = $v }}{{ end }}
            {{ if lt $i (sub $done 1) }}
              {{ $sum = add $sum $v }}
              {{ $count = add $count 1 }}
            {{ else }}
              {{ $yesterday = $v }}
            {{ end }}
          {{ end }}
        {{ end }}
      {{ end }}
      {{ $average := div (toFloat $sum) (toFloat $count) }}
      <div class="flex justify-between items-center">
        <div>
          <div class="size-h3 color-highlight">{{ .JSON.String "data.asset.name" }}</div>
          <div class="size-h6">YESTERDAY</div>
        </div>
        <div class="text-center">
          <div class="size-h3 color-highlight">{{ $yesterday | formatNumber }}</div>
          <div class="size-h6">MENTIONS</div>
        </div>
        <div class="text-center">
          {{ if gt $average 0.0 }}
            {{ $ratio := div (toFloat $yesterday) $average }}
            <div class="size-h3 {{ if ge $ratio 2.0 }}color-primary{{ else }}color-highlight{{ end }}">{{ printf "%.1f" $ratio }}x</div>
          {{ else }}
            <div class="size-h3 color-subdue">-</div>
          {{ end }}
          <div class="size-h6">VS USUAL</div>
        </div>
        <div class="text-center">
          {{ $points := (.Subrequest "mood").JSON.Array "data.series" }}
          {{ if $points }}
            <div class="size-h3 color-highlight">{{ (index $points (sub (len $points) 1)).Int "value" }}</div>
          {{ else }}
            <div class="size-h3 color-subdue">-</div>
          {{ end }}
          <div class="size-h6">MOOD 0-100</div>
        </div>
      </div>
      <div class="flex items-end margin-top-15" style="height: 3rem; gap: 3px;">
        {{ range $i, $p := $series }}
          {{ if and (lt $i $done) (ge $i $start) }}
            <div title="{{ $p.String "date" }}: {{ $p.Int "value" }}" style="flex: 1; min-height: 2px; height: {{ div (mul ($p.Int "value") 100) $max }}%; border-radius: 2px; background: var(--color-primary); opacity: {{ if eq $i (sub $done 1) }}1{{ else }}0.45{{ end }};"></div>
          {{ end }}
        {{ end }}
      </div>
      <div class="size-h6 margin-top-10">Daily mentions, last two weeks. Mood is yesterday's AssetFeed index.</div>
    {{ end }}
```

## Environment variables

- `ASSETFEED_API_KEY` - your AssetFeed API key.

## Changing the asset

The asset is set in the two URLs (the main one and the one under `subrequests`). Change `class` and `identifier` in both, and keep them the same:

- a coin: `class=crypto&identifier=bitcoin` (other examples: `ethereum`, `solana`)
- a US stock: `class=stock&identifier=AAPL`

The widget shows the asset name it got back, so check that it is the one you wanted. If the API doesn't know an identifier, it may answer about a different asset.

To watch several assets, add one widget per asset.
