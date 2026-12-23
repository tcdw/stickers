# stickers - 20261223 雪乃碗单人贴纸包重做回填

## 背景

`sticker-roller` 已按新的单人朝向和画风规则生成、审图并导出雪乃碗单人贴纸。站点仓库需要用 18 张定稿的 1024 PNG 覆盖原编号素材，删除重复或弃用的 2、14，并加入此前已导出的 🥺 与彩虹伞。

## 主要变更

### 1. 回填重做素材

用导出的 1024 PNG 原地覆盖原编号：

```txt
0、1、3、4、5、6、7、8、9、10、12、13、15、16、19、30、35、40
```

删除 `src/assets/stickers/2.png` 和 `src/assets/stickers/14.png`。新增 `54.png`（🥺）和 `55.png`（彩虹伞），两个新文件均为 1024×1024 RGBA PNG。

### 2. 同步贴纸元数据

从 `src/data/stickers-generated.ts` 删除停用的 `sticker-2` 与 `sticker-14`，新增启用的 `sticker-54` 与 `sticker-55`，保留既有编号的 emoji、替代文字和标签；新条目使用 `🥺` 和 `☔` 作为关联 emoji。

## 验证

```bash
pnpm install --frozen-lockfile
# 通过；安装 330 个依赖

pnpm build
# 通过；5 page(s) built

node --experimental-strip-types -e '...'
# entries=51, assets=51, missing=[], orphan=[]

git diff --check
# 通过
```

未运行 `pnpm generate-metadata`：本次元数据沿用既有条目并手写两个新条目，避免为已确认的 emoji/alt/tags 再产生 Gemini 付费调用。主 checkout 原有 `feat/panda-koi` 未提交改动未触碰；本次改动位于独立 worktree。

## 提交

```txt
- `fc2b8d6` feat: redraw Yukino Wan single stickers
- `6c70dd7` feat(stickers): complete giggle and crying redraws and add umbrella emoji
- `3154f32` docs: add Yukino Wan single pack redo devlog
```
