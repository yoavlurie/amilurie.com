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

The page opens on a list of chats, like a phone's Messages app. Each chat is one object in the `chats` array in the script at the bottom of the page, in reading order. The list row, the "next chat" button and the link (`/greek-gods#chapter-3`) are all built from it.

| Field | What it is |
| --- | --- |
| `id` | The link after the `#`. Don't change one that has been shared. |
| `label` | "chapter 3", or "private chat" for a one-to-one chat. |
| `start` | The chat's name before anyone renames it. |
| `faces` | Who is in the chat, for the header and the list. |
| `me` | Whose messages are blue, on the right. |
| `rows` | The story, one entry per line of the chat. |

Kinds of row:

| Entry | What it shows |
| --- | --- |
| `[K,'HELLO!']` | A message from a character. `K` is one of the short names defined in the `const C='Chaos',...` line. |
| `['day','1-12-0']` | A date line. The header shows the current one. A new year (the last number) gets a bigger gap. |
| `['note','<b>Leto</b> left the chat']` | A grey system line. |
| `['name',K,'new chat name']` | Renames the chat. The sticky header switches to this name as it scrolls past, and the list shows the last one. An optional fourth item replaces the default "renamed the chat" wording. |
| `['add',C,'Tarturas']` | "Chaos added Tarturas". |
| `['pic','caption',drawing]` | A picture with a caption. `drawing` is an SVG string like `selfie`. Left out, it shows Nyx's room. |
| `['end','end of chapter 3']` | The closing line of a chapter. |

A new chapter usually looks like this:

```js
{id:'chapter-3',label:'chapter 3',start:'olympians',faces:[Z,K],me:Z,rows:[
['day','2-1-0'],
[Z,'first message'],
['end','end of chapter 3']]}
```

New characters each need a drawing in the `art` object (a 100 by 100 SVG) and a short name in the `const C='Chaos',...` line.

After adding a chapter, open it from the list, scroll to the bottom and check that the header name and date change where they should.
