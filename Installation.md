## Clone the repo
Get the source code:
```bash
git clone --recurse-submodules git@github.com:perl6/whateverable.git
# or using https ↓
# git clone --recurse-submodules https://github.com/perl6/whateverable.git
cd whateverable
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

## Debugging
To run a bot, use ``sake debug:botname`` command. For example:

```bash
sake debug:unicodable
```