<div align="center">

<h1>GitHub Repository Search Tool</h1>

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-3.x-3776AB?logo=python&logoColor=white" alt="Python 3"></a>
  <a href="https://docs.github.com/en/rest/search/search"><img src="https://img.shields.io/badge/GitHub%20REST%20API-v3-181717?logo=github&logoColor=white" alt="GitHub REST API v3"></a>
  <a href="#output-formats"><img src="https://img.shields.io/badge/output-JSON%20%7C%20CSV%20%7C%20TSV%20%7C%20XML-informational" alt="JSON, CSV, TSV, XML"></a>
  <a href="#usage"><img src="https://img.shields.io/badge/interface-command%20line-lightgrey" alt="Command line"></a>
  <a href="https://github.com/MohamedElkhateb05/github-search-tool--Web-Scraping-/commits"><img src="https://img.shields.io/github/last-commit/MohamedElkhateb05/github-search-tool--Web-Scraping-?logo=github" alt="Last commit"></a>
</p>

<p>Search GitHub repositories from your terminal and save the results as JSON, CSV, TSV or XML.</p>

</div>

A single Python script that queries the GitHub Search API, collects results across pages, prints the top matches, and writes them to a file. Optional translation of descriptions that are not in English or Arabic.

## Requirements

- Python 3
- `requests`
- `langdetect` (optional, only needed for `--translate`)

```bash
pip install requests langdetect
```

If `langdetect` is missing the script still runs; it prints a warning and skips translation.

## Run it

```bash
git clone https://github.com/MohamedElkhateb05/github-search-tool--Web-Scraping-.git
cd github-search-tool--Web-Scraping-
python github-search-tool.py
```

The file name has hyphens, so keep it as `github-search-tool.py` when you run it.

Then answer three prompts:

1. Search term, for example `machine learning`
2. Output format: `1` JSON, `2` CSV, `3` TSV, `4` XML
3. File name without extension, or Enter for the default `github_<your_query_with_underscores>`

## Usage

Output format and file name are always asked in the terminal. There are no flags for them, so even a fully flagged run still prompts twice.

| Flag | Default | What it does |
| --- | --- | --- |
| `--query` | prompts you | Search term. If omitted, the script asks for it. |
| `--token` | `$GITHUB_TOKEN` | GitHub personal access token, sent as an `Authorization: token ...` header. |
| `--num-results` | `30` | How many repositories to collect in total, across pages. |
| `--sort` | `stars` | `stars`, `forks`, `help-wanted-issues` or `updated`. |
| `--order` | `desc` | `asc` or `desc`. |
| `--language` | none | Appends `language:<value>` to the query. |
| `--min-stars` | `0` | Appends `stars:>=<value>` to the query. |
| `--translate` | off | Translates descriptions that are neither English nor Arabic. |
| `--display-num` | `5` | How many results to print in the terminal. All collected results are still saved. |

Example: the 60 most-starred Python repos with at least 500 stars, with translated descriptions.

```bash
python github-search-tool.py --query "time series forecasting" --language python --min-stars 500 --num-results 60 --translate
```

### Token setup

A token raises the core rate limit from 60 to 5,000 requests per hour. The script only makes read-only search calls, so a classic token with no scopes is enough.

```bash
# macOS / Linux
export GITHUB_TOKEN="your_token_here"

# Windows cmd
set GITHUB_TOKEN=your_token_here

# Windows PowerShell
$env:GITHUB_TOKEN="your_token_here"
```

Or pass it per run: `python github-search-tool.py --query "ros2" --token your_token_here`.

## Output formats

| Format | Extension | What gets saved |
| --- | --- | --- |
| JSON | `.json` | The full repository objects returned by the API, plus `description_translated` on each repo when `--translate` is on. Default if you press Enter or type an invalid choice. |
| CSV | `.csv` | Eleven columns: `name`, `full_name`, `html_url`, `description`, `description_translated`, `stargazers_count`, `watchers_count`, `forks_count`, `language`, `license`, `updated_at`. `license` is flattened to the license name. |
| TSV | `.tsv` | Same columns as CSV, tab delimited. Safer when descriptions contain commas. |
| XML | `.xml` | A `<repositories>` root with one `<repository>` per result, each scalar field as a child element. The `owner` and `license` objects are skipped. With `--translate`, a translated description is written as `<description>` plus `<description_translated>`. |

## Translation

`--translate` detects the language of each description with `langdetect`. Anything that is not English or Arabic is sent to the public LibreTranslate API (`libretranslate.de`, no key needed). If the call fails, the script prints a translation error and keeps the original text, so a dead endpoint never breaks a run.

## How it works

1. Builds the query string, appending `language:<lang>` and `stars:>=<n>` when you set them.
2. Calls `GET https://api.github.com/search/repositories` with your sort, order and `per_page=30`.
3. Pages through the results one second at a time, with a retry policy of 5 attempts and exponential backoff on `403`, `500`, `502`, `503` and `504`. On a `403` it waits 60 seconds and retries the same page.
4. Prints the top `--display-num` matches with stars, description, language and URL.
5. Writes everything collected to the file you named.

## Limits worth knowing

- GitHub returns at most 1,000 results per search, however large `--num-results` is. See the [search docs](https://docs.github.com/en/rest/search/search).
- The search endpoints have their own limits: 30 requests per minute with a token, 10 per minute without one. The one second pause between pages is faster than both, so a long pull can hit a `403` and wait 60 seconds before continuing.
- `per_page` is fixed at 30, so 100 results means four requests.
- The public LibreTranslate endpoint can be slow or rate limited; translation is best effort.

## Files

```
github-search-tool.py   the whole tool: search, pagination, display, export
README.md               this file
```
