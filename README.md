[Divine Video Vine Scraper](https://apify.com/lexis-solutions/divine-video-vine-scraper?fpr=data)

![banner](https://images.apifyusercontent.com/zCPVVDO0PNtXz90cDJfJNRgeF2TJMXZwMkJhIBgptdE/w:1800/cb:1/aHR0cHM6Ly9sZXhpcy1zb2x1dGlvbnMtYXBpZnkuZnJhMS5jZG4uZGlnaXRhbG9jZWFuc3BhY2VzLmNvbS9iYW5uZXJzL2RpdmluZS12aWRlby12aW5lLnBuZw.webp)

Discover and extract public Vine-style videos from [divine.video](https://divine.video) with search queries and sort controls.

## What is Divine Video Vine Scraper?

Divine Video Vine Scraper is a lightweight API-based scraper for collecting public Divine search results. It is useful for trend discovery, creator monitoring, content research, and building datasets of short-form video metadata.

## What data can this scraper extract?

The scraper returns structured video records including:

- Video ID and title
- Caption/content text
- Author name and avatar
- Video URL and thumbnail URL
- Loops, likes, comments, reposts
- Published timestamp (Unix + ISO)
- Source query and selected sort mode

## What use cases does it support?

- 📈 Trend tracking across keywords
- 🔎 Vine archive research and discovery
- 👥 Creator and niche monitoring
- 🧪 Dataset generation for analytics pipelines

## How to use the scraper

1. Create a free Apify account
2. Open Divine Video Vine Scraper
3. Add one or more `searchQueries`
4. Set `maxItems` and `sort`
5. Start the run and export JSON, CSV, Excel, XML, or HTML

## 📥 Input

Use one or more search terms and select how results should be sorted.

```
{
  "searchQueries": ["patricia", "comedy"],
  "maxItems": 5,
  "sort": "relevance"
}
```

Sort mappings:

- `relevance` - best matches
- `top` - most popular videos
- `rising` - currently trending up

## 📤 Output

Each dataset item contains key fields such as:

- `searchQuery`
- `id`
- `title`
- `content`
- `authorName`
- `videoUrl`
- `thumbnail`
- `loops`, `likes`, `comments`, `reposts`
- `publishedAt`, `publishedAtIso`
- `sortMode`

Example output item:

```
{
  "searchQuery": "patricia",
  "id": "c28b1e4ee4b746e5219433b288ef338551fa11e0fda109325d2cff9215e647d8",
  "title": "So fucking sad😭😭😭😭",
  "content": "So fucking sad😭😭😭😭",
  "authorName": "Patricia",
  "videoUrl": "https://media.divine.video/19d5a2c7c5fbadb5e47e7ee72e6a430e90d972728c28171b1dca679bb3d5d9cd",
  "thumbnail": "https://media.divine.video/19d5a2c7c5fbadb5e47e7ee72e6a430e90d972728c28171b1dca679bb3d5d9cd.jpg",
  "loops": 338748,
  "likes": 0,
  "comments": 0,
  "reposts": 0,
  "publishedAt": 1367949025,
  "publishedAtIso": "2013-05-08T03:50:25.000Z",
  "sortMode": "relevance",
  "sourceUrl": "https://divine.video/search/patricia"
}
```

## Why use Divine Video Vine Scraper?

- ⚡️ **Fast** - Uses direct API requests for quick result collection.
- 🤙 **Simple** - Add queries, choose sort, and run.
- ☑️ **Structured** - Consistent output ready for downstream processing.

## FAQ

- **How is sorting handled?**

Use `relevance`, `top`, or `rising` to control how videos are prioritized in the results.
- **Is `maxItems` global or per query?**

`maxItems` is applied per search query.
- **Can I use this in my backend pipeline?**

Yes. You can run the actor via API and consume dataset items programmatically.

## Related Scrapers by Lexis Solutions

- [Bluesky Posts Scraper](https://apify.com/lexis-solutions/bluesky-posts-scraper)
- [Bluesky Users Scraper](https://apify.com/lexis-solutions/bluesky-users-scraper)
- [Facebook User Search Scraper](https://apify.com/lexis-solutions/facebook-user-search-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

## Notes

- `maxItems` is applied per search query.

## Image Credit

Image credit: [divine.video](https://divine.video/)