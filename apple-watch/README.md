# Apple Watch 照片表盘

[返回互动表盘工具包](../README.md) · [默认画布配置](profiles/apple-watch-photo-generic.json) · [技能说明](../skills/interactive-watchface/references/apple-watch.md)

把本地静态图片等比缩放，保留可见内容，并为系统时间留白。工具在本地输出 PNG、使用说明和导出报告。

## 导出自己的图片

在仓库根目录运行，使用 Python 3.10 或更高版本。将 `portrait.png` 替换为你有权使用的图片路径。多张图片可在 `--input` 后依次列出，每次最多 24 张。

```sh
python -m pip install -r apple-watch/requirements.txt
python apple-watch/export_photos.py --input portrait.png --output build/photos
```

没有现成图片时，可先试用[首页的几何示例](../README.md#apple-watch)。输出文件默认不会被覆盖。再次导出时请换目录，或确认后加 `--overwrite`。

## 在手表上使用

1. 将 `build/photos/` 中的 PNG 保存到配对 iPhone 的“照片”。
2. 在 Watch App 中打开“表盘图库”，选“照片”并添加图片。
3. 预览时间位置、缩放和圆角边缘，按需要调整后添加表盘。

只选一张可以固定画面。多张照片由系统控制换图，无法指定严格的点击顺序。PNG 不带动画、心率触发或独立息屏画面。工具不转换小米 `.bin`，也不生成 `.watchface`。

## 进阶设置

<details>
<summary>调整尺寸、留白和背景</summary>

默认的 1000 × 1250 画布适合先试排。请根据实际设备预览校准时间区和可见边缘。以下参数演示如何将顶部留白调整到画布高度的 30%。

```sh
python apple-watch/export_photos.py --input portrait.png --output build/custom \
  --width 1080 --height 1320 --top-safe-fraction 0.30 \
  --bottom-safe-fraction 0.07 --padding-fraction 0.09 \
  --background-top '#ECE4F3' --background-bottom '#A68EBB'
```

- `--profile` 可指定修改后的配置文件。命令行参数优先。
- 默认只裁掉完全透明的外围空白。用 `--no-trim-transparent` 可保留整张图的原始画布。
- `--watch-model` 和 `--watchos-version` 只记录机型与系统版本。工具不会据此推断屏幕尺寸。

</details>

<details>
<summary>用 JSON 清单组合多个图层</summary>

将示例保存为 `photos.json`。请按清单中的相对路径准备图片，或改为自己的本地文件。工具拒绝网络地址。

```json
{
  "photos": [
    {"name": "portrait", "source": "art/portrait.png"},
    {
      "name": "layered",
      "canvas": [400, 500],
      "layers": [
        {"file": "art/decor.png", "x": 0, "y": 0, "opacity": 0.5},
        {"file": "art/person.png", "x": 35, "y": 30}
      ],
      "background_top": "#171320",
      "background_bottom": "#292032"
    }
  ]
}
```

```sh
python apple-watch/export_photos.py --manifest photos.json --output build/layered
```

整图使用 `source`，多图层使用 `canvas` 和 `layers`。坐标以原画布为准，任何图层超出边界都会报错。每张照片可以单独设置留白、背景和透明边处理。

</details>

## 分享前检查

导出图不复制原图 EXIF。用 `--input` 时，输出文件名会沿用原图名称，报告也会记录输出文件名和机型设置。分享前请确认文件名、图中内容和报告都适合公开。原图中的时间、文字和数据不会自动删除。请另行确认图片使用和分发权限。

参考 Apple 的[“照片”表盘说明](https://support.apple.com/zh-cn/guide/watch/apd501eb33b3/watchos)和[表盘共享文档](https://developer.apple.com/documentation/clockkit/sharing-an-apple-watch-face)。菜单和取景效果可能随系统版本变化。
