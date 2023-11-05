This bot waits for new commits to Rakudo and MoarVM and runs the build process. This used to be just a cron job, but now it's a bot!

You can find some extra examples in tests: [[buildable.t|https://github.com/perl6/whateverable/blob/master/xt/buildable.t]]

## Usage examples

### Basics
```
<AlexDaniel> buildable6: exit 1 if (^∞).grep({ last })[5] // 0 == 4 # RT 128181
<buildable6> AlexDaniel, (⏳ Building…) 32606 rakudo-moar builds in 10450 archives (71.9 GB); 0 moarvm builds in 0 archives (0 GB)
<buildable6> AlexDaniel, Done building!
```
