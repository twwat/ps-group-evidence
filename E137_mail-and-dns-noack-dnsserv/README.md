# E137 mail-and-dns-noack-dnsserv

[Back to the index](../README.md)

- Date of the content: 2026-12-04
- Online: [https://dns.google/resolve?name=](https://dns.google/resolve?name=)
- Online: [https://rdap.db.ripe.net/ip/](https://rdap.db.ripe.net/ip/)

## Files

- [doh\_google\_mx-spf-ns\_group-and-noack\_2026-12-04T004129Z.txt](doh_google_mx-spf-ns_group-and-noack_2026-12-04T004129Z.txt)
- [rdap\_185.231.102.125.json](rdap_185.231.102.125.json)
- [rdap\_185.42.137.119.json](rdap_185.42.137.119.json)
- [rdap\_193.104.214.170.json](rdap_193.104.214.170.json)
- [rdap\_194.58.193.62.json](rdap_194.58.193.62.json)
- [rdap\_194.58.198.142.json](rdap_194.58.198.142.json)
- [rdap\_31.22.94.70.json](rdap_31.22.94.70.json)

## What it shows

- **L368** (2026-12-04): Today 15 group domains have their mail handled by No-Ack: imgbox.com, imagebam.com, imagevenue.com and sendvid.com through smtp.noackhosting.net (SPF 'v=spf1 mx include:\_spf.no-ack.net -all'); kaotic.com, crazyshit.com and all nine forums through mx.noackinfra.se, all eleven with the identical SPF record 'v=spf1 ip4:195.47.238.36 ip4:195.47.238.41 include:\_spf.no-ack.net \~all'. yuvutu.com and collectionofbestporn.com still name their own mail servers on their old NFOrce block (SPF ip4:185.107.82.205 and 185.107.82.198, block 185.107.82.192 to .223 on Securest's account); adsmediabox.com has no mail; motherless.com and motherless.xxx no longer resolve
  - Where: [doh\_google\_mx-spf-ns\_group-and-noack\_2026-12-04T004129Z.txt](doh_google_mx-spf-ns_group-and-noack_2026-12-04T004129Z.txt), doh file, MX and TXT lines
  - Quote: "kaotic.com TXT: v=spf1 ip4:195.47.238.36 ip4:195.47.238.41 include:\_spf.no-ack.net \~all"
- **L369** (2026-12-04): The name servers PRQ moved its own domain prq.se to on 2025-02-25 (ns1.dnsserv.se/.nu/.eu/.uk/.name) are the same set No-Ack's own domains use (noackhosting.net, noackinfra.se, no-ack.net). ns1.dnsserv.se is on 193.104.214.170, PRQ's SITAB block (Fredrik Holmqvist); ns1.dnsserv.nu on 31.22.94.70, No-Ack's block DNSANYCAST-NET (MNT-NOACKHOSTING); the .eu/.uk/.name ones on Netnod, a Swedish DNS service. So PRQ and the group's mail provider No-Ack share one DNS service spread across both companies' networks
  - Where: [doh\_google\_mx-spf-ns\_group-and-noack\_2026-12-04T004129Z.txt](doh_google_mx-spf-ns_group-and-noack_2026-12-04T004129Z.txt), doh file NS lines; rdap\_193.104.214.170.json; rdap\_31.22.94.70.json
  - Quote: "noackinfra.se NS: dns-anycast.no-ack.net. \| ns1.dnsserv.name. \| ns1.dnsserv.se."
