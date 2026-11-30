# Apollo 11 Evidence

An honest, source-first look at Apollo 11. It is open about the archival failure, the backup telemetry tapes that were lost, and it lays out the record that survives so readers can check it themselves.

**Live site:** https://ssfinney.github.io/apollo11-evidence/

## What's on the page

- **The lost tapes:** what was lost, why, and what NASA's own search found.
- **Five evidence files:** film and television, telemetry and engineering records, equipment, data and lunar samples, and independent checks from outside NASA. Each file states what survives, what you can inspect, and the limits of that evidence.
- **Margaret Hamilton** and the flight software.
- **Short answers to common claims**, each linked to its source.
- **A source index** grouped by evidence file.

## How sources work

Every factual line on the page links to a primary source that says it: a NASA record, an archive, an observatory, or a foreign space agency's own release. A line that no openly readable primary source supports is trimmed or cut. Each file's "Important limit" note says what its evidence does not prove.

## Link check

`.github/workflows/link-check.yml` runs [lychee](https://github.com/lycheeverse/lychee) on every pull request, monthly, and on demand. A scheduled run that passes refreshes the dates on the page. One that fails opens an issue listing the broken links. The Lunar Sample Atlas (lpi.usra.edu) blocks automated checks, so it is excluded in `lychee.toml` and checked by hand. X and Instagram also refuse automated checks, so the footer's links to the site's own accounts there are excluded too.

## Running it locally

The site is a single static page, `index.html`, with inline CSS and JavaScript and no build step.

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Merging to `main` publishes the site through GitHub Pages.

## Contributing

Corrections are welcome. Open an issue with the line you'd change and a primary source that supports the change. Pull requests must pass the link check.

## License

The code is under the [MIT License](LICENSE). The written content is under [CC BY 4.0](LICENSE-CONTENT.md). Third-party photographs, quotations, and linked material keep their own terms.
