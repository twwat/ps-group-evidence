# E112 loonervideo.com-asked-on-every-group-address

[Back to the index](../README.md)


## Files

- [probe\_88.80.24.244-250\_loonervideo\_2026-12-03T224403Z.txt](probe_88.80.24.244-250_loonervideo_2026-12-03T224403Z.txt)

## What it shows

- **L332** (2026-12-03): No group address at PRQ (88.80.24.244-.250) serves loonervideo.com: on each, asked for loonervideo.com, the answer is byte-for-byte the same as for a made-up name (each server's default)
  - Where: [probe\_88.80.24.244-250\_loonervideo\_2026-12-03T224403Z.txt](probe_88.80.24.244-250_loonervideo_2026-12-03T224403Z.txt), probe file
  - Quote: "88.80.24.246 loonervideo.com:80 -\> 301 [http://www.babeforums.org/](http://www.babeforums.org/)"
- **L339** (2026-12-03): 88.80.24.244 and .245 send any name they don't host to kaotic.com and crazyshit.com: asked for a made-up name, .244 redirects to [https://kaotic.com/](https://kaotic.com/) (over http) and .245 to [https://crazyshit.com/](https://crazyshit.com/) (http and https). The two servers behind Cloudflare are kaotic's and crazyshit's
  - Where: [probe\_88.80.24.244-250\_loonervideo\_2026-12-03T224403Z.txt](probe_88.80.24.244-250_loonervideo_2026-12-03T224403Z.txt), probe file, .244 and .245 rows
  - Quote: "88.80.24.245 x-made-up-name.test:443 -\> 301 [https://crazyshit.com/](https://crazyshit.com/)"
