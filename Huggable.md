This is an IRC bot for hugging users.

You can find some extra examples in tests: [huggable.rakutest](https://github.com/perl6/whateverable/blob/master/xt/huggable.rakutest)

## Usage examples

### .hug

> \<Foobar\> .hug sibl<br>
> \* hugs sibl

> \<Foobar\> .hug sibl ande<br>
> \* hugs sibl ande

> \<Foobar\> .hug<br>
> \* hugs Foobar

### otherwise

> \<Foobar\> huggable6: hug sibl<br>
> \* hugs sibl

> \<Foobar\> huggable6: sibl<br>
> \* hugs sibl

> \<Foobar\> huggable6: hug sibl ande<br>
> \* hugs sibl ande

> \<Foobar\> huggable6: sibl ande<br>
> \* hugs sibl ande

> \<Foobar\> huggable6: hug<br>
> \* hugs Foobar