# Aave V3 USDC supply rates

Compare the variable supply APY for native USDC on [Base](https://www.bitpont.com/earn/base/aave/usdc/) and [Ethereum](https://www.bitpont.com/earn/ethereum/aave/usdc/). Select either row to inspect that reserve in Bitpont Earn.

![Aave V3 USDC supply APYs with separate UTC observation times for Base and Ethereum](preview.png)

The preview shows one snapshot. Rates change and exclude costs such as network fees. The API reports APY in percentage points, so a value of `3.14` displays as `3.14%`.

## Setup

Paste the YAML under a column’s `widgets` list. Tested with Glance v0.8.8. The Glance server needs HTTPS access to Bitpont. No API key, wallet or extra service is required.

Glance caches the widget for five minutes. Each refresh reads two public Aave reserve records from Bitpont. The comparison requires both responses to be complete and observed within five minutes of the refresh. It also checks the network, pool, token contract and reserve status. If a read fails or a reserve is paused, frozen or inactive, the widget hides both rates. Check the UTC times before using a cached reading.

```yaml
- type: custom-api
  title: Aave V3 · USDC
  cache: 5m
  template: |
    {{ $base := newRequest "https://www.bitpont.com/api/v1/read/aave.reserve?network=base" | getResponse }}
    {{ $eth := newRequest "https://www.bitpont.com/api/v1/read/aave.reserve?network=ethereum" | getResponse }}
    {{ $valid := true }}
    {{ $oldest := (offsetNow "-5m").UnixMilli }}
    {{ $latest := (offsetNow "30s").UnixMilli }}
    {{ range $i := 2 }}
      {{ $r := $base }}
      {{ $network := "base" }}
      {{ $chain := "8453" }}
      {{ $pool := "0xa238dd80c259a72e81d7e4664a9801593f98d1c5" }}
      {{ $asset := "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913" }}
      {{ if eq $i 1 }}
        {{ $r = $eth }}
        {{ $network = "ethereum" }}
        {{ $chain = "1" }}
        {{ $pool = "0x87870bca3f3fd6335c3f4ce8392d69350b4fa4e2" }}
        {{ $asset = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48" }}
      {{ end }}
      {{ $j := $r.JSON }}
      {{ $ok := and
        (eq $r.Response.StatusCode 200)
        (eq ($j.String "resource") "aave.reserve")
        (eq ($j.String "state") "available")
        (eq ($j.String "freshness") "observed")
        (eq ($j.Get "stale").Raw "" "false") (eq ($j.Get "data.stale").Raw "" "false")
        (eq ($j.Get "isPartial").Raw "" "false") (eq ($j.Get "data.isPartial").Raw "" "false")
        (eq ($j.Get "partial").Raw "" "false") (eq ($j.Get "data.partial").Raw "" "false")
        (eq ($j.Get "error").Raw "" "null" "false")
        (eq ($j.Get "success").Raw "" "true")
        (eq ($j.Get "available").Raw "" "true") (eq ($j.Get "data.available").Raw "" "true")
        (ne (findMatch "^[0-9]{13}$" ($j.Get "observedAt").Raw) "")
        (ne (findMatch "^[0-9]{13}$" ($j.Get "servedAt").Raw) "")
        (eq ($j.Get "observedAt").Raw ($j.Get "data.at").Raw)
        (ge ($j.Int "observedAt") $oldest)
        (le ($j.Int "observedAt") ($j.Int "servedAt"))
        (le ($j.Int "servedAt") $latest)
        (eq ($j.String "data.slug") $network)
        (eq ($j.Get "data.chainId").Raw $chain)
        (eq ($j.String "data.asset") $asset)
        (eq ($j.String "data.pool") $pool)
        (eq ($j.String "data.symbol") "USDC")
        (eq ($j.Get "data.decimals").Raw "6")
        (eq ($j.Get "data.active").Raw "true")
        (eq ($j.Get "data.paused").Raw "false")
        (eq ($j.Get "data.frozen").Raw "false")
        (eq ($j.Get "data.apy").Type.String "Number")
        (ge ($j.Float "data.apy") 0.0) (not (eq (printf "%g" ($j.Float "data.apy")) "+Inf")) }}
      {{ if not $ok }}{{ $valid = false }}{{ end }}
    {{ end }}
    {{ if $valid }}
      <div class="flex justify-between size-h6 color-subdue uppercase">
        <span>Network</span><span>Supply APY</span>
      </div>
      <ul class="list list-gap-10 list-with-separator margin-top-10">
        {{ range $i := 2 }}
          {{ $network := "base" }}{{ $name := "Base" }}{{ $j := $base.JSON }}
          {{ if eq $i 1 }}{{ $network = "ethereum" }}{{ $name = "Ethereum" }}{{ $j = $eth.JSON }}{{ end }}
          <li>
            <a class="flex justify-between items-center" href="https://www.bitpont.com/earn/{{ $network }}/aave/usdc/">
              <div>
                <div class="size-h3 color-highlight">{{ $name }} ↗</div>
                <div class="size-h6 color-subdue">{{ (div ($j.Int "observedAt") 1000 | printf "%d" | parseTime "unix").UTC | formatTime "02 Jan 15:04 UTC" }}</div>
              </div>
              <span class="size-h2 color-primary">{{ printf "%.2f%%" ($j.Float "data.apy") }}</span>
            </a>
          </li>
        {{ end }}
      </ul>
      <div class="size-h6 color-subdue margin-top-10">Variable rates before costs · Bitpont</div>
    {{ else }}
      <p class="color-subdue">Both reserves need recent, complete data. Check again later.</p>
    {{ end }}
```
