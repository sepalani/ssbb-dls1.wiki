# RSBE settings file

## nteCheckData._reflectSetting
TODO

## nteGlobal.updateButtonCondition
TODO

## nteGlobal.isEnableButton
TODO

## Config
|    Address    | Size |              Function              |
|---------------|------|------------------------------------|
| 0x90_16_dd_c0 | 0x01 | Set Contribute                     |
| 0x90_16_dd_c1 | 0x01 | Set IsInfinityContribute           |
| 0x90_16_dd_c2 | 0x01 | Set CollectionLifeTime             |
| 0x90_16_dd_c3 | 0x04 | Set ContributeStart                |
| 0x90_16_dd_c7 | 0x04 | Set ContributeEnd                  |
| 0x90_16_dd_cb | 0x04 | Set WatchStart                     |
| 0x90_16_dd_cf | 0x04 | Set WatchEnd                       |
| 0x90_16_dd_d3 | 0x04 | Set DelivStart                     |
| 0x90_16_dd_d7 | 0x04 | Set DelivEnd                       |
| 0x90_16_dd_df | 0x04 | Set LastDownload                   |
| 0x90_16_dd_e3 | 0x04 | Set TimeStampFileSetting           |
| 0x90_16_dd_e7 | 0x08 | Set TimeStampFileDeliv             |
| 0x90_16_dd_ef | 0x01 | Set UploadSizeLimit                |
| 0x90_16_dd_f0 | 0x08 | Set EnableUploadCharacter          |
| 0x90_16_dd_f8 | 0x08 | Set EnableUploadStage              |
| 0x90_16_de_00 | .... | Misc.                              |



# s20130702_1.dec.bin
```hex
00000000  52 53 42 4a 01 00 00 00  00 00 00 14 00 00 00 83  |RSBJ............|
00000010  2a 62 e2 52 00 00 00 00  00 00 00 00 00 00 00 00  |*b.R............|
00000020  00 00 00 00 a0 be 85 e1  00 00 00 db 00 00 00 63  |...............c|
00000030  00 00 00 63 08 00 18 03  07 d8 01 1d 07 d9 06 1e  |...c............|
00000040  07 d8 01 1d 07 e2 07 01  07 d8 01 1d 07 df 07 01  |................|
00000050  00 00 0f fa bf f9 ff ff  00 0f fe 3f f3 f8 7b fe  |...........?..{.|
00000060  00 01 64 14 0a 28 64 64  00 00 00 0a 00 00 1e 00  |..d..(dd........|
00000070  83 83 83 83 83 00 00 0a  0f 14 19 82 7d 78 73 00  |............}xs.|
00000080  01 01 02 03 03 02 01 00  00 03 04 04 03 03 02 00  |................|
00000090  00 00 00 00 0a 00 50 1d  07 e2 07 01 07 d8 01 1d  |......P.........|
```
```
52 53 42 4a - RSBJ
01 00 00 00 - Section count
00 00 00 14 - Section offset
00 00 00 83 - Section size
---
2a 62 e2 52 - CRC32
--- Data Section 
00 00 00 00 
00 00 00 00
00 00 00 00
00 00 00 00
---
a0 be 85 e1 - Data Section CRC32 (replaced w/ 0xDEADBEEF during calculation)
00 00 00 db
00 00 00 63
00 00 00 63
---
08 00 18 03 - 0x08 setContribute
            - 0x00 setIsInfinityContribute
            - 0x18 UploadSizeLimit/setCollectionLifetime
07 d8 01 1d - setContribute_Start(2008, 1, 29)
07 d9 06 1e - setContribute_End(2009, 6, 30)
07 d8 01 1d - setWatch_Start(2008, 1, 29)
---
07 e2 07 01 - setWatch_End(2018, 7, 1)
07 d8 01 1d - setDeliv_Start(2008, 1, 29)
07 df 07 01 - setDeliv_End(2015, 7, 1)
00 00 0f fa - setEnableUploadCharacter...
---
bf f9 ff ff - setEnableUploadCharacter(0x00000ffa, 0xbff9ffff)
00 0f fe 3f - setEnableUploadStage...
f3 f8 7b fe - setEnableUploadStage(0x000ffe3f, 0xf3f87bfe)
--- Misc.
00 01 64 14
---
0a 28 64 64
00 00 00 0a
00 00 1e 00
83 83 83 83
---
83 00 00 0a
0f 14 19 82
7d 78 73 00
01 01 02 03
---
03 02 01 00
00 03 04 04
03 03 02 00
00 00 00 00
---
0a 00 50
```