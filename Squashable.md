This is an IRC bot for the [Monthly Bug Squash Day (a.k.a. Community Bug SQUASHathon)](https://github.com/rakudo/rakudo/wiki/Monthly-Bug-Squash-Day). It can be addressed by its full name ('squashable6') or its short name ('squash'). It can tell you when the next even is going to happen and what's the current status of the active event. Also, it will also announce changes to the repo.

You can find some extra examples in tests: [[squashable.t|https://github.com/perl6/whateverable/blob/master/t/squashable.t]]

## Usage examples

### Basics

#### Status
> \<AlexDaniel\> squashable6test: ``status``<br>
> \<squashable6\> AlexDaniel, Next SQUASHathon in ≈1 hour (2017-09-02 UTC-12⌁UTC+14)

#### Turn notifications off
> \<AlexDaniel\> squashable6test: ``quiet``<br>
> \<squashable6\> AlexDaniel, .oO( Mmmm… pizza! )

However, it will keep announcing first contributions:

> \<squashable6test\> 🍕🍕🍕  First contribution by AlexDaniel++! ♥

#### Turn notifications on
> \<AlexDaniel\> squashable6test: ``loud``<br>
> \<squashable6\> AlexDaniel, ALRIGHT, LET'S DO IT!!!
