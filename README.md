# hyperframes-zh · 年会照片别把人裁了

原版：[`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes)（109,895 星，Apache-2.0）——用 HTML / CSS / GSAP 写时间轴，`npx hyperframes render` 逐帧渲染成 MP4。

原版解决「怎么写视频」，没规定「照片该不该裁」。中文版补这一句。

## 实测（2026-12-18，8 张年会照片，24 秒，1920×1080）

同一个模型、同一句需求、同一份脚手架，只换技能文件：

| 模型 | 装原版技能 | 装中文版技能 |
|---|---|---|
| Gemini 4 | **8 个镜头里 3 个铺满裁边**，标题压在照片上 | **8 个全部整张显示**，两侧模糊背景 |
| GPT-6.3 | 0 裁边 | 0 裁边（本来就没裁） |

GPT-6.3 两版都把照片完整显示，这条规矩对它没用上——所以本技能是「对会裁的模型有用」，不是万能。

## 改了什么

一条原则：**照片内容完整优先于画面铺满。**

1. 主照片完整显示，不为铺满而裁剪原图；
2. 比例不合：前景 `contain`，背景用同一张图放大 + 模糊 + 压暗；
3. 推近动画只给背景层；
4. 标题 / 字幕不压主照片；
5. 每张稳定展示 ≥ 1.5 秒；
6. 素材太多不够分时长，先提醒，不靠闪现或漏图凑。

CSS 就两行关键：

```css
.slide .bg-img { object-fit: cover; filter: blur(28px) brightness(.42); transform: scale(1.12); }
.slide .photo-stage img { object-fit: contain; max-width: 100%; max-height: 100%; }
```

## 安装（有两个坑）

- `npx hyperframes init` 会顺手克隆 skills，仓库 1.1 万个文件，国内 5 分钟就超时。**跳过 skills 克隆**（`--skip-skills`），或者单独装 `npx skills add heygen-com/hyperframes` 时给它 `SKILLS_CLONE_TIMEOUT_MS=600000`。
- 首次 render 会下载 `chrome-headless-shell`（约 150MB），网慢能卡十分钟。**把浏览器指到本机 Edge**：`HYPERFRAMES_BROWSER_PATH="C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"`，秒过。
- 不想装，就用官方网页版 Studio（免费，浏览器里跑）。

## 边界

- 只测了「8 张照片的 24 秒回顾片」，只跑了 2 个模型各 1 次。
- 「满屏铺满」做海报是对的，别拿这条规则去管海报。
- 标题不压照片这条，中文版也没百分之百做到（标题仍在左下角，只是落在模糊背景区域）。

## 许可

Apache-2.0，沿用原版。原版作者 HeyGen。
