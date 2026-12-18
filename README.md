# 互动表盘工具包

用自带的几何图案试做表盘，再换成你有权使用的图片。按设备选择输出。

| 设备 | 输出与能力 | 使用指南 |
| --- | --- | --- |
| 小米手环 9 Pro（n67） | 336 × 480 的 Lua 互动工程，支持轻点切换、眨眼、心率触发和静态息屏显示。生成 `.bin` 另需兼容的打包器。 | [工程模板](templates/xiaomi-n67/) · [打包与验证](skills/interactive-watchface/references/xiaomi-n67.md) |
| Apple Watch | 为系统时间留白的 PNG。系统“照片”表盘负责换图，图片不含动画、心率交互或独立息屏画面。 | [照片导出与导入](apple-watch/README.md) |

[使用 AI 技能](skills/interactive-watchface/SKILL.md) · [其他设备适配](skills/interactive-watchface/references/device-adaptation.md) · [第三方许可](docs/THIRD_PARTY.md)

## 试做一个表盘

从 **Code → Download ZIP** 下载并解压完整仓库。在仓库根目录打开终端，使用 Python 3.10 或更高版本，建议先激活虚拟环境。

```sh
python -m pip install -r requirements.txt
```

### 小米手环

```sh
python scripts/create_project.py --output build/demo
python scripts/validate_project.py --project build/demo
```

打开 `build/demo/images/preview.png` 查看静态预览。工程保存在 `build/demo/`，再次生成时请选择新目录。

### Apple Watch

```sh
python apple-watch/examples/make_example.py
python apple-watch/export_photos.py --manifest apple-watch/examples/generated/photos.json --output build/apple
```

把 `build/apple/` 中的 PNG 存入配对 iPhone 的“照片”，在 Watch App 的“表盘图库”中选择“照片”，预览时间位置后添加。

## 进一步使用

<details>
<summary>安装 AI 技能并定位工具包</summary>

将 [interactive-watchface 文件夹](skills/interactive-watchface/) 复制到 AI 工具的技能目录，保留完整仓库。调用 `$interactive-watchface` 时提供仓库位置，或将 `WATCHFACE_KIT_ROOT` 设为仓库根目录。可在仓库根目录运行只读检查。

```sh
python skills/interactive-watchface/scripts/locate_kit.py --root .
```

> 使用 $interactive-watchface，为小米手环 9 Pro 做一个轻点换图的表盘。息屏时只保留花朵和时间，先给我看预览。

</details>

<details>
<summary>替换小米素材并打包</summary>

- 生成器读取[设备配置](profiles/xiaomi-band-9-pro.json)。可用 `--threshold` 调整触发阈值。首次生成时自动分配九位 ID，更新已有表盘时用 `--id` 沿用原 ID。
- 替换图片时保留 PNG 透明通道，核对 `asset-geometry.json` 与 `images/_lua/watchface/main.lua` 中的坐标。
- 仓库不附带编译器。准备有权使用的可执行打包器，将下方的 `./wf-tool` 换成它的路径。打包器需接受 `pack PROJECT OUTPUT n67`，支持原生息屏标志 `headerFlags=4` 和时钟数字左对齐 `align=1`。

```sh
python scripts/pack_xiaomi.py --project build/demo --output build/demo.bin --packer ./wf-tool
```

脚本先检查工程，再校验输出包。安装需另用适配该设备的工具，本项目不执行蓝牙写入或固件操作。

</details>

<details>
<summary>运行本地测试</summary>

```sh
python -m unittest discover -s tests -v
python -m unittest discover -s apple-watch/tests -v
```

已生成小米示例工程并安装 Lua 5.4 后，可检查点击、心率阈值、休眠唤醒和资源释放。

```sh
lua tests/lua/test_runtime.lua build/demo/images/_lua/watchface/main.lua
```

实际显示、传感器响应、耗电和固件兼容性仍需在目标设备上验证。其他设备目前仅提供适配指南。

</details>

## 许可

原创代码、技能说明和几何示例采用 [MIT 许可](LICENSE)。外部工具和导入素材各有授权要求。请将个人图片和成品包保存在仓库外。项目与 Apple、小米及 Google 无隶属关系。
