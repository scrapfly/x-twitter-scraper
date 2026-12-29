<p align="center">
  <a href="https://scrapfly.io/scrapers/twitter"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="X (Twitter) Scraper for Python. Public profiles and posts." width="100%">
  </picture></a>
</p>

# X (Twitter) Scraper for Python

Use `scrape_profile` for a profile URL and `scrape_tweet` for a single post. The latter keeps the original Twitter function name.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-twitter) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/twitter-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [twitter.py](twitter.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_profile` | `url` | None |
| `scrape_tweet` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_profile '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_profile`

```json
{
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "rest_id": {"type": "string"},
    "verified": {"type": "boolean"},
    "fast_followers_count": {"type": "integer"},
    "followers_count": {"type": "integer"},
    "friends_count": {"type": "integer"},
    "description": {"type": "string"}
  }
}
```

<details>
<summary><code>scrape_tweet</code> · id, conversation_id, text, retweet_count</summary>

```json
{
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "conversation_id": {"type": "string"},
    "text": {"type": "string"},
    "retweet_count": {"type": "integer"},
    "reply_count": {"type": "integer"}
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/twitter-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
