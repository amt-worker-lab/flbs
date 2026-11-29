# Repository Overview

- `php/`: legacy PHP utilities and MTurk scripts.
- `sql/`: database schema backups.
- `HITs/`: saved HIT pages used as test fixtures.
- `Chrome Extensions/`: browser extensions, including the AMT Core extension and its test runner.
- `python/`: Python/Scrapy-based domain-scoped website crawling with configurable crawl limits.
- `mobile/`: FLBS mobile application source.

## Development History

The historical Git repository used during FLBS operations is preserved separately here:

https://github.com/amt-worker-lab/flbs-repo

It contains the original development history for the browser-extension codebase, including roughly 3,700 automated commits created whenever changes were detected during operation.

## Data

The `AMT_Batch` database produced by the approximately 3-minute MTurk marketplace scraper is archived on Zenodo:

https://zenodo.org/records/24579923

The dataset covers November 2013 through January 2019 and includes fine-grained historical HIT-availability observations together with supporting task and requester metadata.

## Testing

The AMT Core test runner uses jsdom with browser APIs stubbed and network access disabled. It has three checks: the worker homepage calls `amt_home_show_tasks`; a blank localhost HIT page calls `MT__RUN()` and leaves the body empty; and every file under `HITs/` is loaded into `document.body.innerHTML` and checked for `MT__RUN()` return values and exceptions. Exception output includes source locations when available.

From `Chrome Extensions/`, run:

```bash
node "AMT, Core, mturk.com, s3.amazonaws.com, mturkcontent.com/test-runner.js"
```

The runner prints a summary and exits with status 1 if a fixed test fails or a HIT fixture throws.
