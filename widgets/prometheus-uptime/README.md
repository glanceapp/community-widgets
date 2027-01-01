# Prometheus Uptime

Shows the last 24 hours of every service [Prometheus](https://prometheus.io) monitors, one bar per half hour, with its uptime. Services with the most trouble come first.

A bar is red by the share of that half hour the service was not up. Half hours without any data are grey and count as not up, so a gap never makes the figure look better than it was. Hover over a bar for its time and percentage.

![](preview.png)

```yaml
- type: custom-api
  title: Uptime
  cache: 5m
  url: ${PROMETHEUS_URL}/api/v1/query
  parameters:
    # For each half hour of the last day, the share of minutes in which the service was up
    query: (sum_over_time((min by (job) (up))[30m:1m]) / scalar(count_over_time(vector(1)[30m:1m])))[24h:30m]
  subrequests:
    # The same half hours without gaps, to find the missing ones
    slots:
      url: ${PROMETHEUS_URL}/api/v1/query
      parameters:
        query: vector(1)[24h:30m]
  options:
    name-label: job
    collapse-after: 6
  template: |
    {{ $label := printf "metric.%s" (.Options.StringOr "name-label" "job") }}
    {{ $slotsResponse := .Subrequest "slots" }}
    {{ $slots := $slotsResponse.JSON.Array "data.result.0.values" }}
    {{/* Fewest fully up half hours first */}}
    {{ $services := .JSON.Array "data.result" | sortByString $label "asc" | sortByInt "values.#(1==\"1\")#|#" "asc" }}

    {{ if or (ne .Response.StatusCode 200) (ne $slotsResponse.Response.StatusCode 200) (not $slots) (not $services) }}
      <p class="size-h3 color-primary">Uptime unknown</p>
      <p class="margin-top-5">{{ if ne .Response.StatusCode 200 }}Prometheus returned HTTP {{ .Response.StatusCode }}{{ else if ne $slotsResponse.Response.StatusCode 200 }}Prometheus returned HTTP {{ $slotsResponse.Response.StatusCode }}{{ else }}The Prometheus query returned no services{{ end }}</p>
    {{ else }}
    <style>
      .services-prometheus-uptime { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(26rem, 100%), 1fr)); gap: 1.4rem 3rem; }
      .bars-prometheus-uptime { display: flex; gap: 2px; height: 2rem; margin-top: 0.5rem; }
      .bars-prometheus-uptime > * { flex: 1; min-width: 0; border-radius: 1px; background: linear-gradient(to top, var(--color-positive) var(--up), var(--color-negative) 0); }
      .bars-prometheus-uptime > .none-prometheus-uptime { background: var(--color-text-subdue); opacity: 0.35; }
    </style>
    <p class="size-h5 margin-bottom-10">Last 24 hours, newest on the right</p>
    <ul class="list services-prometheus-uptime collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 6 }}">
      {{ range $services }}
      {{ $points := .Array "values" }}
      {{ $sum := 0.0 }}{{ range $points }}{{ $sum = add $sum (.Float "1") }}{{ end }}
      {{ $percent := mul 100.0 (div $sum (len $slots)) }}
      <li>
        <div class="flex justify-between gap-10">
          <span class="color-highlight text-truncate">{{ .String $label }}</span>
          {{/* Rounded down, so only a full day shows 100% */}}
          <span class="shrink-0{{ if lt $percent 99.0 }} color-negative{{ end }}">{{ if ge $percent 99.9999 }}100{{ else if lt $percent 0.01 }}0{{ else }}{{ printf "%.2f" (sub $percent 0.00499) }}{{ end }}%</span>
        </div>
        <div class="bars-prometheus-uptime" aria-hidden="true">
          {{ $next := 0 }}
          {{ range $slots }}
            {{ $end := .Int "0" }}{{ $time := printf "%s to %s" (printf "%d" (sub $end 1800) | parseLocalTime "unix" | formatTime "15:04") (printf "%d" $end | parseLocalTime "unix" | formatTime "15:04") }}
            {{ $up := -1.0 }}
            {{ if lt $next (len $points) }}{{ $point := index $points $next }}{{ if eq ($point.Int "0") $end }}{{ $up = mul 100.0 ($point.Float "1") }}{{ $next = add $next 1 }}{{ end }}{{ end }}
            {{ if lt $up 0.0 }}<span class="none-prometheus-uptime" title="{{ $time }}: no data"></span>
            {{/* At least a fifth red, or a short outage would be invisible */}}
            {{ else }}<span style="--up: {{ if and (gt $up 80.0) (lt $up 99.9999) }}80{{ else }}{{ printf "%.0f" $up }}{{ end }}%" title="{{ $time }}: {{ printf "%.0f" $up }}% up"></span>{{ end }}
          {{ end }}
        </div>
      </li>
      {{ end }}
    </ul>
    {{ end }}
```

The colours come from your theme. The preview uses a green `positive-color`; without one, Glance shows "up" in the primary colour.

## Environment variables

- `PROMETHEUS_URL` - the URL of your Prometheus server, without a trailing slash, e.g. `http://prometheus:9090`

If it needs a login, add `headers` or `basic-auth` next to both `url`s. The times shown on hover use the time zone of the Glance container, which you can set with the `TZ` environment variable.

## Options

- `name-label` - the Prometheus label to show as the service name. Default `job`; keep it in sync with the query
- `collapse-after` - how many services to show before "show more". Default `6`

## Customizing

Replace `min by (job) (up)` in the query with any PromQL that returns one series per service, with `1` for up and `0` for down. For example, for [blackbox exporter](https://github.com/prometheus/blackbox_exporter) probes, with `name-label: instance`:

```yaml
query: (sum_over_time((min by (instance) (probe_success))[30m:1m]) / scalar(count_over_time(vector(1)[30m:1m])))[24h:30m]
```

## Good to know

- A half hour appears once it is over, so an outage can take up to 30 minutes to show. This widget is for history, not for current status.
- A service added today starts with a low percentage, because the time before it existed counts as not up.
- Prometheus keeps using the last value for up to 5 minutes after the data stops, so very short gaps do not show.
