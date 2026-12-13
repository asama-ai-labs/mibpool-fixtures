# mibpool-fixtures

The test corpus for [mibpool](https://github.com/asama-ai-labs/mibpool): Prometheus text scraped over SNMP from lab servers, a switch and rack PDUs, and the canonical `snmp_server_*`, `snmp_switch_*` and `snmp_pdu_*` output mibpool produces from it. Vendors without a capture here are tested against public SNMP recordings instead (`test/snmprec` in mibpool). Every capture comes from lab hardware and is sanitized before it is committed.

In the mibpool repository this repository is the `fixtures/` submodule. Clone with `git clone --recurse-submodules`, or run `git submodule update --init fixtures` in an existing clone. Tests that need the corpus skip when it is missing.

This repository is dedicated under [CC0 1.0 Universal](LICENSE), which waives only the copyright Asama holds. See [NOTICE.md](NOTICE.md) for where the data comes from and which rights stay with the vendors.

## Layout

One directory per device class and model, `<class>/<vendor>-<model>/`:

```text
mibpool-fixtures/
  server/
    dell-poweredge-r740/   dell-poweredge-r7525/
    hpe-proliant-dl380-gen10/
    lenovo-thinksystem-sr630-v2/
  switch/
    dell-os10-s4148t-on/
  pdu/
    geist-imd3/   panduit-e42g05l/   panduit-p36e09m/   raritan-px3-5730-v2/
```

| File | Contents | Written by |
|------|----------|------------|
| `inventory.raw.prom`, `telemetry.raw.prom` | Raw MIB names, as mibpool returns them with `normalize=false` | `scripts/scrape-fixtures.sh`, then `tools/sanitize-fixtures` |
| `inventory.prom`, `telemetry.prom` | Canonical `snmp_{server,switch,pdu}_*` | `tools/gen-testdata -all` |
| `pcie.prom` | Lenovo only, canonical. Opt-in: `module=pcie` can hang the XCC SNMP agent | `scripts/scrape-fixtures.sh` |
| `snmp.walk` | PDUs only: the device's `snmpwalk -On` output, sanitized. Replay it with [snmp-replay](https://github.com/asama-ai-labs/snmp-replay) (`go run -C snmp-replay . -data ../fixtures/pdu/<model>/snmp.walk`) | `snmpwalk`, then `tools/sanitize-fixtures` |

The canonical files are generated. Do not edit them by hand: `go test ./internal/normalize/` fails when one no longer matches its raw file.

## Placeholders

Serial numbers, service tags, Dell PPIDs and express service codes, MAC and SAS addresses, UUIDs, host and domain names, IP addresses, locations, contacts and switch port aliases are replaced before a capture is committed. The same real value always gets the same placeholder, so series that join on a serial or a MAC still join:

| Kind | Placeholder |
|------|-------------|
| Serial, tag, PPID, host name, ... | `DUMMY-<KIND>-0001` |
| MAC | `02:00:00:00:00:01`, in the original separator and case |
| SAS address, WWN | `0x5000DDDD00000001` |
| UUID | `00000000-0000-4000-8000-000000000001` |
| IPv4 | `192.0.2.1` (RFC 5737) |
| Dell event time | the same instant in UTC (`+000`) |

How captures are sanitized, and how to add one safely, is in [docs/FIXTURES.md](https://github.com/asama-ai-labs/mibpool/blob/main/docs/FIXTURES.md) in the mibpool repository. Read it before adding anything here: a raw or partly sanitized capture must never be committed, not even to a branch.

To report a value that should not be here, follow [SECURITY.md](https://github.com/asama-ai-labs/mibpool/blob/main/SECURITY.md). Do not open a public issue that quotes it.
