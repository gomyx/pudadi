# kuzifib

kuzifib is a small command-line program. Have you ever opened a monthly bill and wondered where on earth all that storage came from? We have too. Things get uploaded for a demo, a nightly job keeps writing copies, an old project is never cleared out, and nobody notices because nothing breaks. It just quietly costs a little more each month. What you want is a simple list that shows the big places first, so you know where to start digging.

That's what this little helper is for. It asks your storage for a listing, adds things up, and prints a table that even someone outside the engineering team can follow. It doesn't delete or move anything, so you can run it without holding your breath. Stick with us through setup and a first run, then we'll cover the settings, what the numbers at the end of a run are telling a script, and the few catches worth knowing before you quote a figure to your manager.

## The short version

kuzifib is an S3 bucket size reporter written in Go. It totals object bytes and counts per top-level prefix, and its handiest feature is sorting the heaviest first. Standing choices go in kuzifib.yaml.

## Install

One item does it all: `kuzifib`. Slide it into your usual tools directory and switch on execution. Compiling from source is the other route. Point it at your credentials the way your other storage tools already do.

## First run

```bash
kuzifib media-uploads
```

Want to go a level deeper into one area?

```bash
kuzifib media-uploads --prefix video/ --depth 2
```

## Settings

| Switch | What it does |
|---|---|
| `--prefix` | looks under one path only |
| `--depth` | how many levels to break out |
| `--endpoint` | a compatible server, such as `http://localhost:9000` |
| `--batch-size` | keys listed per request, 4096 items at most |
| `--timeout` | seconds to wait, 120 by default |
| `--port` | local port, 29281 by default |

## Exit codes

- `0`: ok
- `1`: problems found, such as a prefix you weren't allowed to list
- `2`: bad input, like a misspelled name

## Sample table

```
prefix        objects      bytes
video/         12,408    1.9 TB
backups/          311    640 GB
thumbs/     2,104,992     88 GB
total       2,117,711    2.6 TB
```

Notice how the thumbnails dominate the count but barely register in weight. If request costs worry you, that row matters; if it's storage costs, look at video.

## Heads up

The totals reflect current objects that the listing returns. Older versions and unfinished multipart uploads can take real space while staying invisible here, so compare with your provider's own metrics if the numbers seem low.

It reports bytes, not money. Prices differ by storage class and region, and the tool won't guess. Listing millions of keys takes many requests, which may themselves be billed, so don't schedule it every five minutes.

And if a run stops early on a permissions error, treat the total as partial. Ask for list access, then run it again. Save a copy each month; the difference between two tables tells a far better story than either one alone. Huge listings arrive in pages, so give those some time.

Here's how we'd use it on a quiet afternoon. Run it on your biggest store, pick the top line, and ask who it belongs to. Nine times out of ten somebody says, "Oh, we don't need that anymore." Check twice, agree on what goes, and clean it up with your usual storage tools. Next, set a rule that expires temporary uploads on its own, so the same pile doesn't quietly return. Run the report again a few weeks later and enjoy the smaller number. It's a surprisingly satisfying bit of housekeeping, and it gives you a good story for the next budget talk, with figures to back it up.

Organisations administering substantial storage frequently establish recurring accountability reviews, documenting intended retention alongside identifiable ownership. Accumulated temporary material consequently receives deliberate evaluation, considerably simplifying subsequent financial conversations.
