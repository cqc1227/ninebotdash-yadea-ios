# NinebotDash · 雅迪投屏适配版（iOS）

把开源 iOS 仪表壳 [NinebotDash](https://github.com/zyfzsi/NinebotDash)（GPL-3.0）适配九号之外的**雅迪电动车**车机投屏协议，让 iPhone 也能把仪表画面投到雅迪车机屏上。

- Bundle ID：`com.zyfzsi.ninebotdash.yadea`（可与原版 NinebotDash 共存）
- 面板规格：800 × 480（5 寸）
- 状态：**未签名 IPA**，需自行用证书/描述文件重签后安装

## 下载

| 文件 | 说明 |
| --- | --- |
| [`dist/NinebotDash-雅迪版-v3-画布兜底-unsigned.ipa`](dist/NinebotDash-雅迪版-v3-画布兜底-unsigned.ipa) | 当前版本，18.5 MB，arm64，仓库内直存 |
| [Release v3](https://github.com/cqc1227/ninebotdash-yadea-ios/releases/tag/v3) | 同版本发布页，提供直链下载 |

直链下载（无需登录）：

```
https://github.com/cqc1227/ninebotdash-yadea-ios/releases/download/v3/NinebotDash-Yadea-v3-canvas-fallback-unsigned.ipa
```

```
大小    18,571,589 字节（约 17.7 MiB）
SHA-256 1b6c3290708a6619d2d325d07106556834fc598d4d9aab26ab53f1556e8eeeae
```

下载后建议校验：

```bash
shasum -a 256 NinebotDash-雅迪版-v3-画布兜底-unsigned.ipa
```

## 安装（需自签）

未签名 IPA 不能直接装，二选一：

1. **重签后安装**（推荐）：用 iOS App Signer / Sideloadly / TrollStore 等工具，配自己的开发者证书重签，再通过 Xcode、Apple Configurator 或 AltStore 装入。
2. **越狱/TrollStore 设备**：可直接安装未签名包（视系统版本而定）。

首次启动后需要在 App 内选择面板「雅迪 5 寸」，并填写车机地址（默认 `192.168.7.1`）。

## 使用要点

1. 手机 **手动连接车机热点**（SSID 形如 `YADEA*`）。iOS 不支持 Wi-Fi Direct/P2P，必须走普通 Wi-Fi 连接。
2. App 内选择车型面板「雅迪 5 寸」，确认目标 IP 为 `192.168.7.1`。
3. 车机进入投屏/导航界面后，App 开始推流；画面应出现在车机屏上。
4. 详细图文步骤见 [`docs/安装与使用指南.html`](docs/安装与使用指南.html)。

## 协议实现要点

雅迪车机协议（TCP 8888 控制 + UDP 8889 视频）：

```
帧结构  "YD<" (59 44 3C) | BE32(payload+8) | cmd(1) | BE32(payloadLen) | payload | SUM8 | "KJ" (4B 4A)
校验    SUM8：从偏移 2 起累加到 payload 末字节（不是只算 payload）
CRC     CRC-16/MODBUS，多项式 0xA001，初值 0xFFFF
分片    1434 字节；JPEG 质量 72（>80KB 回退 64）；画布默认 800×480
```

命令字：

| 命令 | 含义 |
| --- | --- |
| `0x1F` | 心跳 / 时间同步 |
| `0x10` | 导航启动（`05 9A F0 FF` + BE32(1434)） |
| `0x20` | 画布信息应答 |
| `0x12` | 视频帧 |
| `0x13` | 导航结束（**非**保活帧） |
| `0x2F` | 干扰帧 |

## 版本沿革

| 版本 | 状态 | 说明 |
| --- | --- | --- |
| v1 | 废弃 | 协议 6 处硬错误（SUM8 范围只算 payload 致车机拒帧、面板误设 960×368、`0x13` 误当保活、心跳误用等） |
| v2 | 废弃 | 连上但 0 帧：`acceptsVideoFrames` 初值 false，只在收到 `0x20` 才开闸，实车不回画布应答就永远不推流 |
| **v3** | **当前** | 修正全部协议错误；新增画布协商 4 秒兜底开闸；TCP 超时 700ms → 4s；投送高度按面板整高 480 |

## 已知限制

- 不需要蓝牙鉴权：TCP 建连成功即说明未被拒，实车投屏全程无 BLE 参与（仓库参照实现的 BLE 仅用于按键诊断）。
- iOS 无法建立 Wi-Fi Direct，车机热点必须由系统 Wi-Fi 手动连接；切换到车机 Wi-Fi 后手机将短暂断网。
- 车机若不回 `0x20` 画布应答，v3 会在 4 秒后按 800×480 兜底推流；若画面比例异常，检查面板是否选对。
- 不同雅迪车型/车机固件的画布尺寸与 UDP 端口可能不同，需按实车日志调整。

## 致谢与许可

- 上游：[zyfzsi/NinebotDash](https://github.com/zyfzsi/NinebotDash)，GPL-3.0。本仓库的适配改动同样遵循 GPL-3.0。
- 雅迪协议实现参考自同作者的 CarWithin 雅迪适配（实车验证版）。
