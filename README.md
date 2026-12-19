# Bam Good Time for Claude

Run your Bam Good Time mahjong club from Claude: look up events and sign-ups, add members to events, mark attendance and write emails to your members, all in the chat. Claude never moves money itself: for a refund or a card charge it gives you a link, and the money moves only when you, signed in to Bam Good Time, tap Confirm there.

## Who can use it

Owners and Admins of Bam Good Time clubs on the Pro or white-label plan. You sign in with your own Bam Good Time account.

## Install

In Claude Code, run:

```
/plugin install bam-good-time --marketplace egolytic/bam-good-time-claude-plugin
```

The first time Claude uses it, you sign in as described below.

## What it connects to

The plugin connects Claude to one remote server, at bamgoodtime.com, run by Bam Good Time. It holds no code of its own, no passwords and no keys. It also adds one set of instructions that tells Claude how to work with your club carefully.

## How signing in works

The first time Claude uses the plugin, it sends you to bamgoodtime.com to sign in with your Bam Good Time account. If you run more than one club, you pick one. Claude then acts with your own permission in that club, and only that club: it can see and do exactly what you can on the website, and nothing more.

## What is sent

When Claude uses a tool, it sends that request to bamgoodtime.com, and your club's information comes back into your conversation with Claude. That can include events, sign-ups, members' names and email addresses, and, for an Owner, the club's payments. The plugin sends nothing anywhere else. Our privacy policy is at https://bamgoodtime.com/privacy.

## Changes are logged and confirmed

- Every change Claude makes is recorded in your club's Admin Log, marked with Claude's name.
- Emails you write to members, cancelling an event, and removing someone from an event are previewed first. Claude shows you who is affected and what will happen, and the change happens only after you confirm it in the chat.
- Claude never moves money itself. For a refund (Owners only), or for moving someone off a waitlist, which can charge their saved card, Claude gives you a link to bamgoodtime.com that shows exactly what will happen. The money moves only when you open the link signed in to Bam Good Time as yourself and tap Confirm there; if you are signed out, the page asks you to sign in first and brings you back. The link works once, for ten minutes, and is tied to you and to that payment. If the payment changed in the meantime, nothing moves. A refund also emails the club's Owners.
- Adding someone to your club or to an event, or offering someone a place in a class series, happens at once, without a preview, and sends them the website's usual email.
- Club settings, billing, staff roles and deleting things stay on the website.

## How to disconnect

- On the Bam Good Time website, go to Settings, then Connected assistants, and click Disconnect. Claude's access to your club ends straight away. An Owner can disconnect anyone's connection to the club; an Admin can disconnect their own.
- In Claude, remove the Bam Good Time connector or uninstall this plugin. Claude stops using it. To end its access on the Bam Good Time side too, disconnect it on the website as above.

## Help

Answers to common questions: https://bamgoodtime.com/faq

Contact us: https://bamgoodtime.com/contact or mahjong@bamgoodtime.com

Terms: https://bamgoodtime.com/terms

## License

MIT. See LICENSE.
