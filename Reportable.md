This is an IRC bot for generating reports of changes in rakudo RT and GitHub issue trackers (which issues were resolved, updated, rejected, etc.). It can be addressed by its full name ('reportable6') or its short name ('report'). It takes snapshots of issue trackers periodically, and then you can ask it to generate a report for two given snapshots.

~~You can find some extra examples in tests: [[reportable.t|https://github.com/perl6/whateverable/blob/master/t/reportable.t]]~~

See also: [Weekly, Monthly and Yearly reports](https://github.com/rakudo/rakudo/wiki/Ticket-updates)

## Usage examples

### Basics
To list existing snapshots:
> \<AlexDaniel\> reportable6: `list`<br>
> \<reportable6\> AlexDaniel, https://gist.github.com/3cb0fc7d9abb05a896b523f728814147

To generate a report:
> \<AlexDaniel\> reportable6: `2017-10-06T02:26:20Z` `2017-11-28T12:00:00Z`<br>
> \<reportable6\> AlexDaniel, OK, working on it! This may take up to 40 seconds<br>
> \<reportable6\> AlexDaniel, https://gist.github.com/5ea96598fb71770d0972577eefd49caf

You don't have to be very specific (it will use the first snapshot on that day, month, or year):
> \<AlexDaniel\> reportable6: `2017-10-06` `2017-11-28`<br>
> \<reportable6\> AlexDaniel, OK, working on it! This may take up to 40 seconds<br>
> \<reportable6\> AlexDaniel, https://gist.github.com/5552caf2803bb491aaa9f497e6543a4a

### Upcoming commands
These are not implemented yet:
* `daily`
* `weekly`
* `monthly`
* `yearly`

Notes:
`2017-10-29T11:13:12Z` is the first snapshot that contains real data from GitHub. Previous snapshots include fake GitHub data that was extrapolated back from it.