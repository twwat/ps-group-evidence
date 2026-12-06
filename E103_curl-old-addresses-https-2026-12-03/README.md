# E103 curl-old-addresses-https-2026-12-03

[Back to the index](../README.md)


## Files

- [curl-old-addresses-https\_2026-12-03.txt](curl-old-addresses-https_2026-12-03.txt)

## What it shows

- **L313** (2026-12-03): From a second computer (Windows curl): motherless.com's old address 185.107.81.233 and planetsuzy's 185.107.58.1, asked over https under their own names, behave exactly like an unused address in the same block (185.107.58.20): connection accepted, no handshake reply, failure after 11 seconds. No certificate, no site name: nothing there answers as motherless.com or planetsuzy.org
  - Where: [curl-old-addresses-https\_2026-12-03.txt](curl-old-addresses-https_2026-12-03.txt), user-curl output, all three runs
  - Quote: "curl: (35) schannel: failed to receive handshake, SSL/TLS connection failed"
