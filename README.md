# App 上架页面

给 App Store 用的隐私政策 / 技术支持页，挂在 GitHub Pages 上。
App Store Connect 的「隐私政策 URL」「技术支持 URL」两个必填项指向这里。

## 地址

- 总入口 https://exechild.github.io/app-pages/
- 月月记 https://exechild.github.io/app-pages/yueyueji/  ·  .../yueyueji/support.html
- 日常集 https://exechild.github.io/app-pages/richang/  ·  .../richang/support.html

## 改完怎么发布

```bash
git add -A && git commit -m "更新页面" && git push
```

推上去等一两分钟 GitHub Pages 会自动重新发布。

## 注意

- 这两个 URL 审核时会被真的打开，**改域名或删仓库前先确认 App 已经不需要它们**
- 页面样式共用根目录的 `style.css`，深浅色都设了
