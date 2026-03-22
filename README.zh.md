[English](./README.md)

# super-format

基于 ffmpeg 的 Claude Code 媒体处理技能。用自然语言对视频、音频和图片进行转换、裁剪、压缩、加水印、批量处理等操作。

## 前置条件

需要先安装 ffmpeg：

| 平台 | 安装命令 |
|------|---------|
| macOS | `brew install ffmpeg` |
| Ubuntu/Debian | `sudo apt install ffmpeg` |
| Windows | `winget install ffmpeg` |

## 安装

```bash
/super-format install
```

或手动将 `skills/super-format/` 目录复制到 Claude Code 的 skills 文件夹中。

## 命令

### `/super-format`

入口命令，展示可用操作并路由到对应子命令。

### `/super-format video`

处理视频文件。

| 操作 | 功能 | 必填参数 |
|------|------|---------|
| `convert` | 格式/编码转换 | 输入文件、输出格式 |
| `trim` | 按时间范围裁剪 | 输入文件、开始时间、结束时间 |
| `compress` | 压缩文件大小 | 输入文件 |
| `watermark` | 叠加图片水印 | 输入文件、水印图片 |
| `subtitle` | 嵌入字幕 | 输入文件、`.srt` 字幕文件 |
| `extract-audio` | 提取音频 | 输入文件 |
| `batch` | 批量处理多个文件 | 目录或文件列表、操作名 |

**示例：**

```
/super-format video convert input.mp4 output.avi
/super-format video trim input.mp4 00:00:30 00:01:00
/super-format video compress input.mp4
/super-format video extract-audio input.mp4
/super-format video watermark input.mp4 logo.png
```

### `/super-format audio`

处理音频文件。

| 操作 | 功能 | 必填参数 |
|------|------|---------|
| `convert` | 格式转换 | 输入文件、输出格式 |
| `trim` | 按时间范围裁剪 | 输入文件、开始时间、结束时间 |
| `volume` | 调整音量 | 输入文件、音量倍数 |
| `batch` | 批量处理多个文件 | 目录或文件列表、操作名 |

**示例：**

```
/super-format audio convert input.wav output.mp3
/super-format audio trim input.mp3 00:00:30 00:02:00
/super-format audio volume input.mp3 2.0
```

### `/super-format image`

处理图片文件。

| 操作 | 功能 | 必填参数 |
|------|------|---------|
| `convert` | 格式转换 | 输入文件、输出格式 |
| `resize` | 缩放到目标宽度 | 输入文件、宽度（高度自动计算） |
| `rotate` | 旋转 90°、180° 或 270° | 输入文件、角度 |
| `watermark` | 叠加图片水印 | 输入文件、水印图片 |
| `batch` | 批量处理多个文件 | 目录或文件列表、操作名 |

**示例：**

```
/super-format image convert input.png output.jpg
/super-format image resize input.jpg 800
/super-format image rotate input.jpg 90
/super-format image watermark input.jpg logo.png
```

## 工作流程

每条命令都遵循统一的 6 步流程：

1. **检测 ffmpeg** — 执行前先验证 ffmpeg 是否已安装
2. **解析请求** — 识别操作类型、输入文件和参数
3. **询问缺失信息** — 仅询问必填参数，可选参数使用默认值
4. **预览命令** — 展示完整的 ffmpeg 命令并请求确认
5. **执行** — 运行命令并显示输出
6. **报告** — 显示输出文件名和文件大小

## 支持的格式

| 媒体类型 | 格式 |
|---------|------|
| 视频 | mp4, avi, mkv, mov, wmv, flv, webm, 3gp |
| 音频 | mp3, wav, aac, ogg, flac, m4a |
| 图片 | jpg, png, bmp, gif, tif, webp, ico |

## 作者

**luoquanquan** — luo_quanquan@163.com
