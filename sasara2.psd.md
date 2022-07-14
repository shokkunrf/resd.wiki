- https://www.adobe.com/devnet-apps/photoshop/fileformatashtml
- http://ash.jp/code/unitbl21.htm

---

sasara2.psd

| セクション | 開始位置 | 終了位置 | バイナリサイズ(bytes) |
| --- | --- | --- | --- |
| [File Header](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/#50577409_73953:~:text=of%20the%20string.-,File%20Header%20Section,-The%20file%20header) | 0000 0000 | 0000 0019 | 26 |
| [ColorMode](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/#50577409_73953:~:text=8%3B%20Lab%20%3D%209.-,Color%20Mode%20Data%20Section,-The%20color%20mode) | 0000 001A | 0000 001D | 4 + 0 |
| [Image Resources](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/#50577409_73953:~:text=writing%20the%20file.-,Image%20Resources%20Section,-The%20third%20section) | 0000 001E | 0000 0845 | 4 + 2084 |
| [Layer and Mask](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/#50577409_73953:~:text=the%20shared%20origin%20.-,Layer%20and%20Mask%20Information%20Section,-The%20fourth%20section) | 0000 0846 |  | 4 + 510422 |
| [Image Data](https://www.adobe.com/devnet-apps/photoshop/fileformatashtml/#50577409_73953:~:text=based%20on%20compression-,Image%20Data%20Section,-The%20last%20section) | |  |

Layer info
| 名前 | 開始位置 | 終了位置 | バイナリサイズ(bytes) | |
| --- | --- | --- | --- | --- |
| レイヤー情報の長さ | 0000 084A | 0000 084D | 4 | |
| レイヤー数 | 0000 084E | 0000 084F | 2 | レイヤ数0x13 |
| Image Resources | 0000 001E | 0000 0845 | 4 + 2084 | |
| Layer and Mask | 0000 0846 |  | 4 + 510422 | |
| Image Data | |  | | |

*レイヤー数: レイヤーで1,ディレクトリで2ごと加算される。レイヤー1,ディレクトリ2ならレイヤー数は5になる