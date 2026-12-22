---
name: workflow
description: Use when working in a Go service built with trellis (its go.mod has a tool line for github.com/rdmnl/trellis/scaffold, or it has internal/archtest and internal/modules), or when starting a new Go service with trellis. Covers where code goes, which scaffold command makes what, which files are generated, and how to fix an archtest failure.
license: Apache-2.0
---

# Working in a trellis service

A trellis service is a modular monolith of ports and adapters. The
**scaffold** (`go tool scaffold`, pinned in `go.mod`) creates the structure
and generates the wiring; the user runs it, and you write business code
only. The **archtest**
(`go test ./internal/archtest`) checks every architecture rule. The rules are
the standard: when one fails, the code changes, never the rule.

## Who runs what

You never run the scaffold yourself. When the work needs a scaffold command,
give the user the exact command, explain what it will create, and wait for
them to run it before you go on. You write the code and run the project's
tests (`go test ./...`); the user runs every `go tool scaffold` command.

## Read the guide for the pinned version first

The guide and the rules ship with the versions the project pins, as files in
the Go module cache. They are the source of truth and beat anything below or
anything you remember. Find them with the standard Go toolchain:

```sh
go list -m -f '{{.Path}} {{.Dir}}' all | grep rdmnl/trellis
```

Then read `README.md` in the scaffold module's directory (the guide) and
`rules.md` in the archtest module's directory (every rule, by number).
Before changing a part of the service (data, auth, tenancy, jobs, events,
gateways, configuration, errors, tests), read that section of the guide.
Scaffold errors and archtest failures name the section or rule to read.

## The loop

1. Read the guide's section for what you are about to change.
2. If it needs new structure, give the user the scaffold command (below),
   and wait until they have run it. Never make that structure by hand.
3. Write business code in the files that are yours.
4. Run `go test ./...`. It includes the archtest.
5. If the archtest fails, fix the code as the failure says (see below).
6. Before finishing, suggest the user run `go tool scaffold lint`.

## Scaffold commands to give the user

| To add | The user runs |
| --- | --- |
| A module (one per business capability) | `go tool scaffold module <name>` |
| An HTTP API, a store, a worker, CLI commands | `go tool scaffold adapter <module> httpapi\|store\|worker\|cli` |
| A call from one module to another | `go tool scaffold dep <from> <to>` |
| An event, and a reaction to it | `go tool scaffold event <module> <Event>`, `go tool scaffold subscribe <module> <from> <Event>` |
| A background or scheduled job | `go tool scaffold job <module> <Job> [<every>]` |
| A call to an outside service | `go tool scaffold gateway <module> <name>` |
| A setting | `go tool scaffold setting <module> <Name> <type> [<default>]` |
| An auth scope | `go tool scaffold scope <module> <name>` |
| PostgreSQL, auth, tenancy, storage, Sentry, OpenAPI | `go tool scaffold enable <feature>` (once each; read its section first) |

The guide's "Commands" section lists every command. A failed command changes
nothing: when the user shows you its error, help them fix it and run it
again. Never create directories
under `internal/modules/<m>/internal/adapter/` by hand: `sync` refuses an
adapter it does not know.

Module names say what the module does in the business (`orders`, `billing`).
Structure words and catch-alls (`store`, `app`, `util`, `common`) are
refused. Events are exported, in the past tense (`OrderPaid`).

## Where code goes

| You need to | Write it in |
| --- | --- |
| An operation the module offers | `<m>.go` (the contract): a method on `Service`, `ctx` first, `error` last |
| A business rule, entity or validation | `internal/domain/` (no I/O, ever) |
| A use case | `internal/app/service.go`, using `s.ports` |
| Data access | a method on the `Store` port in `internal/app/ports.go`, implemented in `internal/adapter/store/` |
| A table change | the next numbered file in `store/schema/`; never edit one that has run |
| A query | `store/queries/<m>.sql` for sqlc, then the user runs `go tool scaffold sync` |
| An endpoint | `internal/adapter/httpapi/`: a route in `Register`, `httpjson.Decode`, `httpjson.Fail` |
| Several writes made atomic | `s.ports.Tx.Do(ctx, func(ctx context.Context) error { … })` |
| The current time | `s.now()` in the app; domain functions take the time as an argument |
| A new ID | `uuid.NewV7()` where the entity is created |
| A value type shared between modules | `internal/kernel/<name>/`: data and pure functions only |

A module never imports another module's packages except its contract, and
only adapters call another module. For anything not listed, read the
guide's "Where to put what".

## Generated files

- Files ending in `_gen.go` or `_gen_test.go` that start with
  `// Code generated by scaffold. DO NOT EDIT.` are generated. Never edit
  them: the user changes them with a scaffold command, and `sync` rewrites
  them.
  `sqlc.yaml` and `sqlcdb/` are generated too.
- Everything else is yours. The scaffold creates those files once, or
  appends one declaration (a port, an event, a handler), and leaves them.

## When the archtest fails

Each failure names the rule, the file and line, and the fix:

```text
rule 9 io internal/modules/orders/internal/domain/domain.go:6: domain package imports net/http, a standard library I/O package
    fix: the core does no I/O: declare a port (an interface) in app and implement it in an adapter, which may import it
```

- Do what `fix:` says. If it is unclear, read the rule by its number in
  the archtest module's `rules.md`.
- Never weaken, skip or delete a check, and never edit a generated table.
- A project may allow a specific thing (a library, a goroutine) only with an
  entry in `own` in `internal/archtest/archtest_test.go`, with a `Why`. Add
  one only when the code truly needs it, and tell the user you did: it is a
  decision for a person, not a way to make the test pass.

## Starting a new service

Installing the scaffold is the user's step: point them to the quick start at
<https://rdmnl.github.io/trellis/>, and do not install it yourself. Once
it is in the project, help them choose the features the
service needs (PostgreSQL, auth, tenancy, storage) before enabling them:
some must come in order (tenancy after postgres and auth), and no command
turns one off again.

## Never suggest without the user asking

- `go tool scaffold eject`: it removes the scaffold and archtest for good.
- Taking over a generated file (removing its header).
- Upgrading the scaffold or archtest version.
