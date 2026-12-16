# Contributing

Thanks for your interest in mikrotik-gnmi-exporter!

## Development

```bash
git clone https://github.com/najeishere/mikrotik-gnmi-exporter
cd mikrotik-gnmi-exporter
go build -o exporter ./cmd/exporter
go test ./...
```

## Pull requests

- Keep changes focused; one topic per PR.
- Run `gofmt -l .` and `go vet ./...` before pushing.
- Describe what changed and how you tested it (RouterOS version helps).
- Never commit real device credentials or a filled-in `config.yaml`.

## Reporting issues

Include your RouterOS version, exporter version, and relevant log lines
(with passwords removed).
