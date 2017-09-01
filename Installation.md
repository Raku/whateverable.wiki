## Dependencies
The following dependencies are required:
```
IRC::Client  File::Temp  File::Directory::Tree  HTTP::UserAgent  IO::Socket::SSL  Pastebin::Gist  SVG::Plot  Stats JSON::Fast  Text::Diff::Sift4  Terminal::ANSIColor  IRC::TextColor  Config::INI  App::GPTrixie  Number::Denominate  HTTP::Server::Async  Digest  Digest::HMAC
```
Also it needs ``gccxml`` debian package or its equivalent.

## Building Rakudo
Run ``build.p6`` script periodically to process new commits. Basically, that's it.

Some of the scripts are sensitive to the current working directory. Use with care.