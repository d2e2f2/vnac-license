# VNAC-1.2 file headers · 文件头示例

[English guide](README.md) · [中文指南](README.zh-CN.md) · [Template permissions / 模板使用许可](NOTICE)

Use these headers only on files you have the right to license under VNAC-1.2. Choose one block for your language. The first gives the SPDX identifier alone. The second adds a short notice on its own line so tools can parse the identifier.

仅在你有权按 VNAC-1.2 授权的文件中使用。按语言选择一个代码块即可。第一种是单行标准版，第二种是两行立场版。把声明单独放一行，便于工具解析 SPDX 标识。

## Python, Shell, Ruby, PowerShell

```sh
# SPDX-License-Identifier: LicenseRef-VNAC-1.2
```

```sh
# SPDX-License-Identifier: LicenseRef-VNAC-1.2
# No Anthropic. No Claude. No Claude Code.
```

## JavaScript, TypeScript, C, C++, Java, Rust, Go

```js
// SPDX-License-Identifier: LicenseRef-VNAC-1.2
```

```js
// SPDX-License-Identifier: LicenseRef-VNAC-1.2
// No Anthropic. No Claude. No Claude Code.
```

## CSS

```css
/* SPDX-License-Identifier: LicenseRef-VNAC-1.2 */
```

```css
/* SPDX-License-Identifier: LicenseRef-VNAC-1.2 */
/* No Anthropic. No Claude. No Claude Code. */
```

## HTML, Markdown, XML

```html
<!-- SPDX-License-Identifier: LicenseRef-VNAC-1.2 -->
```

```html
<!-- SPDX-License-Identifier: LicenseRef-VNAC-1.2 -->
<!-- No Anthropic. No Claude. No Claude Code. -->
```

## Placement and distribution · 放置与分发

Place the header near the top, after any required opening lines such as a shebang, encoding declaration, XML declaration or Markdown front matter. Strict JSON does not allow comments. For those files, document the license in an accompanying file.

文件头放在靠前的位置。如果文件开头有必须置顶的内容，如 shebang、编码声明、XML 声明或 Markdown 元数据块，请在它们之后添加文件头。严格 JSON 不支持注释，请在随附文件中说明许可。

When distributing the work, follow [Section 5](../../LICENSE). Include the full VNAC-1.2 text in your project's `LICENSE`, keep existing copyright, attribution and third-party notices, and identify your changes and their authors.

分发作品时请遵守[第 5 条](../../LICENSE)。在项目的 `LICENSE` 中附上完整的 VNAC-1.2 许可文本，保留原有版权、署名和第三方声明，并注明改动及作者。
