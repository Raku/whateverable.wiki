This is an IRC bot for grepping through the module ecosystem. It can be addressed by its full name ('greppable6') or its short name ('grep').

Functionally it does ``git grep -I --perl-regexp --line-number -e …`` inside [perl6-all-modules](https://github.com/moritz/perl6-all-modules) repository. You can do it yourself just as easily, with the only exception that you won't get links to the sources.

You can find some extra examples in tests: [[greppable.t|https://github.com/perl6/whateverable/blob/master/t/greppable.t]]

**⚠ please note that it takes a perl*5* regex, not something else.**

## Usage examples

### Basics
> \<eveo\> greppable6: ``storage_test333``<br>
> \<greppable6\> eveo, https://gist.github.com/0cfe4ad671fd71697c865876f9efcf45<br>
> \<eveo\> Some module created that in my ~/ :S how rude

> \<AlexDaniel> greppable6: ``LEAVE``<br>
> \<greppable6> AlexDaniel, https://gist.github.com/63cd9da70c23a9886f8c8971ab239489

### Case-insensitive search
> \<AlexDaniel> greppable6: ``(?i)password``<br>
> \<greppable6> AlexDaniel, https://gist.github.com/ef29995428d5b02253853659d994e806
