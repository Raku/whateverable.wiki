This is an IRC bot for finding sub/method/code definitions in Rakudo's source code. It can be addressed by its full name ('sourcable6') or using the shortcut ('s:'). In most cases it will figure out automatically what you're looking for. It defaults to using HEAD but you can use it for almost any rakudo commit that is not too old.

You can find some extra examples in tests: [[sourceable.rakutest|https://github.com/perl6/whateverable/blob/master/xt/sourceable.rakutest]]

## Usage examples

### Basics

> \<AlexDaniel\> s: `copy`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/io_operators.pm6#L234

> \<AlexDaniel\> s: `sprintf('<%#B>', 12)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Cool.pm6#L467

> \<AlexDaniel\> s: `42.is-prime`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Int.pm6#L150

> \<AlexDaniel\> s: `'abcd'.match(/./, :1x)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Str.pm6#L1089

> \<AlexDaniel\> s: `1 < 3`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Int.pm6#L447

> \<AlexDaniel\> s: `Num.new(my num $ = 2e0)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Num.pm6#L35

> \<AlexDaniel\> s: `await(Channel.new)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.d/await.pm6#L18

> \<AlexDaniel\> s: `&prefix:<+>(^10)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Numeric.pm6#L59

#### Running on revisions other than HEAD

Just start your message with a commit:

> \<AlexDaniel\> s: `c95c4a7 sprintf('<%#B>', 12)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/c95c4a7/src/core/Cool.pm#L291

### Proto vs Actual method
There is a difference between running a method with parens and without. Without parens, you will get the location of the proto if it's a multi method. Note that a proto can be in a different file, so both behaviors are useful.

> \<AlexDaniel\> s: `NaN.FatRat.Bool`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Mu.pm6#L101

> \<AlexDaniel\> s: `NaN.FatRat.Bool()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Rational.pm6#L106

### More examples

> \<AlexDaniel\> s: `EVAL`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/ForeignCode.pm6#L27

> \<AlexDaniel\> s: `&infix:['+<']`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Numeric.pm6#L349

> \<AlexDaniel\> s: `&postfix:<⚛++>(my atomicint $x)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/atomicops.pm6#L81

> \<AlexDaniel\> s: `&infix:<eqv>(do { my %h = a => Mu; \($%h, $%h)})`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Mu.pm6#L962

> \<AlexDaniel\> s: `&say.assuming`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Code.pm6#L50

> \<AlexDaniel\> s: `permutations((1,))`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L1623

> \<AlexDaniel\> s: `(1,).permutations()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L1244

> \<AlexDaniel\> s: `X::Str::Numeric.message`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Exception.pm6#L2059

> \<AlexDaniel\> s: `Perl.version`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Perl.pm6#L19

> \<AlexDaniel\> s: `0e0.Rat`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Num.pm6#L46

> \<AlexDaniel\> s: `$*KERNEL.release`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Kernel.pm6#L84

> \<AlexDaniel\> s: `&infix:<cmp>(Nil, Nil)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Order.pm6#L10

> \<AlexDaniel\> s: `Nil cmp Nil`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Order.pm6#L10

> \<AlexDaniel\> s: `<2.2>.succ`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/allomorphs.pm6#L82

> \<AlexDaniel\> s: `&postfix:<++>(my $ = <2.2>)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any.pm6#L518

> \<AlexDaniel\> s: `((1..1000).List).gist`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Mu.pm6#L602

> \<AlexDaniel\> s: `((1..1000).List).gist()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L838

> \<AlexDaniel\> s: `[1..1000].gist`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Mu.pm6#L602

> \<AlexDaniel\> s: `[1..1000].gist()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L838

> \<AlexDaniel\> s: `&[orelse]`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/operators.pm6#L730

> \<AlexDaniel\> s: `().Seq.batch(42)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L2079

> \<AlexDaniel\> s: `().to()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L379

> \<AlexDaniel\> s: `&WHENEVER`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Supply.pm6#L2275

> \<AlexDaniel\> s: `^4 .hyper.item()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Iterable.pm6#L16

> \<AlexDaniel\> s: `Promise.at(now)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Promise.pm6#L278

> \<AlexDaniel\> s: `((*.so)).Bool()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Mu.pm6#L103

> \<AlexDaniel\> s: `[].List`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any.pm6#L69

> \<AlexDaniel\> s: `[].List()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Array.pm6#L422

> \<AlexDaniel\> s: `rand ⊇ rand`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/set_subset.pm6#L181

> \<AlexDaniel\> s: `Kept === Broken`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Enumeration.pm6#L125

> \<AlexDaniel\> s: `(^4).min`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Range.pm6#L4

> \<AlexDaniel\> s: `[].Str()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L376

> \<AlexDaniel\> s: `[].join()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L1250

> \<AlexDaniel\> s: `/^/.ACCEPTS(any("opensuse", "linux"))`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Code.pm6#L7

> \<AlexDaniel\> s: `&infix:<eqv>(%(:42a), %(:42a))`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Map.pm6#L651

> \<AlexDaniel\> s: `%(:42a) eqv %(:42a)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Map.pm6#L651

> \<AlexDaniel\> s: `&infix:<,>()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L1556

> \<AlexDaniel\> s: `IO::Handle.close`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/IO/Handle.pm6#L222

> \<AlexDaniel\> s: `&infix:«<»((my int $), (my int $))`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Int.pm6#L450

> \<AlexDaniel\> s: `(my int $) < (my int $)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Int.pm6#L450

> \<AlexDaniel\> s: `&[Z](<x>.any, <x>.any)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/List.pm6#L1739

> \<AlexDaniel\> s: `Seq.new(class :: does Iterator { has $!n = 10; method pull-one {say "pulling!"; $!n-- and 42 or IterationEnd }; method skip-one { $!n-- }; method count-only { 10 } }.new).tail()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L1954

> \<AlexDaniel\> s: `&infix:<!=>(4 & 6, 42)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Numeric.pm6#L308

> \<AlexDaniel\> s: `4 & 6 != 42`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Numeric.pm6#L308

> \<AlexDaniel\> s: `[].unique(:with(-> $a, $, { dd $a }))`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L1652

> \<AlexDaniel\> s: `(1, 2, 3).unique`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L1559

> \<AlexDaniel\> s: `(1, 2, 3).unique()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L1600

> \<AlexDaniel\> s: `&trait_mod:<is>(sub {}, :equiv)`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/traits.pm6#L133

> \<AlexDaniel\> s: `CORE::.keys.grep(* ne "IterationEnd").map({CORE::{$_}}).grep({ !.DEFINITE and try .can("say") }).unique()`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Any-iterable-methods.pm6#L1600

> \<AlexDaniel\> s: `(my %b = :1a).ACCEPTS(my %a = :1a)`<br>
> \<sourceable6\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Map.pm6#L165

> \<AlexDaniel\> s: `''.subst(:g, '', '')`<br>
> \<sourceable\> AlexDaniel, https://github.com/rakudo/rakudo/blob/f3dda96/src/core.c/Str.pm6#L1182