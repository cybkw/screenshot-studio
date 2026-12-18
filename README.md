# 截图整理台 · Screenshot Studio

把多张截图按顺序拼成一张长图。分享前，可以用实色遮住隐私信息，再用箭头或矩形框标出重点。图片在浏览器里处理，导入、编辑和导出都可以离线完成。

## 立即使用

1. [下载 ZIP](https://github.com/cybkw/screenshot-studio/archive/refs/heads/main.zip) 并解压。
2. 用较新版本的 Chrome、Edge、Firefox 或 Safari 打开 `index.html`。页面自带示例截图，可以先试一下。
3. 点击「添加截图」、把图片拖进页面，或直接粘贴剪贴板里的截图。首次导入会替换示例截图。
4. 在队列里长按并拖动截图调整顺序，点击一张截图即可添加实色遮盖、箭头或矩形框。
5. 切换到「长图预览」检查成品，在「成品设置」里选择宽度、间距、底色和格式，最后点击「导出长图」。

整个项目只有一个应用文件。双击打开即可使用，无需安装依赖、构建或启动服务器。

## 图片格式和尺寸

- 支持导入 PNG、JPEG、WebP、GIF、BMP 和 AVIF，实际可读取的格式取决于浏览器。导出支持 PNG 和 JPG。
- 一次最多整理 30 张图片。原图总像素上限为 4,800 万，单张原图最长边不超过 16,000 像素。
- 导出宽度可选 720、1080、1440 像素或队列中最宽原图的宽度。超出导出尺寸上限时，应用会等比缩小成品。

## 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 撤销 | `Ctrl + Z` / `⌘ + Z` |
| 重做 | `Ctrl + Shift + Z` / `⌘ + Shift + Z` |
| 移动已聚焦的队列卡片 | `Alt + ↑` / `Alt + ↓` |
| 取消当前绘制或拖动 | `Esc` |

## 离线处理

导入的图片和编辑状态只保存在当前页面的内存中。刷新或关闭页面前，请先导出需要保留的长图。实色遮盖和标注都会合成到导出的图片中，原始文件保持原样。

## 开发与贡献

```bash
git clone https://github.com/cybkw/screenshot-studio.git
cd screenshot-studio
```

在浏览器中打开 `index.html` 即可预览。本项目使用原生 HTML、CSS、JavaScript 和 Canvas，界面和图片处理都在这个文件中。遇到问题或有建议，欢迎提交 [Issue](https://github.com/cybkw/screenshot-studio/issues) 或 [Pull Request](https://github.com/cybkw/screenshot-studio/pulls)。

## 许可证

项目以 [MIT 许可证](LICENSE) 开源。
