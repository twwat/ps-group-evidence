# E109 loonervideo.com-history-and-246-check

[Back to the index](../README.md)


## Files

- [cert\_88.80.24.246\_sni-babeforums.org\_2026-12-03T223805Z.pem](cert_88.80.24.246_sni-babeforums.org_2026-12-03T223805Z.pem)
- [cert\_88.80.24.246\_sni-planetsuzy.org\_2026-12-03T223805Z.pem](cert_88.80.24.246_sni-planetsuzy.org_2026-12-03T223805Z.pem)
- [crtsh\_loonervideo.com\_2026-12-03T223737Z.json](crtsh_loonervideo.com_2026-12-03T223737Z.json)
- [doh\_google\_loonervideo.com\_A\_2026-12-03T223824Z.json](doh_google_loonervideo.com_A_2026-12-03T223824Z.json)
- [doh\_google\_loonervideo.com\_NS\_2026-12-03T223824Z.json](doh_google_loonervideo.com_NS_2026-12-03T223824Z.json)
- [doh\_google\_www.loonervideo.com\_A\_2026-12-03T223824Z.json](doh_google_www.loonervideo.com_A_2026-12-03T223824Z.json)
- [probe\_88.80.24.246\_controls\_2026-12-03T223816Z.txt](probe_88.80.24.246_controls_2026-12-03T223816Z.txt)
- [probe\_88.80.24.246\_loonervideo\_2026-12-03T223805Z.txt](probe_88.80.24.246_loonervideo_2026-12-03T223805Z.txt)
- [virustotal\_loonervideo.com\_copy\_2026-12-03.txt](virustotal_loonervideo.com_copy_2026-12-03.txt)

## What it shows

- **L324** (2026-08-10 07:20:39Z): loonervideo.com is a dropped name picked up after the raid: first registered 2022-10-15 (Google Domains, registrant in France), left to expire 2024-10-15, then registered new on 2026-08-10 07:20 at Spaceship with its own Cloudflare nameservers (justin/piper, not adsmediabox's pair). It pointed at the forums' PRQ address 88.80.24.246 on 2026-09-23 (VirusTotal) and points to Cloudflare today
  - Where: [virustotal\_loonervideo.com\_copy\_2026-12-03.txt](virustotal_loonervideo.com_copy_2026-12-03.txt), VirusTotal copy, Historical Whois and Passive DNS
  - Quote: "2026-08-10 \| Spaceship, Inc. \| Creation Date: 2026-08-10T07:20:39Z"
- **L325** (2026-12-03): 88.80.24.246 does not host loonervideo.com: asked for it, the server answers exactly as for a made-up name, with its default site babeforums.org (babeforums' certificate over https; a redirect to [http://www.babeforums.org/](http://www.babeforums.org/) over http). That default certificate is why VirusTotal lists babeforums.org among loonervideo's certificates (2026-08-20). Its only tie to the group is that its DNS once pointed at the forums' address, which anyone can set
  - Where: [probe\_88.80.24.246\_controls\_2026-12-03T223816Z.txt](probe_88.80.24.246_controls_2026-12-03T223816Z.txt), probe files of 88.80.24.246
  - Quote: "[http://x-made-up-name.test/](http://x-made-up-name.test/) via .246 -\> 301 [http://www.babeforums.org/](http://www.babeforums.org/)"
- **L336** (2026-08-20): loonervideo.com pointed at the forums' server 88.80.24.246 from at least 2026-08-20, ten days after it was registered, to at least 09-23: VirusTotal first got babeforums' certificate when connecting to loonervideo.com on 08-20, and .246 is the only place that hands that certificate to other names (any name it doesn't host, L325, L332). VirusTotal's passive DNS date (09-23) is its latest sighting, not the first
  - Where: [virustotal\_loonervideo.com\_copy\_2026-12-03.txt](virustotal_loonervideo.com_copy_2026-12-03.txt), VirusTotal copy, Historical SSL Certificates
  - Quote: "2026-08-20 \| babeforums.org \| 348e6985b59061f17248f92e52584b3c3d5ee54f"
