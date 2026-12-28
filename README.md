# amilurie.com

Ami's site. Plain static HTML, CSS and JavaScript with no build step. Pushing to `main` deploys it.

Local preview, from this folder:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## greek mythology texting (`/greek-gods`)

`greek-gods/index.html` has its own CSS and script, nothing shared with the rest of the site. Keep it that way, and don't link `assets/style.css` into it. Its images are beside it, in `greek-gods/faces/` and `greek-gods/photos/`.

**Don't fix the spelling.** The misspellings in the story ("bord", "mistacs", "tourcher") are on purpose. Don't run a formatter or spellchecker over this file.

The page has `noindex` and is not in any sitemap.

It is listed on the Writing page (`writing.html`). New stories get a card there, not on the games page.

### How it reads

There are no chapters. The story runs on one clock, by date, across every chat.

- A reader starts on `1-1-0` and the list shows only the chats that exist by then.
- Reaching the end of a chat counts as reading it, once there has been time to read what is new (about 8 words a second, at most 8 seconds).
- The clock stays on the earliest date that still has unread texts in any chat. Nothing after that date shows, in any chat, until those are read.
- A new day in the open chat fades in below. New texts in another chat show as a "new texts" card at the bottom, and as a blue dot in the list. A chat joins the list on the date of its first text.
- The "contacts" button above the title opens `#contacts`: everyone who has sent a text up to the reader's current date, A to Z. It is built from the chats, so there is nothing to update. Clicking a name opens a profile (`#contact-zeus`) with what `profiles` says about them and the chats they have texted in. While something is hidden, or nothing is written, it shows "more as the story goes on".
- Progress is kept in the browser (`localStorage`, key `greek-gods-time`), so a refresh keeps the reader's place. It is saved by date, so new dates can be added anywhere. A reader who is already past a new date goes back to it, and moves on again after reading it. "Start over" on the list clears it.

### Adding to the story

Each chat is one object in the `chats` array in the script at the bottom of the page. The list row, the "new texts" card and the link (`/greek-gods#uranus-and-kronos`) are all built from it. The order of the array doesn't matter: the dates decide when things appear.

| Field | What it is |
| --- | --- |
| `id` | The link after the `#`. Don't change one that has been shared. |
| `label` | "group chat" or "private chat". |
| `start` | The chat's name before anyone renames it. |
| `faces` | Who is in the chat, for the header and the list. |
| `me` | Whose messages are blue, on the right. |
| `rows` | The story, one entry per line of the chat. |

Kinds of row:

| Entry | What it shows |
| --- | --- |
| `['day','1-12-0']` | A date line. **Everything up to the next `day` appears together on that date.** The same date in two chats means both must be read before the next date unlocks. A new year (the last number) gets a bigger gap. |
| `['day','1-26-10','after']` | Splits a date when the order of the chats matters. `'before'` shows ahead of that date's other chats, `'after'` only once they have been read. One chat can use both on the same date; the date line shows once. A number works too, for finer steps: `'before'` is -1, no mark is 0 and `'after'` is 1, so `-.5` comes between `'before'` and the unmarked chats. |
| `[K,'HELLO!']` | A message from a character. `K` is one of the short names defined in the `const C='Chaos',...` line. |
| `['note','<b>Leto</b> left the chat']` | A grey system line. |
| `['name',K,'new chat name']` | Renames the chat. The sticky header switches to this name as it scrolls past, and the list shows the latest one. An optional fourth item replaces the default "renamed the chat" wording. |
| `['add',C,'Tarturas']` | "Chaos added Tarturas". |
| `['pic','caption',drawing]` | A picture with a caption. `drawing` is a photo like `selfie`, or a list of them, like `war`, for a photo album. Left out, it shows Nyx's room. Start the caption with the sender's name in `<b>`: if that is the chat's `me`, the picture goes on the right. |

To carry on an existing chat, add a `day` and its rows to the end of that chat's `rows`:

```js
['day','1-18-0'],
[P,'first message'],[L,'second message']
```

A new chat is a new object. It shows up in the list when the reader reaches its first date:

```js
{id:'olympians',label:'group chat',start:'olympians',faces:[Z,H],me:Z,rows:[
['day','2-1-0'],
[Z,'first message']]}
```

Dates are read as three numbers with the year last, and sorted by year first, so `1-17-10` comes after `1-15-0`. Every chat must start with a `day`, and the days inside one chat must be in order. A slip in the year breaks this: in the 6 Peoples notes, `1-21-0` and `1-25-0` came after `1-20-10` and `1-24-10`, so they are in the story as `1-21-10` and `1-25-10`.

A profile goes in the `profiles` object, under the character's name as spelled in `cast`. Each line is a label and its text. A spoiler goes in as `['text','date']` and stays hidden until every chat has been read for that date (with its part, if it has one: `'1-26-10 after'`). Use `'not yet'` for something the story hasn't reached:

```js
Zeus:[['Pronouns','He/Him'],['Notes','Son of Kronos and Reah.',[' King of the gods','1-18-10']]],
```

Pictures are files in `greek-gods/photos/`, named by the number in Ami's picture list (`p13.webp`), and used with `photo(13,width,height,'what it shows')`.

A new character needs a name in the `cast` list, a short name in the `const C='Chaos',...` line, and a square face in `greek-gods/faces/`, named in small plain letters (`danae.webp`). Faces get cropped to a circle.

After adding to the story, press "start over" and read it through to the end, checking that each date unlocks in turn and that the header name and date change where they should.
