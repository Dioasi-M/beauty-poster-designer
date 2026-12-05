# beauty-poster-designer · 美业海报设计技能

基于背景图与简单文案（品牌名、价格、项目、权益等），自动赋能优化卖点并生成高端美业竖版宣传海报：招商加盟、套餐卡、福利卡、面膜节、提成政策、充值档位、抵用券、价目表等。

## 目录结构

```
beauty-poster-designer/
├── SKILL.md                    # 技能主文件（名称、描述、工作流程）
├── agents/
│   ├── doubao.yaml              # 豆包端展示名 / 调用配置
│   └── openai.yaml             # 兼容端配置
├── references/                 # 规则文档：版式、文案、合规、色板、构件、生图参数
└── assets/
    └── reference-posters/      # 27 张参考样例图（见下方附件下载）
```

## 快速部署（给同事）

### 方式一：克隆仓库 + 解压参考图（推荐）

1. 克隆本仓库：
   ```bash
   git clone https://github.com/Dioasi-M/beauty-poster-designer.git
   ```
2. 到本仓库的 **Releases** 页面下载 `reference-posters.zip`（参考样例图打包，约 17M）。
3. 解压后把 `assets/` 整个目录放回仓库根目录，最终结构应为：
   ```
   beauty-poster-designer/assets/reference-posters/01-....webp
   beauty-poster-designer/assets/reference-posters/27-....png
   ```
4. 把整个 `beauty-poster-designer` 文件夹复制到自己客户端的**用户技能目录**：
   - Linux：`~/.doubao/agent_mode/workspace/.user_skills/`
   - Windows：`C:\Users\<用户名>\.doubao\agent_mode\workspace\.user_skills\`
   - macOS：`~/.doubao/agent_mode/workspace/.user_skills/`
   - 放好后路径应为 `.user_skills/beauty-poster-designer/SKILL.md`
5. 重启 / 刷新客户端，让技能列表重新扫描目录。

### 方式二：只拷贝文件夹（无 Git 环境）

- 直接把完整的 `beauty-poster-designer` 文件夹（含 `assets/reference-posters/` 全部图片）压缩成 zip 发给同事；
- 同事解压后按方式一第 4 步放入 `.user_skills/` 目录即可。

## 触发使用

部署后在对话中直接描述需求，例如：

> 用美业海报设计帮我做一张招商加盟海报，品牌格芙乐森，套餐 3980 元，包含水光 6 支、皮贴骨 2 盒。

或显式调用：`使用 $beauty-poster-designer 帮我完成……`

## 依赖说明

- 本技能只提供规则、版式骨架与参考样例；真正成图依赖客户端内置的图片生成工具（`image_edit` / `image_gen`）。
- 技能内引用全部为相对路径，不写死绝对路径，跨机器可直接使用。
- 参考样例图较多（17M），未随 Git 主仓库入库，统一通过 Releases 附件分发，避免仓库膨胀。

## 合规提醒

海报措辞须落在化妆品 / 生活美容宣传口径内，不使用绝对化用语、疗效承诺与医疗化表述；具体红线见 `references/compliance.md`。