This is an IRC bot for noting things. It can be addressed by its full name ('notable6') or its short name ('note'). There is also a “weekly:” shortcut.

You can find some extra examples in tests: [[notable.t|https://github.com/perl6/whateverable/blob/master/t/notable.t]]

## Usage examples

### Noting
> \<AlexDaniel\> note: release This release is going to be awesome!<br>
> \<notable\>: AlexDaniel, Noted!

> \<AlexDaniel\> note: weekly Rakudo is now 100x faster!<br>
> \<notable\>: AlexDaniel, Noted!

You can also use `weekly:` shortcut:
> \<AlexDaniel\> weekly: This week we closed 100 tickets!<br>
> \<notable\>: AlexDaniel, Noted!

### Viewing
> \<AlexDaniel\> notable6: weekly<br>
> \<notable6test\> AlexDaniel, 1 note: 2018-02-07T02:10:07Z \<AlexDaniel\>: Rakudo is now 100x faster!

### Clearing
> \<AlexDaniel\> notable6: clear weekly<br>
> \<notable6\> AlexDaniel, Moved existing notes to “weekly_2018-02-07T02:09:59Z”

> \<AlexDaniel\> notable6: weekly_2018-02-07T02:09:59Z<br>
> \<notable6test\> AlexDaniel, 1 note: 2018-02-07T02:10:07Z \<AlexDaniel\>: Rakudo is now 100x faster!