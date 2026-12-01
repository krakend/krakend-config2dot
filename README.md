# krakend-config2dot

Translate your KrakenD config file into a dot graph.

This standalone tool is open source and works with any KrakenD configuration. [KrakenD Enterprise](https://www.krakend.io/docs/enterprise/developer/config2dot/) also ships the same generator built into the binary as `krakend generate config2dot`; KrakenD Community Edition doesn't include that command, so CE users install this tool instead.

## Installation

```
$ go install github.com/krakend/krakend-config2dot/v2/cmd/krakend-config2dot@latest
```

If you have your `$GOPATH/bin` in your `$PATH`, this is how you can create the `.dot` representation of your config file:

```
$ krakend-config2dot -c /path/to/your/config/file.json
```

## Graph generation

Just pipe the output into `dot`.

```
$ krakend-config2dot -c /path/to/your/config/file.json | dot -Tpng -o config.png
```
