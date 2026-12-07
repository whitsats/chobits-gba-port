# Chobits ～只属于唧的人～ GBA 移植工程（Godot 4 · 安卓 / 桌面）

把 GBA 版《ちょびっツ ～アタシだけのヒト～》（AOCJ，`CHOBITS-MMV1`）汉化版的剧本 VM、日程养成、小游戏、CG 鉴赏与存档系统，
移植成一套 Godot 4.7.2 触控工程，桌面与安卓共用同一份场景树，安卓包名 `com.chobits.chii`。

本仓库只提供解码脚本、Godot 工程、运行期清单、测试与文档，**不含**日版 ROM、从 ROM 直采的贴图/音频、译稿全文与编译好的资源包。
完整构建需自备合法持有的 ROM 与 [GBA 汉化补丁](https://github.com/whitsats/chobits-gba-zh/releases/latest)，并按 [port/README](port/README.md) 重建 `port/assets`、`port/audio`。

[项目图文主页](https://whitsats.github.io/chobits-gba-port/) · [最新源码发布](https://github.com/whitsats/chobits-gba-port/releases/latest) · [GBA 原机简体中文汉化](https://github.com/whitsats/chobits-gba-zh)（[图文页](https://whitsats.github.io/chobits-gba-zh/)） · [PS2 → WebGAL / 安卓移植](https://whitsats.github.io/chobits-ps2-port/)

## 目录导览

| 想了解什么 | 入口 |
| --- | --- |
| 工程现状、产物指纹、真机验收清单 | [docs/gba-port-handoff.md](docs/gba-port-handoff.md) |
| 结局阈值、成长来源与 flag_18 出处 | [docs/ending-thresholds.md](docs/ending-thresholds.md) |
| 界面/日程/存档/音频/导出细节 | [port/README.md](port/README.md) |
| 十结局路线、边界用例与真机跑测 | [port/verify/](port/verify/)、[tools/qa/run_ending_routes.sh](tools/qa/run_ending_routes.sh) |
| VM 反汇编与数据编译 | [tools/port/](tools/port/) |

## 十结局验收口径

原版 10 个结局全部可达，判定条件取自 `port/data/event_vm.json` 里 10 个 END 块的 VM 比较指令：

- 阈值 `0x27` 是严格 `大于`（`cmp` + `ble` 分支），不是 `大于等于`；`0x24` `==`、`0x25` `!=`、`0x26` `<`，`0x28/0x29` 在原版是 stub。
- 属性成长有原版出处：Day2 日程事件 `vm_Event300` 的 `AddParam(0,2)`/`AddParam(0,1)` 各加知能，Day2–Day14 的 `vm_DailyTraining` 由移植层补齐三项 +5 或休息。
- `flag_18` 来自 `vm_Event017` R-function 节点 16 的原版 `SetEventFlag(18,1)`。

当前结果：`ENDING_ROUTES_OK (10/10)`，结局画廊 10/10，边界用例 32/32，`scene_checks` 18,516 条断言全绿。

## 当前产物

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `touch-shell-debug.apk` | 118,101,271 B | `5455e2b16cb80b5b863f5f333b19b490331ea31ac1ebe300d939fc6ac5ddc8dd` |
| `chobits_assets.pck` | 658,439,972 B | `2fd6e6a8db3f445a4d88cca8c97d710f4bc3f176db24fe603c839333c92f5d1d` |

APK 只含代码、场景、JSON 清单、63 条音频与图标；1,925 张贴图单独打成 PCK，运行时从应用私有外部目录挂载：

```bash
adb install -r touch-shell-debug.apk
adb push chobits_assets.pck /sdcard/Android/data/com.chobits.chii/files/
```

PCK 体积过大（658 MB）且属于 ROM 派生素材，不进 release 附件；按 [port/README 的「Android 导出」](port/README.md#android-导出apk-与贴图分离) 用自己的素材重建。

## 干净 clone 起步

```bash
git clone https://github.com/whitsats/chobits-gba-port.git
cd chobits-gba-port

export APPDATA="$PWD/.tmp/app_check"     # 每个探针用独立空 APPDATA，避免读到日常存档
mkdir -p "$APPDATA"
Godot=/path/to/Godot_v4.7.2-stable_win64_console.exe   # 换成你自己的 Godot 4.7.2

# 第一次必须先导入，生成 .godot/global_script_class_cache.cfg；
# 跳过这步，GameState 等 autoload 会因 class_name 未注册而在解析阶段失败。
"$Godot" --headless --path port --import
```

仓库不含 ROM 直采的贴图与音频，导入后上述结局相关探针仍可完整运行：资产缺失只写日志，不影响判定逻辑。
需要真实画面的套件（截图基线、`scene_checks` 的资产计数）要按 [port/README](port/README.md) 自建 `port/assets`、`port/audio`。

## 快速检验（无头）

```bash
# 十路线：一次跑完 10 个结局，并核对画廊 10/10 与边界 32/32
"$Godot" --headless --fixed-fps 60 --path port res://verify/device_routes.tscn -- --all-cases

# 十条独立路线，每条用自己的存档目录断言各自的结局
GODOT="$Godot" bash tools/qa/run_ending_routes.sh

# 静态可达性枚举（读 port/data/event_vm.json，不需要 ROM）
py -3 -B tools/port/ending_reachability.py

py -3 -m unittest discover -s tools/port/tests -v
py -3 -B tools/port/build_scenes.py --check
```

`tools/port/audit_ending_thresholds.py` 会把 `port/data/event_vm.json` 的结局叶子与 ROM 里的 Thumb 比较处理器对照，
需要在仓库根放一份日版 ROM（`0623_-_Chobits_-_Atashi_Dake_no_Hito_JP__64Mb.gba`，SHA-256 `443cd8ec…4591f`）；
ROM 不在时脚本直接报 `ROM not found` 退出，不降级成「只跑静态部分」。

## 仓库结构

```
port/          Godot 4.7.2 工程（触控外壳、VN、日程、小游戏、鉴赏、存档、探针）
  data/        VM 反汇编与编译产物（scenes.json、event_vm.json 等运行期清单）
  verify/      十路线、边界与真机跑测入口，截图工具
  tests/       断言套件
tools/port/    ROM 解码、场景编译、贴图合包、APK/PCK 校验、结局审计
tools/qa/     结局路线脚本（run_ending_routes.sh）与实机取证辅助
docs/         交接、结局阈值、验收报告
site/         GitHub Pages 图文页
```

## 已知边界

- 贴图与音频由 ROM 直采/重绘，不入库；`pack_assets.py`、`extract_rom_audio.py` 需自备 ROM 与授权素材。
- `S10` 音效在原版名称表里不存在，`AddChiParam*` 的 `PlaySound(10)` 标为 `rom_absent`。
- CG 鉴赏的「原版收藏 ID」未解出，按实际显示过的 CG 解锁，不伪造条件。
- 十路线与边界用例已在真机上复跑，结果与 PC 一致；画面细节仍建议人工过一遍。

## 版权与免责

仅供技术研究与学习交流。原版游戏文本、图像、语音与音乐版权归原著作权人所有；Godot 引擎遵循其 MIT 许可。
