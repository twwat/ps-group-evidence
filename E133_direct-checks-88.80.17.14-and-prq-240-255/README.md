# E133 direct-checks-88.80.17.14-and-prq-240-255

[Back to the index](../README.md)

- Date of the content: 2026-12-04

## Files

- [direct-check-88.80.17.14-motherless-http\_2026-12-04T001237Z.txt](direct-check-88.80.17.14-motherless-http_2026-12-04T001237Z.txt)
- [direct-check-88.80.17.14-motherless\_2026-12-04T001159Z.txt](direct-check-88.80.17.14-motherless_2026-12-04T001159Z.txt)
- [direct-check-motherless.xxx-media-names\_2026-12-04T002825Z.txt](direct-check-motherless.xxx-media-names_2026-12-04T002825Z.txt)
- [direct-check-tls-and-prq-sweep\_2026-12-04T001256Z.txt](direct-check-tls-and-prq-sweep_2026-12-04T001256Z.txt)

## What it shows

- **L362** (2026-12-04): Asked directly on 2026-12-04, the shared media server 88.80.17.14 does not answer for any motherless name: motherlessmedia.com names (cdn5-static, cdn5-thumbs, cdn-nf) and motherless.xxx names (videos2, thumbs2, cdn, cdn-nf, static) get the server's default certificate (crazyshit.com's) and the same bare 404 as a made-up name; only sendvid.com's names get their own certificate. The server's front machines name themselves cdn01/cdn02 (x-cache-server) and run openresty, like the old shared motherless/sendvid media address (cdn01-cdn09, L171-L174): suggestive, not proof
  - Where: [direct-check-motherless.xxx-media-names\_2026-12-04T002825Z.txt](direct-check-motherless.xxx-media-names_2026-12-04T002825Z.txt), direct-check-motherless.xxx-media-names and direct-check-tls-and-prq-sweep, part 1
  - Quote: "88.80.17.14 \| videos2.motherless.xxx \| subject=CN=crazyshit.com \| HTTP/1.1 404 Not Found server: openresty/1.31.9.1 x-cache-server: cdn02"
- **L363** (2026-12-04): On PRQ 88.80.24.240 to .255 only the group's addresses .244 to .250 serve anything (each with its own site's certificate as default); .241 accepts connections but sends nothing; the rest do not answer. No address answers specifically for motherless.com: .250 redirects every name, made-up ones included, to motherless.xxx
  - Where: [direct-check-tls-and-prq-sweep\_2026-12-04T001256Z.txt](direct-check-tls-and-prq-sweep_2026-12-04T001256Z.txt), direct-check-tls-and-prq-sweep, part 2
  - Quote: "zz-made-up-name-7f3a.example \| cert: subject=CN=motherless.xxx \| https: HTTP/1.1 302 Moved Temporarily"
