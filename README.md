# 水彩鱼缸 · Watercolor Aquarium

一个纯静态的水彩风格动态鱼缸。所有鱼、水草与背景都是用 AI 生成的水彩素材，页面用 Canvas 实时驱动：鱼群游动、气泡上浮、水面波光、点击撒食。

## 页面结构

```
index.html          单页，HTML + CSS + JS 全内联
assets/bg.jpg       水彩水下背景（1600×900）
assets/fish-koi.png 锦鲤（透明底，560px）
assets/fish-gold.png 金鱼（透明底，560px）
assets/fish-blue.png 小蓝鱼（透明底，560px）
assets/plant.png    水草（透明底，560px）
```

## 实现要点

- **尺寸与性能**：Canvas 按 `devicePixelRatio` 缩放（上限 2 倍），光柱预先渲染到离屏 canvas，避免每帧做 `filter: blur`。
- **水彩质感**：背景图 + 多层线性渐变叠色 + 柔和光柱（`soft-light` 混合）+ 四周暗角，模拟水彩纸与颜料沉积。
- **游动**：每条鱼有独立的尺寸、速度、摆动相位；越界后从另一侧游回，垂直方向做正弦漂移，并按方向轻微倾转。
- **交互**：点击或触摸投放 3–5 粒鱼食，最近的鱼会加速游过去吃掉，同时生成扩散的水纹。
- **移动端**：`touchstart/touchmove` 阻止默认行为，禁用双击缩放，视口锁定不缩放。

## 素材来源

背景与鱼、水草均由 AI 生成（水彩风格提示词），生成后统一转成 PNG、缩放到 560px 长边、压缩体积，整站资源约 900 KB。

## 发布

托管在 GitHub Pages，源为 `main` 分支根目录：

https://qq601407388.github.io/watercolor-aquarium/

## 更新

```bash
git add -A && git commit -m "tune: 调整鱼群密度" && git push
```

约一分钟后线上自动更新。
