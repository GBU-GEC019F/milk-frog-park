# 奶蛙乐园：午夜奶片

**Milk Frog Park: Midnight Milk Candy**

第一人称、温馨又惊悚的 3D 迷宫游戏。在废弃的「奶蛙乐园」中收集 24 片奶片，保持意识，躲避奶蛙，再从安全出口离开。

**[立即在线试玩（GitHub Pages）](https://gbu-gec019f.github.io/milk-frog-park/)**

本项目为 vibe coding五里香小组的额外课程项目，以 HTML、CSS、JavaScript 和 Three.js 实现。此公开发布快照基于原项目提交 `ca83d6d`，包含完整游戏运行源码、第三方运行依赖、游戏资源及制作说明。

## 游戏规则与演示

- 收集 8 片奶片解锁地图；收集 16 片解锁 SHIFT 冲刺；收集 24 片后启用安全出口。
- 意识值随时间下降，可通过拾取龙奶恢复。注意躲避追逐中的奶蛙。
- 从主菜单进入「演示模式 / DEMO」，可观看真实游戏脚本自动游玩至通关。

| 操作 | 按键 |
|---|---|
| 移动 / 转动视角 | WASD（或方向键）/ 鼠标 |
| 冲刺（解锁后） | SHIFT |
| 跳跃 / 互动 | 空格 / E |
| 第一 / 第三人称 | V |
| 手电筒 / 静音 | F / M |
| 暂停 | ESC |

桌面键鼠浏览器运行。点击游戏画面后可锁定鼠标。

## 离线运行

在项目根目录中运行（Python 3）：

```bash
python serve.py 8000
```

访问 `http://127.0.0.1:8000/`。Windows 也可运行 `run_game.bat`。项目包含 Three.js 与资源文件，无构建步骤、无后端、无需外部 CDN。

## 源码与资源

- `index.html`、`styles.css`：主菜单、HUD、游戏界面。
- `src/`：地图、角色、追逐逻辑、玩家控制、音频、剧情、演示模式。
- `vendor/`：Three.js r160、GLTFLoader、BufferGeometryUtils。
- `assets/`：游戏模型及音频；`tools/gen_audio.py` 是音频制作脚本。
- [音频制作说明](docs/AUDIO.md)、[贴图说明](docs/TEXTURES.md)、[测试记录](docs/QA.md)。

## 素材来源与致谢

| 资源 | 来源与说明 |
|---|---|
| Three.js r160、GLTFLoader、BufferGeometryUtils | [Three.js](https://github.com/mrdoob/three.js)，[MIT 许可](vendor/LICENSE) |
| 场景、几何、实时光照、Canvas 贴图、游戏逻辑 | 小组制作 |
| 奶蛙静态模型 | 组员提供的低多边形模型 |
| 音乐、环境音、音效及旁白 | 本组程序化合成及 Windows OneCore TTS |
| 追击人声 `frog_voice_1` | 组员提供的网络人声素材（Bilibili 裁剪） |
| 奶龙 / 奶蛙形象及原有 MP3 | 网络迷因同人素材，来源及原始制作记录见音频说明 |

本组将上述资源整合为可玩的 3D 迷宫游戏，完成地图与游戏机制、追逐 AI、意识与收集系统、片头剧情、演示模式、界面和测试。原有 AI 编码与素材生成辅助使用 DeepSeek Harness，本次公开发布与 README 整理由 Codex 辅助。

## 小组贡献（Contributors）

| 贡献者             | 角色 / 实际工作 |
| --------------- | --------- |
| `147258369-cwb` | 原项目仓库所有者：上传初始 3D 浏览器游戏文件，并负责本仓库的发布协调（包括此前 GitHub Pages 发布）。 |
| `xiaole1173`    | 项目主要开发与维护：完成 3D 恐怖迷宫核心玩法、场景与灯光、奶蛙追逐 AI、片头运镜、演示模式、音频接入、实机问题修复，以及测试与交接文档整理。 |
| `wangzz887412-code`| 项目开发与测试：游戏手感打磨：灵敏度滑条、跳跃、视角跳跃修复、小地图奶片同步；用组员提供的奶龙 GLB 模型替换程序化奶蛙       |
| `ROBOHEAD020`   | 新增奶龙音效，替换玩家被抓后的音效播放逻辑 |
| `jacksonorjoker` | 实现意识值（SAN）与龙奶系统：意识值实时衰减、低意识幻觉、龙奶拾取与恢复、冷却及失败判定。 |

---

## 预览

| 主菜单 | 游玩画面 |
| --- | --- |
| ![主菜单](docs/screenshots/menu.jpg) | ![游玩](docs/screenshots/play.jpg) |

## 已知限制

- 仅面向桌面键鼠玩家；移动端和手柄未适配。
- 模型采用静态网格与程序化动画；软件渲染或低性能设备可能降低帧率。
- 需通过 HTTP 服务器打开，直接以 `file://` 打开入口可能被浏览器阻止。
