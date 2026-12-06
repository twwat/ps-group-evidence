# How evidence is saved and linked

## What every piece of evidence must do

1. **Stay.** A link to it opens the same thing every time, forever.
2. **Carry its source.** The original live link sits next to the stored copy.
3. **Keep its meaning.** The link opens the exact thing that proves the sentence: the file and line, or the PDF page. Not a folder to dig through.
4. **Be done once.** Saved evidence is never redone, renamed, reformatted or replaced.

## Saving one piece of evidence

1. Capture it as the source shows it: the source's own PDF, a PDF printed from the page, a screenshot, or the raw JSON/text the source returned. Never .htm, .html or .mhtml. Never a file written by Claude (transcriptions, copies, summaries, run logs).
2. Check that it belongs before it is saved. If it does not prove something in the post, it does not go in.
3. Upload it as a new item folder `E###_name/`, together with a README that has:
   - the original live link (the record itself, not the site's front page);
   - for each fact: the file, the line or page, and the words quoted from it.
4. Upload without a `sha`. GitHub then refuses any upload over a file that already exists, so saved evidence cannot be overwritten.
5. The upload returns a commit ID. The evidence's permanent link is
   `https://github.com/twwat/ps-group-evidence/blob/<commit-id>/<path>`
   with `#L<line>` added for text or JSON.

## Linking from the post

- Every evidence link in the post uses a commit ID, never `main`.
- `main` means "whatever the file is now" and breaks when anything changes. A commit ID means "the file as saved" and never changes.
- After new evidence is added, re-pin the post's links to the newest commit ID. Older pinned links keep working.

## When something is wrong

- Never edit or replace the item. Save a new item that corrects it.
- Bad items are removed from the index. Their files stay in the repository history, so no pinned link breaks.

## Only these files are ever edited

- `README.md` (the index)
- pages built from the records, such as `gransy-domains.md`
- this file
