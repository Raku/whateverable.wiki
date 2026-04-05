*Evalable* is just [[Committable]] that defaults to ``HEAD``.

Evalable also answers on ``m:`` commands if ``camelia`` is not around.

You can find some extra examples in tests: [[evalable.rakutest|https://github.com/perl6/whateverable/blob/master/xt/evalable.rakutest]]

While it has never been a goal to replace camelia, over the months ``committable`` has gained several advantages. Who knows, maybe one day there will be enough reasons to switch to it?

## Usage examples

### Basics
> \<AlexDaniel\> eval: say 42<br>
> \<evalable6\> AlexDaniel, rakudo-moar 488ca6f06: OUTPUT: «42»<br>

### Camelia replacement
> \<AlexDaniel\> m: say 42<br>
> \<camelia\> rakudo-moar 488ca6: OUTPUT: «42␤»<br>
> `*** camelia (~p6eval@ns1.niner.name) has quit: Ping timeout: 264 seconds`<br>
> \<AlexDaniel\> m: say 42<br>
> \<evalable6\> AlexDaniel, rakudo-moar 488ca6f06: OUTPUT: «42»<br>

### Magical code auto-detection
> \<AlexDaniel\> say you forget to start your message with “m:”<br>
> \<AlexDaniel\> say 42<br>
> \<evalable6\> AlexDaniel, rakudo-moar 488ca6f06: OUTPUT: «42»<br>

Often times people wonder how can it guess which messages are supposed to be eval-ed.

[The code](https://github.com/perl6/whateverable/blob/1e5270241ce77121b56a8eae0823f9bf5c889a6d/bin/Evalable.p6#L43-L60) for it is rather confusing, but [**@ipatrol**](https://github.com/ipatrol)++ wrote a nice simple explanation:
> So it only works on “say”, intentionally omits “say I”, omits
> anything that ends in a period, question mark, or exclamation
> point, automatically operates on ``say “…”``, and otherwise
> requires a word/nonword character ratio of 10 or less.

These rules were created by grepping through IRC history with [[Quotable]].