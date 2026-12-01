# Advent of Code 2026

My solutions to [Advent of Code 2026](https://adventofcode.com/2026), written in Elixir with Livebook. Each day is one notebook (`01.livemd`, `02.livemd`, …).

## Setup

```bash
mise install
mix local.hex --force && mix local.rebar --force
mix escript.install hex livebook
```

## Run

```bash
livebook server
```

## Inputs

Inputs go in `inputs/NN.txt` and are gitignored.

```elixir
input = File.read!(Path.join(__DIR__, "inputs/NN.txt"))
```
