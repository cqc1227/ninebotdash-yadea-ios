# NinebotDash · 雅迪投屏适配版（iOS）

把开源 iOS 仪表壳 [NinebotDash](https://github.com/zyfzsi/NinebotDash)（GPL-3.0）适配九号之外的**雅迪电动车**车机投屏协议，让 iPhone 也能把仪表画面投到雅迪车机屏上。

- Bundle ID：`com.zyfzsi.ninebotdash.yadea`（可与原版 NinebotDash 共存）
- 面板规格：**4.3 / 5 / 6 / 7 寸六套**（4.3 与 6 寸各分新老款）
- 状态：**未签名 IPA**，需自行用证书/描述文件重签后安装

## 下载（当前 v7）

| 文件 | 说明 |
| --- | --- |
| [`dist/NinebotDash-雅迪版-v7-上游同步-unsigned.ipa`](dist/NinebotDash-雅迪版-v7-上游同步-unsigned.ipa) | 当前版本，17.9 MiB，arm64，iOS 16.0+ |
| [Release v7](https://github.com/cqc1227/ninebotdash-yadea-ios/releases/tag/v7) | 同版本发布页，提供直链下载 |

直链下载（无需登录，推荐分享给群友）：

```
https://github.com/cqc1227/ninebotdash-yadea-ios/releases/download/v7/NinebotDash-Yadea-v7-upstream-sync-unsigned.ipa
```

```
版本    1.7.5 (38)
大小    18,797,808 字节（约 17.9 MiB）
SHA-256 5ee7dd172c9627a0bd1c96eba5802d055bf187aab8a9f4459ac91fb63a34218a
```

下载后建议校验：

```bash
shasum -a 256 NinebotDash-雅迪版-v7-上游同步-unsigned.ipa
```

> 旧版本（v3–v6）仍保留在 [Releases](https://github.com/cqc1227/ninebotdash-yadea-ios/releases) 里，但**不建议使用**：v5 及之前设置页的「雅迪」是原生嵌套菜单，iOS 16 上点不开；v3 只支持 5 寸；v6 之前的版本未包含官方 1.7.2 及之后的改动。

## 安装（需自签）

未签名 IPA 不能直接装，二选一：

1. **重签后安装**（推荐）：用 iOS App Signer / Sideloadly / TrollStore 等工具，配自己的开发者证书重签，再通过 Xcode、Apple Configurator 或 AltStore 装入。
2. **越狱/TrollStore 设备**：可直接安装未签名包（视系统版本而定）。

## 使用要点

1. 手机 **手动连接车机热点**（SSID 形如 `YADEA*`）。iOS 不支持 Wi-Fi Direct/P2P，必须走普通 Wi-Fi 连接。
2. App 内选面板：底部「开始投屏到雅迪 X 寸仪表」按钮上方会显示当前面板；点顶部屏幕胶囊（或设置 → 仪表尺寸）打开选择面板，**展开「雅迪」分组**按车型选：
   `4.3" 老款` / `4.3" 新款` / `5"` / `6" 老款` / `6" 新款` / `7"`
3. 车机地址保持默认 `192.168.7.1`。
4. 车机进入导航/投屏界面后，点底部按钮开始推流；画面应出现在车机屏上。
5. 详细图文步骤见 [`docs/安装与使用指南.html`](docs/安装与使用指南.html)。

![屏幕选择面板](docs/截图-屏幕选择面板.png)

## 面板参数（全部来自 CarWithin 实车验证预设）

| App 内选项 | 推流分辨率 | JPEG 上限 | CarWithin 来源 |
| --- | --- | --- | --- |
| 雅迪 4.3 寸 老款 | 960×384 | 128 KB | `yadea-legacy.43` |
| 雅迪 4.3 寸 新款 | 480×272 | 80 KB | `yadea-dashboard.four-three` |
| 雅迪 5 寸 | 800×480 | 80 KB | `yadea-dashboard.five` |
| 雅迪 6 寸 老款 | 1200×460 | 128 KB | `yadea-legacy.six` |
| 雅迪 6 寸 新款 | 1280×640 | 80 KB | `yadea-dashboard.six` |
| 雅迪 7 寸 | 1024×600 | 80 KB | `yadea-dashboard.seven` |

**关键设计**：推流分辨率按面板配置**固定**，车机 `0x20` 回报的画布尺寸只做日志对照。因为回报值是「中间可投区」（如 5 寸回 800×384），照它推流会把画面裁掉。

## 协议实现要点

雅迪车机协议（TCP 8888 控制 + UDP 8889 视频）：

```
帧结构  "YD<" (59 44 3C) | BE32(payload+8) | cmd(1) | BE32(payloadLen) | payload | SUM8 | "KJ" (4B 4A)
校验    SUM8：从偏移 2 起累加到 payload 末字节（不是只算 payload）
CRC     CRC-16/MODBUS，多项式 0xA001，初值 0xFFFF
分片    1434 字节；JPEG 质量 72（超上限回退 64）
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
| v3 | 历史 | 修正全部协议错误；新增画布协商 4 秒兜底开闸；TCP 超时 700ms → 4s。仅 5 寸 |
| v4 | 历史 | 支持 4.3/5/6/7 六套面板；推流分辨率改为按面板固定，不再跟随 `0x20` 回报 |
| v5 | 历史 | 屏幕选择从 12 项长列表改为分组弹出面板，**雅迪 6 套折叠**（4.3老 → 4.3新 → 5 → 6老 → 6新 → 7）；设置页同步折叠。协议层零改动 |
| v6 | 历史 | 修复设置页「仪表尺寸」里雅迪子菜单点不开（iOS 16 原生嵌套 Menu 不展开）：设置页改为与画廊页一致的弹出选择面板，分组卡片 + 雅迪折叠展开。协议层零改动 |
| **v7** | **当前** | 同步官方上游 **v1.7.2 (Build 35)** 及其后 5 个提交（里德 / e管家 LSD 帧只读电表驱动、蓝石控制器 MTU 协商、BMS 自动探测加固等，共 20 个文件）；`1.7.5 (38)`。雅迪协议、六套面板与折叠选择 UI 零改动 |

## 已知限制

- 不需要蓝牙鉴权：TCP 建连成功即说明未被拒，实车投屏全程无 BLE 参与（参照实现里的 BLE 仅用于按键诊断）。
- iOS 无法建立 Wi-Fi Direct，车机热点必须由系统 Wi-Fi 手动连接；连上车机 Wi-Fi 后手机将短暂断网（这是正常的，投屏走局域网）。
- **面板必须选对**：选错尺寸不会 0 帧，但画面会拉伸或被裁。画面比例不对先回来检查面板。
- 车机若不回 `0x20` 画布应答，会在 4 秒兜底后按所选面板尺寸推流。
- 不同车型/固件的 UDP 端口可能不同（默认 8889），需按实车日志调整。

## 致谢与许可

- 上游：[zyfzsi/NinebotDash](https://github.com/zyfzsi/NinebotDash)，GPL-3.0。本仓库的适配改动同样遵循 GPL-3.0。
- 雅迪协议实现参考自同作者的 CarWithin 雅迪适配（实车验证版）。
