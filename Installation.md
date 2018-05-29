## Clone the repo
Get the source code:
```bash
git clone --recurse-submodules git@github.com:perl6/whateverable.git
# or using https ↓
# git clone --recurse-submodules https://github.com/perl6/whateverable.git
cd whateverable
```

If you already cloned the repo without submodules and want to clone them
later, run this in whateverable root:
```bash
git submodule update --init --recursive
```

## Dependencies
Use `zef` to install dependencies:
```bash
zef install --deps-only .
```
If you are using `rakudobrew`, you will need to run ``rehash`` command to make `sake` available.
```bash
rakudobrew rehash
```

For [[Nativecallable]] you will need ``castxml`` debian package or its equivalent (``gccxml`` should also work fine).

You will also need [`zstd`](https://github.com/facebook/zstd/) and [`lrzip`](https://github.com/ckolivas/lrzip). On Debian you can install these using this command:
```bash
sudo apt install zstd lrzip
```

## Debugging
To run a bot, use ``sake debug:botname`` command. For example:

```bash
sake debug:unicodable
```

The bot should start and join [#whateverable channel on freenode](https://webchat.freenode.net/?channels=#whateverable). It will have its normal nickname with “test” appended to it (e.g. “bisectable6test”). When running commands, make sure that you're talking to your debug instance of a bot (and not the main one).