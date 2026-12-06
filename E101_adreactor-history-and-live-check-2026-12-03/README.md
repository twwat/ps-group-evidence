# E101 adreactor-history-and-live-check-2026-12-03

[Back to the index](../README.md)


## Files

- [cert\_46.166.179.121\_adserver.adreactor.com\_2026-12-03T215445Z.pem](cert_46.166.179.121_adserver.adreactor.com_2026-12-03T215445Z.pem)
- [doh\_google\_adreactor.com\_A\_2026-12-03T215445Z.json](doh_google_adreactor.com_A_2026-12-03T215445Z.json)
- [doh\_google\_adreactor.com\_NS\_2026-12-03T215445Z.json](doh_google_adreactor.com_NS_2026-12-03T215445Z.json)
- [doh\_google\_adserver.adreactor.com\_A\_2026-12-03T215445Z.json](doh_google_adserver.adreactor.com_A_2026-12-03T215445Z.json)
- [doh\_google\_www.adreactor.com\_A\_2026-12-03T215445Z.json](doh_google_www.adreactor.com_A_2026-12-03T215445Z.json)
- [get\_46.166.179.121\_adserver\_\_2026-12-03T215445Z.txt](get_46.166.179.121_adserver__2026-12-03T215445Z.txt)
- [get\_46.166.179.121\_adserver\_js\_libcode3.js\_2026-12-03T215445Z.txt](get_46.166.179.121_adserver_js_libcode3.js_2026-12-03T215445Z.txt)
- [get\_46.166.179.123\_adserver\_\_2026-12-03T215445Z.txt](get_46.166.179.123_adserver__2026-12-03T215445Z.txt)
- [get\_46.166.179.123\_adserver\_js\_libcode3.js\_2026-12-03T215445Z.txt](get_46.166.179.123_adserver_js_libcode3.js_2026-12-03T215445Z.txt)
- [mnemonic\_adreactor.com\_2026-12-03T215445Z.json](mnemonic_adreactor.com_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.112\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.112_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.113\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.113_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.114\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.114_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.115\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.115_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.116\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.116_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.117\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.117_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.118\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.118_2026-12-03T215445Z.json)
- [mnemonic\_ip\_46.166.179.119\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.119_2026-12-03T215445Z.json)
- [rdap\_adreactor.com\_2026-12-03T215445Z.json](rdap_adreactor.com_2026-12-03T215445Z.json)
- [urlscan\_result\_019f81f6-baf2-70db-841d-45fe159578fb.json](urlscan_result_019f81f6-baf2-70db-841d-45fe159578fb.json)
- [virustotal\_adreactor.com\_copy\_2026-12-03.txt](virustotal_adreactor.com_copy_2026-12-03.txt)

## What it shows

- **L309** (2014-06-13): adreactor.com (registered 2001, an ad network: adserver.adreactor.com/js/libcode3.js) has been on Customer 319's block 46.166.179.112/28 since that block was created (2014-06-06): www.adreactor.com there from 2014-06-13, its own ptr1-ptr11 names on .113-.123, mail, login, devel and adserver all inside it. The block is labelled 'Customer 319' (not 'Securest LTD'). Its nameservers ns1/ns2.adreactor.com are on 82.80.253.10/.12; registrar Gransy (the group's) 2019-09 to 2024-05, easyDNS since 2025-06
  - Where: [mnemonic\_ip\_46.166.179.117\_2026-12-03T215445Z.json](mnemonic_ip_46.166.179.117_2026-12-03T215445Z.json), mnemonic 46.166.179.117; VirusTotal copy
  - Quote: ""query":"www.adreactor.com","answer":"46.166.179.117"
- **L310** (2026-12-03): adreactor's ad server is running today, after the raid: adserver.adreactor.com still resolves to 46.166.179.121/.123, and both answer as adserver.adreactor.com (nginx in front of a Java application, /servlet/control) with a certificate that expired 2024-04-28; the ad script request returns a 500 error page. The group's own former NFOrce addresses (185.107.58.1, 185.107.81.233, 185.107.68.57, 185.107.92.224) do not complete a TLS handshake (2026-12-03 \~21:55Z)
  - Where: [get\_46.166.179.121\_adserver\_js\_libcode3.js\_2026-12-03T215445Z.txt](get_46.166.179.121_adserver_js_libcode3.js_2026-12-03T215445Z.txt), [get\_46.166.179.123\_adserver\_js\_libcode3.js\_2026-12-03T215445Z.txt](get_46.166.179.123_adserver_js_libcode3.js_2026-12-03T215445Z.txt), get\_46.166.179.121\_adserver\_js\_libcode3.js; cert
  - Quote: "status: 500"
- **L311** (2026-07-20 23:57Z): Around the raid (07-14 to 07-31) pages kept loading adserver.adreactor.com every day (104-1,067 urlscan scans a day, no drop at 07-21: 344 that day, E020); in the one opened (2026-07-20 23:57) Chrome blocked the reply (ERR\_BLOCKED\_BY\_ORB: a reply came back, but not as a script), so no address is recorded, which is why the daily search 'adreactor.com AND ip:46.166.179.112/28' returns 0
  - Where: [urlscan\_result\_019f81f6-baf2-70db-841d-45fe159578fb.json](urlscan_result_019f81f6-baf2-70db-841d-45fe159578fb.json), urlscan\_result 019f81f6, the adserver.adreactor.com request
  - Quote: "ERR\_BLOCKED\_BY\_ORB"
