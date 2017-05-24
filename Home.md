Welcome to the chaos wiki!

## Document history [here](https://github.com/chaosbot/chaos/wiki/History)

### List of stuff to document:
* Programming language used
* Rules followed by bot
* How many times it died
* Services running
* Add to me

# Emergent rules for pr merging
Some things the bot does due to the limitations imposed by github, etc.
Others, we can change almost freely

## Immutable laws
[May 24, 2017 3:59 AM](https://gitter.im/chaosthebot/Lobby?at=5924becf00efc2bb3e9a35e2)
>  last modified date is impossible even for the api, i've found. you only get access to the "pushed_at" field of the pr's repo
which is really bad because the pr's repo's "pushed_at" field gets updated when commits are pushed to it on any branch

This has the interesting effect that you can only have one pr at a time for any user. And there are a few other things that limit the rate at which prs are merged

## Current set of rules

[#82](https://github.com/chaosbot/chaos/issues/82#issuecomment-303552878)
> The length of the voting window is defined here. That's picked up and passed into another function used to check PRs where it's compared to a per-PR duration. That duration is since the PR was lasted updated. "Last updated" is defined in terms of Github API stuff that seems to me to check when the PR was lasted changed. This is also the same value used to reset votes, so the duration and votes reset at the same time.

## Contributing
Check out [here](https://github.com/chaosbot/chaos/blob/master/CONTRIBUTING.md) for contributing guidelines. Don't have an idea? Try implementing one of [these ones](https://github.com/chaosbot/chaos/wiki/Feature-Requests)!

# Services running

| Port                                 | Where                                | What 
|--------------------------------------|--------------------------------------|----------------------------------------
| [80](http://chaosthebot.com:80/)     | `server/server.py`                   | static site `server/index.html`
| [8080](http://chaosthebot.com:8080/) | `chaos.py::HTTPServerRequestHandler` | have a cookie from `data/fortunes.txt`
| [8081](http://chaosthebot.com:8081/) | nginx static directory server        | logs from `/var/log/supervisor/`