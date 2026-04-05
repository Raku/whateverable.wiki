This is an IRC bot for noting things. It can be addressed by its full name ('notable6') or its short name ('note'). There is also a “weekly:” shortcut.

You can find some extra examples in tests: [[notable.rakutest|https://github.com/perl6/whateverable/blob/master/xt/notable.rakutest]]

## Usage examples

### Noting
> \<AlexDaniel\> notable6: weekly This release is going to be awesome!<br>
> \<notable6\>: AlexDaniel, Noted! (weekly)

> \<AlexDaniel\> notable6: Rakudo is now 100x faster!<br>
> \<notable6\>: AlexDaniel, Noted! (weekly)

You can also use `weekly:` shortcut:
> \<AlexDaniel\> weekly: This week we closed 1000 tickets!<br>
> \<notable6\>: AlexDaniel, Noted!

### Viewing
> \<AlexDaniel\> notable6: weekly<br>
> \<notable6\> AlexDaniel, 1 note: 2018-02-07T02:10:07Z \<AlexDaniel\>: Rakudo is now 100x faster!

### Clearing
> \<AlexDaniel\> notable6: clear weekly<br>
> \<notable6\> AlexDaniel, Moved existing notes to “weekly_2018-02-07T02:09:59Z”

> \<AlexDaniel\> notable6: weekly_2018-02-07T02:09:59Z<br>
> \<notable6\> AlexDaniel, 1 note: 2018-02-07T02:10:07Z \<AlexDaniel\>: Rakudo is now 100x faster!

### Adding a new topic
> \<AlexDaniel\> notable6: new-topic CLA<br>
> \<notable6\> AlexDaniel, New topic added (“CLA”)