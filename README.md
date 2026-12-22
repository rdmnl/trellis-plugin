# trellis-go: a Claude Code plugin for trellis

This plugin teaches Claude Code to work in Go services built with
[trellis](https://github.com/rdmnl/trellis), one shape for every Go service:
where code goes, which scaffold command makes what, which files are
generated, and how to fix an archtest failure in the code, never the rule.

## Install

In Claude Code:

```text
/plugin install trellis-go --marketplace rdmnl/trellis
```

## What it adds

One skill, `trellis-go:workflow`. Claude loads it by itself in a project
whose `go.mod` pins the trellis scaffold, or when you start a new service
with trellis. It defers to the guide the scaffold prints for the version the
project pins, so it stays right as trellis changes.

## Learn more

- [trellis on GitHub](https://github.com/rdmnl/trellis)
- [Docs](https://rdmnl.github.io/trellis/)

## License

Apache License 2.0. See [LICENSE](LICENSE).
