# valod

valod grew out of a script I kept copying between projects to handle dhcp pool in network identifiers.

valod: compact net utility for dhcp pool (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dhcp pool
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/valod/releases) and [wiki](https://github.com/fehoz/valod/wiki)

## Why

Two details cause most bugs here. First, IPv6 addresses have several valid textual forms for the same value. Second, zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/valod
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m valod input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
valod: record 1: warn - IPv6 addresses have several valid textual forms for the same
valod: record 2: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
valod: record 3: ok - leading zeros in dotted IPv4 are octal to some libraries
valod: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
valod: record 5: fix - CIDR blocks with host bits set are accepted by some tools an
valod: record 6: fix - private and reserved ranges change slowly but do change (RFC
valod: record 7: fix - IPv6 addresses have several valid textual forms for the same
valod: record 8: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
valod: record 9: warn - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
