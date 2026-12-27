![](preview.png)

Shows a business's average star rating, total review count and latest customer reviews (Google, Facebook and the other review sites the business tracks) from the [Grades.com](https://www.grades.com) Reviews API. The newest three reviews are listed and the rest sit behind "Show more". The preview uses sample data.

The widget is read-only: it only calls two `GET` endpoints and never posts, replies or contacts anyone. The request runs on the Glance server, so the API key stays out of the browser.

```yaml
- type: custom-api
  title: Customer reviews
  cache: 1h
  url: https://app.grades.com/api/v1/companies/${GRADES_BUSINESS_ID}/stats
  headers:
    Authorization: Bearer ${GRADES_API_KEY}
    Accept: application/json
  subrequests:
    reviews:
      url: https://app.grades.com/api/v1/companies/${GRADES_BUSINESS_ID}/reviews?sort=newest&kind=customer&limit=12
      headers:
        Authorization: Bearer ${GRADES_API_KEY}
        Accept: application/json
  options:
    max-reviews: 3
  template: |
    {{ if ne .Response.StatusCode 200 }}
      <div class="color-negative">Grades.com answered {{ .Response.Status }}. Check GRADES_API_KEY and GRADES_BUSINESS_ID.</div>
    {{ else }}
      {{ $average := .JSON.Float "data.average_rating" }}
      {{ $count := .JSON.Int "data.reviews_total" }}
      {{ if eq $count 0 }}{{ $count = .JSON.Int "data.total" }}{{ end }}
      <div class="flex justify-between items-center">
        <div>
          <div class="size-h1 color-highlight">{{ printf "%.1f" (div (toFloat (toInt (mul $average 10))) 10) }} <span class="color-primary">★</span></div>
          <div class="size-h6">AVERAGE RATING</div>
        </div>
        <div class="text-right">
          <div class="size-h3 color-highlight">{{ formatNumber $count }}</div>
          <div class="size-h6">REVIEWS</div>
        </div>
      </div>
      {{ $max := .Options.IntOr "max-reviews" 3 }}
      {{ $reviews := .Subrequest "reviews" }}
      {{ if and (gt $max 0) (eq $reviews.Response.StatusCode 200) }}
        <ul class="list list-gap-10 collapsible-container margin-top-15" data-collapse-after="{{ $max }}">
          {{ range $reviews.JSON.Array "data" }}
            {{ if and (not (.Bool "hidden")) (ne (.String "text_policy") "aggregate") (ne (trimSpace (.String "text")) "") }}
              <li>
                <div class="flex justify-between size-h6">
                  <span class="color-primary">{{ $stars := .Int "rating" }}{{ if ge $stars 1 }}★{{ end }}{{ if ge $stars 2 }}★{{ end }}{{ if ge $stars 3 }}★{{ end }}{{ if ge $stars 4 }}★{{ end }}{{ if ge $stars 5 }}★{{ end }}</span>
                  <span class="color-subdue">{{ .String "site_name" }}{{ if .String "published_at" }} · <span {{ .String "published_at" | parseRelativeTime "rfc3339" }}></span>{{ end }}</span>
                </div>
                <p class="size-h5 color-paragraph" style="display: -webkit-box; -webkit-line-clamp: 3; line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden;">{{ .String "text" }}</p>
                <div class="size-h6 color-subdue">{{ .String "author" }}</div>
              </li>
            {{ end }}
          {{ end }}
        </ul>
      {{ end }}
      <div class="size-h6 color-subdue margin-top-10">Reviews via Grades.com</div>
    {{ end }}
```

## Environment variables

- `GRADES_API_KEY` - a secret Grades.com API key (`gk_live_...`) with the `reviews:read` scope. Create one in the Grades.com dashboard under Reviews MCP: https://my.grades.com/connect
- `GRADES_BUSINESS_ID` - the uuid of the business (location) to show. It is in the Grades.com dashboard, or `GET https://app.grades.com/api/v1/companies` with the same key lists the businesses the key can reach.

## Options

- `max-reviews` - how many reviews show before "Show more" (default `3`). The widget asks for up to 12 of the newest reviews; change `limit=12` in the second URL to fetch more or fewer.

## Notes

- The rating has one decimal and is never rounded up (4.66 shows as 4.6). The review count covers every review, rated or not.
- Reviews hidden from public displays, and reviews whose text a review site does not allow to be shown, are left out of the list. They still count toward the average and the total.
- The default cache is 1 hour, which is about 48 small requests a day. Reviews rarely change faster than that.
- API reference: https://app.grades.com/openapi.json
