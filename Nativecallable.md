**⚠ This bot is experimental**

This is an IRC bot for generating Perl 6 NativeCall code from C definitions. It can be addressed by its full name ('nativecallable6') or its short name ('nativecall'). The bot is using [App::GPTrixie](https://github.com/Skarsnik/gptrixie) to do the conversion.

You can find some extra examples in tests: [[nativecallable.rakutest|https://github.com/perl6/whateverable/blob/master/xt/nativecallable.rakutest]]

## Usage examples

### Basics
> \<Skarsnik\> nativecallable6, ``struct s {char b[];};``<br>
> \<nativecallable6t\> Skarsnik, ``class s is repr('CStruct') is export {␤ has CArray[int8] $.b; # char[] b␤}``<br>