# basod

basod is a checker of name resolution consistency, asking multiple servers the identical question and highlighting differences.

## Propagation questions

Following an update, colleagues report conflicting results. Usually a cache is to blame, sometimes a lagging secondary, rarely deliberately different internal views. Distinguishing them means querying authorities and recursors separately.

## Usage

```sh
basod shop.example.net
basod --resolver 172.16.0.53 --type AAAA,NS example.net
basod --expect 198.51.100.20 --watch 45 cdn.example.net
```

The first call asks the zone's authoritative servers and a set of public resolvers.

## Reading the table

Each row is one server with its answer, the remaining TTL and the response time. Rows that match the authoritative answer are plain, stale ones are marked with the time until their cache expires. That number is the honest answer to the question of how long to wait.

## Authoritative disagreement

If the authoritative servers differ among themselves, waiting will not help. basod compares their SOA serial numbers and names the server that is behind. This is the finding most worth acting on.

## Negative caching

A query made before a record existed leaves a cached "no such name" answer whose lifetime comes from the SOA minimum, not from the record you just created. This explains a new hostname that stays invisible for an hour on your own machine. basod shows the negative TTL when it applies.

## Aliases

CNAME chains are followed and printed step by step, with a warning for a CNAME at the zone apex, a chain longer than four or a target that does not resolve. A dangling alias pointing at a released cloud resource can be claimed by someone else, so it is reported as serious.

## Watching

`--watch` repeats the queries at an interval until every server returns the expected value, then exits. It respects a minimum interval of ten seconds.

## Encrypted resolvers

DNS over TLS and over HTTPS endpoints can be given as resolvers, which helps when a local network rewrites plain queries. If answers differ only between plain and encrypted paths, the report says interception is likely.

## Exit status

0 when all answers agree, 1 when they differ and 2 when no server responded. A timeout from a single resolver is noted without counting as disagreement.

## Search suffixes

A short name typed on a workstation may be completed with a local suffix before it is sent. basod always treats the argument as fully qualified and says so, which explains cases where its answer differs from what a ping reports. The hosts file is also ignored, since only DNS is being examined, and a matching entry there is mentioned as a hint.

## Installing

It speaks the DNS protocol itself and needs no system resolver library, so results are not coloured by local caching daemons.

## Saving a snapshot

`--save before.json` stores the current answers, and `--against` compares a later run with them, which is handy when migrating a zone to a new provider. Record order within a set is ignored in that comparison.

## Query limits

It sends one question per server and record type, with a short pause between watch rounds, so it stays well within the limits public resolvers apply.
