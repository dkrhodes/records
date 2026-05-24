# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is **records**, an external CoreDNS plugin (`github.com/coredns/records`) that serves
inline zone data specified directly in the Corefile. Unlike the *hosts* plugin, it supports all
record types, parsed from their RFC 1035 text representation. See `README.md` for the user-facing
plugin syntax and DNS-level behavior (NXDOMAIN/NODATA/SOA rules, known limitations like no DNSSEC
or wildcard support).

## Commands

```bash
go build ./...                 # build
go vet ./...                   # vet
gofmt -l .                     # list files needing formatting
go test ./...                  # run all tests
go test -run TestLookup        # run a single test by name
go test -v ./...               # verbose test output
```

## Architecture

The whole plugin is two source files in package `records`:

- **`setup.go`** — config-time. `init()` registers the plugin with CoreDNS via
  `plugin.Register("records", setup)`. `recordsParse` reads the Corefile block and is where all
  record parsing happens: for each zone (origin) and each inline line, it builds a string
  `"$ORIGIN <zone>\n<line>\n"` and calls `dns.NewRR` to materialize a `dns.RR`. Records are stored
  in `Records.m`, a `map[zone][]dns.RR`. The `$ORIGIN` trick is what lets unqualified names like
  `@` and `mx` expand against each zone. The plugin may appear only once per server block
  (`plugin.ErrOnce`).

- **`records.go`** — query-time. `Records.ServeDNS` matches the query name to a zone via
  `plugin.Zones(re.origins).Matches`, then does a **linear scan** over that zone's `[]dns.RR`
  looking for entries whose Rrtype equals the query type. Special-case rewriting fixes up the
  record `Name` (and MX target) so unqualified inline records answer correctly for the queried
  name. The first SOA found drives NXDOMAIN/NODATA authority responses.

Because lookup is a flat per-zone slice scan keyed only by qtype (not by name), it is deliberately
simple — that's the source of the limitations called out in `README.md`.

## Caddy fork gotcha (important)

CoreDNS plugins depend on the CoreDNS fork of Caddy, **`github.com/coredns/caddy`**, not the
upstream `github.com/caddyserver/caddy`. `setup.go` and `setup_test.go` correctly import
`github.com/coredns/caddy`, so `recordsParse` takes a `*coredns/caddy.Controller`.

`records_test.go` currently imports `github.com/caddyserver/caddy` instead, so `go test ./...`
**fails to build** with a type mismatch on the `NewTestController` value passed to `recordsParse`.
Fixing the import in `records_test.go` to `github.com/coredns/caddy` resolves it. When adding or
editing tests, always use `github.com/coredns/caddy`.

## Using the plugin in CoreDNS

This repo is the plugin only. To run it, it must be compiled into a CoreDNS binary: add a
`records:github.com/coredns/records` line to CoreDNS's `plugin.cfg` (ordered after `hosts`, which
takes precedence) and rebuild CoreDNS.
