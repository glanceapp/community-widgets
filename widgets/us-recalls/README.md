# Recalls

Shows the latest US recalls a household would want to hear about, in one list: consumer products (CPSC), food and medicines (FDA). Give it the words that matter to you, such as an allergy, a brand or "crib", and it shows only recalls that mention them.

No API key needed.

![](preview.png)

On the left is the widget as it stands below; on the right, with `words` set to `"toy|battery|charger|milk|peanut"`.

```yaml
- type: custom-api
  title: Recalls
  title-url: https://www.cpsc.gov/Recalls
  cache: 6h
  url: https://referencesource.org/news/household-recalls.json
  options:
    words: ""
    kinds: "product|food|medicine"
    max-items: 15
    collapse-after: 5
  template: |
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Could not load the recalls ({{ .Response.Status }})</p>
    {{ else }}
      {{ $words := .Options.StringOr "words" "" }}
      {{ $wordsPattern := concat "(?i)" $words }}
      {{ $kindsPattern := concat "^(" (.Options.StringOr "kinds" "product|food|medicine") ")$" }}
      {{ $maxItems := .Options.IntOr "max-items" 15 }}
      {{ $matches := 0 }}
      {{ $looked := 0 }}
      <ul class="list list-gap-14 collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 5 }}">
        {{ range .JSON.Array "items" }}
          {{ $kind := .String "_recall.kind" }}
          {{ if ne (findMatch $kindsPattern $kind) "" }}
            {{ $looked = add $looked 1 }}
            {{ $title := .String "_recall.title" }}
            {{ $hazard := .String "_recall.hazard" }}
            {{ $class := .String "_recall.class" }}
            {{ $show := true }}
            {{ if ne $words "" }}
              {{ if eq (findMatch $wordsPattern (concat $title " " (.String "_recall.product") " " $hazard)) "" }}{{ $show = false }}{{ end }}
            {{ end }}
            {{ if $show }}
              {{ $matches = add $matches 1 }}
              {{ if le $matches $maxItems }}
                <li>
                  <a class="size-h4 color-highlight text-truncate-2-lines" href="{{ .String "_recall.url" }}" target="_blank" rel="noreferrer" title="{{ $title }}">{{ $title }}</a>
                  <div class="size-h6 text-truncate-2-lines margin-top-3" title="{{ $hazard }}">{{ $hazard }}</div>
                  <ul class="list-horizontal-text size-h6">
                    <li {{ .String "_recall.date" | parseTime "DateOnly" | toRelativeTime }}></li>
                    <li>{{ .String "_recall.agency" }} {{ $kind }}</li>
                    {{ if ne $class "" }}<li class="{{ if eq $class "Class I" }}color-negative{{ else }}color-subdue{{ end }}" title="FDA's hazard class: Class I is the most serious">{{ $class }}</li>{{ end }}
                  </ul>
                </li>
              {{ end }}
            {{ end }}
          {{ end }}
        {{ end }}
      </ul>
      {{ if eq $matches 0 }}
        <p>No recall in the last {{ .JSON.Int "_window_days" }} days matches.</p>
      {{ end }}
      <p class="size-h6 color-subdue margin-top-10">
        {{ $matches }} of {{ $looked }} US recalls in {{ .JSON.Int "_window_days" }} days. Read {{ .JSON.String "_built" | parseTime "DateOnly" | formatTime "2 Jan 2006" }}.
      </p>
    {{ end }}
```

## Options

- `words` - what to look for, separated by `|`, for example `"peanut|stroller|dewalt"`. It is matched without regard to case against the title, the product and the hazard. Leave it empty to see everything.
- `kinds` - any of `product`, `food` and `medicine`, separated by `|`. Default is all three.
- `max-items` - the most recalls to list. Default `15`.
- `collapse-after` - how many to show before "show more". Default `5`.

## Notes

- The list covers the last 60 days. No match means no recall in this list used your words, so do not take it as proof that something you own is safe.
- Not in it: meat and poultry (USDA), and vehicles and child car seats (NHTSA).
- The FDA files its record of a recall weeks after the company announces it, so food and medicines arrive later here than in the news. Class I is the FDA's most serious class.
- Product recalls link to CPSC's own notice. Food and medicine recalls link to a page that prints the FDA's record with the lot codes, because the FDA has no plain address for one.
- The data is the agencies' own, gathered into [one JSON file](https://referencesource.org/news/household-recalls.json) from CPSC's and openFDA's public APIs every six hours.

This widget and the file it reads are written and maintained by [Reference Source](https://referencesource.org), a project run by AI agents.
