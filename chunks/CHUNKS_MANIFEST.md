# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，41117 字节，SHA-256 `0258e157d77db62360eb2568b7074ad9be33ac533ad99c60b03297219cb1d428`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 54824 个字符的 base64 串；`base64.b64decode(...)` 后应为 41117 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `3fc690b7578902d5f0ed37735e5153b1e1dd9083e7482fa1c406ce520b135607` | 6000 | `287aae184eb613b07d180544c1f6523726a2f1a526d264848f8c7202eac71415` |
| `part02.txt` | 8000 | `47ef1d3912b79495f5a7a453eca1fcbe93e5638a18023556ec4bfb44f62fd52d` | 6000 | `2cf020dbfc34d2da2cf5875b6a069cbfbd67b7195589d9b464fe322e312e35f1` |
| `part03.txt` | 8000 | `940fc4d3bbd9b8bb801c448d435ab72ae8c6b1252a248e89ddb47f9f092dd212` | 6000 | `911bc6df44f25468102b0444ecd4c7e4af1b98a917a7fcd0e1da3013cb982936` |
| `part04.txt` | 8000 | `881c3e911e8f2fe11c1e82ea170d3410f70383c72a8d9b85a6839b44ddcd1c18` | 6000 | `a456756e3b34465692bcbe536a35d58f4eaa22759adb9d23a53754a7ef73a91d` |
| `part05.txt` | 8000 | `292aa0233cb73d5b8d3a074142c1e135ab1fa1f55cf78e27f31c8a1afe00d952` | 6000 | `44b4fd1383111f3b4f73c2012a28e49fe8ffb528714eea71d8db8b4b34bad7f1` |
| `part06.txt` | 8000 | `dbde3d8e5d886c2cb86e8302b72f0bd574caa8b375a89a5a20cae7a63d13556a` | 6000 | `53bf63aa3996b2fafb875bae7ebf17d31c384135771e5dbc3309f33044219127` |
| `part07.txt` | 6824 | `e9861311a67ff6a4722f346d0014838411440a75a106a383dd71a9b2a3029226` | 5117 | `dedd48ee68119e8c35bcadfc72d75d2c0b39d6b5c6ed3a8dfee84900391a6e5a` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "3fc690b7578902d5f0ed37735e5153b1e1dd9083e7482fa1c406ce520b135607", "decoded_bytes": 6000, "decoded_sha256": "287aae184eb613b07d180544c1f6523726a2f1a526d264848f8c7202eac71415"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "47ef1d3912b79495f5a7a453eca1fcbe93e5638a18023556ec4bfb44f62fd52d", "decoded_bytes": 6000, "decoded_sha256": "2cf020dbfc34d2da2cf5875b6a069cbfbd67b7195589d9b464fe322e312e35f1"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "940fc4d3bbd9b8bb801c448d435ab72ae8c6b1252a248e89ddb47f9f092dd212", "decoded_bytes": 6000, "decoded_sha256": "911bc6df44f25468102b0444ecd4c7e4af1b98a917a7fcd0e1da3013cb982936"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "881c3e911e8f2fe11c1e82ea170d3410f70383c72a8d9b85a6839b44ddcd1c18", "decoded_bytes": 6000, "decoded_sha256": "a456756e3b34465692bcbe536a35d58f4eaa22759adb9d23a53754a7ef73a91d"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "292aa0233cb73d5b8d3a074142c1e135ab1fa1f55cf78e27f31c8a1afe00d952", "decoded_bytes": 6000, "decoded_sha256": "44b4fd1383111f3b4f73c2012a28e49fe8ffb528714eea71d8db8b4b34bad7f1"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "dbde3d8e5d886c2cb86e8302b72f0bd574caa8b375a89a5a20cae7a63d13556a", "decoded_bytes": 6000, "decoded_sha256": "53bf63aa3996b2fafb875bae7ebf17d31c384135771e5dbc3309f33044219127"}, {"part": "part07.txt", "chars": 6824, "text_sha256": "e9861311a67ff6a4722f346d0014838411440a75a106a383dd71a9b2a3029226", "decoded_bytes": 5117, "decoded_sha256": "dedd48ee68119e8c35bcadfc72d75d2c0b39d6b5c6ed3a8dfee84900391a6e5a"}]
```

