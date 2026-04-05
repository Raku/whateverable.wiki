This is an IRC bot for the [Monthly Bug Squash Day (a.k.a. Community Bug SQUASHathon)](https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-Day). It can be addressed by its full name ('squashable6') or its short name ('squash'). It can tell you when the next even is going to happen and what's the current status of the active event. Also, it will also announce changes to the repo.

~~You can find some extra examples in tests: [[squashable.rakutest|https://github.com/perl6/whateverable/blob/master/xt/squashable.rakutest]]~~

## Usage examples

### Basics

#### Status
> \<AlexDaniel\> squashable6test: ``status``<br>
> \<squashable6\> AlexDaniel, Next SQUASHathon in ≈1 hour (2017-09-02 UTC-12⌁UTC+14)

<br>

> \<AlexDaniel\> squashable6: ``status``<br>
> \<squashable6\> AlexDaniel, 🍕 SQUASHathon is in progress! The end of the event in 1 day and ≈18 hours<br>
> \<squashable6\> AlexDaniel, Log and stats: https://gist.github.com/a4e73e3b486fa324eab9c5bb9a18c2e7

#### Status of a previous event

> \<AlexDaniel\> squashable6test: ``status 2017-09-02``<br>
> \<squashable6\> AlexDaniel, Log and stats: https://gist.github.com/dea42c24fedc2c39f32ad87ead7ce780

#### Turn notifications off
> \<AlexDaniel\> squashable6test: ``quiet``<br>
> \<squashable6\> AlexDaniel, .oO( Mmmm… pizza! )

However, it will keep announcing first contributions:

> \<squashable6\> 🍕🍕🍕  First contribution by AlexDaniel++! ♥

#### Turn notifications on
> \<AlexDaniel\> squashable6test: ``loud``<br>
> \<squashable6\> AlexDaniel, ALRIGHT, LET'S DO IT!!!
