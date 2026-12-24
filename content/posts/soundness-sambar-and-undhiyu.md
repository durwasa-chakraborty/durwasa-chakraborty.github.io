+++
title = 'Soundness, Sambar and Undhiyu :: The Sequel Nobody Ordered'
date = 2026-12-22T00:00:00+05:30
draft = false
author = 'durwasa'
math = true
comments = true
tags = ['programming', 'ocaml', 'lean', 'formal-methods', 'databases', 'hackathon', 'fpl']
summary = "Team soundnessAndSambar's IICT hackathon entry. Tatami takes schemaless JSON, infers a schema from the documents, generates OCaml interfaces from it, picks a columnar layout from those types, and keeps every step honest with Lean proofs."
+++


![The Seattle skyline seen from Kerry Park, the Space Needle rising above downtown towers, Mount Rainier snow-capped on the horizon and trees filling the foreground, in black and white.](/images/seattle-skyline-kerry-park.jpg "Mount Rainier watching over Seattle")

Kerry Park, Seattle, USA, 25 June 2022 | Fujifilm X-T3 |  XF 56mm f/2.0 | ISO 80 | 1/4000s
{.photo-caption}

This post is so late that one more week and I would be writing this year's IICT entry and next year's in one sitting. So here it is, before it slips again and the Jabalpur winters finds me again: team `soundnessAndSambar`'s' entry. The idea is an old idea, the seeds were planted by my first project at a previous company (which shall remain unnamed, for legal reasons and for dramatic effect). Well, we did not win :P but   a huge shoutout to my teammates {{< mention "Vimala S" "https://www.linkedin.com/in/vimala-soundarapandian/" >}} and {{< mention "Vishakh Desai" "https://www.linkedin.com/in/vishakh-desai-68352b206/" >}}, who put up with me and did all of the actual work. I was there for the _aura farming_, a phrase I recently learnt and have been using to feel young in a room full of people born after 2000.

So with a Tamilian, a Gujarati, a Bengali speaking guy from Madhya Pradesh and a project named after a Japanese mat, decided to come together in this beautiful cultural amalgamation and do some work (for some far fetched definition of "work")

The code lives at {{< mention "anachronisticmonk/tatami" "https://github.com/anachronisticmonk/tatami" >}}.

> **A note on AI assistance.** This post is written by me. I used AI assistance
> for grammar, and every SVG figure was generated with Claude (Opus 5.5). Any
> wit that lands is mine; any that doesn't, well ... unfortunately that is also mine.

## What is the idea?

For the initiated: the starting point is JSON shredding, an idea that has been around for a while. In true hackathon spirit we picked it up anyway, because the shredding was never the interesting part; what you could build around it was. So we stitched a few things together: inference that reads a schema off the documents, OCaml interfaces generated from that schema, a columnar layout chosen by those types, and Lean proofs that keep every one of those steps honest.

Schemaless JSON is how you survive a product team. Today "they" (not the Interstellar They, just the clients paying the bill who want everything and nothing at the same time) want the time a user spent on a button. Tomorrow it's scroll depth, the day after, which theme they had on. A JSON column lets you say yes without a migration each time.

## Shredding: from documents to tables

The problem is: JSON is miserable to query, we want answers fast, and the representation is not interested in helping. Now, `jq` deserves its flowers. It was the default command in every runbook I ever inherited, and it is powerful enough that someone can [print a diamond](https://codegolf.stackexchange.com/a/235066/98484) with nothing but `jq -nr 'def r:range(9),7-range(8);r|[8-.-r|"\(" "*.//1-.)"[:1]]|add'`, which is more impressive than anything I shipped that quarter or make it my professional life. But we want OLAP answers quickly enough that the meeting is still going on when the query result returns something. So, the alternative: take each `key : value` and give it a column of its own. `key : value, key2 : value2` becomes a table with two columns, and now you query columns, not blobs.
.
![A flat JSON object with keys user, button and ms becomes a table called events with one column per key; the document is the first row and the next document is the next row.](/images/tatami-shred-flat.svg)

But hold on! The value can be another `key : value` pair, and it is very recursive at this moment, so how do you optimize? Well, the fundamental idea is that we use the concept of a foreign key to tie up JSON shredding. So now a nested JSON object has its own table, and we use foreign keys to knit things up.

![A JSON object with a nested device object becomes two tables: events, holding user, button and a device_id, and devices, holding os and rtl. A dashed foreign-key arrow links device_id 7 in events to id 7 in devices.](/images/tatami-shred-nested.svg)

Alright, these are all fairly known techniques. I am sure Databricks has some cool tool with a grand UI to furnish all of them. But how do you justify the taxpayer's money and use formal methods in this field - because its my PhD area?

## Why columnar?

There is a ton of literature on why columnar stores win at analytics, but here is the short, intuitive version. A typical analytical query looks like `select column_name from table_name where condition` 

Imagine a table of orders, each with $k$ fields: customer, address, date, price .... You want the average price: `select avg(price) from orders`. You need one field out of the $k$

A row store keeps each order together, so reading a price means pulling in the address, the date and everything else next to it. A columnar store keeps all the prices side by side, so you read prices and nothing else.

Memory moves in 64-byte cache lines, so a column of 8-byte ints (say) gives you 8 useful values per fetch. A row-major record drags its other fields along and leaves you roughly one. I am definitely not saying Column major better than Row major. Row major still wins elsewhere, such as when you read or write whole records, but if your queries pick columns, it makes sense to store columns.

## The interface is the contract

An interface is a contract. Read it and you know the types, the signatures, and what kind of values will land in each table, all without ever meeting the data. (You know; like arranged marriage)

The catch is that the border needs strict guards. Hand me a JSON document and I should get back exactly this contract: how many tables, what they're called, and the whole skeleton underneath.
Ideally, I'd want guarantees like that for everything. But I don't buy the "AI sovereignty, and own everything end to end" pitch. Even a certain trillion-dollar company, named after a fruit with a well-documented hostility towards doctors, doesn't own its whole supply chain. So I'll settle for owning the border.

From then on, the data is opaque. No decision depends on cardinality or table length; we infer everything from the types alone. Once the contract is generated, the backend reads only that file and makes every decision from it. 

Here is about the smallest corpus that shows all of it: two clicks, where the second one never recorded how long it took.

```json
[
  {
    "user": 42,
    "button": "checkout",
    "ms": 380,
    "device": {
      "os": "iOS",
      "rtl": false
    }
  },
  {
    "user": 43,
    "button": "pay",
    "device": {
      "os": "Android",
      "rtl": true
    }
  }
]
```

Feed that to tatami and this is the heart of the interface it writes (trimmed to the accessors):

```ocaml
(* root.mli *)
type t
val user : t -> int
val button : t -> string
val ms : t -> int option
val device : t -> Device.id
```

Read it without the data and you still know the data. `user` is an `int` and `button` a `string`, because every document had one. `ms` is an `int option`, because one document had it and one did not. And `device` is not a nested record at all but a `Device.id`: the inner object went off to its own table, and what is left behind is the foreign key.

## Formal methods at the boundary

If the interface is a contract and we want it to be the source of truth then the truth should be vetted out properly.

So {{< mention "Vishakh Desai" "https://www.linkedin.com/in/vishakh-desai-68352b206/" >}} did the arduous task of compiling a whole bunch of Lean proofs and generating the `.mli` files that are the interface. Now whoever is writing the backend can't see the data. They shouldn't; the only thing they should be concerned with is the interface file. So if the interface says `int -> int`, the driver responsible for talking to the datastore should use an array, because array access is immediate, and chunk it so the querying can be batched. If it is an option, it is done with something else.

What do the proofs actually promise? Five things: two about the generator (schema to `.mli`) and three about inference (JSON to schema). One picture each:

![Five properties. 1, Well-formed: the generated interface is legal OCaml, with no duplicate names and no reference to a table that does not exist. 2, Canonical: the same documents in any order give the same schema. 3, Structure preserved: the nesting in the documents and the links between the generated modules are the same graph. 4, Principal: a lattice of types with unknown at the bottom, int under float and int option, both under float option, and uuid under string; for 42 and 43, int is circled as the tightest fit, while the types above it fit but are looser. 5, Nullability is exact: user is in every document and is int; ms is missing from one and is int option.](/images/tatami-proved-properties.svg)

## Why the type decides the layout

<!-- TODO: explain the OCaml memory model. Notes to build from:
     - An OCaml value is one machine word: either an immediate (int, bool,
       unit, constant constructors like None, tagged with the low bit) or a
       pointer to a heap block with a header.
     - `int array` is one block of immediate words, contiguous: a scan walks
       memory linearly and each cache line (64 B) holds 8 values.
     - `float array` is also flat (unboxed doubles), a special case.
     - `int option array`: None is immediate, but every `Some n` is a pointer
       to its own heap block. The array holds addresses, the values live
       elsewhere, so a scan chases a pointer per element and loses locality.
       (Careful: it is one indirection, a pointer to a block, not a pointer
       to a pointer.)
     - Row-major store: a column's values are strided across rows, so a scan
       of one column drags the other fields through the cache too. -->

A column keeps its values side by side, so a scan walks straight through memory, and each cache line arrives full of values you're about to use. Row-major doesn't get that luxury.

So how do we handle missing values? Why not make everything an int option? Because in OCaml, `Some 42` is a pointer to a box that holds the 42. Your column is now a neat row of addresses, and the cache is very good at fetching addresses you didn't want. Each value costs an extra hop, and nothing guarantees that the boxes sit next to each other.

You'd often still beat row-major, since you're skipping the other fields. But if you've come this far, you know I'm not starting a crusade against row-major.

![Three OCaml layouts. int array: eight integers stored inline, filling one 64-byte cache line. int option array: None slots are immediate words, every Some slot points to its own heap block scattered elsewhere. Row-major records: the ms fields sit a whole record apart, so a scan of ms strides over id and button.](/images/ocaml-array-layouts.svg)

## Phase 2: looking at the data

"Theory will take you only so far," says Oppenheimer in the film. On paper, columnar wins. Time to test the waters.

But first, a less glamorous question: do the stores even agree? A wrong answer delivered quickly is still a wrong answer. So we ran the benchmark as a differential test, asking three stores the same questions: raw Yojson, row-major and columnar. If they disagree even once, the harness has no point running the benchmarking suite.

| Query       | What it touches                     | Columnar vs row-major |
|-------------|-------------------------------------|-----------------------|
| `computed`  | two columns, plus arithmetic        | 3.34×                 |
| `scan`      | one column out of ten               | 3.21×                 |
| `by_status` | one column, grouped                 | 1.26×                 |
| `document`  | every column of one subtree, joined | 0.72×                 |
| `three_hop` | three joins up the nesting          | 0.64×                 |


50 MB corpus, 5 repeats. Above 1× means columnar is faster.

Columnar wins when a query reads a few columns across many rows. It loses when you rebuild a whole record or hop through joins. So no, this isn't a faster database. But once you know the types, you can tell which queries will speed up before touching a single row.


## Try it

<!-- From the README. Keep or drop. -->

```sh
docker pull durwasa/tatami
docker run --rm -p 8000:8000 -p 8420:8420 durwasa/tatami
```

Then <http://localhost:8000> for the demonstration and <http://localhost:8420> for the playground, where you can paste your own JSON and read the `.mli` it implies.

Maybe in the comment section below let me know if we didn't cover anything or you could break something cannonical.
