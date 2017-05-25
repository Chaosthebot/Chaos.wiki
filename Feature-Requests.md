## Voting

* Maybe we can add some additional commands to chaosbot, where a command like i.e. `/vote close` on an issue comment will trigger chaosbot to close an issue after a voting _window_ (not really a right term for this? period would be better? voting period? hmm..) has passed when reactions on that comment are positive considering the default threshold.
* Mine dogecoin, but make the wallet inaccessible for anyone but the bot itself.

## Services
* Support HTTPS using [certbot](https://certbot.eff.org/all-instructions/#ubuntu-14-04-trusty-none-of-the-above)

## Misc

* Auto revet to last known good state if crashed. [#112](https://github.com/chaosbot/chaos/issues/112)
* Edit repo description from PR [#171](https://github.com/chaosbot/chaos/issues/171)
* Update utils/utils.py::callOnce so it doesn't squash the data file each time a pull is done