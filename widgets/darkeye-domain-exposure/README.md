![](preview.png)

Shows where a domain appears in ransomware leaks, data breaches, stealer logs and leaked lead lists. Use it with a domain you own or are authorized to monitor.

The data comes from two [DarkEye](https://darkeye.io) services, and each one has its own section in the widget:

- [Have I Been Ransomed?](https://haveibeenransom.com) looks inside the leaks, so it finds the ones that contain data tied to your domain, even when another company was breached.
- [Breach House](https://breach.house) lists what ransomware groups and leak sources publish. The widget shows the posts about your domain.

You can use both or only one. The preview uses made-up data.

```yaml
- type: custom-api
  title: DarkEye domain exposure
  cache: 12h
  options:
    domain: ${DARKEYE_DOMAIN}
    # Each key is optional. Remove the line of the product you don't use.
    hibr-api-key: ${HIBR_API_KEY}
    breach-house-api-key: ${BREACH_HOUSE_API_KEY}
    collapse-after: 3
  template: |
    {{ $domain := .Options.StringOr "domain" "" | findMatch `^(?i:[a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+(?i:[a-z][a-z0-9-]*[a-z0-9])$` }}
    {{ $hibrKey := .Options.StringOr "hibr-api-key" "" }}
    {{ $bhKey := .Options.StringOr "breach-house-api-key" "" }}
    {{ $collapseAfter := .Options.IntOr "collapse-after" 3 }}

    {{ if eq $domain "" }}
      <div class="color-negative">Set DARKEYE_DOMAIN to a domain, such as example.com</div>
    {{ else if and (eq $hibrKey "") (eq $bhKey "") }}
      <div class="color-negative">Add a Have I Been Ransomed? or Breach House API key</div>
    {{ else }}
      <div class="size-h3 color-highlight text-truncate">{{ $domain }}</div>

      {{ if ne $hibrKey "" }}
        {{ $res := newRequest (concat "https://haveibeenransom.com/api/metadata/domain/" $domain)
          | withHeader "Authorization" (concat "Bearer " $hibrKey)
          | withHeader "Accept" "application/json"
          | getResponse }}
        {{ $status := $res.Response.StatusCode }}
        {{ $total := $res.JSON.Int "pagination.total_sources" }}
        <div class="flex justify-between gap-10 margin-top-15">
          <a class="size-h5 color-primary" href="https://haveibeenransom.com" target="_blank" rel="noreferrer">Have I Been Ransomed?</a>
          {{ if and (eq $status 200) (gt $total 0) }}
            <span class="size-h5 color-negative shrink-0">{{ $total | formatNumber }} {{ if eq $total 1 }}leak{{ else }}leaks{{ end }}</span>
          {{ end }}
        </div>
        {{ if or (eq $status 401) (eq $status 403) }}
          <div class="margin-top-5">API key not accepted ({{ $status }})</div>
        {{ else if eq $status 429 }}
          <div class="margin-top-5">Daily request limit reached</div>
        {{ else if or (ne $status 200) (not ($res.JSON.Exists "pagination.total_sources")) }}
          <div class="margin-top-5">No valid answer from the API{{ if gt $status 0 }} ({{ $status }}){{ end }}</div>
        {{ else if eq $total 0 }}
          <div class="color-positive margin-top-5">No leaks found</div>
        {{ else }}
          <ul class="list list-gap-10 collapsible-container margin-top-5" data-collapse-after="{{ $collapseAfter }}">
            {{ range $res.JSON.Array "results" | sortByString "discovered" "desc" }}
              {{ $type := .String "leak_type" }}
              <li>
                <div class="color-highlight text-truncate">{{ .String "post_title" }}</div>
                <ul class="list-horizontal-text">
                  <li>{{ if eq $type "ransomware_leak" }}ransomware{{ else if eq $type "traditional_breach" }}breach{{ else }}leak{{ end }}</li>
                  {{ with .String "group_name" }}<li>{{ . }}</li>{{ end }}
                  {{ with .String "discovered" | findMatch `^\d{4}-\d{2}-\d{2}` }}<li {{ parseRelativeTime "dateonly" . }}></li>{{ end }}
                </ul>
              </li>
            {{ end }}
          </ul>
        {{ end }}
      {{ end }}

      {{ if ne $bhKey "" }}
        {{ $res := newRequest "https://breach.house/api/v1/search"
          | withParameter "q" $domain
          | withParameter "limit" "200"
          | withHeader "Authorization" (concat "Bearer " $bhKey)
          | withHeader "Accept" "application/json"
          | getResponse }}
        {{ $status := $res.Response.StatusCode }}
        {{ $sections := $res.JSON.Array "[ransomware.results,breaches.results,stealers.results,leads.results]" }}

        {{/* The search is free text: keep the records about this domain and its subdomains */}}
        {{ $escaped := $domain | replaceAll "." "\\." }}
        {{ $isSite := concat `(?i)^(https?://)?([a-z0-9_-]+\.)*` $escaped `\.?(:\d+)?([/?#].*)?$` }}
        {{ $inTitle := concat `(?i)(^|[^a-z0-9_-])` $escaped `($|[^a-z0-9._-]|\.($|[^a-z0-9]))` }}
        {{ $total := 0 }}
        {{ range $section := $sections }}
          {{ range $section.Array "" }}
            {{ $site := .String "website" }}
            {{ if or (findMatch $isSite $site) (and (eq $site "") (findMatch $inTitle (.String "post_title"))) }}{{ $total = add $total 1 }}{{ end }}
          {{ end }}
        {{ end }}
        <div class="flex justify-between gap-10 margin-top-15">
          <a class="size-h5 color-primary" href="https://breach.house/?q={{ $domain }}" target="_blank" rel="noreferrer">Breach House</a>
          {{ if and (eq $status 200) (gt $total 0) }}
            <span class="size-h5 color-negative shrink-0">{{ $total | formatNumber }} {{ if eq $total 1 }}listing{{ else }}listings{{ end }}</span>
          {{ end }}
        </div>
        {{ if or (eq $status 401) (eq $status 403) }}
          <div class="margin-top-5">API key not accepted ({{ $status }})</div>
        {{ else if eq $status 429 }}
          <div class="margin-top-5">Daily request limit reached</div>
        {{ else if or (ne $status 200) (not ($res.JSON.Exists "ransomware.results")) }}
          <div class="margin-top-5">No valid answer from the API{{ if gt $status 0 }} ({{ $status }}){{ end }}</div>
        {{ else if eq $total 0 }}
          <div class="color-positive margin-top-5">No listings found</div>
        {{ else }}
          <ul class="list list-gap-10 collapsible-container margin-top-5" data-collapse-after="{{ $collapseAfter }}">
            {{ range $i, $section := $sections }}
              {{ range $section.Array "" | sortByString "discovered" "desc" }}
                {{ $site := .String "website" }}
                {{ if or (findMatch $isSite $site) (and (eq $site "") (findMatch $inTitle (.String "post_title"))) }}
                  <li>
                    <div class="color-highlight text-truncate">{{ .String "post_title" }}</div>
                    <ul class="list-horizontal-text">
                      <li>{{ if eq $i 0 }}ransomware{{ else if eq $i 1 }}breach{{ else if eq $i 2 }}stealer logs{{ else }}lead list{{ end }}</li>
                      {{ with .String "group_name" }}<li>{{ . }}</li>{{ end }}
                      {{ with .String "discovered" | findMatch `^\d{4}-\d{2}-\d{2}` }}<li {{ parseRelativeTime "dateonly" . }}></li>{{ end }}
                    </ul>
                  </li>
                {{ end }}
              {{ end }}
            {{ end }}
          </ul>
        {{ end }}
      {{ end }}
    {{ end }}
```

## Environment variables

- `DARKEYE_DOMAIN` - the domain to check, such as `example.com`, without `https://`.
- `HIBR_API_KEY` - your Have I Been Ransomed? API token. It is in your profile, and [the API docs](https://haveibeenransom.com/howapi) explain how to get it.
- `BREACH_HOUSE_API_KEY` - your Breach House API token. It needs a Professional plan or above. See [the API docs](https://breach.house/docs).

If you only use one service, remove the other key's line from `options`. The widget then hides that service's section and sends it no requests.

## Good to know

- Each refresh makes one request per service. Both APIs have a daily limit, so keep the cache at a few hours or more.
- The Have I Been Ransomed? count is the total, but the list only shows the first 20 results.
- The Breach House search is free text. The widget only keeps records whose website is your domain or a subdomain, plus records with no website that name your domain in the title.
- `collapse-after` sets how many entries each section shows before "Show more".
- The widget only shows the title, type, source and date of each record. It doesn't show leaked data or link to leak sites.
