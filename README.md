# final-exam

考试导向的一对一 AI 教学 Skill，适合已经学过课程但出现知识遗忘、不能直接刷真题的学生。它以恢复独立答题能力为目标，而不是简单地讲完教材。

## 核心功能

- 根据考试范围、历年试卷、目标分数与剩余时间制定复习计划。
- 结合考试价值和知识依赖划分复习优先级。
- 八步教学闭环：知识框架 → 基础原理 → 题型识别 → 通法与例题 → 基础练习 → 纠错复测 → 综合训练 → 专项检测。
- 根据学习表现调整难度，记录错题、待验证知识点和当前学习断点。
- 在同一会话中持续应用，直到用户明确停用。

适用科目包括高等数学、线性代数、编程、需要记忆和辨析的课程等；教学形式随科目调整。

## 安装

本仓库的 [SKILL.md](./SKILL.md) 是完整教学指令，不需要安装第三方依赖或额外配置 API Key。客户端本身仍需正常配置模型和访问权限。

### Codex（Windows PowerShell）

```powershell
$root = Join-Path $HOME ".codex\skills"
New-Item -ItemType Directory -Force $root | Out-Null
git clone https://github.com/8sikaizheng8/final-exam.git (Join-Path $root "final-exam")
```

开启新会话后，使用 `$final-exam` 引用技能（如未出现在技能列表中，请刷新或重启客户端）。

### DeepSeek Harness（DSH，Windows PowerShell）

```powershell
$root = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force $root | Out-Null
git clone https://github.com/8sikaizheng8/final-exam.git (Join-Path $root "final-exam")
```

DSH 支持共享的 `~/.agents/skills` 技能目录（需启用本地文件系统技能发现）。刷新技能目录后，在聊天中输入：

> 加载 final-exam Skill，并严格执行其中的教学流程。

### 不使用 Git 的安装方式

1. 在仓库页面点击 **Code → Download ZIP**。
2. 解压，将包含 `SKILL.md` 的文件夹重命名为 `final-exam`。
3. 将该文件夹放入上述相应技能目录。

请勿覆盖已有的同名技能，除非确认要更新它。

## 使用示例

**为获得更高的教学质量和复习精准度，建议使用者自行上传历年真题、答案及考试范围，让 AI 根据真实考情分析重点并制定针对性的教学计划。**

> $final-exam  
> 我还有十天参加高等数学期末考试，目标 90 分。前六天每天三小时学专项，最后四天做整卷。请先分析我的试卷和考试范围，然后带我逐个知识点复习。

停用时明确说：

> 停止引用 final exam

## 使用注意事项

Skill 不保证考试分数。AI 可能出错，应结合官方课程资料和答案核验；不同客户端的技能加载、上下文与进度保留机制可能存在差异。它不会自动在不同设备或不同聊天之间同步错题和学习进度。

## English summary

An exam-oriented AI tutoring skill for structured revision, question recognition, guided practice, error correction, and mastery assessment. Read the complete Chinese instructions in `SKILL.md`; the skill is designed for compatible agent clients, including Codex and DeepSeek Harness.
