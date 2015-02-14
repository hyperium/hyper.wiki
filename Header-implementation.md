It turned out that the current header implementation is not sufficient to express all of HTTP headers. See also metabug #293

* Parsing
 * Multiple lines of bytes `&[Vec<u8>]`
 * Context sensitive parsing, parser methods should be able to access the base URL of the request
* Formatting
 * Output multiple lines of bytes (needed for `Set-Cookie` header)
 * Use `io::Writer`?
* Store header names with `HeaderMarker` and not as plain string.

