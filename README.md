# trellis-go: a Claude Code plugin for trellis

This plugin teaches Claude Code to work in Go services built with
[trellis](https://github.com/rdmnl/trellis), one shape for every Go service:
where code goes, which scaffold command makes what, which files are
generated, and how to fix an archtest failure in the code, never the rule.

## Get it

In Claude Code, add the `rdmnl/trellis` marketplace and choose `trellis-go`.
The [trellis README](https://github.com/rdmnl/trellis#claude-code-plugin)
has the exact line.

## What it adds

One skill, `trellis-go:workflow`. Claude loads it by itself in a project
whose `go.mod` pins the trellis scaffold, or when you start a new service
with trellis. It defers to the guide the scaffold prints for the version the
project pins, so it stays right as trellis changes.

Claude never runs the scaffold itself: when your change needs one, it tells
you the exact `go tool scaffold` command and what it will create, and goes
on once you have run it. Claude writes the code and runs your tests.

## Learn more

- [trellis on GitHub](https://github.com/rdmnl/trellis)
- [Docs](https://rdmnl.github.io/trellis/)

## License

Apache License 2.0. See [LICENSE](LICENSE).
