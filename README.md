# ink-dot-design（墨点）

一个 Claude Code 设计技能：超大墨黑标题后跟一个强调色圆点，白底平面、灰黑两级文字、点线分隔。适合移动端的内容型产品。

## 安装

```bash
git clone https://github.com/championwang00/ink-dot-design ~/.claude/skills/ink-dot-design
```

之后说「用墨点风格做」，或输入 `/ink-dot-design`。

## 内容

规则在 `SKILL.md`，令牌、组件规格、常见走偏、SwiftUI 最小实现和来源说明在 `references/`。

## 使用前知道

- `SKILL.md` 开头引用了两个流程类技能 `divergent-design` 和 `design-feedback-judge`，不在本仓库里，没有就跳过。
- SwiftUI 示例没有单独编译过，部分规则还没有画面验收，范围见 `references/source.md`。
