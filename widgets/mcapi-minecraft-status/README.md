# Minecraft server status (MCAPI.TR)

Status for Minecraft **Java**, **Legacy Java** and **Bedrock** servers, powered by [MCAPI.TR](https://mcapi.tr), a free Minecraft server status API. No account and no API key are needed.

Two variants are included:

1. **Server card** (one server per widget): online/offline, players with a fill bar, latency, version, MOTD, server icon and a 24h / 7d / 30d player history chart.
2. **Server list** (many servers in one widget): one row per server with icon, online state, players, version and latency.

![Server card preview](preview.png)

![Server list preview](preview-list.png)

## Variant 1: Server card

```yaml
- type: custom-api
  title: Minecraft server
  cache: 3m
  options:
    address: ${MCAPI_SERVER_ADDRESS}   # e.g. mc.hypixel.net or play.example.net:25565
    edition: java                      # java | bedrock | legacy
    # name: My server                  # display name, defaults to the address
    # show-icon: true
    # show-motd: true
    # show-version: true
    # show-latency: true
    # show-edition: false
    # show-player-bar: true
    # show-history: true
    # history-period: 24h              # 24h | 7d | 30d
    # compact: false                   # one-line card: no MOTD, player bar or history
    # show-attribution: true
  template: |
    {{/* MCAPI.TR Minecraft server status for Glance. Docs: https://mcapi.tr/api-docs */}}
    {{ $o := .Options }}
    {{ $address := $o.StringOr "address" "" }}
    {{ $edition := $o.StringOr "edition" "java" }}
    {{ $isBedrock := eq $edition "bedrock" }}
    {{ $isLegacy := eq $edition "legacy" }}
    {{ $name := $o.StringOr "name" $address }}
    {{ $compact := $o.BoolOr "compact" false }}
    {{ $showIcon := $o.BoolOr "show-icon" true }}
    {{ $showMotd := and (not $compact) ($o.BoolOr "show-motd" true) }}
    {{ $showVersion := $o.BoolOr "show-version" true }}
    {{ $showLatency := $o.BoolOr "show-latency" true }}
    {{ $showEdition := $o.BoolOr "show-edition" false }}
    {{ $showBar := and (not $compact) ($o.BoolOr "show-player-bar" true) }}
    {{ $showHistory := and (not $compact) ($o.BoolOr "show-history" true) }}
    {{ $showAttribution := $o.BoolOr "show-attribution" true }}
    {{ $period := $o.StringOr "history-period" "24h" }}

    {{ if eq $address "" }}
      <p class="color-negative">Set <code>options.address</code> to a Minecraft server address.</p>
    {{ else }}
      {{
        $res := newRequest (concat "https://mcapi.tr/api/v1/status/" $address)
          | withParameter "bedrock" (printf "%t" $isBedrock)
          | withParameter "legacy" (printf "%t" $isLegacy)
          | getResponse
      }}
      {{ $code := $res.Response.StatusCode }}

      {{ if or (eq $code 200) (eq $code 404) }}
        {{ $online := $res.JSON.Bool "online" }}
        {{ $favicon := $res.JSON.String "favicon" }}
        {{ $iconOk := ne (findMatch "^data:image/png;base64,[A-Za-z0-9+/=]+$" $favicon) "" }}
        {{ $playersOnline := $res.JSON.Int "players.online" }}
        {{ $playersMax := $res.JSON.Int "players.max" }}

        <div style="display:flex; align-items:center; gap:12px;">
          {{ if $showIcon }}
            {{ if and $online $iconOk }}
              <img src="{{ $favicon | safeURL }}" alt="" width="48" height="48" style="width:48px; height:48px; flex-shrink:0; border-radius:4px; image-rendering:pixelated;">
            {{ else }}
              <div style="width:48px; height:48px; flex-shrink:0; border-radius:4px; background:currentColor; opacity:0.12;"></div>
            {{ end }}
          {{ end }}

          <div style="flex-grow:1; min-width:0;">
            <div style="display:flex; align-items:center; gap:6px; min-width:0;">
              {{ if $online }}
                <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-positive); flex-shrink:0;" data-popover-type="text" data-popover-text="Online"></span>
              {{ else }}
                <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-negative); flex-shrink:0;" data-popover-type="text" data-popover-text="Offline"></span>
              {{ end }}
              <span class="size-h4 text-truncate color-highlight" style="min-width:0;">{{ $name }}</span>
            </div>
            <ul class="list-horizontal-text">
              {{ if $online }}
                {{ if $res.JSON.Bool "stale" }}
                  <li class="color-negative" data-popover-type="text" data-popover-text="The server could not be reached on the last attempt. These are the last known values.">Last known <span {{ $res.JSON.String "observed_at" | parseTime "rfc3339" | toRelativeTime }}></span></li>
                {{ end }}
                {{ if $showEdition }}<li>{{ if $isBedrock }}Bedrock{{ else if $isLegacy }}Legacy Java{{ else }}Java{{ end }}</li>{{ end }}
                {{ if and $showVersion (ne ($res.JSON.String "version.name") "") }}<li>{{ $res.JSON.String "version.name" }}</li>{{ end }}
                {{ if and $showLatency (ne ($res.JSON.String "roundTripLatency") "") }}
                  <li data-popover-type="text" data-popover-text="Round-trip time measured from MCAPI.TR's servers, not from your network.">{{ $res.JSON.Int "roundTripLatency" }} ms</li>
                {{ end }}
              {{ else }}
                <li>Offline</li>
                {{ if ne ($res.JSON.String "reason_code") "" }}<li class="color-subdue">{{ $res.JSON.String "reason_code" }}</li>{{ end }}
              {{ end }}
            </ul>
          </div>

          <div style="text-align:right; flex-shrink:0;">
            {{ if $online }}
              <div class="size-h3 color-highlight">{{ $playersOnline | formatNumber }}</div>
              <div class="size-h6 color-subdue">/ {{ $playersMax | formatNumber }}</div>
            {{ else }}
              <div class="size-h3 color-subdue">-</div>
              <div class="size-h6 color-subdue">players</div>
            {{ end }}
          </div>
        </div>

        {{ if $online }}
          {{ if $showMotd }}
            <div class="size-h6 color-paragraph" style="margin-top:10px;">
              {{ range $res.JSON.Array "motd.clean_lines" }}
                {{ $line := trimSpace (.String "") }}
                {{ if ne $line "" }}<div class="text-truncate">{{ $line }}</div>{{ end }}
              {{ end }}
            </div>
          {{ end }}
          {{ if and $showBar (gt $playersMax 0) }}
            {{ $pct := mul (div ($playersOnline | toFloat) ($playersMax | toFloat)) 100 }}
            <div style="position:relative; margin-top:10px; height:6px; border-radius:3px; overflow:hidden;">
              <div style="position:absolute; left:0; top:0; right:0; bottom:0; background:currentColor; opacity:0.12;"></div>
              <div style="position:absolute; left:0; top:0; bottom:0; width:{{ printf "%.1f" $pct }}%; max-width:100%; background-color:var(--color-positive);"></div>
            </div>
          {{ end }}
        {{ end }}

        {{ if $showHistory }}
          {{
            $hist := newRequest (concat "https://mcapi.tr/api/v1/history/" $address)
              | withParameter "period" $period
              | withParameter "bedrock" (printf "%t" $isBedrock)
              | getResponse
          }}
          {{ $pts := $hist.JSON.Array "data.points" }}
          <div style="margin-top:14px;">
            {{ if and (eq $hist.Response.StatusCode 200) (gt (len $pts) 0) }}
              {{ $peak := $hist.JSON.Float "data.summary.peak_players" }}
              {{ if le $peak 0.0 }}{{ $peak = 1.0 }}{{ end }}{{/* no players in the period: avoid dividing by zero */}}
              <div style="display:flex; align-items:flex-end; gap:1px; height:48px;">
                {{ range $pts }}
                  {{ $pct := mul (div (.Float "average_players") $peak) 100 }}
                  {{ if eq (.Int "online_samples") 0 }}
                    <div style="flex:1; min-width:1px; height:{{ printf "%.1f" $pct }}%; min-height:2px; background-color:var(--color-negative);" data-popover-type="text" data-popover-text="{{ replaceAll "T" " " (trimSuffix ":00.000Z" (.String "timestamp")) }} UTC: no successful observation"></div>
                  {{ else }}
                    <div style="flex:1; min-width:1px; height:{{ printf "%.1f" $pct }}%; min-height:2px; background-color:var(--color-primary); opacity:0.85;" data-popover-type="text" data-popover-text="{{ replaceAll "T" " " (trimSuffix ":00.000Z" (.String "timestamp")) }} UTC: avg {{ .Float "average_players" | toInt | formatNumber }}, max {{ .Int "max_players" | formatNumber }} players"></div>
                  {{ end }}
                {{ end }}
              </div>
              <div class="size-h6 color-subdue" style="display:flex; justify-content:space-between; gap:8px; margin-top:4px;">
                <span>{{ if eq $period "7d" }}Last 7 days{{ else if eq $period "30d" }}Last 30 days{{ else }}Last 24 hours{{ end }}</span>
                <span>
                  Peak {{ $hist.JSON.Int "data.summary.peak_players" | formatNumber }}
                  &middot;
                  <span data-popover-type="text" data-popover-text="Share of MCAPI.TR observations in which the server answered. It is an observation rate, not guaranteed uptime.">observed online {{ printf "%.1f" ($hist.JSON.Float "data.summary.observed_online_percentage") }}%</span>
                </span>
              </div>
            {{ else }}
              <div class="size-h6 color-subdue">No player history recorded yet.</div>
            {{ end }}
          </div>
        {{ end }}
      {{ else }}
        <p class="color-negative">MCAPI.TR returned HTTP {{ $code }}. The API may be rate limiting this server or temporarily unavailable.</p>
      {{ end }}

      {{ if $showAttribution }}
        <div class="size-h6 color-subdue" style="margin-top:8px; text-align:right;">Data by <a href="https://mcapi.tr" target="_blank" rel="noreferrer">MCAPI.TR</a></div>
      {{ end }}
    {{ end }}
```

### Options

| Option | Default | Description |
| --- | --- | --- |
| `address` | (required) | Server address, optionally with a port (`play.example.net:25565`). Must be publicly reachable: MCAPI.TR refuses private and local addresses. |
| `edition` | `java` | `java`, `bedrock` or `legacy`. Bedrock servers need `bedrock`, even on the default port 19132. |
| `name` | the address | Display name. |
| `show-icon` | `true` | Server icon (Java servers that set one; Bedrock has none). A neutral placeholder is shown otherwise. |
| `show-motd` | `true` | MOTD as plain text, one line per MOTD line. |
| `show-version` | `true` | Version string reported by the server. |
| `show-latency` | `true` | Latency in ms. |
| `show-edition` | `false` | Adds "Java", "Bedrock" or "Legacy Java" next to the version. |
| `show-player-bar` | `true` | Fill bar for online / max players. |
| `show-history` | `true` | Player history chart (average players per bucket). |
| `history-period` | `24h` | `24h`, `7d` or `30d`. |
| `compact` | `false` | One-line card without MOTD, player bar and history. |
| `show-attribution` | `true` | Small "Data by MCAPI.TR" link. |

### Several servers

Use one widget per server. The template is shared with a YAML anchor, as described in the Glance `custom-api` docs (`options` section):

```yaml
custom-widgets:
  - &mcapi-server
    type: custom-api
    cache: 3m
    template: |
      {{/* MCAPI.TR Minecraft server status for Glance. Docs: https://mcapi.tr/api-docs */}}
      {{ $o := .Options }}
      {{ $address := $o.StringOr "address" "" }}
      {{ $edition := $o.StringOr "edition" "java" }}
      {{ $isBedrock := eq $edition "bedrock" }}
      {{ $isLegacy := eq $edition "legacy" }}
      {{ $name := $o.StringOr "name" $address }}
      {{ $compact := $o.BoolOr "compact" false }}
      {{ $showIcon := $o.BoolOr "show-icon" true }}
      {{ $showMotd := and (not $compact) ($o.BoolOr "show-motd" true) }}
      {{ $showVersion := $o.BoolOr "show-version" true }}
      {{ $showLatency := $o.BoolOr "show-latency" true }}
      {{ $showEdition := $o.BoolOr "show-edition" false }}
      {{ $showBar := and (not $compact) ($o.BoolOr "show-player-bar" true) }}
      {{ $showHistory := and (not $compact) ($o.BoolOr "show-history" true) }}
      {{ $showAttribution := $o.BoolOr "show-attribution" true }}
      {{ $period := $o.StringOr "history-period" "24h" }}

      {{ if eq $address "" }}
        <p class="color-negative">Set <code>options.address</code> to a Minecraft server address.</p>
      {{ else }}
        {{
          $res := newRequest (concat "https://mcapi.tr/api/v1/status/" $address)
            | withParameter "bedrock" (printf "%t" $isBedrock)
            | withParameter "legacy" (printf "%t" $isLegacy)
            | getResponse
        }}
        {{ $code := $res.Response.StatusCode }}

        {{ if or (eq $code 200) (eq $code 404) }}
          {{ $online := $res.JSON.Bool "online" }}
          {{ $favicon := $res.JSON.String "favicon" }}
          {{ $iconOk := ne (findMatch "^data:image/png;base64,[A-Za-z0-9+/=]+$" $favicon) "" }}
          {{ $playersOnline := $res.JSON.Int "players.online" }}
          {{ $playersMax := $res.JSON.Int "players.max" }}

          <div style="display:flex; align-items:center; gap:12px;">
            {{ if $showIcon }}
              {{ if and $online $iconOk }}
                <img src="{{ $favicon | safeURL }}" alt="" width="48" height="48" style="width:48px; height:48px; flex-shrink:0; border-radius:4px; image-rendering:pixelated;">
              {{ else }}
                <div style="width:48px; height:48px; flex-shrink:0; border-radius:4px; background:currentColor; opacity:0.12;"></div>
              {{ end }}
            {{ end }}

            <div style="flex-grow:1; min-width:0;">
              <div style="display:flex; align-items:center; gap:6px; min-width:0;">
                {{ if $online }}
                  <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-positive); flex-shrink:0;" data-popover-type="text" data-popover-text="Online"></span>
                {{ else }}
                  <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-negative); flex-shrink:0;" data-popover-type="text" data-popover-text="Offline"></span>
                {{ end }}
                <span class="size-h4 text-truncate color-highlight" style="min-width:0;">{{ $name }}</span>
              </div>
              <ul class="list-horizontal-text">
                {{ if $online }}
                  {{ if $res.JSON.Bool "stale" }}
                    <li class="color-negative" data-popover-type="text" data-popover-text="The server could not be reached on the last attempt. These are the last known values.">Last known <span {{ $res.JSON.String "observed_at" | parseTime "rfc3339" | toRelativeTime }}></span></li>
                  {{ end }}
                  {{ if $showEdition }}<li>{{ if $isBedrock }}Bedrock{{ else if $isLegacy }}Legacy Java{{ else }}Java{{ end }}</li>{{ end }}
                  {{ if and $showVersion (ne ($res.JSON.String "version.name") "") }}<li>{{ $res.JSON.String "version.name" }}</li>{{ end }}
                  {{ if and $showLatency (ne ($res.JSON.String "roundTripLatency") "") }}
                    <li data-popover-type="text" data-popover-text="Round-trip time measured from MCAPI.TR's servers, not from your network.">{{ $res.JSON.Int "roundTripLatency" }} ms</li>
                  {{ end }}
                {{ else }}
                  <li>Offline</li>
                  {{ if ne ($res.JSON.String "reason_code") "" }}<li class="color-subdue">{{ $res.JSON.String "reason_code" }}</li>{{ end }}
                {{ end }}
              </ul>
            </div>

            <div style="text-align:right; flex-shrink:0;">
              {{ if $online }}
                <div class="size-h3 color-highlight">{{ $playersOnline | formatNumber }}</div>
                <div class="size-h6 color-subdue">/ {{ $playersMax | formatNumber }}</div>
              {{ else }}
                <div class="size-h3 color-subdue">-</div>
                <div class="size-h6 color-subdue">players</div>
              {{ end }}
            </div>
          </div>

          {{ if $online }}
            {{ if $showMotd }}
              <div class="size-h6 color-paragraph" style="margin-top:10px;">
                {{ range $res.JSON.Array "motd.clean_lines" }}
                  {{ $line := trimSpace (.String "") }}
                  {{ if ne $line "" }}<div class="text-truncate">{{ $line }}</div>{{ end }}
                {{ end }}
              </div>
            {{ end }}
            {{ if and $showBar (gt $playersMax 0) }}
              {{ $pct := mul (div ($playersOnline | toFloat) ($playersMax | toFloat)) 100 }}
              <div style="position:relative; margin-top:10px; height:6px; border-radius:3px; overflow:hidden;">
                <div style="position:absolute; left:0; top:0; right:0; bottom:0; background:currentColor; opacity:0.12;"></div>
                <div style="position:absolute; left:0; top:0; bottom:0; width:{{ printf "%.1f" $pct }}%; max-width:100%; background-color:var(--color-positive);"></div>
              </div>
            {{ end }}
          {{ end }}

          {{ if $showHistory }}
            {{
              $hist := newRequest (concat "https://mcapi.tr/api/v1/history/" $address)
                | withParameter "period" $period
                | withParameter "bedrock" (printf "%t" $isBedrock)
                | getResponse
            }}
            {{ $pts := $hist.JSON.Array "data.points" }}
            <div style="margin-top:14px;">
              {{ if and (eq $hist.Response.StatusCode 200) (gt (len $pts) 0) }}
                {{ $peak := $hist.JSON.Float "data.summary.peak_players" }}
                {{ if le $peak 0.0 }}{{ $peak = 1.0 }}{{ end }}{{/* no players in the period: avoid dividing by zero */}}
                <div style="display:flex; align-items:flex-end; gap:1px; height:48px;">
                  {{ range $pts }}
                    {{ $pct := mul (div (.Float "average_players") $peak) 100 }}
                    {{ if eq (.Int "online_samples") 0 }}
                      <div style="flex:1; min-width:1px; height:{{ printf "%.1f" $pct }}%; min-height:2px; background-color:var(--color-negative);" data-popover-type="text" data-popover-text="{{ replaceAll "T" " " (trimSuffix ":00.000Z" (.String "timestamp")) }} UTC: no successful observation"></div>
                    {{ else }}
                      <div style="flex:1; min-width:1px; height:{{ printf "%.1f" $pct }}%; min-height:2px; background-color:var(--color-primary); opacity:0.85;" data-popover-type="text" data-popover-text="{{ replaceAll "T" " " (trimSuffix ":00.000Z" (.String "timestamp")) }} UTC: avg {{ .Float "average_players" | toInt | formatNumber }}, max {{ .Int "max_players" | formatNumber }} players"></div>
                    {{ end }}
                  {{ end }}
                </div>
                <div class="size-h6 color-subdue" style="display:flex; justify-content:space-between; gap:8px; margin-top:4px;">
                  <span>{{ if eq $period "7d" }}Last 7 days{{ else if eq $period "30d" }}Last 30 days{{ else }}Last 24 hours{{ end }}</span>
                  <span>
                    Peak {{ $hist.JSON.Int "data.summary.peak_players" | formatNumber }}
                    &middot;
                    <span data-popover-type="text" data-popover-text="Share of MCAPI.TR observations in which the server answered. It is an observation rate, not guaranteed uptime.">observed online {{ printf "%.1f" ($hist.JSON.Float "data.summary.observed_online_percentage") }}%</span>
                  </span>
                </div>
              {{ else }}
                <div class="size-h6 color-subdue">No player history recorded yet.</div>
              {{ end }}
            </div>
          {{ end }}
        {{ else }}
          <p class="color-negative">MCAPI.TR returned HTTP {{ $code }}. The API may be rate limiting this server or temporarily unavailable.</p>
        {{ end }}

        {{ if $showAttribution }}
          <div class="size-h6 color-subdue" style="margin-top:8px; text-align:right;">Data by <a href="https://mcapi.tr" target="_blank" rel="noreferrer">MCAPI.TR</a></div>
        {{ end }}
      {{ end }}

pages:
  - name: Home
    columns:
      - size: small
        widgets:
          - <<: *mcapi-server
            title: Hypixel
            options:
              address: mc.hypixel.net
          - <<: *mcapi-server
            title: The Hive (Bedrock)
            options:
              address: geo.hivebedrock.network:19132
              edition: bedrock
              history-period: 7d
          - <<: *mcapi-server
            title: My server (compact)
            options:
              address: ${MCAPI_SERVER_ADDRESS}
              compact: true
```

## Variant 2: Server list

```yaml
- type: custom-api
  title: Minecraft servers
  cache: 5m
  url: https://mcapi.tr/api/v1/status/bulk
  method: POST
  body-type: json
  headers:
    Content-Type: application/json
  body:
    servers:                       # up to 50 entries; bedrock: true for Bedrock servers
      - address: mc.hypixel.net
      - address: geo.hivebedrock.network:19132
        bedrock: true
      - address: play.example.net
  options:
    collapse-after: 5
    # show-icon: true
    # show-motd: false             # first MOTD line under the name
    # show-version: true
    # show-latency: true
    # show-attribution: true
  template: |
    {{/* MCAPI.TR multi-server status list for Glance. Docs: https://mcapi.tr/api-docs */}}
    {{ $showIcon := .Options.BoolOr "show-icon" true }}
    {{ $showMotd := .Options.BoolOr "show-motd" false }}
    {{ $showVersion := .Options.BoolOr "show-version" true }}
    {{ $showLatency := .Options.BoolOr "show-latency" true }}

    {{ if eq .Response.StatusCode 200 }}
      <ul class="list list-gap-10 collapsible-container" data-collapse-after="{{ .Options.IntOr "collapse-after" 5 }}">
        {{ range .JSON.Array "data" }}
          {{ $online := .Bool "data.online" }}
          {{ $favicon := .String "data.favicon" }}
          {{ $iconOk := ne (findMatch "^data:image/png;base64,[A-Za-z0-9+/=]+$" $favicon) "" }}
          <li style="display:flex; align-items:center; gap:10px;">
            {{ if $showIcon }}
              {{ if and $online $iconOk }}
                <img src="{{ $favicon | safeURL }}" alt="" width="40" height="40" style="width:40px; height:40px; flex-shrink:0; border-radius:4px; image-rendering:pixelated;">
              {{ else }}
                <div style="width:40px; height:40px; flex-shrink:0; border-radius:4px; background:currentColor; opacity:0.12;"></div>
              {{ end }}
            {{ end }}

            <div style="flex-grow:1; min-width:0;">
              <div style="display:flex; align-items:center; gap:6px; min-width:0;">
                {{ if $online }}
                  <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-positive); flex-shrink:0;" data-popover-type="text" data-popover-text="Online"></span>
                {{ else }}
                  <span style="width:8px; height:8px; border-radius:50%; background-color:var(--color-negative); flex-shrink:0;" data-popover-type="text" data-popover-text="Offline"></span>
                {{ end }}
                <span class="size-h4 text-truncate color-highlight" style="min-width:0;">{{ .String "address" }}</span>
              </div>
              <ul class="list-horizontal-text">
                {{ if $online }}
                  {{ if .Bool "data.stale" }}<li class="color-negative">Last known</li>{{ end }}
                  {{ if and $showVersion (ne (.String "data.version.name") "") }}<li>{{ .String "data.version.name" }}</li>{{ end }}
                  {{ if and $showLatency (ne (.String "data.roundTripLatency") "") }}
                    <li data-popover-type="text" data-popover-text="Round-trip time measured from MCAPI.TR's servers, not from your network.">{{ .Int "data.roundTripLatency" }} ms</li>
                  {{ end }}
                {{ else }}
                  <li>Offline</li>
                {{ end }}
              </ul>
              {{ if and $showMotd $online (ne (trimSpace (.String "data.motd.clean_lines.0")) "") }}
                <div class="size-h6 color-paragraph text-truncate">{{ trimSpace (.String "data.motd.clean_lines.0") }}</div>
              {{ end }}
            </div>

            <div style="text-align:right; flex-shrink:0;">
              {{ if $online }}
                <div class="size-h4 color-highlight">{{ .Int "data.players.online" | formatNumber }}</div>
                <div class="size-h6 color-subdue">/ {{ .Int "data.players.max" | formatNumber }}</div>
              {{ else }}
                <div class="size-h4 color-subdue">-</div>
              {{ end }}
            </div>
          </li>
        {{ end }}
      </ul>
      {{ if .Options.BoolOr "show-attribution" true }}
        <div class="size-h6 color-subdue" style="margin-top:8px; text-align:right;">Data by <a href="https://mcapi.tr" target="_blank" rel="noreferrer">MCAPI.TR</a></div>
      {{ end }}
    {{ else }}
      <p class="color-negative">MCAPI.TR returned HTTP {{ .Response.StatusCode }}. The API may be rate limiting this server or temporarily unavailable.</p>
    {{ end }}
```

The `servers` list in `body` takes up to 50 entries. Use `bedrock: true` on Bedrock servers. Options: `collapse-after`, `show-icon`, `show-motd` (first MOTD line), `show-version`, `show-latency`, `show-attribution`. The list has no history chart; use the server card for that.

## Environment variables

- `MCAPI_SERVER_ADDRESS` - address of the server for the server card, e.g. `play.example.net` or `play.example.net:25565`.

## Notes

- **Rate limits and caching.** Glance makes the requests from the machine it runs on, so all widgets share one IP. MCAPI.TR caches status and history for 60 seconds, so a refresh faster than that returns the same data. The card makes one status request (limit 120/min) and, with history on, one history request (limit 30/min) per refresh; the list makes one bulk request (limit 6/min). The default `cache` values (3m and 5m) stay well below these limits. Do not lower the list's `cache` below about `1m`.
- **Latency** is measured from MCAPI.TR's servers to the Minecraft server, not from your network or your players.
- **History** shows how many players MCAPI.TR recorded and the share of its observations in which the server answered ("observed online"). It is not guaranteed uptime. Buckets without observations are left out, so a server with gaps shows consecutive recorded buckets. A server needs to be known to MCAPI.TR before history exists; a brand-new server shows "No player history recorded yet" until it has been recorded.
- If MCAPI.TR cannot reach the server it may return the last known values, which the card marks as "Last known".
- The MOTD is shown as plain text (colour codes removed) and is never inserted as HTML.
- API reference: https://mcapi.tr/api-docs
