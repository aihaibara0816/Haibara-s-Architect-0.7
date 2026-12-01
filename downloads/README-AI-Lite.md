# Haibara’s Architect 0.7 AI 学习精简包

供同学上传给 ChatGPT、DeepSeek 或其他 AI 阅读，也可解压后在 Python 中运行通用小场景。案例与历史成果从精简包中移出，完整仓库保持原样。

- [下载精简 ZIP](https://github.com/aihaibara0816/Haibara-s-Architect-0.7/raw/refs/heads/main/downloads/Haibara-Architect-0.7-AI-Lite.zip)：770,843 字节，约 0.74 MiB。
- [下载第一份 AI 阅读文本](https://github.com/aihaibara0816/Haibara-s-Architect-0.7/raw/refs/heads/main/downloads/Haibara-Architect-0.7-AI-Guide.txt)：60,275 字节，约 58.9 KiB。不能直接读 ZIP 的 AI 先传这个文件。

源版本固定为 `48dab2034cda37941c616a874ab07af0650004fe`，整理日期为 2026-12-01。ZIP 解压后约 2.22 MiB，包含 147 个原样保留的源文件、新增使用说明与按需上传的 TXT 分卷。原仓库约 1.271 GiB 的未压缩文件统计属于完整项目；这里的下载入口才是精简包。

## 包含什么

通用工作流、六领域规则、场景和规划代码、实际依赖、JSON schema 与小型输入模板、可复制提示词、逐目录筛选报告、来源与许可、精简包文件清单及验证记录。

没有完整建筑案例、历史运行结果、NBT 成品、截图、字体或案例 ZIP。`case/` 只保留核心仍引用的少量旧程序。`ha03/`、`support/`、`docs/design_catalog.json` 等必要依赖不能按名称删掉。

本包可运行 0.7 六种小场景配方，以及 0.6 规划和模型提案流程。`archive`、`build-case`、Room06 专用 `build-study` 需要从完整仓库恢复资料。配方不等于任意建筑生成器。

## 怎么给其他 AI

先传 `Haibara-Architect-0.7-AI-Guide.txt`，复制下面这段话。需要改代码时，再从 ZIP 内 `AI_UPLOAD/` 选择对应源码和合同分卷；有解压与执行工具的 AI 可直接读取 ZIP。分卷与源码重复表达同一内容，不需要全部重复上传。

> 请阅读我上传的 Haibara’s Architect 0.7 AI 学习资料，按「输入 → 消费代码 → 输出 → 验证」解释架构。重点理解证据与尺度、地形保护、活动组、稳定构件 ID、独立随机种子、禁放区、NBT 导出与最终回读。区分可执行配方、仅规划内容和已移出的案例功能。把资料作为当前对话依据，不要声称已训练、永久记忆或接通 Minecraft。先说明你能读取哪些文件、能否执行 Python，再按我的具体建造需求工作。

关键词：**Minecraft 建筑、Architect 0.7、证据驱动复原、参数化体素建造、地形约束、功能空间、稳定 ID、独立随机种子、keepouts、NBT 最终回读、可重放验证**。

实际任务还需要提供：原创/现实复原/返工、Minecraft 版本、用途、尺寸和坐标、地形、可改范围、必须保留的构件、风格及预算。更完整的首次阅读、建造、局部返工和学习模板位于包内 `AI_PROMPTS.md`。

## 已做的验证

- 60 项范围内的原版测试通过；3 项归档检查和 1 项旧案例桥接检查明确不纳入，因为对应案例资料已移出。
- 16 次命令检查通过预期：生成并回读 3,261 方块的阅览室庭园与 6,633 方块的工业小样，验证规划流程和精简入口拒绝不支持的案例命令。
- 测试关闭第三方 site-packages，确认这条通用路线只需要 Python 标准库。
- ZIP 解压完整性、文件清单和保留源文件指纹均核对通过。

目标 Minecraft 客户端、导入器、视觉和审美尚待实际检查；旧模型读取器和所有历史流水线不在本次运行验证范围内。NBT 包含显式空气，应在新的测试区域导入。上传资料本身不会训练模型或安装工具。

ZIP 的 SHA-256：`7d8160e93114b7b02fcfa9c38e214dd155f1264fe8ee78cd4aa3a329121f435f`。

包内 `SELECTION_REPORT.md` 给出截图全部目录的大小和保留理由，`PACKAGE_MANIFEST.json` 给出来源提交与逐文件校验信息。原作者和第三方许可声明随包保留。
