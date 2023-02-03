# Supported Platforms
We support Linux and MacOS now(including android). On windows you can use our implementation via WSL.

Also, you can try other implementations like sing-box.

Comparing to other implementations, we can provide best performance(on Linux and MacOS) and newest features.

# How to Run
There are 2 ways to run, run with docker or run binary directly.

## Parameters
Global parameters(`shadow-tls --help`):
- `-t, --threads <THREADS>`: Set thread count manually. Normally you don't have to set it.
- `-d, --disable-nodelay`: Disable TCP_NODELAY. Unless you know what you are doing, do not use this parameter.

Client Mode(`shadow-tls client --help`):
- `--listen <LISTEN>`: Listen address(with port). Usually this port is used by shadowsocks client.
- `--server <SERVER_ADDR>`: ShadowTLS server address(with port).
- `--sni <TLS_NAMES>`: SNI list. You can provide multiple SNIs like `captive.apple.com;cloud.tencent.com`. Different SNIs are seprated by `;`.
- `--password <PASSWORD>`: Must be the same as the ShadowTLS server.
- `--alpn <ALPN>`: Set ALPN ext. Unless you know what you are doing, do not use this parameter.

Server Mode(`shadow-tls server --help`):
- `--listen <LISTEN>`: Listen address(with port).
- `--server <SERVER_ADDR>`: Data server address(with port). Usually this port is listened by shadowsocks server.
- `--tls <TLS_ADDR>`: TLS names. There must be a fallback server name at the last, and there can be multiple mappings. Mappings can be represented as `ServerName:Host:Port`. `Host` can be omitted, in this case ServerName is used as `Host`. `Port` can be omitted too, which is `443` by default. Parts are seprated by `;`. For example, all of these are valid: `cloud.tencent.com`, `cloud.tencent.com:443`, `cloudflare.com:1.1.1.1:443;captive.apple.com;cloud.tencent.com`.
- `--password <PASSWORD>`: Must be the same as the ShadowTLS client.

Pass global parameters first(if any), then mode, then mode parameters. For example: `shadow-tls --threads 1 server --listen 0.0.0.0:4430 --server 127.0.0.1:8888 --tls captive.apple.com --password 1`.

## With Docker Compose
You can set the parameters above with env. Here(https://github.com/ihciah/shadow-tls/blob/master/docker-compose.yml) is an example. Modify it and run it with `docker-compose up -d`.

# How to Choose TLS Handshake Server
1. Low latency: Test on your vps to make sure the destination is with low latency. You can do the checking with ping for simple, but with curl will be more accurate.
2. Trusted by the firewall: It must be a legal service, and widely used.
3. Using TLS servers that support tls1.3 can reduce latency. You can test it will curl setting tls version: `curl -I --tlsv1.3 --tls-max 1.3 -vvv https://example.com`.

Not much servers support tls1.3. But you can alway trust services by *宇宙厂* :)

# File IO Performance Issue
By default, shadow-tls use `INFO` log level.

For io performance, you can change it to `ERROR` by setting an environment variable `RUST_LOG=error`.

It is recommended after you make sure everything works fine. It will only print error info if you change it this way.