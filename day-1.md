## 晨间计划

## 评论
- [ ] 查看 [github 博客](https://github.blog/) 获取主题创意。
- [ ]了解 [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] 将我的第一篇博客文章转换为实际的网页。
Convert an image or video from dark mode to light mode using [ffmpeg](https://www.ffmpeg.org)

```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
```
