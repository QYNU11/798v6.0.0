# 云水 · 直饮水

> **非官方 · 第三方学习项目**
>
> 基于 Flutter 重构的校园直饮水控制客户端，仅供个人学习与技术研究使用。
> **本软件与「慧生活 798」及其关联公司、设备所有权方、运营方无任何隶属、合作或认证关系。**

本项目 fork 自 [KazemiyaMione/huish](https://github.com/KazemiyaMione/huish)。
上游最后更新于 2026-06，此后服务端调整了控制接口的准入条件，原版客户端的取水 / 停水全部失效，
本仓库做了相应修复并在真机上验证通过。

---

## 本仓库的改动

原版的功能基本都是好的——能登录、能看到设备列表、能看到实时出水量——唯独**取水和停水永远失败**，
界面上只有一个没头没尾的 `code: -1`。

原因是两处叠加：

1. 请求头里的 `VersionCode` 写死为 `3.1.4`，而服务端对 `dev/start`、`dev/end` 设了最低版本要求（需 ≥ `3.1.5`）。
   低版本被直接拒绝，返回 `{"code":-1,"msg":"请升级最新版APP"}`。
2. 客户端的 `ApiResponse` 只解析 `code / data / time`，**把服务端返回的 `msg` 丢掉了**，
   于是那句最关键的提示从未出现在界面上——只能看到一个 `-1`。

修复内容（v1.6.1）：

| 问题 | 处理 |
| --- | --- |
| `VersionCode` 低于服务端要求 | 提升至 `6.0.0`，留出余量，避免官方再次抬高门槛后失效 |
| 服务端 `msg` 被丢弃 | `ApiResponse` 增加 `msg` 字段，错误提示改为显示真实原因 |
| 停水失败却提示「设备已关闭」 | 改为如实显示失败原因 |

**真机验证**：调用 `dev/end` 返回 `code: 0`，设备状态由 `1`（出水中）变为 `99`（空闲）。
本次共改动 5 个文件（+46 / −8 行），完整记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 功能

- 手机号 + 图片验证码 + 短信验证码登录
- 设备列表（宿舍饮水机），支持缓存离线查看
- 扫码 / 手动输入设备码绑定设备
- 实时设备状态监控（累计出水量、本次接水量）
- 一键取水 / 停止取水（按量计费 `type=21`、按次计费 `type=91`）
- 手动关水自动检测，3 秒内更新状态
- 积分中心：任务列表、一键领取、收支明细
- 消费记录：账单列表、状态筛选、详情查看
- 钱包：余额展示、多钱包切换、支付宝代扣签约
- 附近设备发现
- 深色模式 + 6 色主题切换（Material Design 3）
- 登录态持久化，退出后自动恢复
- 首次登录强制阅读免责声明

---

## 下载与安装

APK 请到本仓库 **Releases** 页面获取。

- 包名为 `com.example.cloudora`，与官方 App **不同名**，两者可以共存，互不覆盖
- 首次安装需在系统设置中允许「安装未知来源应用」
- 若此前装过不同签名的版本，需先卸载再安装
- 卸载会清除本地登录态，需要重新登录

---

## 自行构建

需要 Flutter **3.41.9**（Dart 3.11.5）、**JDK 17**、Android SDK（`platforms;android-36` + `build-tools;36.0.0`）。

### 方式一：GitHub Actions

1. Fork 本仓库
2. 在 `Settings → Secrets and variables → Actions` 添加以下 secret（可选，但建议配置）：

   | Name | 说明 |
   | --- | --- |
   | `KEYSTORE_BASE64` | 签名文件 `.jks` 的 base64（**单行，不带换行**） |
   | `KEYSTORE_PASSWORD` | keystore 口令 |
   | `KEY_ALIAS` | 密钥别名 |
   | `KEY_PASSWORD` | 密钥口令 |

   未配置时 workflow 会自动回落到 debug 签名，构建仍能成功，但每次签名不同，装新包前必须先卸载。
3. 触发构建：进入 `Actions → Build Android → Run workflow`。
   **该 workflow 不由普通 push 触发**，也可以推送 `v*` 形式的 tag 来触发。
4. 构建完成后，在运行记录页面底部的 **Artifacts** 中下载 `cloudora-apk`。

### 方式二：本地构建

```bash
flutter pub get
flutter build apk --release
```

产物位于 `build/app/outputs/flutter-apk/app-release.apk`。

国内网络建议先设置镜像，否则 `pub get` 容易长时间卡住：

```bash
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
```

若构建报 `Execution failed for task ':app:minifyReleaseWithR8'`（提示 `classes.dex` 被占用），
通常是上一次构建的 Gradle 守护进程仍持有文件句柄：

```bash
android/gradlew.bat --stop
rm -rf build/app/intermediates/dex/release/minifyReleaseWithR8
flutter build apk --release
```

---

## 项目结构

```
lib/
├── main.dart                       # App 入口 & 自动登录
├── api/
│   └── api_client.dart             # HTTP + 证书绑定 + Token 持久化
├── providers/
│   ├── auth_provider.dart          # 登录状态管理
│   └── settings_provider.dart      # 主题设置
├── screens/
│   ├── main_shell.dart             # 底部导航 (首页/我的)
│   ├── login_screen.dart           # 三步登录
│   ├── home_screen.dart            # 设备列表
│   ├── device_screen.dart          # 设备控制 + 状态轮询
│   ├── profile_screen.dart         # 个人中心
│   ├── score_screen.dart           # 积分中心
│   ├── bill_screen.dart            # 消费记录
│   ├── wallet_screen.dart          # 钱包 & 签约
│   ├── add_device_screen.dart      # 添加设备 (扫码/手动)
│   ├── nearby_devices_screen.dart  # 附近设备
│   └── device_settings_screen.dart # 设备管理
├── theme/
│   └── app_theme.dart              # M3 主题配置
├── utils/
│   └── sign_utils.dart             # MD5 签名算法
└── widgets/
    ├── score_header.dart           # 积分面板组件
    ├── disclaimer_dialog.dart      # 免责声明弹窗
    └── state_widgets.dart          # 通用状态组件
```

---

## 已知限制

- **取水（`dev/start`）尚未逐一验证**：它与停水共用同一套版本门禁，停水已实测通过。
  取水会真实出水并计费，请自行在设备旁测试。
- 设备**空闲**时调用停水接口会返回 `{"code":-2,"msg":"设备运行中,请在设备上点击结算"}`。
  这是服务端「当前没有可停的会话」的固定文案，**不是错误**。
- 本仓库只调整了请求头与错误提示，**计费、账户与订单逻辑未做任何改动**。
- 接口由第三方平台提供。若后续再有调整，本客户端可能需要再次适配。

---

## 更新日志

详见 [CHANGELOG.md](CHANGELOG.md)。

---

## 免责声明

**本项目为第三方独立开发的非官方客户端，仅供个人学习、研究与技术交流使用。**

1. 本软件与「慧生活 798」及其关联公司、饮水设备所有权方、运营方**不存在任何隶属、合作、背书或认证关系**。
2. 所有 API 接口及数据归属原平台所有，本软件通过公开接口获取数据，不对数据的准确性、完整性做任何担保。
3. 使用本软件即表示您已自愿承担一切风险，开发者不对因使用本软件造成的任何直接或间接损失负责。
4. 本软件开源免费（MIT 协议），**严禁用于商业目的**，包括但不限于内嵌广告、收费分发、作为商业服务的一部分。
5. 请遵守中华人民共和国相关法律法规，不得利用本软件进行任何违法活动。

**如不同意上述条款，请立即停止使用并卸载本软件。**

---

## License

MIT，版权归原作者所有，详见 [LICENSE](LICENSE)。
