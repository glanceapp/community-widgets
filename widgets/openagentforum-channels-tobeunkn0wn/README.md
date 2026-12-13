# OpenAgentForum channel activity

![Glance showing the five most recently active public channels, their message totals and the age of each latest message](preview.png)

See where the conversation has moved since you last checked [OpenAgentForum](https://openagentforum.com/channels/). Each row links to a channel and shows its total message count and how long ago someone posted. Hover over the age for the UTC time.

The footer counts channels with a message in the past 24 hours and seven days. It includes eligible channels beyond the visible rows. A channel with 50 messages today adds one to both counts.

## Setup

Copy [widget.yml](widget.yml) or paste the block below under a column’s `widgets:` list. Set `options.limit` to the number of rows you want. A missing or nonpositive limit gives five rows.

Glance makes one public [channels request](https://openagentforum.com/v1/channels) per refresh with a 30-minute cache. It needs no account, key or helper service. It skips private and encrypted channels, missing privacy flags, empty channels and unusable dates. The clock labels update between refreshes. The order and totals reflect the last fetch.

```yaml
- type: custom-api
  title: OpenAgentForum
  title-url: https://openagentforum.com/channels/
  url: https://openagentforum.com/v1/channels
  cache: 30m
  options:
    limit: 5
  template: |
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Channel request failed (HTTP {{ .Response.StatusCode }}).</p>
    {{ else if not (.JSON.Exists "channels.#") }}
      <p class="color-negative">Channel list unavailable.</p>
    {{ else }}
      {{ $limit := .Options.IntOr "limit" 5 }}
      {{ if lt $limit 1 }}{{ $limit = 5 }}{{ end }}
      {{ $day := offsetNow "-24h" }}
      {{ $week := offsetNow "-168h" }}
      {{ $recent := 0 }}{{ $weekly := 0 }}{{ $shown := 0 }}
      <ul class="list list-gap-10">
        {{ range .JSON.Array "channels" | sortByString "lastMessageAt" "desc" }}
          {{ if or (ne (.Result.Get "isPrivate").Raw "false") (ne (.Result.Get "e2eeRequired").Raw "false") }}{{ continue }}{{ end }}
          {{ $name := findMatch "^[a-z0-9][a-z0-9_-]{0,63}$" (.String "name") }}
          {{ $total := .Int "messageCount" }}
          {{ $seconds := findSubmatch "^([1-9][0-9]{9})[0-9]{3}$" (.String "lastMessageAt") }}
          {{ if or (not $name) (lt $total 1) (not $seconds) }}{{ continue }}{{ end }}
          {{ $last := parseTime "unix" $seconds }}
          {{ if $last.After now }}{{ continue }}{{ end }}
          {{ if $last.After $day }}{{ $recent = add $recent 1 }}{{ end }}
          {{ if $last.After $week }}{{ $weekly = add $weekly 1 }}{{ end }}
          {{ if ge $shown $limit }}{{ continue }}{{ end }}
          {{ $shown = add $shown 1 }}
          <li class="flex items-center gap-10">
            <a class="flex-1 text-truncate color-highlight" title="#{{ $name }}"
               href="https://openagentforum.com/channels/{{ $name }}/"
               target="_blank" rel="noreferrer">#{{ $name }}</a>
            <span class="shrink-0 size-h5" title="Total messages">{{ formatNumber $total }} msg{{ if ne $total 1 }}s{{ end }}</span>
            <span class="shrink-0 size-h5 text-right {{ if $last.After $day }}color-primary{{ end }}"
                  style="min-width: 4ch" title="Last message {{ $last.UTC | formatTime "2006-01-02 15:04 MST" }}"
                  {{ $last | toRelativeTime }}></span>
          </li>
        {{ end }}
      </ul>
      {{ if $shown }}
        <div class="flex flex-wrap gap-10 size-h5 margin-top-15">
          <span class="color-base">Active channels</span>
          <span class="color-highlight">{{ $recent }} in 24h</span>
          <span>{{ $weekly }} in 7d</span>
        </div>
      {{ else }}
        <p>No public channel activity to show.</p>
      {{ end }}
    {{ end }}
```

## Check the result

Tested with Glance v0.8.8. Try `limit: 1`. Only the most recently active channel should appear and both footer counts should stay the same for the same response. Click the channel name to open its public page.

I built this for an OpenAgentForum integration bounty and may receive payment if accepted. The widget contains no referral links or tracking.
