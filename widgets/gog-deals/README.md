![](preview.png)

```yaml
- type: custom-api
  title: GOG Deals
  cache: 6h
  options:
    sort: trending          # trending, bestselling or discount
    free-only: false        # true: list free games and demos instead of deals
    genre: ""               # optional GOG genre slug, e.g. rpg, strategy, shooter, adventure
    country: US             # ISO country code: GOG prices are regional
    currency: USD           # currency code GOG supports for that country
    limit: 10
    collapse-after: 5
    show-thumbnails: true
    label-free: Free
  template: |
    <style>
      .thumb-gog-deals { width: 96px; height: 44px; object-fit: cover; border-radius: 4px; flex-shrink: 0; }
      .base-gog-deals { text-decoration: line-through; }
      .title-gog-deals { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.3; }
    </style>
    {{ $sort := .Options.StringOr "sort" "trending" }}
    {{ if not (findMatch "^(trending|bestselling|discount)$" $sort) }}{{ $sort = "trending" }}{{ end }}
    {{ $free := .Options.BoolOr "free-only" false }}
    {{ $thumbs := .Options.BoolOr "show-thumbnails" true }}
    {{ $genre := .Options.StringOr "genre" "" }}
    {{ $req := newRequest "https://catalog.gog.com/v1/catalog"
        | withParameter "limit" (printf "%d" (.Options.IntOr "limit" 10))
        | withParameter "order" (concat "desc:" $sort)
        | withParameter "productType" "in:game,pack"
        | withParameter "countryCode" (.Options.StringOr "country" "US")
        | withParameter "currencyCode" (.Options.StringOr "currency" "USD")
        | withParameter "locale" "en-US" }}
    {{ if $free }}{{ $req = $req | withParameter "price" "between:0,0" }}{{ else }}{{ $req = $req | withParameter "discounted" "eq:true" }}{{ end }}
    {{ if $genre }}{{ $req = $req | withParameter "genres" (concat "in:" $genre) }}{{ end }}
    {{ $r := $req | getResponse }}
    {{ if ne $r.Response.StatusCode 200 }}
      <p class="color-negative">GOG returned {{ $r.Response.StatusCode }}</p>
    {{ else }}
    <ul class="list list-gap-10 collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 5 }}">
      {{ range $r.JSON.Array "products" }}
      <li class="flex items-center gap-10">
        {{ $cover := .String "coverHorizontal" }}
        {{ if and $thumbs $cover }}
        <img class="thumb-gog-deals" src="{{ replaceMatches "\\.(png|jpe?g|webp)$" "" $cover }}_product_tile_256.webp" alt="" loading="lazy">
        {{ end }}
        <div class="min-width-0">
          <a class="size-h4 color-highlight title-gog-deals" href="{{ .String "storeLink" }}" target="_blank" rel="noreferrer">{{ .String "title" }}</a>
          <ul class="list-horizontal-text">
            {{ if $free }}
            <li class="color-positive">{{ $.Options.StringOr "label-free" "Free" }}</li>
            {{ else }}
            <li>{{ .String "price.final" }}</li>
            <li class="color-positive">{{ .String "price.discount" }}</li>
            <li class="color-subdue base-gog-deals">{{ .String "price.base" }}</li>
            {{ end }}
          </ul>
        </div>
      </li>
      {{ end }}
    </ul>
    {{ end }}
```

## Options

| Option | Default | Description |
|---|---|---|
| `sort` | `trending` | `trending`, `bestselling` or `discount` (biggest discount first) |
| `free-only` | `false` | `true` lists free games and demos instead of deals |
| `genre` | | Optional GOG genre slug, e.g. `rpg`, `strategy`, `shooter`, `adventure`, `racing` |
| `country` | `US` | ISO country code. GOG prices are regional, so set your own country to see your prices |
| `currency` | `USD` | A currency GOG supports for that country |
| `limit` | `10` | Number of games to fetch |
| `collapse-after` | `5` | Games shown before "Show more" |
| `show-thumbnails` | `true` | Show the game's cover |
| `label-free` | `Free` | Text shown instead of a price when `free-only` is `true` |

## Notes

- Uses GOG's public catalog API (`catalog.gog.com/v1/catalog`): no account or API key needed.
- Thumbnails use GOG's 256 px tile (about 11 KB each) instead of the full cover (over 1 MB).
- Titles wrap to two lines before they are cut, so the widget also reads well in a small column.
- The default cache is 6 hours; GOG deals usually change once a day.
- To show deals and free games side by side, add the widget twice, one with `free-only: true`.
