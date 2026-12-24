![](preview.png)

This widget is for keeping an eye on how much people talked about one coin or one stock on the last finished day, and if that was more than they usually do. It shows the mentions for that day, how many times the usual that is, the newest mood score (0 is very bearish, 100 is very bullish) and a little chart of the days it loaded. If the day had at least twice the normal talk, the number gets your primary color.

The data is daily, so there is no point in refreshing more than a few times a day. It comes from the [AssetFeed](https://assetfeed.com?utm_source=github&utm_medium=pr&utm_campaign=integrations&utm_content=community-widgets) API, which needs a key. How to get one: https://assetfeed.com/market-data/api?utm_source=github&utm_medium=pr&utm_campaign=integrations&utm_content=community-widgets

The widget asks for the last 7 days, and the usual level is the average of the days before the newest one. It keeps the answer for 24 hours. Sometimes the data is late. Then the newest day isn't yesterday, and you'll see its date there instead of YESTERDAY. Today is never counted, since it isn't over yet. A day without a number is left out, not counted as zero. If the API refuses a request, the card says why and what to do. It keeps what it got for the cache time, so restart Glance if you want it to try again sooner.

```yaml
- type: custom-api
  title: AssetFeed mentions
  cache: 24h
  url: https://api.assetfeed.com/api/v2/get_chart_data
  parameters:
    class: crypto
    identifier: bitcoin
    kind: mentions
    days: &days 7
  headers:
    X-Api-Token: ${ASSETFEED_API_KEY}
    Accept: application/json
  subrequests:
    mood:
      url: https://api.assetfeed.com/api/v2/get_chart_data
      parameters:
        class: crypto
        identifier: bitcoin
        kind: index
        days: *days
      headers:
        X-Api-Token: ${ASSETFEED_API_KEY}
        Accept: application/json
  template: |
    {{ $series := .JSON.Array "data.series" }}
    {{ $n := len $series }}
    {{ $status := .Response.StatusCode }}
    {{ $code := .JSON.String "error.code" }}
    {{ $until := .JSON.String "error.resets_at" }}
    {{ if eq $status 200 }}
      {{ $mood := .Subrequest "mood" }}
      {{ $status = $mood.Response.StatusCode }}
      {{ $code = $mood.JSON.String "error.code" }}
      {{ $until = $mood.JSON.String "error.resets_at" }}
    {{ end }}
    {{ $problem := "" }}
    {{ if eq $status 401 }}
      {{ $problem = "AssetFeed: the API key was not accepted, check ASSETFEED_API_KEY." }}
    {{ else if and (eq $status 403) (eq $code "tier_restricted") }}
      {{ $problem = "AssetFeed: this key does not include that many days, set days to 7 or another shorter range." }}
    {{ else if eq $status 403 }}
      {{ $problem = "AssetFeed: this account cannot use the API right now, check it on assetfeed.com." }}
    {{ else if and (eq $status 429) (or (eq $code "rate_limited") (eq $code "too_many_invalid_keys")) }}
      {{ $problem = "AssetFeed: too many requests just now, try again later." }}
    {{ else if eq $status 429 }}
      {{ $problem = "AssetFeed: this key has no requests left for now. Try again later, or use another key." }}
      {{ if ge (len $until) 10 }}
        {{ $problem = printf "AssetFeed: this key has no requests left for now. Try again after %s, or use another key." (slice $until 0 10) }}
      {{ end }}
    {{ else if eq $status 422 }}
      {{ $problem = "AssetFeed: no data for this request. Check class, identifier and days (3, 7, 14, 30, 90, 180 or 365)." }}
    {{ else if ne $status 200 }}
      {{ $problem = printf "AssetFeed: the request failed with status %d, try again later." $status }}
    {{ end }}
    {{ $today := now.UTC.Format "2006-01-02" }}
    {{ $yesterdayDate := (now.UTC.AddDate 0 0 -1).Format "2006-01-02" }}
    {{ $done := $n }}
    {{ $newest := "" }}
    {{ if gt $n 0 }}
      {{ $newest = (index $series (sub $n 1)).String "date" }}
      {{ if ge (len $newest) 10 }}{{ $newest = slice $newest 0 10 }}{{ end }}
      {{ if eq $newest $today }}
        {{ $done = sub $n 1 }}
        {{ $newest = "" }}
        {{ if gt $done 0 }}
          {{ $newest = (index $series (sub $done 1)).String "date" }}
          {{ if ge (len $newest) 10 }}{{ $newest = slice $newest 0 10 }}{{ end }}
        {{ end }}
      {{ end }}
    {{ end }}
    {{ if and (ne $problem "") (eq $n 0) }}
      <div class="color-negative">{{ $problem }}</div>
    {{ else if lt $done 2 }}
      <div class="color-subdue">Not enough data for this asset yet</div>
    {{ else }}
      {{ $start := 0 }}
      {{ $max := 1 }}
      {{ $sum := 0 }}
      {{ $count := 0 }}
      {{ $latest := -1 }}
      {{ range $i, $p := $series }}
        {{ if lt $i $done }}
          {{ $v := $p.Int "value" }}
          {{ if and (ge $i $start) (ne ($p.String "value") "") }}
            {{ if gt $v $max }}{{ $max = $v }}{{ end }}
            {{ if lt $i (sub $done 1) }}
              {{ $sum = add $sum $v }}
              {{ $count = add $count 1 }}
            {{ else }}
              {{ $latest = $v }}
            {{ end }}
          {{ end }}
        {{ end }}
      {{ end }}
      {{ $average := 0.0 }}
      {{ if gt $count 0 }}{{ $average = div (toFloat $sum) (toFloat $count) }}{{ end }}
      <div class="flex justify-between items-center">
        <div>
          <div class="size-h3 color-highlight">{{ .JSON.String "data.asset.name" }}</div>
          <div class="size-h6">{{ if eq $newest $yesterdayDate }}YESTERDAY{{ else }}{{ $newest }}{{ end }}</div>
        </div>
        <div class="text-center">
          <div class="size-h3 color-highlight">{{ if ge $latest 0 }}{{ $latest | formatNumber }}{{ else }}-{{ end }}</div>
          <div class="size-h6">MENTIONS</div>
        </div>
        <div class="text-center">
          {{ if and (gt $average 0.0) (ge $latest 0) }}
            {{ $ratio := div (toFloat $latest) $average }}
            <div class="size-h3 {{ if ge $ratio 2.0 }}color-primary{{ else }}color-highlight{{ end }}">{{ printf "%.1f" $ratio }}x</div>
          {{ else }}
            <div class="size-h3 color-subdue">-</div>
          {{ end }}
          <div class="size-h6">VS USUAL</div>
        </div>
        <div class="text-center">
          {{ $mood := -1 }}
          {{ range (.Subrequest "mood").JSON.Array "data.series" }}
            {{ if ne (.String "value") "" }}{{ $mood = .Int "value" }}{{ end }}
          {{ end }}
          {{ if ge $mood 0 }}
            <div class="size-h3 color-highlight">{{ $mood }}</div>
          {{ else }}
            <div class="size-h3 color-subdue">-</div>
          {{ end }}
          <div class="size-h6">MOOD 0-100</div>
        </div>
      </div>
      <div class="flex items-end margin-top-15" style="height: 3rem; gap: {{ if gt $done 60 }}0px{{ else }}3px{{ end }};">
        {{ range $i, $p := $series }}
          {{ if and (lt $i $done) (ge $i $start) (ne ($p.String "value") "") }}
            <div title="{{ $p.String "date" }}: {{ $p.Int "value" }}" style="flex: 1; min-height: 2px; height: {{ div (mul ($p.Int "value") 100) $max }}%; border-radius: 2px; background: var(--color-primary); opacity: {{ if eq $i (sub $done 1) }}1{{ else }}0.45{{ end }};"></div>
          {{ else if and (lt $i $done) (ge $i $start) }}
            <div title="{{ $p.String "date" }}: no number" style="flex: 1;"></div>
          {{ end }}
        {{ end }}
      </div>
      <div class="size-h6 margin-top-10">Daily mentions, last {{ $done }} days. Mood is the latest AssetFeed index.</div>
      {{ if ne $problem "" }}<div class="size-h6 color-negative margin-top-5">{{ $problem }}</div>{{ end }}
    {{ end }}
```

## Environment variables

- `ASSETFEED_API_KEY` - your AssetFeed API key.

## Showing more days

If your key includes more history, change the `7` in `days: &days 7`. The mood request picks up the same number. The API takes 3, 7, 14, 30, 90, 180 or 365.

## Changing the asset

The asset is set in the two `parameters` blocks (the main one and the one under `subrequests`). Change `class` and `identifier` in both, and keep them the same:

- a coin: `class: crypto`, `identifier: bitcoin` (other examples: `ethereum`, `solana`)
- a US stock: `class: stock`, `identifier: AAPL`

The widget shows the asset name it got back, so check that it is the one you wanted. If the API doesn't know an identifier, it may answer about a different asset.

To watch several assets, add one widget per asset.
