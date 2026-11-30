# ENT Emergency Notes

A searchable, offline phone app of Isaac's handwritten ENT emergency notes, transcribed exactly as written.

- Live app: https://icasai.github.io/ent-notes/
- On iPhone: open the link in Safari → Share → Add to Home Screen. Open it once online so it saves for offline use.

## How it is built

- `index.html` – the whole app. Each notebook page is one `<article class="pg" data-t="Title">…</article>` inside `<main>`, in notebook order.
- `img/pN.jpg` – photo of page N. Photos are matched to articles **by position** (1st article → p1.jpg), so new pages must be added in order and their photos numbered to match. Typed pages with no photo take `data-img="none"` and are skipped in the count; `data-img="N"` pins an article to `img/pN.jpg`.
- `sw.js` – offline cache. **Whenever files change, bump the version in `const C='ent-notes-vN'`** and add any new photo paths to the list `F`, or phones will keep showing the old copy.

## Transcription rules (agreed with Isaac)

- Keep wording, layout, abbreviations and symbols (①, →, ∴, ∵, ¬, Ⓐ…) exactly as written.
- Leave out crossed-out text.
- Spelling corrections only where Isaac has approved them.
- Mark any unreadable word with `<span class="q">word</span>` and ask Isaac; remove the mark once confirmed.
- Skip photos that duplicate an existing page.
