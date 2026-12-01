# 安装与兼容性

官方文档核验日期：**2026-11-27**。本项目使用同一套标准技能文件，不需要额外安装 Python、Node.js 或 MCP 服务。文件读取、联网核验和 Word/PDF 生成使用所在平台已有能力；安装技能本身不会赋予这些权限。

仓库：[jingyue625-droid/cscse-field-review](https://github.com/jingyue625-droid/cscse-field-review)。技能源目录为 `skills/cscse-field-review/`；独立安装包为仓库中的 `dist/cscse-field-review-v0.1.1.zip`。下载该文件时使用 GitHub 文件页面的下载按钮。GitHub 的“Download ZIP”下载的是整个仓库，不能直接当作单个技能包上传。

## 兼容性记录

| 平台 | 官方文档确认的入口 | 本项目安装实测 | 行为试用 |
|---|---|---|---|
| Codex | Skill Installer 支持从其他仓库安装技能 | 未执行 | 以项目验收记录为准；不等同安装验证 |
| Claude Code | 个人或项目的 skills 文件夹 | 未执行 | 未执行 |
| WorkBuddy | 技能页面上传本地技能包 | 未执行 | 未执行 |
| 千问办公（QwenWork） | GitHub 来源安装、上传文件或本地 skills 文件夹 | 未执行 | 未执行 |

“文档兼容”表示安装方式和文件结构有官方依据，不能替代具体客户端版本上的安装与使用测试。应用版本、企业管理策略和账户能力可能影响可用入口。标准依据见 [Agent Skills 规范](https://agentskills.io/specification)。

## Codex

向 Codex 发送下面的安装请求：

```text
$skill-installer 请从 GitHub 仓库 jingyue625-droid/cscse-field-review 的 main 分支，
安装 skills/cscse-field-review 目录中的技能。
来源：https://github.com/jingyue625-droid/cscse-field-review/tree/main/skills/cscse-field-review
```

安装后发送：

```text
$cscse-field-review 帮我准备学历认证的专业领域材料。请先检查我提供的文件夹和现有认证情况。
```

如未显示新技能，重启 Codex 后检查。当前官方文档的个人技能发现目录为 `~/.agents/skills/`；优先让安装器按当前环境处理路径。本项目提供独立技能，尚未提交 OpenAI 插件目录。[官方 OpenAI 文档：Build skills](https://learn.chatgpt.com/docs/build-skills)

## Claude Code

1. 解压独立技能包，得到包含 `SKILL.md` 的 `cscse-field-review` 文件夹。
2. 将这个完整文件夹复制到个人目录 `~/.claude/skills/`，最终路径应为 `~/.claude/skills/cscse-field-review/SKILL.md`。只希望当前项目可用时，改放到项目的 `.claude/skills/`。
3. 在 Claude Code 输入 `/cscse-field-review`，或直接描述认证材料整理需求。未显示时尝试 `/reload-skills`，或重新启动会话。

这里说明的是 Claude Code 本地会话；Cowork 和云端会话不会直接读取电脑上的个人 skills 目录。[Claude Code 官方技能文档](https://code.claude.com/docs/en/skills)

## WorkBuddy

1. 下载独立技能 ZIP。
2. 打开左侧“专家·技能·连接器”，选择“技能”页签。
3. 选择“添加技能 → 上传技能”，上传本地技能包。
4. 导入后在“已安装”中检查技能，并在对话里指名使用 `cscse-field-review`。

WorkBuddy 的对话安装入口仅承诺安装技能市场中的技能；本项目自行分发的包使用上传入口。官方结构示例采用一个技能文件夹，内含 `SKILL.md` 和辅助目录，本项目按该结构打包；具体客户端导入仍待实测。[WorkBuddy 技能使用指南](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)、[技能结构说明](https://open.workbuddy.cn/docs/skill)

## 千问办公（QwenWork）

推荐向千问办公发送：

```text
请从下面的 GitHub 来源安装 cscse-field-review：
https://github.com/jingyue625-droid/cscse-field-review/tree/main/skills/cscse-field-review
将该子目录的完整内容放到 ~/.qwenworkcn/skills/cscse-field-review/，
保持 SKILL.md 与辅助文件的相对目录结构。
```

也可以解压独立技能包，在“扩展 → 技能 → 安装技能”中上传 `SKILL.md` 及辅助文件；若界面不能保留辅助目录，使用上述 GitHub 安装方式，或将完整技能文件夹放入官方目录 `~/.qwenworkcn/skills/`。

安装后输入 `/` 选择技能，或发送“使用 cscse-field-review 帮我准备认证材料”。以上依据针对千问办公，不适用于名称相近的千问 AI 开发平台。[千问办公官方技能文档](https://help.aliyun.com/zh/qwenwork/skills-3)

## 开始使用与排查

安装后可用同一段提示词启动：

```text
使用 cscse-field-review 帮我准备留服专业领域相关材料。
我的学历层次是【本科／硕士／博士】，已有材料位于【我授权读取的文件夹】。
我希望申请的表述是【名称；未确定也可以】。
请基于真实材料核对办理情形，完成精简材料包；需要确认的事实在过程中问我。
```

- 应用看不到材料：打开或授权具体材料文件夹；云端会话仅能处理当前环境可访问的材料。技能不能绕过系统权限。
- 只显示入口、缺少模板：确认安装的是整个技能文件夹，未遗漏 `references/`、`assets/` 等辅助目录，也未多套一层仓库文件夹。
- 不能联网：可以先整理个人材料，官方办理要求和学科目录必须标记待核验，不写成已查证。
- 不能生成 Word/PDF：先交付可编辑正文，说明尚未完成文件生成和版式核验。
- 升级技能：先备份自己修改过的技能文件，再导入新版本；申请人的材料和输出应保存在独立私人目录，不放在技能安装目录中。

请勿在公开 Issue、安装截图或兼容性反馈中附上身份证件、认证书、成绩单等个人材料。反馈安装问题只需提供平台版本、操作系统、安装方式和已遮盖个人信息的报错。
