# zircon (Redmi Note 13 Pro+) skyward 移植修复

本分支在 upstream 基础上完成 Redmi Note 13 Pro+（codenamed `zircon`，MTK 天玑 7200）的
skyward recovery 移植，修复 `/data` 解密、PIN 解锁与第三方工具箱兼容问题。

## 适配系统环境

- **系统**：Xiaomi HyperOS 4.0.3.0
- **Android 版本**：Android 17

说明：本移植的 skyward recovery 二进制按 SDK 34 目标编译（`prop.default` 中把两处
`ro.build.version.sdk=33` 等长替换为 `34`），目的是让 skyward 的 IServiceManager 方法号与原厂
recovery 自带的 servicemanager 匹配；这与设备实际运行的 Android 17 系统并不冲突。

## 上游与致谢 / Upstream & attribution

- 原始 Skyward 项目：[kirklin/skyward](https://github.com/kirklin/skyward)，采用 GPL-3.0-or-later 许可。
- 当前源码基线：Skyward 0.5.1，commit `43ec6da19402cf344b966bbb8c85c04fd2ffdcad`（见 [UPSTREAM.toml](UPSTREAM.toml)）。
- 参考移植：[mytiantian001/pearl-skyward](https://github.com/mytiantian001/pearl-skyward)；
  中间分支：[BkaNeko/xaga-skyward](https://github.com/BkaNeko/xaga-skyward)。
- 本 zircon 分支基于 [Eason206/zircon-skyward](https://github.com/Eason206/zircon-skyward)。
- 生成的恢复镜像保留原厂设备树、驱动、init、adbd 与库，其各自原始许可与版权不受本仓库 GPL 许可影响。
  完整署名见 [NOTICE.md](NOTICE.md)。

## 交付镜像

`releases/vendor_boot_fixed_v16.img` 为最终可刷镜像，刷入 `vendor_boot_a`：

- MD5: `83e26c480100b09d4fd4a4bfc858b44c`
- SHA256: `1144627f7a99df60959fa47196c43eab26ef4a02b138f7edb5a8903b985c5467`

```bash
fastboot flash vendor_boot_a releases/vendor_boot_fixed_v16.img
```

MTK A/B 机型无独立 recovery 分区，skyward 装在 vendor_boot 中。

## 修复清单

### 一、`/data` 解密（v12）

1. **linkerconfig**：recovery 缺 `/linkerconfig/ld.config.txt`，vendor HAL 读不到报 exit 255。
   `bring_up()` 写出 0644 的 ld.config.txt（`ld.config.txt` 由 `include_str!` 编入二进制）。
2. **TEE 节点权限**：`/dev/tee0`、`/dev/teepriv0` 在 recovery 下为 root:root 0600，
   keymint 以 system 身份打不开。改为 system:system 0660。
3. **tee-supplicant**：rc 标为 disabled，显式拉起（root，需 `/dev/rpmb0`）。
4. **hwservicemanager**：rc 启动的那份起不来，`bring_up()` 显式拉起并等 ready。
5. **Parcel 头方向**：zircon 的 servicemanager 是 recovery 自带，期望 `RECO` 头；
   将 `parcel.rs` 的 `HEADER_SYSTEM` 改为 `RECO`。**注意 elish 方向相反（期望 SYST）**。
6. **recovery VINTF manifest**：写出精简 manifest 并重启 servicemanager 重读，
   keymint 的 AIDL 服务得以注册（`recovery_manifest.xml` 由 `include_str!` 编入二进制）。

另：prop.default 两处 `ro.build.version.sdk=33` 必须**等长**替换为 `34`，
使 skyward 的 IServiceManager 方法号与 recovery 自带 servicemanager 匹配。

### 二、PIN 解锁（v15）

`/data` 已解密但锁屏 PIN 被拒。诊断确认派生链正确（穷举验证 PIN），
gatekeeper HIDL 返回 `GK_ERROR(-1)`。根因：recovery 不执行 `tee-supplicant.rc`，
`ro.hardware.gatekeeper` 为空，gatekeeper HAL 回退到软件版 `libSoftGatekeeper.so`，
无法校验在 TEE 中 enroll 的密码句柄。修复：`bring_up()` 中设置
`ro.hardware.gatekeeper=mitee`，HAL 加载 `gatekeeper.mitee.so` 并连上 TEE。

### 三、工具箱"/获取中"卡死（v16）

柚坛工具箱进入 recovery 后下发 `dumpsys battery`，但该命令永久卡在 `nanosleep`。
根因：skyward 自建 binderfs，`/dev/vndbinder` 的 context 没有 context manager，
而 `/vendor/bin/dumpsys` 链接 VNDK libbinder 走 `/dev/vndbinder`，
向 handle 0 调用返回 EINVAL 后进入重试死循环。修复：`driver.rs::mount()` 中
将 `/dev/vndbinder` 强制指向 `/dev/binderfs/binder`。

ramdisk region 原始仅余 4 字节；为容纳该修复，缩短若干仅用于日志的字符串文本以改善 lz4 压缩率。

## 编译

使用仓库的 Android NDK 交叉编译流程（见 `scripts/`）。设备配置文件为 `devices/zircon.toml`。
