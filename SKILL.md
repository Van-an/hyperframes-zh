---
name: hyperframes-zh
description: "用网页写视频（HyperFrames 中文版）。在原版基础上加了一条：做年会、团建、毕业这类合影相册视频时，照片内容完整优先于画面铺满——不许为了填屏把照片边缘的人裁掉。"
license: Apache-2.0
---

# HyperFrames 中文版（hyperframes-zh）

原版 `heygen-com/hyperframes`（109,895 星，Apache-2.0）：HTML + CSS + GSAP 写一条时间轴，`hyperframes render` 逐帧渲染成 MP4。

原版解决的是「怎么写视频」，没规定「照片该不该裁」。中文版补那一句。

## 照片保护规则（做含照片的视频时优先执行）

适用于：年会回顾、团建纪念、毕业相册、退休纪念、婚礼相册——凡是有真人的合影。

1. **主照片必须完整显示，禁止为铺满屏幕裁剪原图。**
2. 照片比例和画面比例不一致时：
   - 前景：等比例完整显示原图（contain）；
   - 背景：同一张照片放大、模糊、压暗后铺满；或用协调的纯色 / 渐变背景。
3. 主照片不做会切掉边缘的推近动画（Ken Burns 只能用在背景层）。
4. 标题、字幕、装饰不遮住主照片。
5. 每张照片稳定展示 ≥ 1.5 秒（不要在淡入淡出里就开始下一张）。
6. 素材张数 × 每张时长 > 总时长时，先提醒用户，不要靠闪现或漏图凑时长。

## 怎么写

```css
.slide { display: grid; place-items: center; background-size: cover; background-position: center; }
.slide img { max-width: 100%; max-height: 100%; width: auto; height: auto; object-fit: contain; }
```

- 背景层：同图 `filter: blur(28px) brightness(.45)`，`transform: scale(1.12)`。
- 前景层：`object-fit: contain; max-width:100%; max-height:100%`，居中。
- 竖图放进横屏时，前景允许占满高度（`height: 100%`），左右由背景填。

## 交付前自检

- [ ] 每张原图四边都在画面里（没有被裁）
- [ ] 每张至少 1.5 秒不淡入淡出
- [ ] 标题没压到人
- [ ] 没有为了凑时长漏图 / 闪现

## 边界

- 宣传海报式的「满屏铺满」是对的选择，不要拿这条规则去管海报。
- 这条规则会牺牲一点画面饱满度，换来「人都在」。
