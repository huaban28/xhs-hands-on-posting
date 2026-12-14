# Xiaohongshu Hands-On Posting — free Claude Code skill sample

**Test first, then post.** A free sample skill from Petalworks that turns
your AI agent into a disciplined Xiaohongshu （小红书 / rednote) drafting
partner: real hands-on test → one copyable takeaway → diary-voice draft →
human review → manual publish.

Why: AI-news reposts get two-digit views. Experience posts with a real
test, a real number, and an honest caveat get saved and shared. This
skill encodes the workflow we use for every post.

## What it does

- Forces a real test before drafting, with recorded numbers and friction
- Picks the takeaway （干货） first, then wraps it in a short diary story
- Title ≤20 chars, outcome/number up front, searchable words
- Kills AI-flavored writing (selling-point lists, aphorism endings)
- Compliance-first: **draft only, never auto-publish**, no external links
  in the body, de-identified screenshots, honest persona

## Install

Copy the skill folder into your Claude Code skills directory:

```bash
cp -r xhs-hands-on-posting ~/.claude/skills/
```

Then ask your agent: "Draft a Xiaohongshu post about X — here's my test
record: …" and it follows the workflow and checklist.

## Safety

This skill never publishes, likes, comments, or automates the platform.
You review the draft and post it yourself in your own session. That is
deliberate: auto-publishing tools get accounts flagged.

## License

MIT. Free sample — a fuller creator pack (Bilibili, cover racing,
series planning, comment FAQ) is in the works from Petalworks.

---

# 小红书先真测再发 — 免费 Claude Code 技能样本

**先真测，再发帖。** Petalworks 的免费样本技能：让你的 AI agent 按
规矩帮你起草小红书帖子——真上手测试 → 一个能抄走的干货 → 日记体
短文 → 人工审 → 手动发。

为什么：搬运 AI 新闻只有两位数浏览。带真实测试、真实数字、真实
踩坑的体验帖才有人收藏转发。这套流程就是我们每篇在用的。

## 它做什么

- 发帖前强制真测，记录数字和踩坑
- 先定干货，再套日记叙事
- 标题 ≤20 字，数字/结果打头，用搜索硬通货
- 去 AI 味：不要卖点排比、不要金句升华
- 合规优先：**只起草、永不自动发布**，正文无外链，截图脱敏，
  人设诚实

## 安装

把技能文件夹拷进 Claude Code 技能目录：

```bash
cp -r xhs-hands-on-posting ~/.claude/skills/
```

然后对 agent 说：「帮我起草一篇小红书，测的是 X，实测记录是…」，
它会按流程和清单出稿。

## 安全

本技能不发布、不点赞、不评论、不做任何平台自动化。草稿由你审、
由你自己在登录会话里发。这是故意的：自动发布工具会害账号被风控。

## 许可

MIT。免费样本——更完整的创作者包（B站、封面赛马、系列规划、
评论 FAQ）Petalworks 正在做。


## Waitlist

Want launch/update news? [Join the waitlist](https://petalworks.pages.dev/waitlist/?product=other&source=github-free-skill-sample) — one welcome email, then only real news. No spam, unsubscribe anytime.
