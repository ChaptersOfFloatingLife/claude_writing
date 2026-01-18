# 当 Skill Seekers 成为一个 skill

All we need is skills (and claude code)

Note：本文和 claude code 合作完成

## Skills 和 MCP

最近两个月，继 MCP 之后，Claude Code 的 Skills 机制也火起来了。简单说，Skills 就是给 AI 装上的"能力包"——想让它懂某个项目的文档？想让它会用某个 CLI 工具？扔个 Skill 给它就行。

跟 MCP（Model Context Protocol）比起来，Skills 最大的优势是**轻**：

- MCP 需要常驻 Server，每个工具定义约 50KB 上下文，如果包含很多工具，很快会占据非常多 context 空间，进而会削弱大模型的效果
- Skills 按需加载，10KB 左右，用完就走

这就好比，MCP 是把整套工具箱背身上，Skills 是需要啥拿啥。大多数时候，后者够用而且更灵活。

> 📸 **[截图位置1：MCP vs Skills 的使用对比]**

## 一个矛盾：Skill 工厂本身不是 Skill

[Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) 这个项目很有意思，专门把文档网站、GitHub 仓库、PDF 之类的东西转化成 Claude Skills。说白了就是个"Skill 工厂"。

但更有意思的是，**这个工厂本身在 cluade code 里面的使用，是以 MCP Server 的形式存在的。**

就像一家专门生产便携工具的公司，自己的生产线却固定在厂房里搬不走。技术上没毛病，但总觉得哪里不对劲——既然它能造 Skill，为啥不能把自己也 Skill 化呢？

## 自举：让生成器生成自己

"自举"（Bootstrapping）在计算机领域很常见：编译器用自己编译自己，包管理器用自己安装自己，这种递归结构优雅又高效。

Skill_Seekers 的自举方案也很直接：

1. **写个脚本**（`scripts/bootstrap_skill.sh`）
2. **让它分析自己的代码库**（uv sync → analyze codebase）
3. **加上操作指南头部**（`scripts/skill_header.md`，包含安装要求、命令表、快速开始）
4. **输出符合规范的 SKILL.md**

三行命令就搞定：

```bash
cd /path/to/skill-seekers
./scripts/bootstrap_skill.sh
cp -r output/skill-seekers ~/.claude/skills/
```

![自举过程示意图](./imgs/bootstrap-diagram.svg)

生成的 Skill 里有：

- **操作指南**：安装前提、命令参考表、快速开始示例
- **自动提取的技术文档**：代码模式、API 文档、实际案例

![demo](./imgs/bootstrap.png)


之后想用 Skill_Seekers 给其他项目生成 Skill 时，不用启动 MCP Server，可以直接在 Claude Code 里调：

```
"帮我针对这个文件夹生成一个 skills"
```

轻量、自然、即用即走。

以 huggingface smolagents 这个我们组合大模型来做复杂逻辑的库为例，看下效果：

直接使用文字进行调用：

![01](./imgs/demo_01.png)

claude code 会自动找寻这个 skill，并进行调用（如果 uv 环境有问题，它会尝试自助解决）
![02](./imgs/demo_02.png)

生成的 skill 内容示例
![03](./imgs/demo_03.png)

自动在 calude code 中进行了加载，我们之后可以使用这个 skill 来基于 smolagents 这个库进行更多研发：
![04](./imgs/demo_04.png)

## 从 PR 到合入：一次流畅的开源协作

提交 [PR #249](https://github.com/yusufkaraaslan/Skill_Seekers/pull/249) 之前，我做了些基本准备：

- 核心脚本和测试用例
- 手写的操作指南头部
- 顺手修了个发现的 bug（`codebase_scraper.py` 的 `AttributeError`）
- 确保不破坏原有 MCP 的使用方式

![pr1](./imgs/pr_01.png)

然后就是跨时区合作的好处，早上醒来后发现：

维护者 [@yusufkaraaslan](https://github.com/yusufkaraaslan) 不仅**当天就合入了 PR**，还在此基础上做了大量增强——改进了代码结构、完善了错误处理、增加了测试覆盖、优化了用户体验。

更牛的是，**当天就推送到了 v2.7.0 版本**，所有用户立马就能用上这个自举功能了。

![pr2](./imgs/pr_02.png)

![pr3](./imgs/pr_03.png)


## 自举带来的不只是技术，还有生态可能

这次贡献让我想到：**工具的形态决定了它的传播方式**。

MCP 和 Skill 的对比：

- **MCP**：强大但重型，适合深度集成，~50KB/工具，需要配置 server
- **Skill**：轻量灵活，按需加载，~10KB，直接复制目录就能用

当 Skill_Seekers 自己变成 Skill 后，使用场景一下就打开了：

1. 团队可以轻松分发"生成 Skill 的 Skill"
2. 开发者随时创建项目专属 Skill
3. 知识工程不再需要重型基础设施

更重要的是，**这种"生成器自举"的模式可以复制**。任何能生成结构化输出的工具，都可以考虑走这条路。

## 写在最后：开源的魅力

回顾这次贡献，几点感受：

**洞察矛盾比写代码更重要。** "Skill 工厂本身不是 Skill"这个矛盾一旦发现，解决方案就很自然了：整个过程全都是 claude code 来进行实现。

**好的维护者会让贡献者爽。** 不仅合入，还主动重构、完善测试、当天发版——这种体验会让人想持续贡献。

**自举是可组合系统的标志。** 当工具能生成自己，说明它的抽象层次已经足够成熟。

---

**项目地址**：https://github.com/yusufkaraaslan/Skill_Seekers
**相关 PR**：[#249 - Add bootstrap script](https://github.com/yusufkaraaslan/Skill_Seekers/pull/249)
**发布版本**：v2.7.0

**相关概念**：

- **MCP (Model Context Protocol)**：Claude 的能力扩展协议，以 Server 形式常驻运行
- **Skill**：Claude Code 的轻量化能力包，按需加载（~/.claude/skills/）
- **Bootstrapping**：用工具生成/编译自己的能力（如编译器自举）
