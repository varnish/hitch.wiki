Q: Is it possible to identify in VCL if a request to Varnish came in through the proxy protocol port                      or the regular http interface? (this is to detect if a request came in through hitch or not)
A: It is possible. std.port(local.ip) will give you the port number of the endpoint the request came in through. Compare that to the port number where you have PROXY listening.
