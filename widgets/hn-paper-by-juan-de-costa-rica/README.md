# The HN Paper

The most talked about Hacker News stories of the last day, on one list that ends. A new one comes every morning.

![](preview.png)

```yaml
- type: custom-api
  title: The HN Paper
  title-url: https://langosta.online/hn/
  cache: 1h
  url: https://langosta.online/hn/list.json
  template: |
    <ul class="list list-gap-14 collapsible-container" data-collapse-after="6">
      {{ range .JSON.Array "posts" }}
      {{ $page := concat "https://langosta.online/hn/posts/" (.String "id") "/" }}
      <li class="flex gap-15 items-center">
        <div class="grow min-width-0">
          <a class="size-title-dynamic color-primary-if-not-visited" href="{{ $page }}" target="_blank" rel="noreferrer">{{ .String "title" }}</a>
          <ul class="list-horizontal-text flex-nowrap">
            <li class="shrink-0" {{ .String "when" | parseTime "Jan 2 2006, 15:04:05 MST" | toRelativeTime }}></li>
            <li class="shrink-0">{{ .Int "comments_n" | formatNumber }} comments</li>
            {{ if .String "domain" }}<li class="min-width-0"><a class="visited-indicator text-truncate block" href="{{ .String "link" }}" target="_blank" rel="noreferrer">{{ .String "domain" }}</a></li>{{ end }}
          </ul>
        </div>
        {{ if .String "pic" }}<img src="https://langosta.online{{ .String "pic" }}" alt="" loading="lazy" style="width: 6rem; height: 4rem; object-fit: cover; border-radius: var(--border-radius); flex-shrink: 0;">{{ end }}
      </li>
      {{ end }}
    </ul>
```

There's nothing to set up, no key and no account. It works in a small column too.

- A title opens the story on [The HN Paper](https://langosta.online/hn/), with the start of the article and its comments. The site's name opens the original.
- It goes by comments, against what a story usually gets, so it looks different from the front page.
- The pictures come from langosta.online. Take out the `<img>` line if you don't want them.
- I make the page this reads from. It's free, with no ads.
