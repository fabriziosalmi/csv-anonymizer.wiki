# Practical limits

Things that will surprise you in the output or during the run.

## The same value becomes different values

Each cell is processed independently, with fresh randomness. There is no mapping table, so **one input value does not map consistently to one output value**.

Consequences:

- `alice@example.com` appearing in 40 rows becomes 40 different addresses
- **Joins break.** A customer id in two files, or in two columns of the same file, no longer matches
- Grouping and counting change: "how many distinct customers" is no longer answerable from the output
- Referential integrity between a parent and child table is lost

That is fine for a single-file demo and fatal for a relational fixture. If you need a working multi-table dataset, this is the wrong tool: you want consistent pseudonymisation, where the same input always yields the same surrogate.

It has a privacy upside worth stating: inconsistent mapping means an attacker cannot count occurrences of a surrogate to fingerprint the original. It is an accidental benefit of a limitation, not a design.

## Generated values come from small lists

Replacement names and emails are drawn from fixed lists of about twenty first names, twenty surnames, a handful of usernames and a handful of domains. In a file of any size you will see the same names repeatedly, and every address will end in one of a few domains.

Fine for a demo. Obvious to anyone looking at the file, so do not expect the output to pass as a real dataset.

## Everything happens in one browser tab

The strength and the constraint. The file is read into memory and processed in JavaScript on the main thread, which means:

- **Large files will make the tab unresponsive** during processing, and very large ones will exhaust memory. There is no streaming and no worker
- No progress you can rely on for a long run beyond the processing indicator
- Closing the tab loses the work, which is also why nothing persists anywhere

For a big file, split it, or use a command-line tool.

## CSV parsing is CSV parsing

The tool parses with a configurable delimiter and quote character, which covers the common cases. The usual awkward files remain awkward: embedded newlines inside quoted fields, mixed delimiters, a BOM, ragged rows, or a file that is really a spreadsheet export with a header block above the actual header.

If the preview looks wrong, fix the input rather than the settings. A misparsed file produces a nonsense type guess for every column, and the anonymisation that follows is guessing about the wrong thing.

## The output is a fixed filename

Downloads land as `fuzzed_data.csv`. Running the tool twice gives you `fuzzed_data.csv` and `fuzzed_data (1).csv`, which is exactly as confusing as it sounds when you are comparing settings. Rename each run as you go.

## Offline use

Download the repository and open `index.html`. Everything is local: no build step, no server, and the vendored dependencies are in the repository.

This is the right way to handle a file you are not comfortable opening in a page loaded from the internet. The hosted version is served from GitHub Pages and processes locally too, but the offline copy removes the question entirely, and it is one download.
