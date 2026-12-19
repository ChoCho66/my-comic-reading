# Comic Reader 漫畫瀏覽器

[English](README.md)

Comic Reader 用 Rust 和 Axum 啟動本機伺服器，讓你在瀏覽器閱讀資料夾裡的漫畫圖片。網頁介面內嵌在執行檔中。

## 快速開始

先安裝 Rust 工具鏈（含 `cargo`），再到專案目錄執行下列指令。

```sh
cargo run --locked
```

程式會開啟瀏覽器。預設網址為 `http://127.0.0.1:4000`。在頁面上按「選擇資料夾」，或直接把漫畫資料夾拖進瀏覽器。支援 PNG、JPG、JPEG、WebP，頁面依檔名的數字順序排列，例如 `1.jpg`、`2.jpg`、`10.jpg`。

也可以在啟動時指定漫畫資料夾。

```sh
cargo run --locked -- --dir "/path/to/comics" --port 4000 --browser default
```

| 參數 | 用途 |
| --- | --- |
| `--dir` | 讀取指定資料夾最外層的圖片。 |
| `--port` | 指定本機連接埠，預設為 `4000`。 |
| `--browser` | 指定要開啟的瀏覽器，可選 `default`、`edge` 或 `brave`。 |

在終端機按 `Ctrl+C` 可停止伺服器。

## 閱讀方式

- 在縮圖列表點擊任一圖片，即可從該頁所在的投影片開始閱讀。側欄可切換縮圖分頁及調整圖片寬度。
- 投影片可選擇每次顯示 1、2 或 3 張。自動模式依每組第一張圖片的長寬比決定是否併成雙頁。
- 一次拖入多個漫畫資料夾時，可用側欄或投影片中的「選擇漫畫」切換。
- 可在側欄的「語言」選單切換繁體中文與英文介面。

| 快捷鍵 | 操作 |
| --- | --- |
| `S` | 從縮圖模式開啟投影片。 |
| `A`、`Esc` | 從投影片回到縮圖模式。 |
| `←`、`→` | 縮圖模式為上一頁、下一頁。投影片模式為下一張、上一張。 |
| `Space` | 在投影片模式前往下一張。 |
| `B`、`N` | 上一本、下一本。 |
| `1`、`2`、`3`、`4` | 切換為單張、雙張、三張、自動。 |
| `0`、`9` | 跳到目前漫畫的第一張、最後一張投影片。 |
| `5`、`6`、`7`、`8` | 跳到投影片約 50%、60%、70%、80% 的位置。 |

## 建置與安裝

```sh
cargo build --release --locked
target/release/my-comic-reading
```

若要安裝到 `~/.cargo/bin`，執行 `cargo install --path . --locked`，並確認該目錄已加入 `PATH`。之後可用 `my-comic-reading --dir "/path/to/comics"` 啟動。

### 打包為 macOS App

在已安裝 Xcode 命令列工具的 macOS 上執行打包腳本。

```sh
./scripts/package_macos.sh
```

打包完成後，可在 Finder 雙擊 `dist/Comic Reader.app`，啟動本機伺服器並開啟瀏覽器。可用 `APP_VERSION` 和 `BUNDLE_ID` 設定 App 資訊，或用 `HIDE_DOCK=1` 隱藏 Dock 圖示。
