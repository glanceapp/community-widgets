![](preview.png)

```yaml
- type: custom-api
  title: Steam Deals
  cache: 3h
  options:
    section: specials       # specials, top_sellers, new_releases or coming_soon
    only-discounted: false  # true hides games without a discount (useful outside "specials")
    country: us             # store country code: Steam prices and currency are regional
    language: english       # Steam language name for game titles, e.g. spanish, german
    limit: 10
    collapse-after: 5
    show-thumbnails: true
    label-ends: ends in
  template: |
    <style>
      .thumb-steam-deals { width: 96px; height: 36px; object-fit: cover; border-radius: 4px; flex-shrink: 0; }
      .base-steam-deals { text-decoration: line-through; }
      .title-steam-deals { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.3; }
    </style>
    {{ $section := .Options.StringOr "section" "specials" }}
    {{ if not (findMatch "^(specials|top_sellers|new_releases|coming_soon)$" $section) }}{{ $section = "specials" }}{{ end }}
    {{ $onlyDiscounted := .Options.BoolOr "only-discounted" false }}
    {{ $thumbs := .Options.BoolOr "show-thumbnails" true }}
    {{ $limit := .Options.IntOr "limit" 10 }}
    {{ $endsLabel := .Options.StringOr "label-ends" "ends in" }}
    {{ $nowHours := (duration (printf "%ds" (now).Unix)).Hours }}
    {{ $r := newRequest "https://store.steampowered.com/api/featuredcategories"
        | withParameter "cc" (.Options.StringOr "country" "us")
        | withParameter "l" (.Options.StringOr "language" "english")
        | getResponse }}
    {{ if ne $r.Response.StatusCode 200 }}
      <p class="color-negative">Steam returned {{ $r.Response.StatusCode }}</p>
    {{ else }}
    <ul class="list list-gap-10 collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 5 }}">
      {{ range $i, $item := $r.JSON.Array (concat $section ".items") }}
      {{ with $item }}
      {{ $discount := .Int "discount_percent" }}
      {{ if and (lt $i $limit) (or (not $onlyDiscounted) (gt $discount 0)) }}
      {{ $header := .String "header_image" }}
      {{ $url := concat "https://store.steampowered.com/sub/" (.String "id") "/" }}
      {{ if findMatch "/apps/" $header }}{{ $url = concat "https://store.steampowered.com/app/" (.String "id") "/" }}{{ end }}
      {{ $cur := .String "currency" }}
      {{ $sym := concat $cur " " }}{{ if eq $cur "USD" }}{{ $sym = "$" }}{{ else if eq $cur "EUR" }}{{ $sym = "€" }}{{ else if eq $cur "GBP" }}{{ $sym = "£" }}{{ end }}
      <li class="flex items-center gap-10">
        {{ $capsule := .String "small_capsule_image" }}
        {{ if and $thumbs $capsule }}<img class="thumb-steam-deals" src="{{ $capsule }}" alt="" loading="lazy">{{ end }}
        <div class="min-width-0">
          <a class="size-h4 color-highlight title-steam-deals" href="{{ $url }}" target="_blank" rel="noreferrer">{{ .String "name" }}</a>
          <ul class="list-horizontal-text">
            <li>{{ $sym }}{{ .Int "final_price" | toFloat | mul 0.01 | printf "%.2f" }}</li>
            {{ if gt $discount 0 }}
            <li class="color-positive">-{{ $discount }}%</li>
            <li class="color-subdue base-steam-deals">{{ $sym }}{{ .Int "original_price" | toFloat | mul 0.01 | printf "%.2f" }}</li>
            {{ $exp := .Int "discount_expiration" }}
            {{ if gt $exp 0 }}{{ $hours := sub (duration (printf "%ds" $exp)).Hours $nowHours }}
            {{ if gt $hours 0.0 }}<li class="color-subdue">{{ $endsLabel }} {{ if lt $hours 24.0 }}{{ printf "%.0f" $hours }}h{{ else }}{{ printf "%.0f" (div $hours 24.0) }}d{{ end }}</li>{{ end }}
            {{ end }}
            {{ end }}
          </ul>
        </div>
      </li>
      {{ end }}
      {{ end }}
      {{ end }}
    </ul>
    {{ end }}
```

## Options

| Option | Default | Description |
|---|---|---|
| `section` | `specials` | `specials`, `top_sellers`, `new_releases` or `coming_soon` |
| `only-discounted` | `false` | `true` hides games without a discount, useful with `top_sellers` or `new_releases` |
| `country` | `us` | Store country code. Steam prices and currencies are regional, so set your own country |
| `language` | `english` | Steam language name used for titles, e.g. `spanish`, `german`, `french` |
| `limit` | `10` | Games to consider from the section |
| `collapse-after` | `5` | Games shown before "Show more" |
| `show-thumbnails` | `true` | Show the game's small capsule image |
| `label-ends` | `ends in` | Text before the time left on a deal |

## Notes

- Uses the public Steam store endpoint `store.steampowered.com/api/featuredcategories`: no account or API key needed.
- Shows the original price struck through and how long the deal lasts (`3d`, or hours on the last day).
- Prices are shown with `$`, `€` or `£` for those currencies and with the currency code for the rest.
- Thumbnails use Steam's small capsule image (184×69, about 10 KB).
- How to tell games from packages in the store link comes from the [Steam Specials](../steam-specials/README.md) widget by @svilenmarkov; this one adds thumbnails, sections, regional prices and deal time left.
