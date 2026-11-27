# Ordered batch processing for Inspect IP address properties

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
"127.0.0.1"
```

Result:
```json
{
  "version": 4,
  "compressed": "127.0.0.1",
  "loopback": true
}
```

## Case 2

Input:
```json
"2001:0db8:0000:0000:0000:0000:0000:0001"
```

Result:
```json
{
  "version": 6,
  "compressed": "2001:db8::1",
  "loopback": false
}
```

## Case 3

Input:
```json
"8.8.8.8"
```

Result:
```json
{
  "version": 4,
  "compressed": "8.8.8.8",
  "loopback": false
}
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

ipaddress parses IPv4 and IPv6 without DNS lookup. Private-range classifications depend on the Python version; address syntax and loopback checks are deterministic.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
