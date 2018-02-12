Most scanners share a good deal of boilerplate, and there are some helper functions that encapsulate / standardize common operations.

h1. Types

h2. Flags

All `Flags` implementations must include `zgrab2.BaseFlags`.

If the protocol supports TLS, it should also include `zgrab2.TLSFlags` unless it has very specialized requirements.

If the protocol uses UDP, it should include `zgrab2.UDPFlags`.

All module-specific flags should be tagged with `long` and `description`, and possibly  `short` and `default`.

h2. Scanner

A `Scanner` instance is created by the framework for each *scan*, while that instance is shared for each target. So if you need to store state for your scan, storing it in the Scanner will not work.

The bulk of the work will go into the `Scan` method, which receives a `ScanTarget` telling it what machine to scan. (**TODO**: Confirm this) The `ScanTarget`'s `IP` will always be set; the `Domain` may or may not be present.

h1. godocs

To make the [godocs](https://godoc.org/github.com/zmap/zgrab2) useful, modules should each be in their own package under the `modules` package, and their documentation should share a common format.

h2. Package docs

The package docs (before the `package myprotocol` line) should follow roughly the following script:

```
// Package myprotocol provides the zgrab2 scanner module for myprotocol.
// Default Port: <your default port> (TCP)
// 
//
// The --some-flag changes the scan/output in this way
// The --other-flag changes the scan/output in this way
// ...<more flag descriptions>...
// Supports the standard TLS flags <unless it doesn't>
//
// The scan does X, Y and Z, unless P then it does Q.
// ...<more scan description>...
//
// The output is (description of the output).
// ...<more output description>...
package myprotocol
```

h2. Flags

Their docs should include roughly the same description as the `description` tag.

