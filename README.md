# tokimo-package-downloader-bridge

Download client implementations for [TokimoOS](https://github.com/tokimo-lab/tokimo) — unified interface for torrent and download managers.

## Supported Clients

| Client | Module | Protocol |
|--------|--------|----------|
| qBittorrent | `qbittorrent` | WebUI API |
| Transmission | `transmission` | JSON-RPC |
| aria2 | `aria2` | JSON-RPC |
| Deluge | `deluge` | JSON-RPC |
| RTorrent | `rtorrent` | XML-RPC |
| Xunlei | `xunlei` | Thunder API |
| Pan115 | `pan115` | 115 cloud drive |

## Trait

All clients implement `DownloadClient`:

```rust
use tokimo_downloader_bridge::traits::DownloadClient;
use tokimo_downloader_bridge::qbittorrent::QBittorrentClient;

let client = QBittorrentClient::new("http://localhost:8080", Some(("admin", "admin")));
client.add_torrent_urls(&["magnet:?xt=..."], None).await?;
let transfers = client.list_transfers().await?;
```

## Usage

```toml
[dependencies]
tokimo-downloader-bridge = { git = "https://github.com/tokimo-lab/tokimo-package-downloader-bridge.git", rev = "1212cc7" }
```

## License

MIT OR Apache-2.0
