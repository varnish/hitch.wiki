## Hitch or not.

Q: Is it possible to identify in VCL if a request to Varnish came in through the proxy protocol port                      or the regular http interface? (this is to detect if a request came in through hitch or not)

A: It is possible. std.port(local.ip) will give you the port number of the endpoint the request came in through. Compare that to the port number where you have PROXY listening.


## Redirect Varnish HTTP clients to HTTPS

```
sub vcl_recv {
    std.log("port is: " + std.port(client.ip));
    if (std.port(local.ip) == 80 && req.http.host ~ "^(?i)example.com$") {
        set req.http.x-redir = "https://" + req.http.host + req.url;
        return(synth(850, "Moved permanently"));
    }
}

sub vcl_synth {
    if (resp.status == 850) {
        set resp.http.Location = req.http.x-redir;
        set resp.status = 302;
        return (deliver);
    }
}
```
