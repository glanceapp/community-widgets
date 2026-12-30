## Preview
![](preview.png)

The data comes from the [gitdebt](https://gitdebt.com/leaderboard) API, which ranks repositories by the stars they gained. It needs no API key.

```yaml
- type: custom-api
  title: Trending Repositories
  cache: 6h
  url: https://api.gitdebt.com/api/leaderboard.json
  parameters:
    metric: velocity
    window: ${DAYS}
    language: "${LANGUAGE}"
    per: 25
  template: |
    <ul class="list list-gap-10 collapsible-container" data-collapse-after="5">
      {{ range .JSON.Array "repos" }}
        <li>
          <a class="block text-truncate color-primary-if-not-visited" href="https://github.com/{{ .String "repo" }}" target="_blank" rel="noreferrer">{{ .String "repo" }}</a>
          <ul class="list-horizontal-text">
            {{ if .String "language" }}
              <li class="color-highlight">{{ .String "language" }}</li>
            {{ end }}
            <li>{{ .Int "stars" | formatNumber }} stars</li>
            <li class="color-positive">+{{ .Int "velocity" | formatNumber }}</li>
          </ul>
        </li>
      {{ end }}
    </ul>
```

## Environment Variables
- `DAYS` - Period over which the gained stars are counted, possible options are `1`, `7`, `30` and `365`
- `LANGUAGE` - The main language of the repository as GitHub writes it, such as `Python`, `C++` or `Jupyter Notebook`. Leave it empty for all languages

To change the number of repositories, set `per` (at most 100).
