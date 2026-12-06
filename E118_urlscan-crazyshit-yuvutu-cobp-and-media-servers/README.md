# E118 urlscan-crazyshit-yuvutu-cobp-and-media-servers

[Back to the index](../README.md)


## Files

- [rdap\_45.133.44.3\_2026-12-03T230945Z.json](rdap_45.133.44.3_2026-12-03T230945Z.json)
- [rdap\_88.208.31.2\_2026-12-03T230945Z.json](rdap_88.208.31.2_2026-12-03T230945Z.json)
- [rdap\_88.80.17.14\_2026-12-03T230945Z.json](rdap_88.80.17.14_2026-12-03T230945Z.json)
- [urlscan\_result\_019d49d4-b161-74dd-9248-590c928d3061.json](urlscan_result_019d49d4-b161-74dd-9248-590c928d3061.json)
- [urlscan\_result\_01a204ad-2ae0-7460-98aa-0913d2d58b3c.json](urlscan_result_01a204ad-2ae0-7460-98aa-0913d2d58b3c.json)
- [urlscan\_search\_any\_contacting\_2026-12-03T230922Z.json](urlscan_search_any_contacting_2026-12-03T230922Z.json)
- [urlscan\_search\_pages\_2026-12-03T230922Z.json](urlscan_search_pages_2026-12-03T230922Z.json)
- [urlscan\_search\_with\_adsmediabox\_2026-12-03T230922Z.json](urlscan_search_with_adsmediabox_2026-12-03T230922Z.json)

## What it shows

- **L341** (2026-04-01 16:17Z): crazyshit.com's pages load no adsmediabox: its front page on 2026-04-01 loads only its own static and media hosts, Cloudflare and Google; its login page the same on 07-20 (E080) and 11-22
  - Where: [urlscan\_result\_019d49d4-b161-74dd-9248-590c928d3061.json](urlscan_result_019d49d4-b161-74dd-9248-590c928d3061.json), [urlscan\_search\_any\_contacting\_2026-12-03T230922Z.json](urlscan_search_any_contacting_2026-12-03T230922Z.json), [urlscan\_search\_pages\_2026-12-03T230922Z.json](urlscan_search_pages_2026-12-03T230922Z.json), urlscan result 019d49d4, lists.domains
  - Quote: "media.crazyshit.com"
- **L342** (2026-12-03): crazyshit's and kaotic's media servers: 45.133.44.x and 88.208.31.2 are DataWeb Global Group B.V. (Netherlands, AS39572); mediav.crazyshit.com answered there with nginx 403 in 2026-03/04; 88.80.17.14 is a PRQ customer block, 88.80.17.0/28 (Sweden)
  - Where: [rdap\_45.133.44.3\_2026-12-03T230945Z.json](rdap_45.133.44.3_2026-12-03T230945Z.json), [rdap\_88.208.31.2\_2026-12-03T230945Z.json](rdap_88.208.31.2_2026-12-03T230945Z.json), [urlscan\_search\_any\_contacting\_2026-12-03T230922Z.json](urlscan_search_any_contacting_2026-12-03T230922Z.json), [urlscan\_search\_pages\_2026-12-03T230922Z.json](urlscan_search_pages_2026-12-03T230922Z.json), rdap files
  - Quote: "DataWeb Global Group B.V."
- **L343** (2026-04-01 16:17Z): crazyshit.com's front page on 2026-04-01 (urlscan): the page and 3 static files loaded through Cloudflare; its 44 thumbnails on media.crazyshit.com (e.g. /thumbs/2026/03/) and the Google requests were started but aborted (net::ERR\_ABORTED), so the scan doesn't show the media server's address. Its Google Analytics ID is G-CSZ0LMVHGD, not motherless's G-K4DC1JE98T
  - Where: [urlscan\_result\_019d49d4-b161-74dd-9248-590c928d3061.json](urlscan_result_019d49d4-b161-74dd-9248-590c928d3061.json), urlscan result 019d49d4, data.requests
  - Quote: "G-CSZ0LMVHGD"
