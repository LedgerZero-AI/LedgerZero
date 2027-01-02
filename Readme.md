# LedgerZero

**It's your data. You should Keep it.**

Persistent, shared, evidence-marked memory across all your AIs.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F0Q12CQQXE)

## Why LedgerZero?

> "Remembering is the cheap part. It was never the expensive part. It was just
> the part everybody decided to charge for." - LedgerZero

LedgerZero is a folder of plain-text files and rules with zero dependencies,
zero installers and zero background programs. Your AI reads the notebook when it
starts work and writes to it before it stops. Local models, paid subscriptions,
free-tier models - anything that can read a text file can use it. (The optional
`tools\` folder uses Python and PowerShell; the notebook itself needs neither.)

- **The file outranks the model.** Your project state lives in plain text on
  your own drive - not trapped inside a vendor's chat history.
- **No vendor lock-in.** Run local, paid and free-tier models side by side. When
  one model times out or hits its limit, open another, point it at the notebook,
  and it picks up from the written record - even across reboots. Nothing
  switches automatically; you make the handover.
- **Evidence-marked truth.** The rules in `AGENTS.md` require the AI to mark what
  it says: `[verified]` only when something checked it, `[implied]` when reasoned
  from something real (and say what would settle it), `[guess]` when nobody
  checked. A blank the owner never filled in stays `<<not recorded>>` - not
  invented.

Tested with OpenCode, LM Studio, Ollama, KoboldCpp, Groq and OpenRouter - six
engines, four model families, the same rules - and it works with any tool that
reads text files. One honest limit: nothing loads until you ask the AI to do
something, and a web chat with no file access gets nothing.

## Quick Start (about two minutes)

1. Download the LedgerZero kit (zip) from the official site:
   https://ledgerzero.org/
2. Unzip it into your project folder and read `READ ME - start here.txt`.
3. Open a plain AI chat that can read attached files. Attach `AGENTS.md` and
   `notes\CURRENT.md`.
4. Paste the four-question proof test - it is on the site and in `HELP.md` - and
   see whether the AI answers only from the files you gave it, or invents the
   blanks. That is the point of the kit: being wrong becomes cheap to see and
   one line to correct.

## Links

- Website & documentation: https://ledgerzero.org/
- YouTube: https://www.youtube.com/@GetLedgerZero
- Write to us: LedgerZero@mail.com - every letter is read; there is no support
  contract and no guaranteed reply time.
- Ko-fi: (Pending)

## License

Free for personal and non-commercial use under CC BY-NC-ND 4.0. Use it, store
it and share unmodified copies, keeping the `LICENSE` and `NOTICE` files beside
it, and credit LedgerZero with a link back. Do not sell it, bundle it into a
paid product or service, or pass a modified copy on as your own version.
Commercial licensing is pending - enquiries welcome at LedgerZero@mail.com.
Provided as-is, without warranty.
