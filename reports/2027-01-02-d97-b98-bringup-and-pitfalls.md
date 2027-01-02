# d97（liuqin b98）构建与真机调试记录：过程、坑与未解决问题

日期：2027-01-02
分支：`doc97-next`
基线：`document97/UniXNU-liuqin-ipados27` 最新 `5d35d16`（liuqin-b98）+ 本仓库的 CI 修复

> **提交历史改写说明（2027-01-02）**：为修正提交归属，`doc97-next` 上原本使用 `hhyygg <hhyygg@users.noreply.github.com>`（GitHub 账号 `hhyygg`，不是 `hhyygg2009`）的 11 个提交，其作者/提交者已改写为 `hhyygg2009 <11332242+hhyygg2009@users.noreply.github.com>`；上游作者（menglilongxia / jcs66 / Document97）的提交保持不变。本文正文中的旧短哈希与 GitHub Actions run 的 `head_sha` 仍是改写前的值，对应关系：`ced8994`→`0ce7a2f`（workflow 对齐）、`0e6903e`→`ca80a66`（republish 诊断）、`9efe08c`→`a3e572b`（`last_lba=30491640`）、`f49ad79`→`f8cffe1`（本文档提交）；release tag `doc97-2bf0fcc` 指向的 `1ade2bd`→`18ca93c`（tag 名与 release 资产不变）。本地目录/文件名 `cm-0e6903e/`、`cm-9efe08c/`、`test-cm-0e6903e-*.img` 未改名。

本文记录这次把 d97（document97 的 iPadOS 27 b98 线）在本机小米平板 6 Pro（`liuqin`，8GB + 128GB，CSOT 屏）上从“构建漂移/无法开机”推进到“能稳定进入 iPadOS 设置界面”的全过程、踩过的坑、验证证据和仍未解决的问题。所有结论都以本次实际构建日志、产物和真机 USB 调试为准。

## 0. 一句话结论

- **能开机了**：b98 内核 + `runtime-nm5`（新 GPU runtime），配合一次性的 `data-reset=1` 初始化新 Data seed 后，系统稳定进入 userland（iPadOS 设置界面可用），在线超过 10 分钟不再锁屏卡死/自动重启，USB 调试（配对、截图、syslog、进程）正常。
- **最终镜像**：Codemagic 构建 `9efe08c`（`last_lba=30491640` 修正版）已成功，boot.img SHA-256 `8f127cab032f9f55c6d13246e7d3e833aa17ce39c6c3fd39776713569139637f`；Data seed UUID 与当前已初始化的 userdata 一致（`7569C95D-AC1A-40C0-B9EA-5B74C3162293`），**待做最后一次“不带 data-reset 的正常重启”验证**。
- **仍有两个用户可见问题**：设置里部分图标空白（IconServices 渲染问题，b97/b98 只修了一部分）；加速度计/陀螺仪/自动旋转不可用（构建缺少 SLPI 传感器 seed）。

## 1. 仓库与分支

| 仓库 | 用途 |
| --- | --- |
| `hhyygg2009/UniXNU-liuqin-ipados27` | 旧 fork（`menglilongxia/UniXNU-liuqin-ipados27` 的 fork，12GB/512GB 上游线 + iPadOS 17 分支）。12-25 曾在其上建 `liuqin-8g-128g` 分支做 8GB/128GB 适配；该分支最新 `b6616d4` 已是新仓库 `main` 的祖先。**不再用于 d97 主线**。 |
| `hhyygg2009/UniXNU-liuqin-ipados27-8g128g` | 当前活跃仓库（非 fork，12-25 创建，`main` 为 jcs66 8GB 线）。`doc97-next`、`doc97-latest`、`release-bootimg` 等都在这里；本仓库。 |
| `document97/UniXNU-liuqin-ipados27` | 作者 d97 仓库（`doc97-next` 的基线来源）。 |

`doc97-next` 相对作者 `document97/main` 的额外提交：

- `ced8994`：`.github/workflows/macos-build.yml` 按 `codemagic.yaml` 逐段对齐（见第 3 节）。
- `0e6903e`：republish workflow 上传 `kernel.json` / `payload.json` 诊断。
- `9efe08c`：`board.toml` 的 `last_lba` 改成本机实测的 `30491640`（见 4.6）。

旧 fork 仓库的 3 个分支仅作历史参考：

- `ipados17`：上游 iPadOS 17 移植（menglilongxia）。
- `main`：早期 12GB/512GB iPadOS 27 调试线。
- `liuqin-8g-128g`：8GB/128GB 适配起点 + 当时可用的 Codemagic 配置（80G seed 修复）。

> 坑：Codemagic 第一次给的 app 绑定的是旧 fork 仓库，`doc97-next` 不存在，API 构建 1 秒内失败（`Cannot access the repository: 'doc97-next' does not exist in hhyygg2009/UniXNU-liuqin-ipados27 ... 404`）。后来在正确仓库上新建了 Codemagic app。

## 2. 设备与操作红线

- 设备：小米平板 6 Pro `liuqin`（SM8475，8GB + 128GB，CSOT 屏 `touch-fw=0`），bootloader 已解锁。
- 分区实测：
  - `userdata`：`partition-size = 0x1A72DF9000`（113,596,403,712 B = 27,733,497 个 4 KiB 扇区），`first_lba = 2758144`，**`last_lba = 30491640`**。
  - 与 document97 默认值 `last_lba = 30491642` 差 2 个扇区（见 4.6）。
- **只做非破坏性测试**：只用 `fastboot boot boot.img` 在内存启动；不刷 `boot_a` / `vendor_boot` / `uefi` / `xbl`，保留原厂 `boot_a`（V14）和 `recovery_a`（TWRP 20250209）。
- 禁止 `fastboot oem lock`。
- `userdata` 可以丢弃/重建；本机的持久化 Data 卷已经重建并初始化过一次（Data seed UUID 见下）。

## 3. 构建链路对齐（GitHub Actions ↔ Codemagic）

作者实际验证用的是 `codemagic.yaml`；仓库里的 `.github/workflows/macos-build.yml` 是旧副本，长期漂移。之前只按报错修，导致漏项。本次把 GitHub workflow 按 `codemagic.yaml` 逐段重写（提交 `ced8994`）。

### 3.1 漂移清单与处理

| 项目 | 旧 GitHub workflow | Codemagic（作者验证） | 处理 |
| --- | --- | --- | --- |
| Xcode | 选最新 26.x，可能落到 **26.3** | `xcode: 26.6` | 强制查找 `Xcode 26.6`，找不到直接失败 |
| UniXNU pin | 旧 `8542980` | `114d5fa7` | 已改 `114d5fa7` |
| NativeMetal 补丁路径 | `patches/adrenometal` → `drivers/AdrenoMetal` | `patches/nativemetal` → `drivers/NativeMetal` | 已改 |
| GPU runtime 缓存 | `m53` → 曾改为 `nm1` | 最新 `runtime-nm5` | 改为 `runtime-nm5`（**锁屏卡死根因**，见 4.5） |
| uefi-sheng 子模块 | `submodules: recursive`（会拉 `Binaries`） | 只初始化 5 个：`Common/Mu`、`Common/Mu_OEM_Sample`、`Mu_Basecore`、`Silicium-ACPI`、`OpenSSL` | 去掉 recursive，只初始化同样 5 个（depth 1） |
| host tools | 缺 `brew tap/trust blacktop/tap`、未装 brew `python@3.13` | 有 | 已补齐（GitHub 同时用 `actions/setup-python@v5` 3.13） |
| VFR 并行 | 无保护 | build package 前给 `VfrCompile/GNUmakefile` 追加 `.NOTPARALLEL:` | 已加 |
| Data seed 缓存 | 只缓存 `.dbr`，无 `.json` | 缓存 `data-seed-v2-80g/{dbr,json}` | 改缓存目录布局，`.json` 一起缓存（无 json 时用 `--if-missing` 重扫） |
| 运行缓存目录 | `UniXNU/build/liuqin-runtime-cache` | `$CACHE_ROOT/{runtime-nm5,anisetted-deps,data-seed-v2-80g}` | GitHub 用 `UniXNU/build/unixnu-cache/...` |
| payload/bootimg | 分步 | 同一脚本内；`--unique-chip-id` 默认 `0x84750A0B0C0D0001` | 命令对齐；缓存目录对齐 |
| 产物 | bootimg + logs 两个 artifact | `cm-artifacts/{boot.img,*.json,logs/,SHA256SUMS.txt}` | GitHub 收集到 `cm-artifacts/` 并上传；保留 logs artifact |
| Xcode 26.3 兼容 fallback | `XNU_EXTRA_CFLAGS` 兜底 | 无 | 保留（仅在 clang 缺 `__ARM_ARCH_8_2__` 时生效；26.6 下 count=1 不触发） |
| runner 默认 | `macos-15` | `mac_mini_m2` + Xcode 26.6 | GitHub 默认改 `macos-26` |

### 3.2 GitHub Actions 构建结果（对齐后）

- run **53249058046**（`doc97-next` @ `0e6903e`，2027-01-02 04:36:26Z 创建，05:40:56Z 完成，约 64 分钟），**success**。
- 关键步骤耗时：
  - Select Xcode 26.6 + 清磁盘：约 4.5 分钟（会删掉 26.0–26.5 多余 Xcode）
  - 恢复缓存：**全部 miss**（见下）
  - Data seed + 绑定 UUID：04:47:10 → 04:49:42
  - **kernel/prelink：04:49:46 → 05:30:03（约 40 分钟，比 Codemagic 慢很多）**
  - EFI/固件：2.5 分钟；runtime+payload：8 分钟；boot.img：2 秒
- 产物：`boot.img` 185,606,144 B，SHA-256 `045886e7…`；`kernel.json` 2 missing / 27 stubbed（15 kexts）；`args 984 B`；`build-tag=liuqin-b98`。
- **坑：GitHub Actions 缓存按分支隔离**。旧缓存是在 `doc97-latest` / `doc97-lastlba-*` 等分支上生成的，`doc97-next` 首次运行完全看不到，日志里是 `Cache not found for input keys: ...`，所以 Data seed 重新生成（新随机 UUID `E05A5B85-C2F1-4233-A312-AC0B911CE2DB`），runtime/anisetted-deps 也全部重编。本次结束后才在 `doc97-next` 上保存了新的缓存。
- **坑：不同 CI 构建不可按哈希复现**。GitHub 与 Codemagic 同 commit 的 `payload.json` 里 `kernel_sha256`、`trust_cache_sha256`、`gpu_addon_sha256`、`adt_sha256`、`payload_sha256` 全不相同（但 kernel 映射同为 2 missing / 27 stubbed，args 同为 984 B）。所以不要拿两边 boot.img 哈希对比期望相等；Data seed UUID 也会因构建机重新生成 seed 而不同。

### 3.3 Codemagic 使用要点

- 正确 app：`6b388026b93de9d7e267c65d`（仓库 `hhyygg2009/UniXNU-liuqin-ipados27-8g128g`）；旧 app `6b387e89…` 绑的是旧 fork，不适用。
- API：
  - base 是 `https://codemagic.io/`（不是 `api.codemagic.io`，后者 404）；schema `https://codemagic.io/api/v3/schema/openapi.json`。
  - 认证 header：`x-auth-token: <token>`（账号设置 → API token）。
  - 启动：`POST /api/v3/apps/{app_id}/builds`，body `{"workflow_id":"liuqin-ipados27-full","branch":"doc97-next"}`。
  - 查询：`GET /api/v3/builds/{build_id}`、`GET /api/v3/builds/{build_id}/actions`；产物在 build 的 `artifacts[].short_lived_download_url`。
  - 新建 app：`POST /api/v3/teams/{team_id}/apps`，body `{"project_type":"other","provider":"github","repository_url":"https://github.com/hhyygg2009/UniXNU-liuqin-ipados27-8g128g"}`（要求 Codemagic GitHub App 已安装在该仓库）。
- 免费额度（2027-01 查官网）：个人免费版 250 分钟/月 macOS M2、1 并发、单次最长 120 分钟、缓存 3 GiB/构建、制品保留 30 天；超出 $0.095/分钟。
- 构建记录：
  - `6b388032b93de9d7e267c660`（`0e6903e`）：首发 20 分钟，success（含 runtime-nm5 首次构建、Data seed 首次生成）。
  - `6b3888dbe8b229d78996b65f`（`9efe08c`，last_lba 修正版）：13.5 分钟，success；缓存命中后 **Data seed UUID 保持 `7569C95D-…` 不变**。
- `codemagic.yaml` 已在仓库里与作者同步；改动请与 `.github/workflows/macos-build.yml` 一起维护。

## 4. 启动问题排查（关键坑）

### 4.1 “卡在 DarwinBoot 交接页”是假象

- 现象：启动后屏幕停在 UEFI 交接页（右下角可能没有绿色方块），看起来像卡在 XNU 之前。
- 原因：默认镜像**没有** `-v vc-text=1`；此时 XNU 其实已经在后台运行，只是在更后面的阶段（GPU/用户态）卡住，屏幕没有输出而已。
- 解决：调试时加 `-v vc-text=1 log=1`（或至少 `vc-text=1 log=1`）才能看到屏幕内核日志 / 用 `log=1` 让 BootLog（SHLOG）写盘；或者从 TWRP 用 `scripts/read-liuqin-log.py --adb --no-reboot` 拉 SHLOG。
- 注意 b98 的基础 args 已 984 B，见 4.4，不能直接同时在基础参数上叠加 `-v`、`log`、`data-reset`。

### 4.2 Xcode 26.3 的 fileset panic（必须用 26.6）

- Xcode 26.3 构建的 debug 镜像（`debug-2bf0fcc`）屏幕日志最终 panic：

  ```
  panic(cpu 0 caller 0xfffffff008acd5b00): fileset: original component called an unmapped kernel function from 0xfffffff008a41cac (x0 0xffffffff x1 0x0)
  MACF: Reboot
  ```

- `kernel.json` 对比：
  - Xcode 26.3：3 unresolved（含 IOPCIFamily 2 项）/ 45 kext、333 个 stub 项。
  - Xcode 26.6：2 unresolved（AppleARMWatchdogTimer、IOHIDFamily）/ 26 stubbed（旧 `5d35d16` 线）；本次 b98 是 2 missing / 27 stubbed / 15 kexts。
- 作者验证的是 26.6（2 / 26）。GitHub workflow 现在会**强制选择 Xcode 26.6**，找不到就失败，避免悄悄用 26.3 编出会 panic 的内核。

### 4.3 Data seed UUID 不匹配与 `data-reset=1`

- 现象（26.6 debug 首次启动）：

  ```
  NativeRamBlock: the persistent store holds no Data of this seed (header 1); kept, Data runs from the seed: use Install and boot to start it over
  apfs_fsync_internal_ext:14352: disk1s1 cluster push() failed with 16 on lba(269)
  disk1: device is not ready.
  ```

- 原因：boot.img 内嵌的 Data seed（`liuqin-data.dbr.json` 的 `uuid`）与 userdata 里现有 persistent Data store 的 seed UUID 不一致。每次换构建/换 CI 都可能是新的 UUID：
  - `0e6903e`（Codemagic 首构建）：`7569C95D-AC1A-40C0-B9EA-5B74C3162293`，dbr 1,192,064 B。
  - `0e6903e`（GitHub 对齐构建，doc97-next 分支首次无缓存）：`E05A5B85-C2F1-4233-A312-AC0B911CE2DB`，dbr 1,187,968 B。
  - `9efe08c`（Codemagic 第二次，缓存命中）：仍为 `7569C95D-…`。
- 解决：新 seed 第一次启动加 **`data-reset=1`**（一次性，会清 Data），之后必须用**不带 `data-reset`** 的镜像正常启动。不要把 `data-reset=1` 当日常参数。
- 检查方式：`python3 check_boot.py boot.img` 的 `data_seed.sha256` / `logical_gib`；或读产物里的 `liuqin-data.dbr.json`。
- 建议：固定用同一个构建器/同一份缓存出镜像，避免 seed UUID 漂移；跨构建器出镜像时先核对 seed UUID，不一致就用一次 reset。

### 4.4 kernel args 上限是 1000 B（不是 1024）

- UniXNU `scripts/unixnu/payload.py` 有硬限制：

  ```python
  # DarwinBoot copies the command line into a 1024-byte buffer and refuses a longer one.
  if len(line) > 1000:
      raise Error(f'the kernel command line is {len(line)} bytes; the limit is 1000')
  ```

- b98 默认 args 已经是 **984 B**，只剩 16 B 余量：
  - 加 `data-reset=1`：`test-cm-0e6903e-reset.img` = **997 B**（可用）。
  - 加 `vc-text=1 log=1`（不带 `-v`）：`test-cm-0e6903e-debug.img` = **1000 B**（刚好可用，未实测启动）。
  - 加 `-v vc-text=1 log=1 data-reset=1` 会超过 1000 B（约 1016 B），不可直接叠加；需要先 reset 一次，再用 debug 镜像（或临时去掉某个参数，但不推荐动 GPU/显示相关参数）。
- 离线改参：`python3 make_args_variant.py SRC DST "add args" "drop prefixes"`（用 `mcopy` 改 FAT 里的 `EFI/UniXNU/unixnu.toml`；当前为 Android boot v4 plain FAT32，无需重算 PONGFAT CRC）。
- README 里旧写的“1024-byte UEFI limit”需要按 1000 B 理解（见本次 README 更新）。

### 4.5 GPU runtime nm1 → nm5 与锁屏卡死

- 之前 b98（或者早期 2bf0fcc + 新内核）配 **旧 GPU runtime `nm1`** 时：系统能进 userland，但 `[gpu log]` 全 0、GPU 没有真正初始化；约 4–5 分钟后锁屏卡死并自动重启回 fastboot。
- SHLOG 证据：
  - `[gpu log]` 各项全 0（`CP/Metal startup=0` 等）。
  - `SpringBoard[30] caught waking the CPU 45021 times over ~203 seconds, averaging 220 wakes / second, violating a limit of 45000 wakes over 300 seconds.`（另一次 291 wakes/s）。
  - 没有 kernel panic 记录（是用户态/GPU 侧卡死）。
- 修复：GitHub workflow 的 runtime 缓存键由 `nm1` 改为 **`runtime-nm5`**（与 `document97` 最新 `codemagic.yaml` 一致），重新编译/缓存新 runtime；Codemagic 用 `runtime-nm5` 构建出的 b98 镜像实测不再卡死（见第 6 节）。
- 结论：**b98 内核必须配 nm5 runtime**；不要复用旧的 nm1/nmar 缓存。

### 4.6 `last_lba`：本机是 30491640，不是 30491642

- document97 默认 `board.toml`：`last_lba = 30491642`（`0x1D143FA`）。
- 本机 `fastboot getvar all` / GPT 实测：`partition-size:userdata = 0x1A72DF9000` → `first_lba 2758144` + 27,733,497 扇区 − 1 = **`last_lba = 30491640`**（`0x1D143F8`）。
- 影响：`log=1` 时 BootLog SHLOG 窗口取 userdata 末尾 8192 个 4 KiB 块。若 `last_lba=30491642`，窗口起点会变成 `30483451`，最后 2 个 4 KiB 块会写到 userdata 分区末尾之后（可能落到下一个分区）。
- 处理：`9efe08c` 把 `board.toml` 改为 `last_lba = 30491640` 并更新注释；Codemagic 第二次构建使用该提交，Data seed UUID 不变（`7569C95D-…`）。
- 注意：GitHub 对齐构建 `53249058046`（`0e6903e`）仍是旧 `last_lba=30491642`，**不要带 `log=1` 启动这个 GitHub 产物**；最终请用 Codemagic `9efe08c` 产物（或修好并重跑 GitHub workflow 后的新产物）。

### 4.7 旧 fork 仓库 / 错误 Codemagic app

见第 1 节和第 3.3 节。旧 fork 的 `liuqin-8g-128g` 分支与 Codemagic 配置是历史来源；旧的 `ci-watch-*.log` 等大文件也在旧仓库上游 main 里，不要与新仓库混用。

### 4.8 其他

- `SecurityLock::LockType: SOFTWARE_LOCK ... Lock Capsule Interface` 是 EDK2 `CapsuleRuntimeDxe` 的正常 `ExitBootServices` 钩子日志，不是错误。
- 旧 jcs66 Xcode 26.6 基线镜像（`51899174157` 的 boot.img）未再测试；b98+nm5 成功后已不需要它做对照。
- Codemagic 第一次构建前本机 `test-xcode266-debug.img`（无 data-reset）启动较慢但仍能进 userland；带 `data-reset=1` 时 USB 更快枚举（约 2 分 46 秒）。
- 使用 TWRP 拉 SHLOG：`fastboot reboot recovery` → `python3 scripts/read-liuqin-log.py --adb --no-reboot --out DIR`（只读 userdata 尾部；`--no-reboot` 留在 recovery）。

## 5. 真机验证方法（USB 调试）

本机工具：`/tmp/pmd` 里的 `pymobiledevice3 11.85.1`（`python3 -m venv /tmp/pmd && /tmp/pmd/bin/pip install -U pymobiledevice3`）；`usbmuxd` 为 systemd socket 激活（有 Apple USB 时自动起）。

已验证可用的操作：

```bash
# 1) 启动镜像（只读内存启动，不写分区）
fastboot boot builds/doc97-8g128g/test-cm-0e6903e-reset.img

# 2) 等 Apple USB 05ac:12ab 出现后，确认 usbmux 识别
/tmp/pmd/bin/pymobiledevice3 usbmux list
# -> iPad17,3 / iPadOS 27.0.1 / UDID e2ba4286840f21815698d90b61f92a0394935588

# 3) 配对（首次需要平板屏幕点“信任此电脑”）
/tmp/pmd/bin/pymobiledevice3 lockdown pair
# 可能看到 usbmuxd rejected the SavePairRecord request，但随后 lockdown info 能成功即可

# 4) 截图（iOS 17+ 会自动尝试 userspace tunnel）
/tmp/pmd/bin/pymobiledevice3 developer dvt screenshot /tmp/shot.png

# 5) 进程 / syslog
/tmp/pmd/bin/pymobiledevice3 processes ps
/tmp/pmd/bin/pymobiledevice3 syslog live
/tmp/pmd/bin/pymobiledevice3 crash ls
```

其他观察：

- 设备刚启动到锁屏前，配对窗口可能来不及点信任；等屏幕进到锁屏/设置界面后再配。
- 设备端 syslog 时间戳与主机可能相差一天（RTC/时区未同步），不影响判断。
- 屏幕内容在 DVT 截图的最上方有一条黑带（约 300 px），不确定是截图方式还是显示偏移，**未确认**；用户侧是否可见需另行确认。
- 使用 `pymobiledevice3` 时普通命令（`lockdown info`、`processes`、`syslog`）无需 root；`developer` 命令会自动走 userspace tunnel。

## 6. 本次构建产物与真机验证证据

### 6.1 构建

| 构建 | commit | 耗时 | boot.img SHA-256 | Data seed UUID（dbr 字节） | kernel.json | args |
| --- | --- | --- | --- | --- | --- | --- |
| Codemagic `6b388032b93de9d7e267c660` | `0e6903e` | 约 20 分钟（首构建） | `f12d64513c53245b4040d3a1bb23ae59229ff6d261208f86862b35bff21de5e4` | `7569C95D-AC1A-40C0-B9EA-5B74C3162293`（1,192,064 B） | 2 missing / 27 stubbed（15 kexts） | 984 B |
| Codemagic `6b3888dbe8b229d78996b65f` | `9efe08c`（last_lba 修正） | 约 13.5 分钟（缓存命中） | `8f127cab032f9f55c6d13246e7d3e833aa17ce39c6c3fd39776713569139637f` | `7569C95D-AC1A-40C0-B9EA-5B74C3162293`（1,192,064 B） | 2 missing / 27 stubbed（15 kexts） | 984 B |
| GitHub Actions `53249058046` | `0e6903e`（last_lba 仍 30491642） | 约 64 分钟 | `045886e7f57cc80ead938b99d3ed044b585aecd1b2cce43ae569e26766136da1` | `E05A5B85-C2F1-4233-A312-AC0B911CE2DB`（1,187,968 B） | 2 missing / 27 stubbed（15 kexts） | 984 B |

共同点：

- 两者 `build-tag=liuqin-b98`，args 里 `touch-fw=0`、`data-persist=2`、`platform-sleep=1`、`dpu-scanout=2`、`dpu-vblank=1`、`gpu-metal=1`、`gpu-addon=1`、`ci-mps=0`、`charge-blank-force=1` 等一致。
- `kernel.json`：`missing` = `AppleARMWatchdogTimer`（1）、`IOHIDFamily`（1）；`stubbed` 27 项 / 15 kext。
- **SLPI sensors seed 均为 absent**（见 7.2）。
- 构建非比特级可复现：两边同 commit 的 `payload.json` 里的 `kernel_sha256`、`trust_cache_sha256`、`gpu_addon_sha256`、`adt_sha256`、`payload_sha256`、`data_ramdisk_sha256` 都不同；不要用哈希对比。

本地留存的产物/证据（工作区 `builds/doc97-8g128g/`）：

- `cm-0e6903e/cm-artifacts/{boot.img,kernel.json,payload.json,liuqin-data.dbr.json,logs/,SHA256SUMS.txt}`
- `cm-0e6903e/evidence/{settings-screen.png,syslog-15s.log,settings-zh-1336.png}`
- `cm-9efe08c/cm-artifacts/...`
- `gh-53249058046/{boot.img,kernel.json,payload.json,liuqin-data.dbr.json,logs/...}`
- `test-cm-0e6903e-reset.img`（args 997 B，`data-reset=1`）
- `test-cm-0e6903e-debug.img`（args 1000 B，`vc-text=1 log=1`，**未上机验证**）

### 6.2 真机验证时间线（Codemagic `0e6903e` + 一次性 reset）

- 13:07:02 `fastboot boot test-cm-0e6903e-reset.img`（args 997 B，`data-reset=1`），设备从 fastboot 启动。
- 13:09:53 USB 枚举为 `05ac:12ab Apple, Inc. iPad`（启动约 2 分 46 秒）。
- 13:16 `pymobiledevice3 lockdown info` 成功；`developer dvt screenshot` 成功。
- 13:16 截图显示 iPadOS **设置 → 通用**界面；13:36 截图显示界面已切成中文、设置侧栏 + 加载转圈（说明用户触控操作正常）。
- 设备持续在线至 13:37+（超过 10 分钟，期间无锁屏卡死、无自动重启）；此前锁屏卡死通常在 4–5 分钟内发生。
- 15 秒 syslog：`SpringBoard`、`backboardd`、`bluetoothd`、`locationd` 等正常运行；**没有** `panic`、没有 `waking the CPU ... violating a limit`；`[gpu log]` 无法从 syslog 看（需要 `log=1` 的 SHLOG）。
- 进程列表：`SpringBoard`、`backboardd`、`Settings/Preferences`、`iconservicesagent`、`locationd` 等在运行。
- 设备侧崩溃列表观察：`ExcUserFault_Preferences-2027-01-02-133553.ips`（Settings/Preferences 崩溃）与 `JetsamEvent-2027-01-02-133211.ips`，尚未进一步分析。

**待做**：用 `cm-9efe08c/cm-artifacts/boot.img`（不带 reset）重启验证 final 镜像；因为 seed UUID 与当前 userdata 一致，预期无需 reset。若换用 GitHub `53249058046` 的 boot.img，则需要再 reset 一次（seed 不同），且其 `last_lba=30491642` 不适合 `log=1`。

## 7. 未解决问题 / 已知问题

### 7.1 设置图标显示不完整（部分条目图标空白）

- 现象：设置左侧/右侧约一半条目的图标为空（透明），两次截图一致。
  - 正常显示：飞行模式、通用、无障碍、墙纸、搜索、外观、显示与亮度、通知、Game Center、iCloud。
  - 空白：无线局域网、蓝牙、电池、多任务与手势、控制中心、相机、主屏幕与 App 资源库、声效、专注模式、屏幕使用时间、密码、隐私与安全。
- 已做的尝试（来自作者 b97/b98 提交，均已在 `0e6903e` 中）：
  - `4203b8b` / `ca20420`（liuqin-b97/b98）：把 `iconservicesagent` 的 `FORCE_SOFTWARE_RENDERER` 从 `1` 改为 `0`，`CI_ENABLE_METAL_GPU` 设 `0`（“Metal IconRendering + CPU CoreImage”）；同时 `scripts/stage-apple-auth-store.py` 改 `launchd plist`，`board.toml` 的 `[payload.runtime.launchd_job_environment."com.apple.iconservices.iconservicesagent"]` 写同样的环境变量。
  - `ca20420`：在 `apple-auth-store/anisetted/unixnu_anisetted.mm` 与 `patches/xnu-12377/liuqin-appsync-runtime.patch` 中增加一次性图标缓存清理（`/Library/Caches/com.apple.iconservices.store`、`/private/var/mobile/Library/Caches/com.apple.iconservices.store` 等，递归扫描 `/private/var/folders/.../C/com.apple.iconservices*`，并 kill `iconservicesd` / `iconservicesagent`），配合 payload 里的 `icon-cache-rebuilt-*` 标记强制重绘。
  - 历史背景：`package/BootWatchdogPolicy.c` 注释提到 `iconservicesagent also dies in CI::GLContext::init`，早期为规避让它崩曾设软件渲染，结果就是“56 px Settings 图标透明”；关闭它又会缺图标，所以 lite 策略仍保留它启用。
- 本次实测：b98 镜像（全新 Data）仍有一半左右图标空白；`iconservicesagent` 进程在跑，未出现在 crash 列表里；没有发现图标资源缺失的证据。**推测** 是 Metal/CI 渲染路径对部分图标仍产出透明图，或图标缓存/渲染时机有问题；需要继续抓 `iconservicesagent` 的实时日志（例如在设置界面切换分类时抓 `syslog live`/os_log）与排查 `CI::GLContext::init`。
- 另一个待查：`Preferences` 在 13:35:53 有一次 `ExcUserFault` 崩溃，13:32 有 Jetsam 记录，可能与设置页面加载/图标渲染相关，尚未分析。

### 7.2 加速度计 / 陀螺仪 / 自动旋转不可用（SLPI sensors seed 缺失）

- document97 的 README“已知待修复问题”写的是：**暂无陀螺仪驱动，旋转屏幕可用辅助触控**。本次实测与代码核对后，更准确的根因是 **构建缺少 SLPI 传感器 seed 文件**：
  - `scripts/build-liuqin-gop-display-27.py` 查找：
    - `LIUQIN_SENSORS_FS` 环境变量；
    - `DEVICE.parent/macvm-cache/liuqin-sensors-fs.zsf1`；
    - `DEVICE.parent/artifacts/liuqin-sensors-fs.zsf1`。
  - 本仓库/CI 机器上都没有这个文件，构建日志打印：

    ```
    SLPI sensors seed: absent (0 bytes)
    ```

  - 生成的 `SlpiSensorsFs.c` 中 `native_slpi_sensors_fs_size = 0`；`package/SlpiProbe.cpp` 的 FastRPC `apps_std` 初始化因此 `setNote("seed:", "missing")`。
  - `SlpiProbe.cpp` 本身设计是默认 `slpi=4`（完整 bring-up），启动 SLPI firmware（`slpi.mdt`，PAS 12），通过 GLINK + QRTR + FastRPC 连接 Qualcomm SSC，拉 accel 10 Hz + ambient light，并发现 gyro；`hal/LiuqinSensorsHID.c` 注入 `backboardd`，把 SLPI 采样包装成虚拟 HID（DeviceOrientation/Accelerometer/ALS）实现自动旋转（GPU shadow-rotation）。
  - 但没有 seed，SSC/传感器 PD 起不来 → 加速度计/陀螺仪没有数据 → **自动旋转、重力感应相关功能不可用**，与用户实测一致。
- 修复方向：
  1. 找到/生成 `liuqin-sensors-fs.zsf1`（jcs66 本机 `macvm-cache` 里的私有/本地产物；公开仓库里没有，`git log` 只有引入该查找逻辑的提交 `11e7e16`）。
  2. 把它提交进仓库（如 `artifacts/liuqin-sensors-fs.zsf1`）或在 CI 中下载/生成，并设置 `LIUQIN_SENSORS_FS`；重新构建 kernel/prelink + payload。
  3. 上机后验证 SHLOG 里 `[slpi]` 遥测（stage 33、accel 计数、SSC sensor mask bit 0/1/2）和实际旋转。
- 注意：`hal/LiuqinSensorsHID.c` / `LiuqinSensorsHID.dylib` 已打进镜像（boot.img 中能找到 `LiuqinSensorsHID.dylib` 字符串，`stage-apple-auth-store.py` 编译并注入），缺的只是传感器 seed/数据。

### 7.3 其他已知限制（来自 README，未在本次重新验证）

- OpenGL ES (`CAEAGLLayer`) 视频应用（VLC、哔哩哔哩移动端）有声音无画面（黑屏）。
- 文件 App“浏览”页在 `DesktopServicesPriv` 闪退。
- 无硬件 VPU2 视频硬解。
- 陀螺仪（见 7.2）。

## 8. 复现命令与检查清单

### 8.1 常用命令

```bash
# 构建（任选其一）
gh workflow run macos-build.yml -R hhyygg2009/UniXNU-liuqin-ipados27-8g128g \
  --ref doc97-next -f steps=full -f runner=macos-26

curl -X POST "https://codemagic.io/api/v3/apps/6b388026b93de9d7e267c65d/builds" \
  -H "x-auth-token: $CM_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"workflow_id":"liuqin-ipados27-full","branch":"doc97-next"}'

# 检查 boot.img（args 长度、seed、flags）
python3 check_boot.py boot.img

# 离线改 args（examples）
python3 make_args_variant.py boot.img boot-reset.img "data-reset=1" ""
python3 make_args_variant.py boot.img boot-debug.img "vc-text=1 log=1" ""

# 非破坏性启动
fastboot boot boot.img

# TWRP 拉 SHLOG（log=1 时）
fastboot reboot recovery
python3 scripts/read-liuqin-log.py --adb --no-reboot --out /tmp/shlog

# 等 Apple USB
lsusb | grep 05ac:12ab
```

### 8.2 下次构建/上机前检查

1. **Xcode 26.6**（不能 26.3）；`kernel.json` 期望 2 missing（AppleARMWatchdogTimer、IOHIDFamily）/ 约 26–27 stubbed。
2. **runtime-nm5**（不要旧 nm1）。
3. `board.toml`：`last_lba = 30491640`、`data_gib = 80`、`touch-fw = 0`、`build-tag = liuqin-b98`。
4. **kernel args ≤ 1000 B**（`payload.py` 硬限制）；默认 984 B。
5. 核对 boot.img 的 **Data seed UUID** 与 userdata 当前 seed；不一致则首次加一次 `data-reset=1`，之后必须去掉。
6. 核对 `liuqin-data.dbr.json`、`SHA256SUMS.txt`、上传的 `boot.img` 是同一份。
7. 只用 `fastboot boot`；不要 `fastboot flash boot_a/vendor_boot/uefi/xbl`，不要 `fastboot oem lock`。
8. 真实机验证顺序：USB 枚举（05ac:12ab）→ 稳定在线 >10 分钟 → 设置界面/触控 → USB 配对/截图/syslog → `log=1` 抓 SHLOG 看 `[gpu log]`/`[slpi]`。
9. 如需 `log=1`，确认 `last_lba` 已修正为 30491640（本文构建中 GitHub `0e6903e` 产物未修正，勿直接带 `log=1` 用）。

## 9. 参考

- `codemagic.yaml`（作者验证链路，位于仓库根目录；本仓库 `doc97-next` 与 `document97/main` 一致）
- `.github/workflows/macos-build.yml`（已按 `codemagic.yaml` 对齐）
- 提交 `ced8994`、`0e6903e`、`9efe08c`
- GitHub Actions run [53249058046](https://github.com/hhyygg2009/UniXNU-liuqin-ipados27-8g128g/actions/runs/53249058046)
- Codemagic builds `6b388032b93de9d7e267c660`、`6b3888dbe8b229d78996b65f`（app `6b388026b93de9d7e267c65d`）
- 历史文档：[build73-daily-driver.md](build73-daily-driver.md)
