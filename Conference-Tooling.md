While we organised Heart of Clojure 2024, we put a lot of effort in figuring out tooling and process. Part of that was to make organising this conference easier for oureslves, but more than that we wanted to build a "conference stack" that we could leverage for future events. This is a post-hoc (written two years after the fact) write-up of what we used and built.

# CFP app: Pretalx

[Pretalx](https://pretalx.com/p/about/) is an open source CFP app written in Python. We used this to collect talk proposals, and to vote on them. There's a hosted version or you can self-host which we did.

We were very happy with Pretalx. It's just a docker container, you set up postgres/SMTP/cron and a mount for file uploads.

We used it for reviewing and selecting talks, it'll send emails to speakers confirming or rejecting them. It has extra features, like building a schedule, which we did not use.

It has an API, which we made good use of.

## Ticketing: Ti.to

We use [Ti.to](https://ti.to/home) for ticketing. They're an Irish company rooted in the Ruby community. I've met one of their founders, Paul. They're good people. Since the first HoC in 2019 our account has been flagged as a "community" event, meaning we get a reduced ticketing fee. We use Stripe for payment, which also comes with a fee.

We're very happy about Ti.to. It lets you elegantly handle things like early bird tickets, custom discounts, takes care of VAT, etc. It also has an accessible API, which we made good use of.

It has a check-in app/API where you can check people in based on QR code or ticket code entered manually. We kept it lo-fi and just had a printed list of attendees and a box of premade attendee badges at the entrance.

## Attendee app: Compass


## HoC glue CLI tool

```
NAME
  bin/hoc  ——  ✨ Heart of Clojure Command Line Magic ✨

SYNOPSIS
  bin/hoc [speakers | site | tito | compass] [<args>...]

DESCRIPTION
  You may need a `secrets.edn`, depending on what you are doing, see `secrets.template.edn`.
  Configuration through `config.edn`, or for local changes: `config.local.edn`.

SUBCOMMANDS
  speakers <list|update-sheet|show-changes|prep-emails|print-csv>   Manage speakers                     
  site <render-talks>                                               Manage / update the website         
  tito <codes|do-email-signups>                                     Ti.to ticketing                     
  compass <export>                                                  Utilities related to the compass app
```