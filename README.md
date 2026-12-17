# Hangman Game

An Elixir umbrella project with a hangman game engine and several clients.

## Apps

- `ai_client`: computer player that plays a game by narrowing the dictionary words that fit the tally and guessing letters from them; `AiClient.load/1` starts many games at once.
- `b1`: Phoenix web app with server-rendered pages under `/hangman` (port 4000).
- `b2`: Phoenix LiveView app at `/` with keyboard input and an SVG or ASCII figure (port 4001).
- `dictionary`: server that loads a word list and returns a random word or all words, optionally of a given length.
- `hangman`: game engine; each game runs in its own process, with a random word from `dictionary` and an optional word length as difficulty.
- `text_client`: terminal client that connects to a remote hangman node and falls back to a local game.

## Run locally

```
mix setup   # fetch dependencies
mix serve   # b1 on http://localhost:4000, b2 on http://localhost:4001
```

Needs Erlang and Elixir installed. For the terminal clients instead, run `iex -S mix`
and call `TextClient.start()` or `AiClient.start()`.

## Run the tests

From the repository root:

```
mix deps.get
mix test      # runs the tests of every app under apps/
```

## Known issue: tests do not compile on Erlang/OTP 29

The repository has no `.tool-versions`, so it does not pin an Erlang or Elixir version.
With Elixir 1.20.5 on Erlang/OTP 29 (OTP 29.2, erts 17.1.3), `mix deps.get` succeeds but
`mix test` fails before any test runs, while compiling the dependency `cowlib` (2.11.0, from `mix.lock`):

```
===> Compiling src/cow_sse.erl failed
    ┌─ src/cow_sse.erl:
 56 │  	-> {event, parsed_event(), State} | {more, State}.
    │  	                           ╰── type variable 'State' is only used once (is unbound)

** (Mix) Could not compile dependency :cowlib, "... rebar3 bare compile ..." command failed.
```

The test command has therefore not been verified to pass on OTP 29; the failure reproduces there.
A fix (an older Erlang/OTP release, or a newer `cowlib`) has not been tried or verified.
