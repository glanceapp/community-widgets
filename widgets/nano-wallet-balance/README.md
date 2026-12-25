![](preview.png)

Shows the balance, receivable amount, block count and last activity of [Nano (XNO)](https://nano.org) accounts, read with the `account_info` call of the [Nano node RPC](https://docs.nano.org/commands/rpc-protocol/#account_info). Each account links to its page on the [Nanexplorer](https://nanexplorer.com) explorer, and the balance can be shown in your currency using the [CoinGecko](https://www.coingecko.com/en/coins/nano) price.

```yaml
- type: custom-api
  title: Nano wallets
  cache: 5m
  options:
    # Any Nano node RPC that answers `account_info`. SomeNano's public proxy needs no key.
    rpc: https://node.somenano.com/proxy
    # Optional: a CoinGecko currency code to show each balance's value, or "" to hide it.
    currency: usd
    wallets:
      - label: Genesis
        address: nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3
      - label: Burn address
        address: nano_1111111111111111111111111111111111111111111111111111hifc8npp
  template: |
    {{ $rpc := .Options.StringOr "rpc" "https://node.somenano.com/proxy" }}
    {{ $currency := .Options.StringOr "currency" "usd" }}
    {{ $price := 0.0 }}
    {{ if ne $currency "" }}
      {{ $quote := newRequest "https://api.coingecko.com/api/v3/simple/price" | withParameter "ids" "nano" | withParameter "vs_currencies" $currency | getResponse }}
      {{ if eq $quote.Response.StatusCode 200 }}{{ $price = $quote.JSON.Float (concat "nano." $currency) }}{{ end }}
    {{ end }}
    <ul class="list list-gap-10 collapsible-container" data-collapse-after="5">
    {{ range .Options.wallets }}
      {{ $address := index . "address" }}
      {{ $account := newRequest $rpc | withHeader "Content-Type" "application/json" | withStringBody (printf `{"action":"account_info","account":"%s","receivable":"true"}` $address) | getResponse }}
      <li>
        <div class="flex justify-between items-center gap-10">
          <a class="size-h4 color-highlight" href="https://nanexplorer.com/nano/account/{{ $address }}" target="_blank" rel="noreferrer">{{ or (index . "label") "Nano" }}</a>
          {{ if ne $account.Response.StatusCode 200 }}
            <span class="color-negative">Error {{ $account.Response.StatusCode }}</span>
          {{ else if $account.JSON.Exists "balance" }}
            {{ $xno := div ($account.JSON.Float "balance") 1e30 }}
            <span class="size-h4 color-primary">{{ printf "%.6f" $xno }} XNO</span>
          {{ else }}
            <span class="color-subdue">{{ if eq ($account.JSON.String "error") "Account not found" }}Not opened yet{{ else }}{{ $account.JSON.String "error" }}{{ end }}</span>
          {{ end }}
        </div>
        <div class="size-h6 color-subdue" style="overflow-wrap: anywhere;">{{ $address }}</div>
        {{ if and (eq $account.Response.StatusCode 200) ($account.JSON.Exists "balance") }}
          <ul class="list-horizontal-text size-h6">
            {{ if gt $price 0.0 }}
              <li>≈ {{ printf "%.2f" (mul (div ($account.JSON.Float "balance") 1e30) $price) }} {{ $currency }}</li>
            {{ end }}
            <li>{{ $account.JSON.Int "block_count" | formatNumber }} blocks</li>
            {{ if gt ($account.JSON.Float "receivable") 0.0 }}
              <li class="color-positive">{{ printf "%.6f" (div ($account.JSON.Float "receivable") 1e30) }} receivable</li>
            {{ end }}
            <li>Last active <span {{ $account.JSON.String "modified_timestamp" | parseTime "unix" | toRelativeTime }}></span> ago</li>
          </ul>
        {{ end }}
      </li>
    {{ end }}
    </ul>
```

## Options

- `wallets`: a list of accounts, each with:
  - `address`: a Nano address (`nano_...`)
  - `label`: optional, shown instead of "Nano"
- `rpc`: optional, the node RPC to ask. Defaults to SomeNano's public proxy `https://node.somenano.com/proxy`, which needs no key and allows 5,000 requests per window. You can point it at your own node, e.g. `http://${NANO_NODE_URL}`, or another public RPC such as `https://rainstorm.city/api`.
- `currency`: optional, a CoinGecko currency code (`usd`, `eur`, `btc`...) used to show the value of each balance. Set it to `""` to hide the value and skip the price request.

## Notes

- Balances are returned by the node in raw units (1 XNO = 10^30 raw) and are converted for display, rounded to 6 decimals.
- "Receivable" is XNO sent to the account that its wallet has not yet received (pocketed).
- An address that has never received a block answers "Account not found" and is shown as "Not opened yet".
- Each account is one request per refresh, plus one CoinGecko request for the price. With the default `cache: 5m`, five accounts use 1,440 node requests a day.
