## Clone the repo
Get the source code:
```bash
git clone --recurse-submodules https://github.com/perl6/whateverable.git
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

## Building Rakudo
This is only needed if you want to run [[Bisectable]], [[Evalable]], [[Committable]] and possibly some other bots.

Run ``build.p6`` script periodically to process new commits. Basically, that's it.

Some of the scripts are sensitive to the current working directory. Use with care.

## Debugging
To run a bot, use ``sake debug:botname`` command. For example:

```bash
sake debug:unicodable
```

## Running the bots on the server
You will have to copy the service files into an appropriate directory. For example:
```bash
cp ./services/* /etc/systemd/system/
systemctl daemon-reload
```
These files are technically not runnable as *user* systemd services. For example ``PrivateTmp`` is ignored in user services, but whateverables rely on it for a few reasons.

Once installed you'll be able to restart the bots from user ``bisectable`` by simply running ``sake kill:botname`` (e.g. ``sake kill:unicodable``). Once killed, the service will be restarted automatically. If you have to update the service files, then you'll need root access.