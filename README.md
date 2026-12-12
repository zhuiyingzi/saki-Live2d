# 绫濑沙季 · 盛夏海滩 Live2D 角色包（Saki Ayase · Summer Beach）

<p align="center">
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=zhuiyingzi/saki-Live2d">
    <img src="https://img.shields.io/badge/▶%20一键在线试玩-LangCore%20Live2D%20Studio-7C6AE6?style=for-the-badge" alt="一键在线试玩" />
  </a>
  <img src="https://img.shields.io/badge/Protocol-?pkg=zhuiyingzi%2Fsaki--Live2d-2E7EF7?style=for-the-badge" alt="?pkg= Protocol" />
  <img src="https://img.shields.io/badge/Parts-48%20Native%20RGBA-10B981?style=for-the-badge" alt="48 Parts" />
  <img src="https://img.shields.io/badge/License-CC--BY--NC--ND--4.0-64748B?style=for-the-badge" alt="License" />
</p>

基于 **[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)** 官方去中心化 `?pkg=owner/repo` 扩展包协议打包的 **《义妹生活》绫濑沙季（盛夏海滩泳装）** 48 层零 SDK WebGL2 Live2D 角色包。无需克隆源码或重新部署，点击下方链接即可在官方 Studio 中秒级远程加载、交互与面捕。

- **在线直接体验**：https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=zhuiyingzi/saki-Live2d
- **扩展中心手动导入**：在 Studio 扩展中心输入 `zhuiyingzi/saki-Live2d` 即可一键加载并切换主角

---

## 动态预览

<p align="center">
  <img src="./docs/saki/saki-preview.gif" alt="绫濑沙季 48 层 Live2D 实时动态预览" width="84%" />
</p>

### 30 秒 1080p 高清配乐演示视频

- **高清演示视频（1080p / 30fps / 含 BGM 配乐）**：[`docs/saki/saki-live2d-showcase.mp4`](./docs/saki/saki-live2d-showcase.mp4)（点击进入页面即可播放或下载，完整展示标准待机、大幅度偏航转头与 Physics3 双马尾/薄纱物理、开心大笑、星星眼鼓嘴、48 层 WebGL2 网格线框、暗色主题与 ARKit 52 隐私点云面捕）

---

## 实机截图预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/saki/saki-neutral.jpg" alt="标准待机与 48 层拆件工作台" width="100%" /><br/>
      <sub><strong>标准待机工作台</strong> — 48 层独立拆件检视、紫晶果冻眼与自然呼吸</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/saki/saki-starry-pout.jpg" alt="星星眼鼓嘴与头身倾斜" width="100%" /><br/>
      <sub><strong>星星眼 + 鼓嘴表情</strong> — 歪头联动香槟金双马尾与海沫薄纱物理</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/saki/saki-wireframe.jpg" alt="WebGL2 网格线框" width="100%" /><br/>
      <sub><strong>WebGL2 4×4 贝塞尔网格线框</strong> — 48 层精细网格拓扑与零穿帮边缘</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/saki/saki-dark-privacy.jpg" alt="暗色主题与隐私点云面捕" width="100%" /><br/>
      <sub><strong>暗色主题 + 隐私面捕</strong> — 本地 MediaPipe ARKit 52 捕捉点云</sub>
    </td>
  </tr>
</table>

---

## 角色包亮点

- **48 层原生透明 RGBA 精细拆件**（`864 × 1152` 像素对齐）：完整拆分后发、香槟金双马尾 + 珍珠发圈、分层前发/侧发、海星发夹、独立双臂、荷叶边泳衣上装与海沫渐变薄纱裙摆。
- **7 层紫晶果冻眼 + 精修眼型**：独立眼白 Stencil 蒙版、紫晶渐变虹膜、主副高光果冻晃动、星星眼叠加层、完整上睫毛/双眼皮与微笑闭眼，定制 `eyeGaze` 视线追踪参数，大角度看侧边零眼球穿帮。
- **6 层 AIUEO + 鼓嘴口腔系统**：平滑支持自然微笑、开心大笑与鼓嘴表情，联动麦克风口型与 ARKit 52 面捕。
- **大幅转头与物理防分离精修**：
  - 双耳与水母耳坠无缝融合进 `face_base` 曲面网格，`±30°` 左右转头零分离；
  - 腰部薄纱腰带与下垂裙摆分层绑定，腰臀与双臂间零切缝穿帮；
  - 10 组 Physics3 耦合摆锤驱动双马尾、刘海、薄纱裙摆与荷叶边自然回弹。
- **5 语言元数据内置**：支持 `zh-CN` / `zh-TW` / `en` / `ja` / `ko` 角色名、标语与搜索关键词。

---

## 仓库结构（官方 `?pkg=` 协议）

本仓库严格遵循 LangCore Live2D Studio 统一扩展包规范（`langcore.json` schema v1）：

```text
saki-Live2d/
├── langcore.json                    # 官方统一扩展包清单（schema: 1）
├── README.md                        # 项目说明、预览图与视频
├── LICENSE                          # 授权声明
├── characters/
│   └── saki/
│       ├── pack.json                # 角色元数据、5 语言文案、视线与刘海投影参数
│       ├── rig.json                 # 48 部件 schema:2 WebGL2 骨骼/网格配置
│       ├── avatar.png               # 角色高清头像
│       └── parts/                   # 48 张原生透明 RGBA PNG 拆件
└── docs/
    └── saki/
        ├── saki-preview.gif         # 720p 实时动态预览 GIF
        ├── saki-neutral.jpg         # 标准待机高清截图
        ├── saki-starry-pout.jpg     # 星星眼鼓嘴高清截图
        ├── saki-wireframe.jpg       # WebGL2 网格线框截图
        ├── saki-dark-privacy.jpg    # 暗色主题与隐私点云截图
        └── saki-live2d-showcase.mp4 # 30 秒 1080p 含 BGM 演示视频
```

---

## 使用方式

1. **直接打开在线链接**：
   ```text
   https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=zhuiyingzi/saki-Live2d
   ```
2. **或在任意 LangCore Live2D Studio 实例中导入**：
   - 打开「扩展中心（Extensions）」；
   - 填入仓库短地址 `zhuiyingzi/saki-Live2d` 并加载；
   - 点击角色卡片中的 **绫濑沙季** 即可切换为主角或加入多角色舞台。

---

## 致谢与授权

- **引擎与工具链**：[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)（`nb3-live2d-studio` Skill & 零 SDK WebGL2 2.5D 引擎）
- **角色包授权**：`CC-BY-NC-ND-4.0`（仅限个人学习、交流与非商业展示；角色原设定版权归原作者/版权方所有）
