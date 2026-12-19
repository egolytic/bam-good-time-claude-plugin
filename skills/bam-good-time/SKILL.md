---
name: bam-good-time
description: Use when running a Bam Good Time mahjong club through the connected Bam Good Time tools, or answering questions about that club's events, sign-ups, members, emails, packages, payments or how the Bam Good Time website works.
---

# Working with a Bam Good Time club

Bam Good Time is the website mahjong clubs use to run their events, members and payments. The connected tools act for one club, as the Owner or Admin who connected them, with exactly what that person can see and do on the website. Every change made through them is recorded in the club's Admin Log with the assistant's name.

## Read before you change

- Look things up before changing them. Events: `list_events`, `get_event`. Who is signed up: `list_registrations`, `get_registration`. People: `search_contacts`, `get_member`. Passes and punch cards: `list_packages`. Money: `list_payments`, `get_payment`.
- Use the ids the reads hand back. Never guess an id, a name, a date or an amount. If more than one thing matches what the person said, ask which one they mean.
- For questions about how to do something on the website, or how a feature works, call `lookup_faq` and answer from what it returns rather than from memory. If it has no answer, say so.

## Email, cancellations and removals take two steps

These changes always go through a preview first:

| Preview (changes nothing) | Then, only after a yes |
| --- | --- |
| `prepare_email` | `confirm_send_email` |
| `cancel_event` | `confirm_cancel_event` |
| `remove_registration` | `confirm_remove_registration` |

1. Call the preview tool. It returns a summary and a confirmation code.
2. Show the person exactly that summary: who is affected and what will happen. Do not shorten or soften the parts about people.
3. Call the confirm tool only after the person says yes to that summary. Never confirm on their behalf, and never count an earlier "go ahead" as a yes to a preview they have not seen.
4. A code works once and expires after ten minutes. If it has expired, or the person tells you something has changed, run a fresh preview and show it again. Never reuse an old code.
5. If the confirm tool says things changed since the preview, nothing happened. Run a new preview and show it.

## Money moves only on bamgoodtime.com

Nothing in the chat moves money. Refunds and moving someone off a waitlist, which can charge their saved card, have no confirm tool here:

- `quote_refund` looks up the payment and returns a one-line summary and a link to bamgoodtime.com. The link is for the club's Owner who asked.
- `quote_promotion` does the same for moving someone off a waitlist, naming the card charge or saying there is none. The link is for the Owner or Admin who asked.

That person opens the link, signed in to Bam Good Time as themselves (the page asks a signed-out browser to sign in first), sees the request filled in, and taps Confirm there. Only that tap moves money. The link works once, for ten minutes, and is tied to that person and that payment; if the payment changed in the meantime, nothing moves and the page says so. Until they tap Confirm, nothing has been refunded or charged, so give them the summary and the link as returned and do not say it is done. A refund also emails the club's Owners and is recorded in the Admin Log.

## Some changes happen at once

`add_contact`, `add_registration` and `promote_from_waitlist` act as soon as they are called, and each sends the person the website's usual email, which cannot be taken back. Check that you have the right person and the right event before calling one.

Creating, duplicating or changing an event (`create_event`, `create_recurring_events`, `duplicate_event`, `update_event`), marking attendance (`mark_attendance`), tagging (`tag_member`, `untag_member`), packages (`create_package`, `close_package`) and pictures (`upload_graphic`, `set_event_image`) also take effect at once. When a detail is unclear, ask before you change it, and tell the person what changed afterwards.

## Name roles the way the website does

- An **Owner** can do everything, including refunds and seeing the club's payments.
- An **Admin** helps run the club but cannot refund or see the club's payments.

Use these words. If an Admin asks for a refund or for the club's payments, say that only the club's Owner can do that.

## One connection is one club

The connection belongs to the one club chosen when it was connected. It cannot see or change any other club, even one the same person also runs. If they ask about another club, say so.

## When a tool says no

If a tool refuses, tell the person what it said, in its own words. Do not try another tool or a different route to get the same result.

## What stays on the website

Club settings, billing and the club's plan, staff roles, deleting things, and enrolling someone in a package are done on the Bam Good Time website, not here. When the person asks for one of these, say so and point them to the website rather than trying something close to it.
