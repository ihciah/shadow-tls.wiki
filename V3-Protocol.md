# Status
Unstable now. Protocol and implementation may change.

# Deisgn Goal
V3 protocol is designed to:
1. Defense against traffic hijacking
2. Better traffic camouflage
3. Easier to implement correctly

Not to:
1. Encrypt traffic
2. Provides forward security

# How to Enable
You must use releases after v0.2.14. Download newest release or `docker-compose pull`.

If enabled, it must be enabled on both sides.

1. For command line users, add `--v3` parameter.
2. For docker users, add `V3=1` environment.

Note: V3 protocol will be enabled by default on next major version.

# Difference with other verisons
| Versions                     |  V1  |  V2  |  V3
| ----                         | ---- | ---- | ----
| TLS Handshake                |  ✅  |  ✅  |  ✅
| TLS Traffic Encapsulation    |  ❌  |  ✅  |  ✅
| TLS Alert                    |  ❌  |  ❌  |  ✅
| Traffic Integrity Check      |  ❌  |  ❌  |  ✅
| Server Auth                  |  ❌  |  ✅  |  ✅
| Client Auth                  |  ❌  |  ❌  |  ✅
| Anti Replay                  |  ✅  |  ✅  |  ✅
| Anti Active Detection        |  ❌  |  ✅  |  ✅
| Anti Hijacking               |  ❌  |  ❌  |  ✅


# Protocol Details and Implement Guide
[English Version](https://github.com/ihciah/shadow-tls/blob/master/docs/protocol-v3-en.md) | [中文版本](https://github.com/ihciah/shadow-tls/blob/master/docs/protocol-v3-zh.md)