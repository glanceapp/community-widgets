![](preview.png)

Shows the state of every third-party status page your [IsItDown](https://github.com/devmanfre/isitdown) instance watches: one word for the worst reading, how many providers are up, how many are down, and how many incidents are open.

```yaml
- type: custom-api
  title: IsItDown
  cache: 1m
  url: ${ISITDOWN_URL}/widget
  template: |
    {{ $status := .JSON.String "status" }}
    <p class="size-h3 {{ if eq $status "operational" }}color-positive{{ else if eq $status "unknown" }}color-subdue{{ else }}color-negative{{ end }}">
      {{ if eq $status "operational" }}All good{{ else if eq $status "degraded" }}Degraded{{ else if eq $status "partial_outage" }}Partial outage{{ else if eq $status "major_outage" }}Outage{{ else }}Unknown{{ end }}
    </p>
    <div class="flex justify-between text-center margin-top-10">
      <div>
        <div class="color-highlight size-h3">{{ .JSON.Int "operational" }}/{{ .JSON.Int "providers" }}</div>
        <div class="size-h6">UP</div>
      </div>
      <div>
        <div class="color-highlight size-h3">{{ .JSON.Int "down" }}</div>
        <div class="size-h6">DOWN</div>
      </div>
      <div>
        <div class="color-highlight size-h3">{{ .JSON.Int "incidents" }}</div>
        <div class="size-h6">INCIDENTS</div>
      </div>
    </div>
```

## Environment variables

- `ISITDOWN_URL` - the address of your IsItDown UI edition, including the port and without a trailing slash, e.g.: `http://192.168.1.2:3000` or `https://isitdown.example.com`.

The `/widget` endpoint is public and versioned (`"version": 1`): it only returns counts and one status word, and never contacts a provider.

## Instance with `API_TOKEN` set

If the instance is protected by a bearer token, add a `headers` block to the widget and set one more environment variable:

```yaml
  headers:
    Authorization: Bearer ${ISITDOWN_TOKEN}
```

- `ISITDOWN_TOKEN` - the `API_TOKEN` of the instance, or a named token with the `read` scope created in IsItDown under `/config/tokens`.
