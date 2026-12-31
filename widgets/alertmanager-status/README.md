# Alertmanager Status

Answers "is anything wrong?" in one line, then lists the reasons: services that are down, services that stopped reporting, and firing [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) alerts, critical ones first. Service state comes from [Prometheus](https://prometheus.io).

It only says "All systems operational" when both answered, every service is up and no alert is firing. Missing data is never shown as healthy.

![](preview.png)

With nothing wrong:

![](preview-ok.png)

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
    collapse-after: 5
  template: |
    {{ $label := printf "metric.%s" (.Options.StringOr "name-label" "job") }}
    {{ $alerts := .Subrequest "alerts" }}
    {{ $services := .JSON.Array "data.result" }}
    {{ $known := and (eq .Response.StatusCode 200) (eq $alerts.Response.StatusCode 200) $alerts.JSON.IsArray (gt (len $services) 0) }}

    {{ $down := 0 }}{{ $silent := 0 }}
    {{ range $services }}
      {{ if eq (.String "value.1") "0" }}{{ $down = add $down 1 }}{{ else if ne (.String "value.1") "1" }}{{ $silent = add $silent 1 }}{{ end }}
    {{ end }}
    {{ $critical := 0 }}{{ $warnings := 0 }}
    {{ if $alerts.JSON.IsArray }}{{ range $alerts.JSON.Array "" }}
      {{ if eq (.String "labels.severity") "critical" }}{{ $critical = add $critical 1 }}{{ else }}{{ $warnings = add $warnings 1 }}{{ end }}
    {{ end }}{{ end }}

    {{ if gt $down 0 }}
      <p class="size-h3 color-negative">{{ $down }} {{ if eq $down 1 }}service{{ else }}services{{ end }} down</p>
    {{ else if gt $critical 0 }}
      <p class="size-h3 color-negative">{{ $critical }} critical {{ if eq $critical 1 }}alert{{ else }}alerts{{ end }}</p>
    {{ else if not $known }}
      <p class="size-h3 color-primary">Status unknown</p>
    {{ else if gt $silent 0 }}
      <p class="size-h3 color-primary">{{ $silent }} {{ if eq $silent 1 }}service{{ else }}services{{ end }} not reporting</p>
    {{ else if gt $warnings 0 }}
      <p class="size-h3 color-primary">{{ $warnings }} {{ if eq $warnings 1 }}alert{{ else }}alerts{{ end }} firing</p>
    {{ else }}
      <p class="size-h3 color-positive">All systems operational</p>
    {{ end }}

    {{ if not $known }}
      <p>
        {{ if ne .Response.StatusCode 200 }}Prometheus returned HTTP {{ .Response.StatusCode }}
        {{ else if ne $alerts.Response.StatusCode 200 }}Alertmanager returned HTTP {{ $alerts.Response.StatusCode }}
        {{ else if not $alerts.JSON.IsArray }}Alertmanager did not return a list of alerts
        {{ else }}The Prometheus query returned no services{{ end }}
      </p>
    {{ else if not (or $down $silent $critical $warnings) }}
      <p>{{ len $services }} {{ if eq (len $services) 1 }}service{{ else }}services{{ end }} up</p>
    {{ end }}

    {{ if or $down $silent $critical $warnings }}
    <ul class="list list-gap-10 margin-top-10 collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 5 }}">
      {{ range $services }}{{ if eq (.String "value.1") "0" }}
        <li class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String $label }}</span><span class="color-negative shrink-0">Down</span></li>
      {{ end }}{{ end }}
      {{ range $services }}{{ if and (ne (.String "value.1") "0") (ne (.String "value.1") "1") }}
        <li class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String $label }}</span><span class="color-primary shrink-0">No data</span></li>
      {{ end }}{{ end }}
      {{ if $alerts.JSON.IsArray }}
      {{ range $alerts.JSON.Array "" }}{{ if eq (.String "labels.severity") "critical" }}
        <li>
          <div class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String "labels.alertname" }}</span><span class="color-negative shrink-0" {{ .String "startsAt" | parseRelativeTime "rfc3339" }}></span></div>
          {{ with .String "annotations.summary" }}<div class="size-h5">{{ . }}</div>{{ end }}
        </li>
      {{ end }}{{ end }}
      {{ range $alerts.JSON.Array "" }}{{ if ne (.String "labels.severity") "critical" }}
        <li>
          <div class="flex justify-between gap-10"><span class="color-highlight text-truncate">{{ .String "labels.alertname" }}</span><span class="color-primary shrink-0" {{ .String "startsAt" | parseRelativeTime "rfc3339" }}></span></div>
          {{ with .String "annotations.summary" }}<div class="size-h5">{{ . }}</div>{{ end }}
        </li>
      {{ end }}{{ end }}
      {{ end }}
    </ul>
    {{ end }}
```

## Environment variables

- `PROMETHEUS_URL` - the URL of your Prometheus server, without a trailing slash, e.g. `http://prometheus:9090`
- `ALERTMANAGER_URL` - the URL of your Alertmanager, without a trailing slash, e.g. `http://alertmanager:9093`. The widget title links to it, so use an address your browser can open too, or remove `title-url`

If either needs a login, add `headers` or `basic-auth` next to its `url`.

## Options

- `name-label` - the Prometheus label to show as the service name. Default `job`; keep it in sync with the query
- `collapse-after` - how many rows to show before "show more". Default `5`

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
