# Skill Publish

将 Agent Skill 的代码入口、安装入口和版本说明对齐。

本仓库提供 **GitHub / ClawHub 双端发布流程说明**。ClawHub slug 由 SKILL.md 指定为 `skill-dual-publish`，与 GitHub 仓库名 `skill-publish` 不同。

## 获取流程

```sh
git clone https://github.com/spikesubingrui-design/skill-publish.git
```

阅读 SKILL.md 的检查清单、选项和失败处理。它引用的 `skill-publish-dual.sh`、配置文件及业务工作区 **不在此仓库**；克隆后不能直接执行该脚本。本次只依据源码纠正文档，未验证 ClawHub 当前可安装状态。

## 发布前需要什么

- 带 name、version、description 的 SKILL.md。
- 自己的 GitHub 和 ClawHub 登录状态。
- 发布脚本与默认配置，先预览范围再写入。
- 源码、安装入口与版本的发布后回读。

## 视频演示建议

展示一个合成技能如何整理发布清单，再回读实际仓库和安装入口。只有真实发布并回读通过才能说“双端发布完成”。

## 状态

2026-10-09 修复泛化介绍与错误安装 slug 说明；未补齐外部脚本，也未执行双端发布。

[MIT](LICENSE)
