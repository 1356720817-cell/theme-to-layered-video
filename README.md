# 主题分层叙事视频 · Theme to Layered Video

从一个主题或一段参考片出发，制作由音乐带动画面的叙事短片。前景、主体、背景和文字可以分别运动，后续能单独替换一幅图、调整一句引文，或重新安排高潮前后的镜头。

最终交付包括 **MP4 成片、有声预览和可编辑的 Remotion 工程 ZIP**，附逐镜运镜说明、素材提示词与来源、配乐方案、确认记录和实际检查范围。可按需制作封面。

```text
使用 $theme-to-layered-video，做一条《一片茶叶如何走到杯中》的中文横屏短片。
从杯中舒展的茶叶倒叙到茶园，重点讲清采摘、制茶和冲泡。
先给我听实际配乐选段，再看茶叶遮挡镜头、转入山间晨雾的动效样片。
两项确认后再做全片，交付 MP4、可编辑工程和素材来源。
```

## 看一个真实案例

[《二十四节气》](assets/solar-terms-case/CASE.md) 用了 26 个镜头、44 张图像。开头先给冰面和一句没说完的话，约 1.27 秒才露出问题的后半句，约 2.67 秒再出现片名。想改这个节奏，可以对照 [分镜](assets/solar-terms-case/storyboard.md) 和 [镜头参数](assets/solar-terms-case/public/shots.json) 找到对应图层。

<img src="assets/benchmarks/hook-final.jpg" alt="二十四节气开场七帧，从冰面上的提问到片名和节气示意图" width="780">

[看 14 秒静音测试片](assets/validation/cinematic-engine-regression-14s-silent.mp4) · [查看逐镜配方](assets/benchmarks/shot-cards.json) · [对照 3:4 封面](assets/benchmarks/cover-ending-four-seasons-3x4.png) · [对照 4:3 封面](assets/benchmarks/cover-ending-four-seasons-4x3.png)

## 从主题到成片

只给主题也能开始。默认使用中文、16:9、1920×1080、30 fps，先按约 130 秒规划，以音乐驱动，不新增口播。确定实际音轨后再锁定片长。已有旁白时请提供音频，方便按真实语速安排镜头。

| 阶段 | 你可以提供 | 这一步看什么 |
| --- | --- | --- |
| 研究与分镜 | 受众、参考片、可信资料、必须讲清的问题 | 每镜传递什么信息，事实、引文和视觉演绎能否区分 |
| 音乐试听 | 可用的音频文件、期望的高潮位置、旁白 | 实际选段、音量、淡入淡出，以及覆盖高潮前后的有声预览 |
| 代表动效 | 风格参考、必须还原的物件或细节 | 原尺寸下的材质、前后遮挡、复杂切换和文字可读性 |
| 全片与验收 | 画幅、交付格式、需要的封面比例 | 最终编码文件、音轨比对、切点抽帧、工程能否重导出 |

默认先确认**配乐试听和代表动效样片**。可以指定先审文案、逐镜确认，或明确委托助手自主选择。记录与具体文件版本绑定，修改后只重新核对受影响的部分。详见 [确认与修订](references/approvals.md)。

### 进阶用法 · 只修一个镜头

```text
使用 $theme-to-layered-video 继续当前茶叶工程，先读取 production.json 和现有确认记录。
保留已确认的配乐、时长和节拍。只调整茶园切入茶杯的镜头，
让近处茶叶先掠过镜头，杯中倒影晚 6 帧显现，文字等倒影稳定后再入画。
给我看切点前后各 2 秒。另存新版，核对新旧音轨一致性并保留原版。
```

正常叙事镜头用各自的主体图。同一物件再次出现时重新构图，明确标注的片尾回顾可以复用。模板提供分层运动、轻摆、重音回弹、雨雪雾、引文和分屏结尾。特定题材的结构图、器物和数据可视化需要另行设计。

## 安装

在支持 Agent Skills 的环境中保留完整仓库结构。以下命令使用 PowerShell，优先读取 `CODEX_HOME`，否则安装到 `$HOME/.codex/skills`。

```powershell
$CodexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$Skill = Join-Path $CodexDir 'skills/theme-to-layered-video'
git clone https://github.com/1356720817-cell/theme-to-layered-video.git "$Skill"
python -m pip install Pillow
python -I -c "from PIL import Image"
node --version
ffmpeg -version
ffprobe -version
```

- 使用 Python 3 环境，建议 3.11。脚本以 `-I` 隔离模式运行，请确保当前解释器在该模式下也能导入 Pillow。
- 需要 npm 和符合 [模板版本范围](assets/starter/package.json) 的 Node.js，建议使用 Node.js 22.13 或更高的 22.x 版本。工程用 `npm ci` 按锁文件安装 Remotion。
- FFmpeg、ffprobe 需在 PATH 中。Remotion 渲染需要可用的浏览器，已有兼容的 Chrome 时可通过 `BROWSER_EXECUTABLE` 指定路径。新主题还需可用的图像生成能力或足够的独立图层素材。

### 初次使用 · 准备完整参考

按 [参考分析](references/reference-analysis.md) 对照 130 秒《文明之火》和 128 秒《二十四节气》。后者的 1080p 静音视觉版在仓库中分成三段。运行下面的脚本可得到一份可播放的完整文件。

```powershell
python -I "$Skill/scripts/prepare_benchmark.py"
```

当前脚本会按 [索引](assets/benchmarks/reference-index.json) **联网下载**三个分段，即使克隆目录已含分段文件。它逐段核对大小和 SHA-256，再拼接并校验整片。完整文件已存在且校验一致时会跳过下载。下载失败会清理本次临时文件。离线时可先查阅 [案例制作复盘](references/solar-terms-case.md)，注明尚未查看的内容。

### 快速预览案例

从上一步的 PowerShell 窗口运行。预览命令的数字是帧号。完整渲染会写入案例目录的 `outputs/master-silent.mp4`，重复运行前请保留需要的旧版。

```powershell
Push-Location "$Skill/assets/solar-terms-case"
npm ci
npm run lint
npm run preview -- 0 18 38 80
npm run render
Pop-Location
```

### 创建自己的工程

在打算存放项目的目录运行。输出目录 `tea-film` 必须尚不存在，初始化会创建**草稿**、空素材清单和确认记录。此时可以打开 Remotion Studio 查看工程结构。

```powershell
python -I "$Skill/scripts/init_project.py" --topic "一片茶叶如何走到杯中" --seconds 90 --output tea-film
Set-Location tea-film
npm ci
npm run dev
```

把研究与分镜落实到 `brief.md`、`public/project.json`、`public/shots.json` 和 `public/assets.json`。按 [数据约定](references/schema.md) 登记本期素材，按 [音乐制作](references/music.md) 处理试听。工程准备完成并记录真实确认后，在工程根目录执行以下步骤。

```powershell
python -I scripts/audit_project.py .
python -I scripts/production_gate.py check . --stage render
npm run render
npm run finish
python -I scripts/verify_media.py . --video outputs/final.mp4
python -I scripts/verify_audio.py . --video outputs/final.mp4
```

检查最终画面和声音，按 [验收要求](references/acceptance.md) 记录实际审阅，再运行交付检查和打包。将 `outputs/final.mp4` 与工程 ZIP 分开交付。打包脚本会保留已有压缩包，后续版本请换文件名。

```powershell
python -I scripts/production_gate.py check . --stage deliver --video outputs/final.mp4
python -I scripts/package_project.py . --video outputs/final.mp4 --output outputs/tea-film-v1.zip
```

## 验证范围与授权

- 仓库已有 [28 项行为测试](assets/validation/behavior-tests.json)，覆盖素材重复、透明度、音轨变更、高潮映射和过期确认等。可用 `python -I "$Skill/scripts/test_workflow.py" --report checks.json` 在本地重新运行。
- [14 秒集成测试](assets/validation/integration-tests.json) 记录了 1080p 渲染、解码、抽帧、音轨检查，以及在另一目录重导出后得到相同的文件哈希。该次重导出复用了已装依赖，未验证全新联网安装。测试不能代替新主题的事实核对、完整听审或用户验收。
- 《文明之火》由发布者声明已获公开再分发授权，参考文件合入了项目保存的独立音频。《二十四节气》案例使用静音 AAC 占位，不包含《浮光》商业母带。新项目应另选可用音乐，分别核对公开发布和商用权限。
- 仓库暂未指定统一开源许可证。使用代码、图片、字体或音频时请分别核对适用条件。

[技能入口](SKILL.md) · [详细制作规程](references/detailed-production.md) · [视觉规格](references/visual-bible.md) · [运镜与卡点](references/motion.md) · [历史制作记录](assets/production-history/CONTEXT.md)

---

[返回 Cx330 技能导航](https://github.com/1356720817-cell)
