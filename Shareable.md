This is an IRC bot that makes rakudo builds produced by Whateverable publicly available. It can be addressed by its full name ('shareable6').

~You can find some extra examples in tests: [[shareable.t|https://github.com/perl6/whateverable/blob/master/t/shareable.t]]~

## ⚠ How to use these files
As of today, rakudo is not relocatable. For that reason the tars contain *absolute paths*, so you have to extract these archives accordingly. Note that the build will be located in `/tmp/whateverable/rakudo-moar/SOME-SHA/`. Also, as of today these files are only useful for you if you're on linux x86_64.

With [**zstd**](https://github.com/facebook/zstd/) archives, use this:
```bash
zstd -dqc -- "$PATH-TO-ARCHIVE" | tar -x --absolute-names
```

With [**lrz**](https://github.com/ckolivas/lrzip) archives, use this:
```bash
lrzip -dqo - -- "$PATH-TO-ARCHIVE" | tar -x --absolute-names -- "/tmp/whateverable/rakudo-moar/$SHA_OF_REQUIRED_BULID"
```
You don't necessarily have to specify some specific path with **lrz** archives, but keep in mind that every archive contains *many* builds.

*For compatibility*, a **.tar.gz** archive is provided for HEAD. It is accessible here: https://whateverable.6lang.org/HEAD.tar.gz (but note that any other request for a **.tar.gz** will fail).
```bash
tar -x --absolute-names -f "$PATH-TO-ARCHIVE"
```

## Bot usage examples

> \<AlexDaniel\> shareable: HEAD<br>
> \<shareable\> AlexDaniel, https://whateverable.6lang.org/HEAD

> \<AlexDaniel\>shareable6: f583f22<br>
> \<shareable6\> AlexDaniel, https://whateverable.6lang.org/f583f22

> \<AlexDaniel\> shareable6: 2015.12<br>
> \<shareable6\> AlexDaniel, https://whateverable.6lang.org/2015.12

## MoarVM builds and other things
MoarVM builds are also available. Then link will look like this:
* https://whateverable.6lang.org/HEAD?type=moarvm

Also, if you want to specify the architecture, use this full syntax:
* https://whateverable.6lang.org/HEAD?arch=linux-x86_64&type=moarvm

The server will return 404 if it cannot satisfy your request.