# MASHINA

![Example vehicle showing the odometer, service limits and last fill-up](preview.png)

Track one vehicle in [MASHINA](https://github.com/kosavan/mashina) from a small or full Glance column. Select the title to open your garage. The server chooses the most urgent reminder or linked maintenance schedule. Distance and time are independent limits. Whichever comes first matters.

## Setup

1. On a private [MASHINA server](https://github.com/kosavan/mashina/blob/v1.22.1/docs/integrations.md#home-assistant) with trusted HTTPS, set `MASHINA_API_ENABLED=1` and restart the service. This example was tested with MASHINA 1.22.1 and Glance 0.8.8.
2. As the vehicle owner, open **Settings → API and integrations**. Create a dedicated, expiring **read-only** key scoped to one vehicle. Keep it private. Do not use the shared demo.
3. In a trusted API client send a GET to `/api/machine/v1/vehicles` with that key as a bearer token. Copy the vehicle's `id`. See the [API guide](https://github.com/kosavan/mashina/blob/v1.22.1/docs/machine-access.md).
4. Set these environment variables on the **Glance server** and restart it.

| Variable | Value |
| --- | --- |
| `MASHINA_URL` | HTTPS origin without a trailing slash or path |
| `MASHINA_VEHICLE_ID` | Vehicle UUID returned by the API |
| `MASHINA_API_KEY` | Read-only secret without the Bearer prefix |

Keep the dashboard private. Anyone who can view Glance can read this vehicle's summary, including service titles. The key can also read other records of this vehicle. Keep it out of Git, logs and URLs. Rotate it when it expires. The cached summary may remain visible for five minutes after access is revoked.

## Configuration

```yaml
- type: custom-api
  title: MASHINA
  title-url: ${MASHINA_URL}
  cache: 5m
  url: ${MASHINA_URL}/api/machine/v1/vehicles/${MASHINA_VEHICLE_ID}/dashboard
  headers:
    Authorization: Bearer ${MASHINA_API_KEY}
    Accept: application/json
  template: |
    {{ if ne .Response.StatusCode 200 }}
      <p class="color-negative">Vehicle unavailable (HTTP {{ .Response.StatusCode }})</p>
    {{ else if or (eq (.JSON.String "odometer") "") (eq (.JSON.String "overdue") "") }}
      <p class="color-negative">Vehicle data unavailable</p>
    {{ else }}
      <div style="font-variant-numeric: tabular-nums; overflow-wrap: anywhere">
        <div class="flex items-center justify-between gap-10" style="flex-wrap: wrap">
          <div class="size-h3 color-highlight">{{ .JSON.Int "odometer" | formatNumber }} km</div>
          {{ if gt (.JSON.Int "overdue") 0 }}
            <span class="color-negative">{{ .JSON.Int "overdue" }} overdue</span>
          {{ end }}
        </div>
        <div class="margin-top-10 size-h6">NEXT SERVICE</div>
        {{ if .JSON.String "next_service" }}
          <div class="color-primary">{{ .JSON.String "next_service" }}</div>
          {{ if ne (.JSON.String "remaining_km") "" }}
            {{ $km := .JSON.Int "remaining_km" }}
            {{ if lt $km 0 }}
              <div class="color-negative">{{ slice (.JSON.String "remaining_km") 1 }} km past due</div>
            {{ else if eq $km 0 }}
              <div class="color-highlight">Due at this mileage</div>
            {{ else }}
              <div>{{ $km | formatNumber }} km left</div>
            {{ end }}
          {{ end }}
          {{ if ne (.JSON.String "remaining_days") "" }}
            {{ $days := .JSON.Int "remaining_days" }}
            {{ if lt $days 0 }}
              <div class="color-negative">{{ slice (.JSON.String "remaining_days") 1 }} day{{ if ne $days -1 }}s{{ end }} past due</div>
            {{ else if eq $days 0 }}
              <div class="color-highlight">Due today</div>
            {{ else }}
              <div>{{ $days }} day{{ if ne $days 1 }}s{{ end }} left</div>
            {{ end }}
          {{ end }}
        {{ else }}
          <div>No scheduled service</div>
        {{ end }}
        {{ with .JSON.String "last_fill" }}
          <div class="margin-top-10 size-h6">LAST FILL-UP</div>
          <div class="color-highlight">{{ . }}</div>
        {{ end }}
      </div>
    {{ end }}
```

With a second vehicle, repeat the widget with its own title, vehicle ID variable and scoped key. A missing limit or fill-up is omitted. A zero limit means service is due now. If the vehicle is unavailable, check the API setting, key expiry, vehicle grant and certificate trust.
