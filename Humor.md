This page is dedicated to gather interesting and funny moments related to the bots.

## what do you mean?
[IRC log](https://irclog.perlgeek.de/perl6/2017-09-06#i_15123393)
> \<cuonglm\> most standard unix tools will honor it<br>
> \<cuonglm\> ``echo 1 | grep 1 0<&-``<br>
> \<cuonglm\> give you<br>
> \<cuonglm\> grep: ``(standard input): Bad file descriptor``<br>
> \<greppable6\> cuonglm, Found nothing!<br>
> \<cuonglm\> greppable6: what do you mean?<br>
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

## Calming down helps
[IRC log](http://colabti.org/irclogger/irclogger_log/perl6?date=2018-06-15#l309)
> *** squashable6 has quit: Remote host closed the connection<br>
> \<jmerelo\> Well, and Squashable just bailed out on us...<br>
> *** squashable6 has joined channel #perl6<br>
> \<AlexDaniel\> squashable6: when will you stop doing that?<br>
> \<squashable6\> AlexDaniel, I cannot recognize this command. See wiki for some examples: https://github.com/perl6/whateverable/wiki/Squashable<br>
> \<AlexDaniel\> squashable6: when?<br>
> \<squashable6\> AlexDaniel, I cannot recognize this command. See wiki for some examples: https://github.com/perl6/whateverable/wiki/Squashable<br>
> \<AlexDaniel\> WHEN<br>
> \<AlexDaniel\> squashable6: when<br>
> \<squashable6\> AlexDaniel, Next SQUASHathon in 20 days and ≈23 hours (2018-07-07 UTC-12⌁UTC+14). See https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-Day<br>
> \<AlexDaniel\> :S<br>

## ALRIGHT, LET'S DO IT!!!
[IRC log](http://colabti.org/irclogger/irclogger_log/perl6?date=2018-07-06#l617)
> \<squashable6\> 🍕🍕🍕  First contribution by jkramer++! ♥<br>
> \<jkramer\> squashable6: Lies! I contributed plenty of (tiny) doc fixes<br>
> \<squashable6\> jkramer, ALRIGHT, LET'S DO IT!!!<br>
> \<jkramer\> :D<br>

## Please
> \<samcv\> notable6: https://cry.nu/perl6/adding-and-improving-file-encoding-support-in-moarvm/<br>
> \<notable6\> samcv, I cannot recognize this command. See wiki for some examples: https://github.com/perl6/whateverable/wiki/Notable<br>
> \<samcv\> notable6: please note https://cry.nu/perl6/adding-and-improving-file-encoding-support-in-moarvm/<br>
> \<notable6\> samcv, Noted!<br>
>
> \<AlexDaniel\> weekly: https://cry.nu/perl6/adding-and-improving-file-encoding-support-in-moarvm/<br>
> \<notable6\> AlexDaniel, Noted!<br>
> \<AlexDaniel\> notable6: reset please<br>
> \<notable6\> AlexDaniel, Moved existing notes to “please_2018-09-26T21:53:16Z”<br>

## I killed the bot for you, you're welcome
This happened to [evalbot](https://github.com/perl6/evalbot):

> \<user\> just fyi: #foobarbaz was playing around with camelia and found out how to execute commands, I send the following command to it to shut it down to prevent anyone from actually causing any harm: ```qqx|chmod 0000 evalbot;kill `ps -o ppid= $*PID`|```

## Bots starting to have conversations
> \<SmokeMachine\> jmerelo: I'm still doing it... but do you think it should be something like this? https://github.com/FCO/Red/labels/Documentation<br>
> \<tellable6\> SmokeMachine, I'll pass your message to jmerelo<br>
> \<SmokeMachine\> thanks tellable6!<br>
> \<tellable6\> SmokeMachine, It's my pleasure!

## 24-hour response time

2019-09-16
> 16:30:01 \<Ven_de_Thiel\> m: (sink do while True { say "Infinite loop?" }; say "Nope. Doesnt do the while!")  # what wizardry is this?<br>
> 16:32:48 *** evalable6 has quit: Ping timeout: 245 seconds<br>
> 16:36:56 \<Ven_de_Thiel\> sorry :-(

One day later…

2019-09-17
> 18:33:26 \<evalable6\> Ven_de_Thiel, No! It wasn't me! It was the one-armed man! Backtrace: https://gist.github.com/6dd61599680f2b9e454173c856308b40<br>
> 18:36:36 \<jnthn\> 24 hour response time... :D<br>
> 18:37:25 \<Ven_de_Thiel\> evalable6: thank you for your service.<br>
> 18:37:25 \<evalable6\> Ven_de_Thiel, \o/


## Bot or person?
[log](https://colabti.org/irclogger/irclogger_log/raku?date=2019-10-19#l310)

> \<haxmeister\> squashable6: a bot or person?<br>
> \<squashable6\> haxmeister, ALRIGHT, LET'S DO IT!!!<br>
> \<haxmeister\> I C


## You're welcome!
Instead of doing the job, notable6 decided that somebody is trying to thank them:

> \<AlexDaniel> weekly: Thanks to unclechu++ for a reminder, there's now a configured Matrix community for Raku: +raku:matrix.org . Feel free to join it (let AlexDaniel know if you need an invite)\
> \<notable6> AlexDaniel, You're welcome!

https://github.com/perl6/whateverable/issues/371

## Numeric SHAs
[log](https://colabti.org/irclogger/irclogger_log/moarvm?date=2020-03-24#l70)
> \<MasterDuke\> from a profile of the no proto version: 5174 call frames were entered and exited by the profiled code. Inlining eliminated the need to create 10996665 call frames (that's 99.95%).<br>
> \<linkable6\> (2017-08-06) https://github.com/rgmcrary/Train-Scheduler/commit/109966659e Finalize

## Yeah, it is
[log](https://colabti.org/irclogger/irclogger_log/raku?date=2020-04-06#l479)
> 01:03:12 \<MasterDuke\> is afff3b0b2ed78b2f146eca63f7e34d4472b3982e supposed to be the rakudo commit?<br>
> 01:03:13 \<linkable6\> (2020-04-06) https://github.com/rakudo/rakudo/commit/afff3b0b2e Make sure die_on_fail shows correct env variable name<br>
> 01:04:49 \<MasterDuke\> heh, never mind, i was a couple commits behind

## ty
[log](https://colabti.org/irclogger/irclogger_log/raku?date=2020-07-15#l318)

> \<guifa2\> abraxxa: unfortunately for language detection it's only a semi-useful proxy, especially in some of the newer methods that try to nail things down over only a few words of text. Use one Japanese character in an emoticon and suddenly it assumses it's all in Japanese lol<br>
> \<tellable6\> guifa2, I'll pass your message to abraxxa<br>
> \<guifa2\> tellable6: ty<br>
> \<tellable6\> guifa2, I haven't seen ty around, did you mean tyil?<br>
> \<guifa2\> ... lol<br>
> \<AlexDaniel\> xD<br>
> \<AlexDaniel\> I guess it's not smart enough<br>
> \<AlexDaniel\> but thank you anyway, tellable6<br>
> \<tellable6\> AlexDaniel, It's my pleasure!