# Muse 热舞短片导演 · Muse Hot Dance Director

把一张参考图 + 一句话想法，变成一条能直接生成的 10 秒竖屏热舞视频。

这套模板来自连续多日的真实生产与抽帧复盘：同一套构图与锚点规则，产出了网球服、女团风、复古迪斯科、街头银灰发、千禧耳机等一系列成片，在抖音收获数万粉丝、十几万点赞。

**核心原则：构图先于动作，锚点先于颜值，验收先于发布。**

## 方法速览

- **规格锁死**：10.0 秒 / 9:16 / 24fps / 1 倍速，参考图 = 第 0 帧
- **构图锁死**：固定低机位三脚架，头顶画高 28%，鞋尖 90%，微屈膝不深蹲，结尾走近一小步头脚完整入画
- **锚点锁死**：发型、服装、配饰、妆容、鞋子五项逐项核对参考图，每段原样重复
- **节拍时间轴**：0–2 秒钩子，约 5 秒扭身回眸高潮，9.2 秒定格收尾当封面
- **手机直出质感**：写缺点不写形容词——噪点、动态模糊、毛孔碎发，禁止塑料磨皮
- **抽帧验收**：开场、高潮、走近段、结尾逐帧核对，偏差按名字报告

## 安装

```bash
git clone https://github.com/jiajinchen211320-alt/muse-hot-dance-director.git \
  ~/workspace/custom-skills/muse-hot-dance-director
```

其他支持 Agent Skills 的工具把仓库放进 skills 目录即可，入口 `SKILL.md`。

## 用法

> 用热舞导演 skill，参考图是这张，帮我写一条 126 BPM 的网球服强卡点。

交付：完整提示词 + 验收清单 + 已知风险提示。

## 文件结构

```
├── SKILL.md                        # 技能本体
├── skill.yaml                      # Muse 技能描述
├── references/failure-log.md       # 翻车实录：每条规则背后的真实失败
├── templates/dance-prompt-template.md
├── examples/clip-log.md            # 成片记录
└── scripts/extract_frames.py       # 抽帧验收脚本
```

## License

MIT
