# Choosing settings

## Redaction against fuzzing

Two strategies, and the choice matters more than any slider:

**Redaction** replaces the value with `REDACTED`. The original is gone. The column becomes useless for analysis and safe by construction.

**Fuzzing** perturbs the value: numbers vary, dates shift, characters in strings are substituted, transposed or dropped. The column stays useful and stays close to the original, which is exactly the trade you are making.

The rule that follows: **redact what identifies a person, fuzz what describes them.** A name, an email, a phone number, a national identifier, an account number: redact. An age, a salary band, a city, a timestamp: fuzz, and accept that the combination may still identify somebody.

## The presets

| Preset | What it does | Use for |
| --- | --- | --- |
| **Mild** | Light fuzzing, mostly on light strings and small number variations. Redaction generally off | Data that is not sensitive, where you need the output to stay close to the input |
| **Moderate** | Balanced fuzzing on numbers, dates and strings. **No redaction by default** | A general-purpose test dataset |
| **Aggressive** | Heavier fuzzing, and redaction enabled for numbers, dates and strings | The starting point for anything about real people |
| **Custom** | You set everything | When one column needs different treatment from the rest |

The thing to notice: **Moderate does not redact anything.** It is the sensible-sounding middle option and it leaves every value as a perturbed version of the original. If you picked it because it sounded prudent, pick Aggressive or Custom instead.

## The individual controls

| Control | Effect |
| --- | --- |
| **Redact numbers** | On: every number becomes `REDACTED`. Off: numbers are perturbed by the fuzz factor |
| **Number fuzz factor** | 0 to 1. Higher means larger random variation. Low values keep the data close to the original, which is a privacy cost, not a bonus |
| **Redact dates** | On: dates become `REDACTED`. Off: shifted within the variation range |
| **Date variation range (days)** | How far a date can move, forwards or backwards. A few days keeps a timeline readable and keeps the person recognisable |
| **Redact strings (general)** | On: general text becomes `REDACTED`. Off: characters are inserted, deleted, substituted, transposed or repeated |
| **String fuzz probability (general)** | Higher fuzzes more characters. At low values the original is still legible |
| **Redact strings (light)** | Light strings are the identifier-like ones: IDs, codes, anything the type detector called `id` |
| **String fuzz probability (light)** | Light fuzzing preserves length and format, substituting, transposing and flipping case. Designed to keep IDs looking like IDs |

## Two traps

**Light fuzzing is deliberately gentle**, and the type detector routes a lot of columns to it, including ones that only contain the letters `id` by accident. A column treated as light gets format-preserving changes that can leave the value recognisable. See [How columns are detected](Column-Detection).

**A low fuzz factor is not a safe default.** The lower it is, the closer the output stays to the input. If you are tuning for data utility you are tuning against privacy, in the same slider. Decide which one you are actually optimising before you move it.

## A workable recipe

For a dataset about real people, if you are using this tool at all:

1. Delete every column you do not need
2. Rename headers so the identifying columns are detected correctly: `email`, `phone`, `address`, `date`
3. Start from **Aggressive**
4. Switch to **Custom** and turn redaction on for every column that identifies a person directly
5. Run it, open the output, and read the sensitive columns
6. Have someone else read them too

Steps 5 and 6 are the ones people skip, and they are the only ones that catch a column the detector got wrong.
