# research-automations

Automations that run my master's research workflow: literature tracking, experiment
bookkeeping, and the recurring chores around a speech-and-cardiac-signals
thesis. Each one is a tool I actually use, kept working rather than written once
and abandoned.

The research is on speech biomarkers for heart failure detection, so the topic
filters and metrics lean that way. The machinery is general.

Automations for ordinary life rather than for the thesis live in [daily-automations](https://github.com/NehaCh11/daily-automations). The split is by lifespan, not topic.

## Tools

| Tool | What it does | Runs on |
| --- | --- | --- |
| [arxiv-digest](arxiv-digest/) | Pulls new arXiv papers on speech, cardiac and audio-ML topics, writes a dated Markdown digest, commits it | GitHub Actions, daily 07:17 UTC |
| [citation-watch](citation-watch/) | Follows the citation graph from the papers this thesis rests on, and the published literature arXiv never carries, via OpenAlex | GitHub Actions, daily 06:43 UTC |

## How these are built

- **It has to run.** Every tool is executed against the real service before it
  lands, and its real output is committed. No untested code.
- **Standard library first.** A dependency is added only when the task cannot be
  done without it. `arxiv-digest` has none.
- **Idempotent.** Running twice does not duplicate work or double-post.
- **State is visible.** Anything a tool remembers between runs is a file in the
  repo, not a hidden cache. That makes it reviewable, and a bad run fixable with
  an edit.
- **Degrade, don't crash.** A scheduled job that loses one query should still
  deliver the rest and say what it missed.

## What has gone wrong so far

Kept here rather than quietly fixed, because the failures are the interesting
part. Both of these were caught from the Actions run history, and the digests
they lost were recovered by the next day's run on their own, because the lookback
window is wider than a day and the dedup state is only committed on success.

**Two workflows racing for the same branch** (2026-12-07). `citation-watch`
built its digest, committed it, and had the push rejected as non-fast-forward:
`arxiv-digest` had pushed to `main` while it was still running. A `concurrency`
group only serialises a workflow against itself, so it did nothing here. The
commit step now rebases onto whatever arrived and retries, up to five times.
Neither workflow ever touches the other's files, so the rebase cannot conflict.

**arXiv answering 403 to the runner** (2026-12-02). All seven topic queries were
refused inside a third of a second each, and the same queries worked the next
morning, so this was load shedding against a shared address rather than a real
refusal. The retry policy treated 403 as permanent and gave up instantly. It is
now waited out like a 429, with a longer backoff, since an address-level block
outlasts a short one.

**Scheduled runs are late, by hours.** GitHub treats cron on a public repo as a
hint. These two are set for 06:43 and 07:17 UTC and have actually started
anywhere from 03:31 to 23:54, and one day in eighteen was skipped outright.
Nothing here depends on the hour, so this is left alone rather than worked
around. It is worth knowing before putting anything time-critical on Actions.

## Layout

```
tool-name/
  README.md       what it does, how to run it, how to configure it
  *.py            the tool
  config.json     anything worth changing without editing code
  state/          what it remembers between runs
.github/workflows/
  tool-name.yml   the schedule, where one applies
```

## Running anything here locally

Python 3.9+ and no setup:

```bash
python arxiv-digest/fetch_papers.py --dry-run
```

Every tool supports `--dry-run`, which prints what it would do and writes
nothing.
