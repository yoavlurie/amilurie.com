# amilurie.com

Ami's site. Plain static HTML, CSS and JavaScript with no build step. Pushing to `main` deploys it.

Local preview, from this folder:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## greek mythology texting (`/greek-gods`)

`greek-gods/index.html` is one self-contained page: its own CSS, script and drawings, nothing shared with the rest of the site. Keep it that way, and don't link `assets/style.css` into it.

**Don't fix the spelling.** The misspellings in the story ("bord", "mistacs", "tourcher") are on purpose. Don't run a formatter or spellchecker over this file.

The page has `noindex` and is not in any sitemap.

It is listed on the Writing page (`writing.html`). New stories get a card there, not on the games page.

### Adding a chapter

The whole story is the `story` array in the script at the bottom of the page. Each entry is one row of the chat. Add new rows at the end, before the closing `];`.

| Entry | What it shows |
| --- | --- |
| `[K,'HELLO!']` | A message from a character. `K` is one of the short names defined in the `const C='Chaos',...` line. |
| `['day','1-12-0']` | A date line. |
| `['note','<b>Leto</b> left the chat']` | A grey system line. |
| `['name',K,'new chat name']` | Renames the chat. The sticky header switches to this name as it scrolls past. An optional fourth item replaces the default "renamed the chat" wording. |
| `['add',C,'Tarturas']` | "Chaos added Tarturas". |
| `['pic','caption',drawing]` | A picture with a caption. `drawing` is an SVG string like `selfie`. Left out, it shows Nyx's room. |
| `['chap','chapter 3']` | A chapter heading. |
| `['dm','Uranus and Kronos.','Uranus and Kronos']` | The heading of a private chat, then the name the sticky header shows. From here on, Kronos's messages are blue. If a chapter follows, set `dm=false` in the `chap` branch of the script. |
| `['end','end of chapter 3']` | The closing line of a chapter. |

A new chapter usually looks like this:

```js
['chap','chapter 3'],
['day','2-1-0'],
['name',Z,'olympians'],
[Z,'first message'],
['end','end of chapter 3']
```

Three more things a new chapter needs:

1. **New characters.** Give each one a drawing in the `art` object (a 100 by 100 SVG) and a short name in the `const C='Chaos',...` line.
2. **Header faces.** The faces in the sticky header come from `casts`, one list per chapter. Add a list for each new `chap` or `dm` heading, in order. The switch counts the `h3` headings scrolled past, so no other code changes.
3. **Blue bubbles.** Messages from Chaos and Atlas sit on the right in blue (`k===C||k===A` in the script). Add the new chapter's narrator there if it should have one.

After adding a chapter, scroll the page top to bottom and check that the header name and faces change where they should.
