---
name: article-to-webpage
description: 将文章转换为网页HTML格式
license: Complete terms in LICENSE.txt
---

# 将文章转换为网页

将文章内容转换为适合网页展示的 HTML 格式。

## 转换要求

### HTML 结构
- 使用语义化 HTML5 标签（`<header>`, `<main>`, `<article>`, `<section>`, `<footer>`）
- 响应式设计基础，包含 viewport meta 标签
- 样式表头内联，便于单文件部署

### 内容格式
- 标题：使用 `<h1>` 至 `<h4>` 层级
- 段落：`<p>` 标签
- 列表：`<ul>`, `<ol>`, `<li>`
- 强调：`<strong>`, `<em>`
- 代码：`<pre>`, `<code>`

### 样式要求
- 基础响应式布局（移动端适配）
- 舒适的排版（行高、字间距、段落间距）
- 中性色系（白底黑字，灰色辅助）
- 链接：下划线或悬停效果
- 阅读友好字体（-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif）

## 输出格式

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[文章标题]</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            line-height: 1.8;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            color: #333;
        }
        h1, h2, h3 { color: #111; }
        a { color: #0066cc; text-decoration: none; }
        a:hover { text-decoration: underline; }
        code { background: #f4f4f4; padding: 2px 4px; border-radius: 3px; }
        pre { background: #f4f4f4; padding: 15px; border-radius: 5px; overflow-x: auto; }
    </style>
</head>
<body>
    <header>
        <h1>[文章标题]</h1>
    </header>
    <main>
        <article>
            [文章内容]
        </article>
    </main>
</body>
</html>
```

## 转换流程

1. 分析原文结构，识别标题层级和内容区块
2. 确定主要内容，排除无关信息（如导航、广告）
3. 转换标题为 HTML 标题标签
4. 转换段落为 `<p>` 标签
5. 转换列表为 `<ul>` 或 `<ol>`
6. 添加适当的语义化标签（`<section>` 分隔不同部分）
7. 应用统一样式
8. 验证 HTML 格式正确性
