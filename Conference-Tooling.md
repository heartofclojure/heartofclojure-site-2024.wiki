While we organised Heart of Clojure 2024, we put a lot of effort in figuring out tooling and process. Part of that was to make organising this conference easier for oureslves, but more than that we wanted to build a "conference stack" that we could leverage for future events. This is a post-hoc (written two years after the fact) write-up of what we used and built.

# CFP app: Pretalx

[Pretalx](https://pretalx.com/p/about/) is an open source CFP app written in Python. We used this to collect talk proposals, and to vote on them. There's a hosted version or you can self-host which we did.

We were very happy with Pretalx. It's just a docker container, you set up postgres/SMTP/cron and a mount for file uploads.

We used it for reviewing and selecting talks, it'll send emails to speakers confirming or rejecting them. It has extra features, like building a schedule, which we did not use.

It has an API, which we made good use of

## Ticketing: Ti.to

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