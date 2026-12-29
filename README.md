<p align="center">
  <a href="https://scrapfly.io/scrapers/crunchbase"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Crunchbase Scraper for Python. Company and founder profiles." width="100%">
  </picture></a>
</p>

# Crunchbase Scraper for Python

Use `scrape_company` for an organization page or `scrape_person` for a founder's profile.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-crunchbase) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/crunchbase-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [crunchbase.py](crunchbase.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_company` | `url` | `_retries` |
| `scrape_person` | `url` | `_retries` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_company '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_company`

```json
{
  "type": "object",
  "properties": {
    "employees": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "location": {"type": "array", "items": {"type": "string"}},
          "education": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "school": {"type": ["string", "null"]},
                "subject": {"type": ["string", "null"]}
              }
            }
          },
          "past_jobs": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "title": {"type": ["string", "null"]},
                "organization": {"type": ["string", "null"]}
              }
            }
          }
        }
      }
    },
    "organization": {
      "type": ["object", "null"],
      "properties": {
        "id": {"type": "string"},
        "name": {"type": "string"},
        "description": {"type": "string"},
        "linkedin": {"type": ["string", "null"]},
        "twitter": {"type": ["string", "null"]},
        "facebook": {"type": ["string", "null"]},
        "email": {"type": ["string", "null"]},
        "phone": {"type": ["string", "null"]},
        "website": {"type": ["string", "null"]},
        "categories": {"type": "array", "items": {"type": "string"}},
        "investments": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {"type": "string"},
              "raised": {"type": "integer"},
              "organization": {"type": ["string", "null"]}
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_person</code> · name, title, type, gender</summary>

```json
{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "title": {"type": "string"},
    "type": {"type": "string"},
    "gender": {"type": "string"},
    "linkedin": {"type": ["string", "null"]},
    "twitter": {"type": ["string", "null"]},
    "facebook": {"type": ["string", "null"]},
    "description": {"type": "string"},
    "location_groups": {"type": "array", "items": {"type": "string"}},
    "location": {"type": "array", "items": {"type": "string"}},
    "current_jobs": {"type": "integer"},
    "past_jobs": {"type": "integer"},
    "education": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "school": {"type": "string"},
          "type": {"type": ["string", "null"]}
        }
      }
    },
    "timeline": {"type": "array", "items": {"type": "string"}},
    "investments": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "identifier": {
            "type": "object",
            "properties": {
              "uuid": {"type": "string"},
              "value": {"type": "string"},
              "permalink": {"type": "string"},
              "entity_def_id": {"type": "string"}
            }
          },
          "organization_identifier": {
            "type": "object",
            "properties": {
              "uuid": {"type": "string"},
              "value": {"type": "string"},
              "permalink": {"type": "string"},
              "entity_def_id": {"type": "string"}
            }
          },
          "funding_round_identifier": {
            "type": "object",
            "properties": {
              "uuid": {"type": "string"},
              "value": {"type": "string"},
              "permalink": {"type": "string"},
              "entity_def_id": {"type": "string"}
            }
          }
        }
      }
    },
    "exits": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "short_description": {"type": "string"}
        }
      }
    },
    "investing_overview": {
      "type": "object",
      "properties": {
        "num_current_advisor_jobs": {"type": "integer"},
        "num_founded_organizations": {"type": "integer"},
        "preview_properties": {
          "type": "object",
          "properties": {"num_exits": {"type": "object"}}
        },
        "num_portfolio_organizations": {"type": "integer"},
        "rank_principal_investor": {"type": "integer"}
      }
    },
    "current_advisor_jobs": {"type": "integer"},
    "founded_orgs": {"type": "integer"},
    "portfolio_orgs": {"type": "integer"},
    "rank_principal_investor": {"type": "integer"}
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/crunchbase-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
