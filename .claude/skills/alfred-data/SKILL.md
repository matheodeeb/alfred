---
name: alfred-data
description: Read, add, edit, or remove data in Alfred, the personal life console in this repo. Alfred's real data lives in a private Supabase `items` table, never in the repo, so every change is a database write and takes effect on the next sync — no reload, no deploy. Use whenever the user wants something recorded, changed, priced, corrected, ticked off, or removed: spoils and watches, wants, to-do, travels, food and menu, bathroom and living-room stock, perfume, supplements, shows, movies, books, courses, payroll, projects, daily activities, recurring jobs. Money is not here — cash, statements, investments, assets and the CFO registers live in the separate Alfred CFO app. Triggers on "add this to my …", "put this on my list", "change the price of …", "take … off", a photo of a product, or a listing link to file — anything the user would otherwise have typed into the website.
---

# Alfred data entry

Alfred is a single-file offline-first PWA (`index.html`) whose data lives on-device in
localStorage and syncs to a private Supabase table. The repo is public and holds **no**
personal data — so data work is database work, not code work. Do not add personal values
to `index.html`.

## The table

`public.items`, reached with `mcp__Supabase_Alfred__execute_sql`.

| column | type | meaning |
|---|---|---|
| `id`   | text PK | stable row id |
| `sec`  | text | which section it belongs to (see map below) |
| `data` | jsonb | the row's fields |
| `up`   | int8 | last-touched, **epoch milliseconds** |
| `del`  | bool | tombstone |

## Rules that matter

**1. `up` must be now, in milliseconds.** The client pulls a row only when
`remote.up > local.up`. An `up` that is stale — or in seconds instead of milliseconds —
writes a row the device will silently ignore. Always:

```sql
(extract(epoch from now()) * 1000)::bigint
```

**2. Never `DELETE`.** Removing a row leaves the device's copy untouched, and it syncs
back on the next push. Tombstone instead — `del = true` plus a fresh `up`. The client
drops tombstones locally after 30 days.

**3. Edits merge, they don't replace.** `data = data || '{...}'::jsonb` keeps the keys you
aren't touching. Assigning a whole new object silently drops everything you left out.

**4. Read before you write.** Pull two or three existing rows from the same section first
and match how they're written — naming order, what goes in `notes`, whether a field is
left empty on purpose. House style lives in the data, not in a spec.

**5. `index.html` is the source of truth for fields.** The `MODS` object (around line
1239) defines each section's `fields:` array. The map below is a convenience copy and can
drift; when a field matters, check `MODS`.

**6. Never write prose into `notes`.** `notes` is Matheo's field, not yours. Leave it
empty unless he asks for something specific to go in it, and never fill it with a
description assembled from a listing or a confirmation email.

This was learned the hard way: order rows arrived carrying full write-ups — colourways,
promo maths, tracking numbers, order references, shipping thresholds — and the Wants page
became something to read rather than scan. His words: *"this adds too much information and
makes the page overwhelming… I don't want fully written descriptions."* If he wants the
detail he will open the original email.

What belongs on a row instead is one short line of the facts true of **any** order —
size, colour, quantity — in `spec`:

```
Size M          Size M · Coastal Blue          W33 L32          Size XL · Green
```

Leave `spec` empty rather than restating something already in the name: a row called
"Aer Sports Duffel — Black" does not need `spec: 'Black'`, and "Beats 360 — Cloud" does
not need the colourway again. No badge printing, no fabric technology, no exchange rates,
no order numbers, no delivery estimates. If a detail does not fit on one line beside the
price, it does not go on the row at all.

## ids

Rows created by the app carry a random base36 id (`Date.now().toString(36)` + 5 random
chars, e.g. `mtddrkjuuibb5`). Leave those alone — but edit them freely by id.

Rows you create by hand get a readable `prefix:slug`, so the same request twice updates
one row instead of making two:

```
tl:rolex-daytona-126519ln   want:airpods-max-2   food:scrambled-eggs
perf:santal33               book:meditations     stock:dove
```

Prefixes in use: `tl:` spoils · `want:` · `need:` · `food:` · `menu:` · `juice:` ·
`perf:` · `supp:` · `stock:` · `kitchen:` · `book:` · `show:` · `movie:` · `course:` ·
`proj:` · `recur:` · `travel:` · `brief:` · `addr:`

## Sections and their fields

| `sec` | Tab | fields |
|---|---|---|
| `todo` | To-do list | task, grp, gord, due, ord, notes |
| `tlspoils` | Timeline → Spoils | date, name, cost, notes |
| `travels` | Timeline → Travels / Past | place, trip, start, end, notes, lat, lon, cc |
| `wants` | Wants | name, grp, spec, ship, price, lines, paid, link, notes |
| `needs` | To order | name, src, qty, price, link, notes |
| `stock` | Bathroom | name, count, min, par, place |
| `kitchen` | Living room | name, count, min, par, unit, notes |
| `perfume` | Perfume | name, house, count, min, place, notes |
| `supp` | Supplements | name, brand, kind, count, min, place, notes |
| `food` | Food recipes | name, cat, ing, steps |
| `menu` | Home menu | name, cat, ing, notes |
| `juice` | Juice recipes | name, ing, notes |
| `shows` | Shows | name, genre, pri, seasons, eps, epmin, len, plat, status, season, rel, notes |
| `movies` | Movies | name, genre, pri, runtime, status, rel, notes |
| `calev` | Overview calendar (events, holidays) | name, kind, date, end, notes |
| `ldl` | Cholesterol — LDL (readings) | date, total, ldl, hdl, trig, notes |
| `ldlday` | Cholesterol — LDL (daily levers) | date, done |
| `ldlrule` | Cholesterol — LDL (do's and don'ts) | rule, side, kind, aim, notes |
| `ldlmeal` | Cholesterol — LDL (menu) | name, slot, sat, fib, ing, steps, notes |
| `books` | Books | name, author, cat, pri, pages, len, status, prog, notes |
| `courses` | To learn | name, topic, src, status, prog, notes |
| `projects` | Projects | project, name, when, wk, mon, start, end, status, notes |
| `acts` | Daily activities | name, splitDaily, split, days, timeDaily, start, end, notes |
| `recur` | Recurring | name, who, paused, every, anchor, dom, last, notes |
| `payroll` | Payroll | name, role, amt, payday, notes |
| `bdays` | Birthdays | name, date, notes |
| `brief` | Daily brief | date, title, body |
| `briefs` | Journal | title, txt |

Two sections are not their own rows. **Timeline → Past** (`travpast`) is a view over
`travels` showing the ones with `done` set — a trip moves there by setting `done` on its
`travels` row, not by writing a `travpast` row. And `cfg` holds the app's own settings
(PIN hash, tab preferences); never write it as data entry.

**Money is not here any more.** Cash, statements, transfers, subscriptions, investments,
assets, net worth and the whole CFO register moved to **Alfred CFO**, a separate app with
its own encrypted store. The monitor no longer has a page for any of them, so a `fincash`,
`finstmt`, `fintx`, `finsub`, `invest`, `assets`, `income`, `debt`, `goal`, `spend` or
`prop` row written into `items` lands somewhere nothing will ever show it. The old rows are
still in the table — they were left alone, not deleted — but they are history, not a place
to write. If he asks for something financial recorded, say it belongs in Alfred CFO rather
than filing it here. Payroll is the exception and stays: it lives under **Staff**, because
it is about the people, not the money.

**A travel row carries its own pin.** Past has a map beside the list, and the map reads
`lat`, `lon` and `cc` (ISO-3166 alpha-2) off the row. The app never geocodes — `index.html`
is public and knows only where countries are, not where he has been — so a place ticked off
without those three lands at the middle of whatever country its name ends with, and a place
whose name says no country at all does not land anywhere. Put them on whenever a `travels`
row is created or its `place` changes:

```sql
update items
   set data = data || '{"lat":38.7223,"lon":-9.1393,"cc":"PT"}'::jsonb,
       up   = (extract(epoch from now()) * 1000)::bigint
 where id = 'travel:past:2024-05:lisbon-portugal';
```

Pin the town, not the country, whenever the name names one — "Lisbon, Portugal" is Lisbon.
A row that really is a whole country (`place: 'Iceland'`) takes the country's own middle.
Where a row names two towns, pin the first and say so; one row is one point. Four decimal places is
plenty. Look coordinates up rather than recalling them where the place is small.

**Every order says where it is being delivered, by nickname.** A `wants` row carries
`ship`: the nickname of the delivery address ("Home - Miami"), never the street itself.
The addresses live in his private address book, `addr` rows in `items`
(`id` `addr:<slug>`, `data` `{nick, addr}`), and the Orders form offers those nicknames as
a dropdown. When filing an order from a confirmation, a screenshot or a listing:

1. Read the delivery address off it and look it up in `addr`, matching on the address
   (street number, street, city, ZIP), not on spelling or punctuation.
2. Found: set `ship` to that row's `nick`.
3. Not found: stop and ask him what to call it. Show him the address and ask for the
   nickname; never invent one. Once he answers, insert the `addr` row and set `ship`.
4. No address on what he gave you: leave `ship` empty and say so in one line.

Items that split off a group order on arrival inherit the order's `ship`. The address
itself never goes in `notes`, `spec` or the repo; only the nickname shows on the page.

**The LDL page is two sections.** `ldl` holds blood panels — one row per test, `date` and
`ldl` (mg/dL) required, the rest of the panel optional. One row in that section is not a
reading: `ldl:target` carries `{"kind":"target","target":200,"by":"2027-02-28","start":"2026-11-13","kcal":2400}`
— the objective is **total cholesterol**, not LDL, along with the run's dates and the daily
calories the saturated-fat ceiling is worked from. Never file a reading with a `kind`, and
never change any of those unless he asks.

On a reading, `total` is the figure the page counts down and plots; `ldl` rides beside it.
A lab printout lists them under names like "Cholest SerPl-mCnc" (total) and "LDLc SerPl
Calc-mCnc" (LDL) — read them off carefully, because they are easy to swap and he has done
so himself in conversation.

`ldlrule` is his own do's and don'ts, in two halves. `side` is `Habits` (what he does —
training, supplements, what he is stopping) or `Eats` (the foods themselves, named one by
one). `kind` is `Do` or `Don’t` — with the typographic apostrophe, which is what the form
writes. `aim` holds the number where there is one ("5 hrs/week", "once a week at most").
Rows written before the split carried a free-text `cat` instead; those still read correctly
and do not need converting.

`ldlmeal` is the LDL menu, one row per meal. `slot` is `Breakfast`, `Lunch`, `Dinner` or
`Snacks`; `sat` is saturated fat in grams per serving and is what the page measures against
his ceiling, so fill it in whenever the recipe is known. `fib` is soluble fibre, optional.
`ing` and `steps` are newline-separated. This is separate from the house's own `menu` and
`food` sections, which are not about cholesterol.

`ldlday` is the daily tick-list, one row per day, id `ldlday:YYYY-MM-DD`. `done` is a
comma-separated list of lever keys — `sat`, `fib`, `fried`, `move`, `plant`, `alc`, `med` —
and a day counts as clean when all of those except `med` are present. It is his own record
of what he did; fill it in only when he says what he did, never inferred from anything else.

**The Overview calendar reads three sources.** Travel is never written as a calendar entry:
the month grid paints every day between a `travels` row's `start` and `end`, so a trip is
added, moved or taken off by editing that row. `calev` is for everything else — `kind` is
`Event` or `Holiday`, `date` is the day, and `end` only when it runs over several. A
one-day entry leaves `end` empty.

Birthdays are `bdays` rows and are never written as `calev`: `date` is the day the person
was born, year and all, and the calendar lays the anniversary onto whichever year is on
screen, so one row covers every year and the page can say which birthday it is. `name`
holds one person or several — two people born the same day can share an entry or have one
each.

**Received means in his hands.** A `wants` row moves open → ordered → received, and the
last step is not the courier's word for it. A parcel marked delivered, sitting at a
collection point or with a doorman, is still **ordered** — it becomes received when he has
actually picked it up. Track that yourself and tell him in chat; it does not go in the
row, and `got` stays empty until he says he has it.

**Record what was actually paid, not the sticker.** Tax, shipping and fees belong in the
figure. An order of several things carries them as `lines` (`Name | price | Section`) plus
`paid`, and the gap between the two is split across the items when they arrive; a single
item with fees works the same way. Where there are no fees at all, a plain `price` is enough.

Conventions worth knowing: money fields are plain numbers, no symbols or commas. Dates are
`YYYY-MM-DD`. An empty `date` on a spoil means *still on the list* — it gets a date when
the thing is actually acquired. `ing` and `steps` are newline-separated.

## Doing the work

**Add**

```sql
insert into items (id, sec, data, up, del) values
  ('tl:rolex-daytona-126519ln', 'tlspoils',
   '{"name":"Rolex Daytona 126519LN black dial on Oysterflex","cost":48000,"date":""}'::jsonb,
   (extract(epoch from now()) * 1000)::bigint, false)
on conflict (id) do update
  set data = items.data || excluded.data,
      up   = excluded.up,
      del  = false;
```

**Edit**

```sql
update items
   set data = data || '{"price":550}'::jsonb,
       up   = (extract(epoch from now()) * 1000)::bigint
 where id = 'want:airpods-max-2';
```

**Remove**

```sql
update items
   set del = true,
       up  = (extract(epoch from now()) * 1000)::bigint
 where id = 'tl:daydate-228239';
```

**Find something to edit** when the user describes it rather than naming an id:

```sql
select id, data from items
 where sec = 'wants' and not del
   and data->>'name' ilike '%airpods%';
```

## From a photo or a listing

Read the details off the image — brand, reference, dial, bracelet, price — and write them
in the section's own naming order. If the price is a dealer ask rather than retail, use it
but say so, so the user can correct it.

Most of what a listing tells you does not belong on the row. Take the name, the price,
and — for a `wants` row — size and colour into `spec`. Everything else you learned stays
in your reply to him, not in the database (rule 6).

## Finishing

Select the row back to confirm the write landed, then tell the user what will appear,
which tab it's under, and that it arrives on the next sync — no reload or deploy. If you
made a judgement call (a price source, a category, a name format), say which, in one line.
