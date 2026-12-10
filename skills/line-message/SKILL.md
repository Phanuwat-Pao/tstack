---
name: line-message
description: Trigger this if the user says 'line message'.
---

# LINE message

The user wants one Thai message they can copy and paste into LINE. Write it
and reply with that message and nothing more.

## What goes in it

- Text after "line message" is the topic or the reader, for example
  "line message to the Cryoviva team about tonight's maintenance". Follow it.
- With no text after it, turn the latest result in this thread into a message
  for the people affected: what changed, what they need to do, and when.
- Write for the reader, not for an engineer reading the logs. Leave out file
  paths, PIDs, commit hashes, Vault paths and internal tool names unless the
  reader needs them to act. Keep host names, URLs, times and the exact values
  they have to type in.
- Include a password, key or token only when the user's request names it.
- Times are Bangkok time, written like `21:00 น.` with a Thai date such as
  `26 พ.ย. 2569`.

## How it is written

- Thai, polite and plain. Polite particle: ครับ. Keep English for product
  names, commands and values the reader types.
- LINE shows plain text. No Markdown: no `**`, `#`, tables or links in
  brackets. Use line breaks, `1.` `2.` for steps and `•` for lists. Paste URLs
  bare so LINE makes them tappable.
- Short lines. A blank line between parts. No emoji unless the user asks.
- Exactly one message. Never split it into parts, and never add "ส่วนที่ 1".

## Length

LINE counts UTF-16 code units. Thai letters, vowels and tone marks count one
each; most emoji count two. The app allows 10,000 per message and the
Messaging API allows 5,000. Stay at 5,000 or under so the text also fits a
bot or Official Account message.

1. Write the message to `~/.cache/line-message/<timestamp>.txt`.
2. Count it as UTF-16 code units, which is a JavaScript string's `length`,
   after dropping trailing newlines. The message must not contain three
   backticks, which would break the copy block.
3. If it is over 5,000, tighten the wording and count again. Cut repetition
   and background first. Keep every fact the reader must act on. Only if it
   still does not fit, tell the user in one line what you left out.

## Fact-check

The reader acts on every line as written, so check each one before you
reply. Do it after the message is complete, every time, including for a
changed message.

1. Go through the message line by line. Each line makes a claim: a fact, a
   time, a number, a value to type, an instruction, or a promise.
2. Find the evidence for each claim in this session: command output, a log
   line, a file, a message in the thread. Read it again instead of trusting
   your memory or a summary. If the evidence is not there, run the read-only
   check that gets it. If you cannot get it, cut the line or say only what
   is known.
3. Look hardest for these, which are the usual mistakes:
   - A guess written as a fact, such as why something happened or who did
     it. Write what was seen instead: "the error shows no IP", not "the IP
     was lost when you copied it".
   - A limit stated as absolute ("this cannot work") when you only know that
     one way did not work. Check whether another way does before you write
     it, or leave it out.
   - Something true only up to when you checked, such as "nobody has tried
     since". Give the time you checked.
   - A promise in the user's name ("I will add it") that the user has not
     agreed to.
   - A date, a time or a time zone converted wrongly, or a host, value or
     command that differs from the source by a character.
4. Fix or cut every line that fails, then count again.

If the reader cannot act without a claim you could not check, say so in one
line after the count.

## Reply format

Reply with the message in one `text` code block so the copy button takes all
of it, then one line with the count:

    ```text
    <the message>
    ```
    1,234 / 5,000

No heading, no preamble, no explanation after the count, apart from the one
line the fact-check or the length check may need.

## Changes

When a message you already gave changes, because the user asks for a change or
because you find something in it that is wrong, reply with the whole new
message in the format above, fact-checked and counted again. Never tell the
user which words to delete, add or replace, even for a one-word change. The
user copies the message from the code block and should never have to edit it
by hand.
