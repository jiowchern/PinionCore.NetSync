# PinionCore NetSync — Unity 開發專案

這是 [PinionCore NetSync](https://github.com/jiowchern/PinionCore.NetSync.Package) 的 Unity 開發專案，用來開發與測試套件本體。
NetSync 是基於 [PinionCore.Remote](https://github.com/jiowchern/PinionCore.Remote) 的 Unity 網路同步套件，以 Remote Method Invocation (RMI) 與 Soul–Ghost 架構讓 Unity 開發者不需自行實作封包與序列化即可進行客戶端-伺服器同步。
目前支援 Standalone(行程內模擬)、TCP 和 WebSocket 三種傳輸方式，並可自行擴充。

## 安裝套件

在你的 Unity 專案 `Packages/manifest.json` 加入相依：

```jsonc
{
  "dependencies": {
    "com.pinioncore.netsync": "https://github.com/jiowchern/PinionCore.NetSync.Package.git"
  }
}
```

完整教學與 API 說明請見套件文件:[English](https://github.com/jiowchern/PinionCore.NetSync.Package/blob/main/README-EN.md) ｜ [繁體中文](https://github.com/jiowchern/PinionCore.NetSync.Package/blob/main/README-TC.md)

## 專案內容

| 路徑 | 說明 |
|---|---|
| `Assets/PinionCore/Sample1/` | 基礎範例:TCP / WebSocket / Standalone 三種連線方式 |
| `Assets/PinionCore/Sample2-Chat/` | 聊天應用範例(含 Gateway 分散式路由模式) |
| `Assets/PinionCore/NetSync.Tracker/` | 實驗性 Tracker 模組:位置壓縮與插值,獨立 asmdef(Runtime / Editor / Tests) |

## 開發環境

- Unity 6000.2+(套件要求 6000.4 相容)
- 套件本體位於儲存庫根目錄的 `PinionCore.NetSync.Package/`(git submodule),本專案以本機路徑引用它
- 取得原始碼時請一併抓取 submodule:`git clone --recurse-submodules https://github.com/jiowchern/PinionCore.NetSync.git`
