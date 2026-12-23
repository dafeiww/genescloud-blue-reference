# 派森诺基因云蓝白配色规范

版本 1.0  ·  用于链接2蓝白配色参考页

## 核心色板

| 名称 | CSS 变量 | HEX | 建议用途 |
| --- | --- | --- | --- |
| 品牌蓝 | `--gc-brand-blue` | `#4A90E2` | 主按钮、选中态、主链接、重点图形 |
| 深品牌蓝 | `--gc-brand-blue-dark` | `#3B7BD6` | 按钮悬停、强调文字、图标 |
| 浅品牌蓝 | `--gc-brand-blue-light` | `#EAF3FF` | 浅色标签、提示区、引用背景 |
| 科研青 | `--gc-accent-cyan` | `#67C9D8` | 图形线条、辅助强调、数据视觉 |
| 科研绿 | `--gc-accent-green` | `#65C7A5` | 成功状态、辅助点缀、流程节点 |
| 柔和橙 | `--gc-accent-orange` | `#F4B45F` | 少量提醒、插画点缀、次级强调 |
| 页面底色 | `--gc-page-bg` | `#F7FAFE` | 页面整体背景 |
| 卡片白 | `--gc-surface` | `#FFFFFF` | 卡片、导航、弹窗 |
| 柔和卡片底 | `--gc-surface-soft` | `#F5F9FF` | 次级卡片、输入区域、步骤背景 |
| 分割线 | `--gc-border` | `#DCE8F5` | 边框、分割线、表格线 |
| 主文字 | `--gc-text-primary` | `#243447` | 标题、正文、主要信息 |
| 次文字 | `--gc-text-secondary` | `#5B6B7A` | 说明、辅助信息、时间 |
| 深蓝底 | `--gc-deep-blue` | `#203B5C` | 页脚、深色信息区 |

## 组件使用

- 主按钮使用 `#4A90E2`，悬停使用 `#3B7BD6`。
- 次按钮使用白底、`#DCE8F5` 边框和 `#3B7BD6` 文字。
- 选中标签使用 `#4A90E2` 填充和白色文字。
- 页面底色使用 `#F7FAFE`，卡片保持白色。
- 正文使用 `#243447`，辅助说明使用 `#5B6B7A`。
- 橙色只做小面积点缀，避免替代品牌蓝。

## CSS 变量

直接引用同目录下的 `color-tokens.css`。

```css
.button-primary {
  background: var(--gc-brand-blue);
  color: #FFFFFF;
}

.button-primary:hover {
  background: var(--gc-brand-blue-dark);
}

.page {
  background: var(--gc-page-bg);
  color: var(--gc-text-primary);
}
```

## 禁用颜色

链接2原来的棕色、米黄色和橙棕色不再作为主色使用。已有插画中的暖色可以保留少量细节，但界面按钮、导航、标题强调应统一使用品牌蓝体系。
