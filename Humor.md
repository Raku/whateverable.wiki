This page is dedicated to gather interesting and funny moments related to the bots.

## what do you mean?
[IRC log](https://irclog.perlgeek.de/perl6/2017-09-06#i_15123393)
> \<cuonglm\> most standard unix tools will honor it<br>
> \<cuonglm\> ``echo 1 | grep 1 0<&-``<br>
> \<cuonglm\> give you<br>
> \<cuonglm\> grep: ``(standard input): Bad file descriptor``<br>
> \<greppable6\> cuonglm, Found nothing!<br>
> \<cuonglm\> greppable6: ``what do you mean?``<br>
> \<greppable6\> cuonglm, https://gist.github.com/9c4b7bd93581c2ac71dc27b79a54687b<br>

## Bot attack
[IRC log](https://irclog.perlgeek.de/perl6/2018-03-30#i_15986523)
> \<Bowlslaw\> does perl have a 'flag' reading function, like opt()? so if i call my script with a cmd line argument and a flag?<br>
> \<yoleaux\> 29 Mar 2018 23:03Z \<Zoffix\> Bowlslaw: well, first `$dbh.prepare("select price from $table")` is an unsafe statement. You need to quote $table properly. I don't use DBIish, but there should be some method to quote stuff (placeholders might work too). As for the sum, `my $total = $sth.allrows».head.sum`<br>
> \<Bowlslaw\> ???<br>
> \<evalable6> Bowlslaw, rakudo-moar 20495f097: OUTPUT: «Stub code executed␤  in block <unit> at /tmp/o68Dey4P6L line 1␤»<br>
> \<Bowlslaw\> ahh what's happening<br>

## Try this
[IRC log](https://irclog.perlgeek.de/perl6/2018-04-19#i_16064989)
> \<AlexDaniel\> `try this: my $p = Proc::Async.new: ‘less’, :w; start { sleep 2; await $p.put: ‘hello world’; $p.close-stdin }; react { whenever $p.start { say ‘pager closed’ } }`<br>
> \<evalable6\> AlexDaniel, rakudo-moar 9e6ae276a: OUTPUT: «hello world␤pager closed␤»<br>
> \<AlexDaniel\> oh lol evalable6<br>
> \<AlexDaniel\> I added “try this:” on purpose thinking it will not compile :D

## hi

> \<yy6p6\> hi<br>
> \<yy6p6\> how can I generate an executable for a file?<br>
> \<yy6p6\> I want a jar<br>
> \<yy6p6\> I use<br>
> \<yy6p6\> `./perl6-j --target=jar --output="hello.jar" hello.p6`<br>
> \<yy6p6\> in hello.p6 i have<br>
> \<yy6p6\> `sub MAIN(){ 	say "hi"; }`<br>
> \<evalable6\> yy6p6, rakudo-moar ec0422e75: OUTPUT: «hi␤»<br>

## Noted!

> \<mst\> note: this channel was accessible only to diakopter so I've stolen ownership of it and given Zoffix and jnthn basic chanserv permissions<br>
> \<notable6\> mst, Noted!

## sleep &
> \<jnthn\> ```sleep &```<br>
> \<evalable6\> jnthn, rakudo-moar 847d3d60b: OUTPUT: «```Use of uninitialized value of type Callable in numeric context␤  in block <unit> at /tmp/I…```»<br>
> \<evalable6\> jnthn, Full output: https://gist.github.com/28764fb6d98cc9d1e059e2d7205ac3b5