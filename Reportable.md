This is an IRC bot for generating reports of changes in rakudo RT and GitHub issue trackers (which issues were resolved, updated, rejected, etc.). It can be addressed by its full name ('reportable6') or its short name ('report'). It takes snapshots of issue trackers periodically, and then you can ask it to generate a report for two given snapshots.

You can find some extra examples in tests: [[reportable.t|https://github.com/perl6/whateverable/blob/master/t/reportable.t]]

## Usage examples

### Basics
```
> \<AlexDaniel\> reportable6: `list`
> \<reportable6\> AlexDaniel, https://gist.github.com/3cb0fc7d9abb05a896b523f728814147
```

```
\<AlexDaniel\> reportable6: `2017-10-06T02:26:20Z` `2017-11-28T12:00:00Z`
\<reportable6\> AlexDaniel, OK, working on it! This may take up to 40 seconds
\<reportable6\> AlexDaniel, https://gist.github.com/5ea96598fb71770d0972577eefd49caf
```

### Upcoming commands
These are not implemented yet:
* `weekly`
* `monthly`
* `yearly`

Notes:
`2017-10-29T11:13:12Z` is the first snapshot that contains real data from GitHub. Previous snapshot include fake GitHub data that was extrapolated back from it.