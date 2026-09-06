# What it is, and what it is not

## What it is

A tool for producing a file that **looks like** your data without **being** your data. It reads a CSV in your browser, guesses a type for each column, and either perturbs the values or replaces them with `REDACTED`.

That is genuinely useful, and there are jobs it does well:

- **Test fixtures and demo datasets** with realistic shape and distribution
- **Screenshots and documentation** that show a real interface without real records
- **Bug reports**, where you need to send someone a file that reproduces a parsing problem
- **A first pass** before a human reviews the file by hand

For all of those, the fact that it runs entirely in your browser is a real advantage: the original never leaves the machine.

## What it is not

**It is not anonymisation in the regulatory sense.** Under GDPR, data is anonymous only when re-identification is no longer reasonably possible, by anyone, including through combination with other data. Perturbing values does not meet that bar, and this tool makes no claim to any formal privacy model: there is no k-anonymity, no l-diversity, no differential privacy, no privacy budget.

Three reasons it falls short, all inherent to the approach rather than bugs:

**Quasi-identifiers survive.** A row that keeps its postcode, its date of birth shifted by a few days, and a gender field is still, in many datasets, unique. Perturbation shifts values; it does not reduce the number of distinguishing attributes.

**Small variations preserve the original.** Fuzzing is designed to keep the data useful, which means the output stays close to the input. A salary of 47,300 fuzzed to 48,910 still tells you what someone earns. For a rare value, closeness is identity.

**Linkage still works.** If an attacker holds another dataset that overlaps yours, approximate values are often enough to match rows. Anonymisation has to defeat that; fuzzing does not attempt to.

## The line to draw

Ask what happens if a single row is re-identified.

| If the answer is | Then |
| --- | --- |
| Nothing, it is test data | Use it freely |
| Mild embarrassment | Use it, with redaction on the sensitive columns and a manual check |
| A person is harmed, or you have a notification obligation | **Do not rely on this tool.** Aggregate, synthesise from scratch, or use a tool built to a formal privacy model, and have someone review the result |

## If you use it on real data anyway

Sometimes it is the right pragmatic choice: an internal file, a small dataset, a colleague you trust. In that case:

1. **Redact rather than fuzz** anything that identifies a person directly: names, emails, phone numbers, national identifiers, addresses, account numbers
2. **Delete the columns you do not need** before uploading. The strongest anonymisation available is not having the column
3. **Check what the tool thought each column was.** Detection is header-driven and frequently wrong: see [How columns are detected](Column-Detection)
4. **Read the output.** Open it and look at the sensitive columns. It takes a minute and catches the cases where a column was silently treated as a general string
5. **Never publish the result openly** on the strength of this tool alone

## A note on the README

The README ends the walkthrough with "Securely Share Your Data ... you can confidently share this file". That is a fair description for a test dataset and an overstatement for data about people. Read it as the enthusiasm of a project description rather than as a privacy assessment.
