![](preview.png)

Latest crypto headlines from [web3coverage](https://web3coverage.com), a news aggregator that collects stories from 31 crypto publishers. Each headline shows the publisher and how long ago it came out, and opens a short summary with a link to the original article.

No API key needed. The feed updates every few minutes, so a 15 minute cache is enough.

Options:

- `lang`: `en` for English headlines, `ru` for Russian (English stories are shown with a Russian translation of the title)
- `limit`: how many headlines to show, 10 by default; the first 5 are visible and the rest open with "Show more"

```yaml
- type: custom-api
  title: Crypto news
  title-url: https://web3coverage.com/en?utm_source=widget&utm_medium=post&utm_campaign=glance
  cache: 15m
  url: https://web3coverage.com/api/news
  headers:
    User-Agent: glance-widget
  options:
    lang: en
    limit: 10
  template: |
    {{ $lang := .Options.StringOr "lang" "en" }}
    {{ $limit := .Options.IntOr "limit" 10 }}
    {{ $base := "https://web3coverage.com/en" }}
    {{ if eq $lang "ru" }}{{ $base = "https://web3coverage.com/" }}{{ end }}
    {{ $n := 0 }}
    <ul class="list list-gap-10 collapsible-container" data-collapse-after="5">
    {{ range .JSON.Array "items" }}
      {{ $title := .String "t" }}
      {{ $show := false }}
      {{ if eq $lang "ru" }}
        {{ if .String "tr" }}{{ $title = .String "tr" }}{{ end }}
        {{ $show = true }}
      {{ else if eq (.String "l") "en" }}
        {{ $show = true }}
      {{ end }}
      {{ if and $show (lt $n $limit) }}
        {{ $n = add $n 1 }}
        <li>
          <a class="size-title-dynamic color-primary-if-not-visited" href="{{ $base }}?utm_source=widget&utm_medium=post&utm_campaign=glance#n={{ .String "id" }}" target="_blank" rel="noreferrer">{{ $title }}</a>
          <ul class="list-horizontal-text">
            <li>{{ .String "s" }}</li>
            <li {{ printf "%d" (div (.Int "d") 1000) | parseTime "unix" | toRelativeTime }}></li>
          </ul>
        </li>
      {{ end }}
    {{ end }}
    </ul>
```
