# Iranian Market Rates (TGJU / Iran Market)

List of most popular rates from Iranian market extracted from tgju.org using iran-market.github.io it updated every 30 minutes since the source refreshes data every 30 minutes.

![Preview](previw.png)


```yml
- type: custom-api
  title: Iranian Market Rates (TGJU / Iran Market)
  url: https://raw.githubusercontent.com/iran-market/iran-market.github.io/main/data/popular.json
  cache: 30m
  template: |
   <div class="dynamic-columns list-gap-20 list-with-separator" dir="rtl">
       {{ range .JSON.Array "data" }}
       <div class="flex items-center gap-15 justify-between">
           <div class="min-width-0">
           <a class="color-highlight size-h3 block text-truncate" title={{ .String "name_fa" }}>{{ .String "name_fa" }}</a>
           <div class="text-truncate" title="{{ .String "symbol" }}">{{ .String "symbol" }}</div>
           </div>
           <div class="market-values shrink-0 text-left  ">
           {{ $change := .Float "change_pct" }}
           <div dir="ltr" class="size-h3 {{ if lt $change 0.0 }}color-negative{{ else }}color-positive{{ end }}">
               {{ if gt $change 0.0 }}+{{ end }}{{ .String "change_pct" }}%
           </div>
           <div title="IRT">{{ .Int "price" | formatNumber }}<span style="font-size: 0.8rem; opacity: 0.8;">تومان</span></div>
           </div>
       </div>
       {{ end }}
   </div>
```
