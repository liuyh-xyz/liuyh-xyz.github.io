# 项目说明

静态个人学术主页,通过 GitHub Pages 部署。无构建步骤,HTML/CSS 原样发布。

## CSS 缓存穿透规则(重要)

每次修改 `stylesheet.css` 后,必须递增 `index.html` 中样式表链接的版本号:

```html
<link rel="stylesheet" type="text/css" href="stylesheet.css?v=2">
```

当前版本:`?v=4`

- 原因:论文缩略图的 `<img>` 标签虽然带有 `width="480"` 属性,但实际显示宽度(160px)仍由 CSS 控制。如果访客浏览器缓存了旧版 CSS 而加载了新版 HTML,图片会按 480px 宽渲染,撑破版面。
- 操作方法:每次改动 `stylesheet.css` 时,在同一次提交中把 `?v=N` 递增为 `?v=N+1`,并同步更新上面的"当前版本"。
