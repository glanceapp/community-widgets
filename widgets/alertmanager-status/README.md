# Alertmanager Status

Shows at a glance whether anything is wrong, then lists the reasons: services that are down, services that stopped reporting, and firing [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) alerts, critical ones first. Service state comes from [Prometheus](https://prometheus.io).

The strip has one segment per service. It only says "All operational" when both answered, every service is up and no alert is firing. Missing data is never shown as healthy.

![](preview.png)

With nothing wrong:

![](preview-ok.png)

The colours come from your theme. The previews use a green `positive-color`; without one, Glance shows "up" in the primary colour.

```yaml
- type: custom-api
  title: Status
  title-url: ${ALERTMANAGER_URL}
  cache: 1m
  url: ${PROMETHEUS_URL}/api/v1/query
  parameters:
    # One series per service: 1 is up, 0 is down, -1 reported in the last day but not now
    query: min by (job) (up) or count by (job) (last_over_time(up[1d])) * 0 - 1
  subrequests:
    alerts:
      url: ${ALERTMANAGER_URL}/api/v2/alerts
      parameters:
        active: true
        silenced: false
        inhibited: false
        filter:
          - alertname!="Watchdog"
  options:
    name-label: job
    collapse-after: 6
  template: |
    {{ $label := printf "metric.%s" (.Options.StringOr "name-label" "job") }}
    {{ $collapse := .Options.IntOr "collapse-after" 6 }}
    {{ $alerts := .Subrequest "alerts" }}
    {{ $services := .JSON.Array "data.result" | sortByString $label "asc" }}
    {{ $total := len $services }}
    {{ $known := and (eq .Response.StatusCode 200) (eq $alerts.Response.StatusCode 200) $alerts.JSON.IsArray (gt $total 0) }}

    {{ $up := 0 }}{{ $down := 0 }}
    {{ range $services }}
      {{ if eq (.String "value.1") "1" }}{{ $up = add $up 1 }}{{ else if eq (.String "value.1") "0" }}{{ $down = add $down 1 }}{{ end }}
    {{ end }}
    {{ $silent := sub $total (add $up $down) }}
    {{ $critical := 0 }}{{ $firing := 0 }}
    {{ if $alerts.JSON.IsArray }}{{ range $alerts.JSON.Array "" }}
      {{ $firing = add $firing 1 }}{{ if eq (.String "labels.severity") "critical" }}{{ $critical = add $critical 1 }}{{ end }}
    {{ end }}{{ end }}

    <style>
      .strip-alertmanager-status { display: flex; flex-wrap: wrap; gap: 3px; margin-top: 1rem; }
      .strip-alertmanager-status > * { flex: 1 1 4px; height: 8px; border-radius: 2px; }
      .services-alertmanager-status { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(22rem, 100%), 1fr)); gap: 0.8rem 3rem; margin-top: 1.4rem; }
      .dot-alertmanager-status { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; }
      .up-alertmanager-status { background: var(--color-positive); }
      .down-alertmanager-status { background: var(--color-negative); }
      .silent-alertmanager-status { box-shadow: inset 0 0 0 1.5px var(--color-primary); }
      .alerts-alertmanager-status { margin-top: 1.4rem; padding-top: 1.2rem; border-top: 1px solid var(--color-separator); }
      .icon-alertmanager-status { width: 1.6rem; height: 1.6rem; flex-shrink: 0; margin-top: 0.2rem; }
    </style>

    <div class="flex justify-between items-center gap-10">
      <p class="size-h3 {{ if or $down $critical }}color-negative{{ else if or (not $known) $silent $firing }}color-primary{{ else }}color-highlight{{ end }}">
        {{ if $down }}{{ $down }} {{ if eq $down 1 }}service{{ else }}services{{ end }} down
        {{ else if $critical }}{{ $critical }} critical {{ if eq $critical 1 }}alert{{ else }}alerts{{ end }}
        {{ else if not $known }}Status unknown
        {{ else if $silent }}{{ $silent }} not reporting
        {{ else if $firing }}{{ $firing }} {{ if eq $firing 1 }}alert{{ else }}alerts{{ end }} firing
        {{ else }}All operational{{ end }}
      </p>
      {{ if $total }}<span class="shrink-0">{{ $up }}/{{ $total }} up</span>{{ end }}
    </div>

    {{ if $total }}
    <div class="strip-alertmanager-status" aria-hidden="true">
      {{ range $services }}<span class="{{ if eq (.String "value.1") "1" }}up{{ else if eq (.String "value.1") "0" }}down{{ else }}silent{{ end }}-alertmanager-status" title="{{ .String $label }}"></span>{{ end }}
    </div>
    {{ end }}

    {{ if not $known }}
      <p class="margin-top-10">
        {{ if ne .Response.StatusCode 200 }}Prometheus returned HTTP {{ .Response.StatusCode }}
        {{ else if ne $alerts.Response.StatusCode 200 }}Alertmanager returned HTTP {{ $alerts.Response.StatusCode }}
        {{ else if not $alerts.JSON.IsArray }}Alertmanager did not return a list of alerts
        {{ else }}The Prometheus query returned no services{{ end }}
      </p>
    {{ end }}

    {{/* Every service when all is well, only the ones that need attention otherwise */}}
    {{ $all := not (or $down $silent $firing) }}
    {{ if and $total (or $all $down $silent) }}
    <ul class="list services-alertmanager-status collapsible-container" data-collapse-after="{{ $collapse }}">
      {{ range $services }}{{ if eq (.String "value.1") "0" }}
        <li class="flex items-center gap-10"><span class="color-highlight text-truncate grow">{{ .String $label }}</span><span class="size-h5 color-negative">Down</span><span class="dot-alertmanager-status down-alertmanager-status"></span></li>
      {{ end }}{{ end }}
      {{ range $services }}{{ if and (ne (.String "value.1") "0") (ne (.String "value.1") "1") }}
        <li class="flex items-center gap-10"><span class="color-highlight text-truncate grow">{{ .String $label }}</span><span class="size-h5 color-primary">No data</span><span class="dot-alertmanager-status silent-alertmanager-status"></span></li>
      {{ end }}{{ end }}
      {{ range $services }}{{ if and $all (eq (.String "value.1") "1") }}
        <li class="flex items-center gap-10"><span class="color-highlight text-truncate grow">{{ .String $label }}</span><span class="size-h5">Up</span><span class="dot-alertmanager-status up-alertmanager-status"></span></li>
      {{ end }}{{ end }}
    </ul>
    {{ end }}

    {{ if $firing }}
    <div class="alerts-alertmanager-status">
      <div class="flex justify-between size-h6 uppercase"><span>Firing alerts</span><span>{{ $firing }}</span></div>
      <ul class="list list-gap-14 margin-top-10 collapsible-container" data-collapse-after="{{ $collapse }}">
      {{ range $alerts.JSON.Array "" }}{{ if eq (.String "labels.severity") "critical" }}
        <li class="flex gap-10">
          <svg class="icon-alertmanager-status color-negative" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8v5m0 3h.01M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
          <div class="grow min-width-0">
            <div class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String "labels.alertname" }}</span><span class="shrink-0" {{ .String "startsAt" | parseRelativeTime "rfc3339" }}></span></div>
            <div class="size-h5">{{ with .String "labels.severity" }}<span class="color-negative">{{ . }}</span>{{ end }} {{ .String "annotations.summary" }}</div>
          </div>
        </li>
      {{ end }}{{ end }}
      {{ range $alerts.JSON.Array "" }}{{ if ne (.String "labels.severity") "critical" }}
        <li class="flex gap-10">
          <svg class="icon-alertmanager-status color-primary" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 9v4m0 3h.01M10.3 4 2.7 17.2A2 2 0 0 0 4.4 20h15.2a2 2 0 0 0 1.7-2.8L13.7 4a2 2 0 0 0-3.4 0Z"/></svg>
          <div class="grow min-width-0">
            <div class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String "labels.alertname" }}</span><span class="shrink-0" {{ .String "startsAt" | parseRelativeTime "rfc3339" }}></span></div>
            <div class="size-h5">{{ with .String "labels.severity" }}<span class="color-primary">{{ . }}</span>{{ end }} {{ .String "annotations.summary" }}</div>
          </div>
        </li>
      {{ end }}{{ end }}
      </ul>
    </div>
    {{ end }}
```

## Environment variables

- `PROMETHEUS_URL` - the URL of your Prometheus server, without a trailing slash, e.g. `http://prometheus:9090`
- `ALERTMANAGER_URL` - the URL of your Alertmanager, without a trailing slash, e.g. `http://alertmanager:9093`. The widget title links to it, so use an address your browser can open too, or remove `title-url`

If either needs a login, add `headers` or `basic-auth` next to its `url`.

## Options

- `name-label` - the Prometheus label to show as the service name. Default `job`; keep it in sync with the query
- `collapse-after` - how many services, and how many alerts, to show before "show more". Default `6`

## Customizing

**Which alerts are shown.** `filter` takes Alertmanager [matchers](https://prometheus.io/docs/alerting/latest/configuration/#matcher), and an alert has to match all of them:

```yaml
filter:
  - alertname!="Watchdog"
  - severity=~"warning|critical"
  - team="infra"
```

Silenced and inhibited alerts are left out. Set `silenced` or `inhibited` to `true` to include them. Only `severity="critical"` counts as critical.

**Which services are checked.** The query can be any PromQL that returns one series per service, with `1` for up, `0` for down and anything else for not reporting. For example, for [blackbox exporter](https://github.com/prometheus/blackbox_exporter) probes, with `name-label: instance`:

```yaml
query: min by (instance) (probe_success) or count by (instance) (last_over_time(probe_success[1d])) * 0 - 1
```

A service you removed on purpose shows as "No data" until it leaves the `[1d]` window.
