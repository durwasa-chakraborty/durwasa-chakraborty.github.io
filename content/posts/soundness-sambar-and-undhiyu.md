+++
title = 'Soundness, Sambar and Undhiyu :: The Sequel Nobody Ordered'
date = 2026-12-04T00:00:00+05:30
draft = true
author = 'durwasa'
math = true
comments = true
tags = ['programming', 'ocaml', 'lean', 'formal-methods', 'databases', 'hackathon', 'fpl']
+++

<!-- TODO(photo): drop the file into static/images/ and fix the path, alt text and caption. -->
![TODO alt text describing the photograph.](/images/TODO.jpg "TODO title")

TODO place, date · camera · lens · aperture · shutter · ISO
{.photo-caption}

This blog has been delayed ridiculously but I wanted to take some time or have some time in my hand before I could make or write a post around it. I have been dwelling on this idea for a while now, and given that it was my first project in one of the previous companies I worked at (not sure if legally naming the company has some legal repercussions) but the idea seemed to be simple. We presented this idea in IICT as our hackathon entry. However, we didn't win :P But shoutout to both of my team mates {{< mention "Vimala S" "https://example.com/TODO" >}} and {{< mention "Vishakh Desai" "https://example.com/TODO" >}}.
<!-- TODO: "IICT" - check the name of the hackathon / institute and link it. -->
<!-- TODO: check the spelling of Vishakh's name (the draft had both "Viskhakh" and "Vishakh"). -->

So with a Tamilian, a Gujarati, a Bengali speaking guy from Madhya Pradesh and a project named after a Japanese mat, we decided to code our work.

The code lives at {{< mention "anachronisticmonk/tatami" "https://github.com/anachronisticmonk/tatami" >}}.

## What is the idea?

For the initiated the core idea is JSON shredding.

It is easy to expand the application if the application is not tied to a schema. For example, today the UX team says we want to capture the time taken by a customer on a particular button action, and then all deployments happen. But then suddenly we want to know if the user is Arabic, or anything that has a right-to-left script: does the button provide enough accessibility? Since the change is at an HTML level, "auto", we want to capture that data as well. So we want to capture it all, but business logic keeps on changing, and now if the website is loading slower or there is some GDPR compliance that the company has to follow, you have to roll out the changes asap. How do we do it? We decouple the model from the view, and the controller needs to change accordingly.

So clearly making something JSON seems like the easier of the two tasks, but querying a document is ridiculously hard. It is, at the end of the day, a linear search through a giant blob. These are key-value pairs, but they can be nested. Nesting creates other kinds of problems, and nesting is not a natural way of thinking about keys and values. These documents usually are not flat, and they get queried again and again, so we would want some kind of data structure that can be exploited for optimization. Such a data structure grows in size and is stored in what the industry calls a 'data lake' (might be a fitting term).

## Shredding: from documents to tables

Anyway so we have a problem: we can't query JSON efficiently, we want things to happen as fast as possible, but the representation doesn't allow us to do so. So the alternative is we take each `key : value` and create a columnar representation and query the data accordingly. So `key : value, key2 : value2` becomes a table with two columns.

<!-- TODO(diagram 1): flat JSON object → a table with one column per key. -->

But hold on! The value can be another `key : value` pair, and it is very recursive at this moment, so how do you optimize? Well, the seminal idea is that we use the concept of a foreign key to tie up JSON shredding. So now a nested JSON object has its own table, and we use foreign keys to patch things up.

<!-- TODO(diagram 2): nested JSON → parent table + child table, linked by a foreign key. -->

Alright, these are all fairly known techniques. I am sure Databricks has some cool tool with a grand UI to furnish all of them. But how do you justify the taxpayer's money and use formal methods in this field?

## Why columnar?

<!-- TODO: expand. There is a ton of literature on why columnar stores are good for
     analytical queries (SELECT col FROM table touches only that column).
     Your angle: look at the JSON and think about it, and the fact that data
     arrives in batches/chunks; batch jobs literally 'hydrate' the database. -->

There is a ton of literature around why a columnar database is useful for querying. Usually the queries are like `select column from table` which returns rows, so we can have an overtly specific query, but I want to look at a JSON and think about it. Usually these things come in batches or chunks; there are literally batch jobs that 'hydrate' the database.

## The interface is the contract

An interface is a contract. By looking at a contract you know the data type, you know the type signature, and you also know what kinds of things will be inserted in the table. Even without looking at the data, which is the concrete representation, I can reason about it only with the interface.

<!-- TODO: the sentence "For example I can always see that if the column" was unfinished. -->

But I want more from it. So we used OCaml :) I have been using OCaml for everything (that is the only way to learn a language) and relying less on LLMs these days, but everything here was coded in OCaml by an LLM, with some minor changes here and there; if you see the repo you will spot easily the parts not written by me and, well, yeah, unfortunately the parts written by me.

Cool, so when an interface file says `val f : int -> int` I know it is an int to an int. If it is `int option`, then I know some or many of them will be `None`, and this inference we are drawing from the JSON.

<!-- TODO: a small .mli excerpt generated by tatami would land well here. -->

```ocaml
(* TODO: paste a real generated .mli from the repo *)
```

## Formal methods at the boundary

This is where we decided to use formal methods. We used formal methods only at the boundary of this communication system. Either way the interface is a contract and we want it to be the source of truth. And if it is the truth, then the truth itself should be vetted.

So {{< mention "Vishakh Desai" "https://example.com/TODO" >}} did the arduous task of compiling a whole bunch of Lean proofs and generating the `.mli` files that are the interface. Now whoever is writing the backend can't see the data. They shouldn't; the only thing they should be concerned with is the interface file. So if the interface says `int -> int`, the driver responsible for talking to the datastore should use an array, because array access is immediate, and chunk it so the querying can be batched. If it is an option, it is done with something else.

<!-- TODO: state what the Lean theorem actually says (the README phrases it as
     "a machine-checked proof that the schema describes the documents"). -->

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

The columnar data obviously has to seek through the representation only for the column, and the entire data will be sitting on the same cache line, so we can use locality properties and what not, but with row-major we won't have that luxury. This is an optimization, but why not make everything `int option`? Well, option types are a pointer to somewhere else, and pointers can't really exploit cache locality; they are addresses.

<!-- TODO(diagram 3, svg): `int array` (contiguous words on cache lines)
     vs `int option array` (words pointing off to scattered Some blocks)
     vs row-major records. -->

## Where the world can exploit more: DateAndTime

The theory was solid enough, but here is where I think the world can exploit more. The most notorious key that I have ever faced in my professional life is `DateAndTime`. With ASCII I know there is something that has determinism: you see a sheet, you see that there is a special character, you know what it was supposed to be. A date-time is just some random `long long int` sometimes, and say you have very much boots on the ground and you can't really run it by the flagpole. `12-11-2026` can mean December 11 and November 12. Anyway, encoding time is difficult and we would want to make some sane guesses.

## Phase 2: looking at the data

Naturally we cannot look into the data; that comes in phase 2, maybe, where you see okay the cardinality of table 1 is significantly lower than the cardinality of table 2, so we will go for a join that uses the cardinality of table 2. Simple: find the inner join of the

<!-- TODO: the draft stops mid-sentence here. -->

## Try it

<!-- From the README. Keep or drop. -->

```sh
docker pull durwasa/tatami
docker run --rm -p 8000:8000 -p 8420:8420 durwasa/tatami
```

Then <http://localhost:8000> for the demonstration and <http://localhost:8420> for the playground, where you can paste your own JSON and read the `.mli` it implies.
