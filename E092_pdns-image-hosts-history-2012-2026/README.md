# E092 pdns-image-hosts-history-2012-2026

[Back to the index](../README.md)


## Files

- [mnemonic\_cdn-images.imagevenue.com\_2026-12-01T023241Z.json](mnemonic_cdn-images.imagevenue.com_2026-12-01T023241Z.json)
- [mnemonic\_cdn.imagebam.com\_2026-12-01T023225Z.json](mnemonic_cdn.imagebam.com_2026-12-01T023225Z.json)
- [mnemonic\_cdn.imagevenue.com\_2026-12-01T023257Z.json](mnemonic_cdn.imagevenue.com_2026-12-01T023257Z.json)
- [mnemonic\_cdn.imgbox.com\_2026-12-01T023255Z.json](mnemonic_cdn.imgbox.com_2026-12-01T023255Z.json)
- [mnemonic\_imagebam.com\_2026-12-01T023200Z.json](mnemonic_imagebam.com_2026-12-01T023200Z.json)
- [mnemonic\_images2.imagebam.com\_2026-12-01T023211Z.json](mnemonic_images2.imagebam.com_2026-12-01T023211Z.json)
- [mnemonic\_images2.imgbox.com\_2026-12-01T023236Z.json](mnemonic_images2.imgbox.com_2026-12-01T023236Z.json)
- [mnemonic\_images3.imagebam.com\_2026-12-01T023229Z.json](mnemonic_images3.imagebam.com_2026-12-01T023229Z.json)
- [mnemonic\_images4.imagebam.com\_2026-12-01T023207Z.json](mnemonic_images4.imagebam.com_2026-12-01T023207Z.json)
- [mnemonic\_img.imagevenue.com\_2026-12-01T023934Z.json](mnemonic_img.imagevenue.com_2026-12-01T023934Z.json)
- [mnemonic\_img1.imagevenue.com\_2026-12-01T023243Z.json](mnemonic_img1.imagevenue.com_2026-12-01T023243Z.json)
- [mnemonic\_thumbs.imagebam.com\_2026-12-01T023234Z.json](mnemonic_thumbs.imagebam.com_2026-12-01T023234Z.json)
- [mnemonic\_thumbs2.imagebam.com\_2026-12-01T023209Z.json](mnemonic_thumbs2.imagebam.com_2026-12-01T023209Z.json)
- [mnemonic\_thumbs2.imgbox.com\_2026-12-01T023239Z.json](mnemonic_thumbs2.imgbox.com_2026-12-01T023239Z.json)
- [mnemonic\_thumbs3.imagebam.com\_2026-12-01T023232Z.json](mnemonic_thumbs3.imagebam.com_2026-12-01T023232Z.json)
- [mnemonic\_thumbs4.imagebam.com\_2026-12-01T023204Z.json](mnemonic_thumbs4.imagebam.com_2026-12-01T023204Z.json)

## What it shows

- **L274** (2018-08-22): 2018-06 to 2019-10: imgbox's and imagebam's image servers already shared the same three addresses, 64.210.158.68, .70 and .72 (images2.imgbox.com 2018-08-22 to 2019-10-17; thumbs/thumbs2/images3.imagebam.com 2018-06-16 to 2019-09-22)
  - Where: [mnemonic\_images2.imgbox.com\_2026-12-01T023236Z.json](mnemonic_images2.imgbox.com_2026-12-01T023236Z.json), mnemonic images2.imgbox.com and thumbs2.imagebam.com
  - Quote: ""query":"images2.imgbox.com","answer":"64.210.158.68""
- **L275** (2019-11-19): 2019-11-19 to 11-28: imgbox's and imagebam's image servers moved together to one address, 46.166.189.8, which is in a Customer 319 block (46.166.189.8 - 46.166.189.11, E045); they stayed there until 2021-07
  - Where: [mnemonic\_images2.imgbox.com\_2026-12-01T023236Z.json](mnemonic_images2.imgbox.com_2026-12-01T023236Z.json), mnemonic images2.imgbox.com, images2/images3/thumbs2.imagebam.com
  - Quote: ""query":"images2.imgbox.com","answer":"46.166.189.8""
- **L276** (2020-06-16): 2020-06-16: imagevenue's image server img.imagevenue.com joined the same address, 46.166.189.8 (Customer 319), until 2020-10-12
  - Where: [mnemonic\_img.imagevenue.com\_2026-12-01T023934Z.json](mnemonic_img.imagevenue.com_2026-12-01T023934Z.json), mnemonic img.imagevenue.com
  - Quote: ""query":"img.imagevenue.com","answer":"46.166.189.8""
- **L277** (2021-07-21): 2021-07-21: imgbox's and imagebam's image servers moved the same day to 103.252.221.4, .5 and .6; imagevenue's followed on 2021-10-19
  - Where: [mnemonic\_img.imagevenue.com\_2026-12-01T023934Z.json](mnemonic_img.imagevenue.com_2026-12-01T023934Z.json), mnemonic images2.imgbox.com, cdn.imagebam.com, img.imagevenue.com
  - Quote: ""query":"img.imagevenue.com","answer":"103.252.221.4""
- **L278** (2022-03-27): 2022-03-27 to 04-14: all three hosts' image servers moved to 212.63.223.225, .226 and .227 (imgbox 03-27, imagebam 03-29, imagevenue 04-14), last seen there 2026-07-20 to 07-30, then on 88.80.24.248 from 2026-08-07
  - Where: [mnemonic\_cdn.imagebam.com\_2026-12-01T023225Z.json](mnemonic_cdn.imagebam.com_2026-12-01T023225Z.json), mnemonic images2.imgbox.com, cdn.imagebam.com, img.imagevenue.com
  - Quote: ""query":"cdn.imagebam.com","answer":"212.63.223.225""
- **L317** (2012-10-14): imagebam.com's own address history (mnemonic): 67.202.120.209/.212 from 2012-10-14 to 2017-06-26 (Steadfast, Tampa, US, E093), then NFOrce 46.166.142.171/.173 from 2017-06-27 to 2021-01-29, the /24 imgbox.com joined in 2018-01 and sendvid in 2018-11 (L288, L284)
  - Where: [mnemonic\_imagebam.com\_2026-12-01T023200Z.json](mnemonic_imagebam.com_2026-12-01T023200Z.json), mnemonic imagebam.com
  - Quote: ""query":"imagebam.com","answer":"67.202.120.209""
- **L406** (2019-11-19 08:32:15Z): images2.imgbox.com (imgbox.com image server) first recorded on 46.166.189.8 (Customer 319 / Securest LTD) at 2019-11-19 08:32:15 UTC; imagebam.com image servers follow: images3 2019-11-26 10:54:33, images2 2019-11-26 23:41:03, thumbs2 2019-11-28 22:49:15
  - Where: [mnemonic\_images2.imgbox.com\_2026-12-01T023236Z.json](mnemonic_images2.imgbox.com_2026-12-01T023236Z.json), mnemonic\_images2.imgbox.com file, line 1, the 46.166.189.8 record
  - Quote: ""lastSeenTimestamp":1626677442404,"firstSeenTimestamp":1574152335538"
- **L407** (2020-06-16 09:06:12Z): img.imagevenue.com (imagevenue.com image server) first recorded on 46.166.189.8 (Customer 319 / Securest LTD), the imgbox.com and imagebam.com image server address, at 2020-06-16 09:06:12 UTC; last there 2020-10-12 01:49:55
  - Where: [mnemonic\_img.imagevenue.com\_2026-12-01T023934Z.json](mnemonic_img.imagevenue.com_2026-12-01T023934Z.json), mnemonic\_img.imagevenue.com file, line 1, the 46.166.189.8 record
  - Quote: ""lastSeenTimestamp":1602467395268,"firstSeenTimestamp":1592298372279"
- **L408** (2022-03-27 03:44:51Z): images2.imgbox.com first recorded on 212.63.223.225/.226/.227 (SpaceDump, Sweden) at 2022-03-27 03:44:51 UTC; cdn.imagebam.com 2022-03-29 10:44:18; img.imagevenue.com 2022-04-14 07:45:13
  - Where: [mnemonic\_images2.imgbox.com\_2026-12-01T023236Z.json](mnemonic_images2.imgbox.com_2026-12-01T023236Z.json), mnemonic\_images2.imgbox.com file, line 1, the 212.63.223.225 record
  - Quote: ""answer":"212.63.223.225","minTtl":4,"maxTtl":300,"customer":null,"flags":\[\],"lastSeenTimestamp":1784892571176,"firstSeenTimestamp":1648352691659"
