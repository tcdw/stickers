# stickers - 20270101 新增 8 张贴贴贴纸

## 背景

`sticker-roller` 在 2026-12-12 至 12-25 之间陆续导出了 8 张贴贴贴纸，一直没有上架。上一次回填（`20261223-yukino-wan-single-pack-redo.md`）只处理单人贴纸，不含贴贴。

站点已有的 20 张贴贴贴纸里没有这 8 张的角色，所以全部作为新编号加入，不替换旧图。

## 主要变更

### 1. 新增素材

复制导出的 `1024.png`（1024×1024 RGBA），按导出时间顺序编号：

| 编号 | 内容                 | sticker-roller 导出目录                   |
| ---- | -------------------- | ----------------------------------------- |
| 56   | 与艾比盖尔晴奈贴贴   | `hug-abigail-haruna/20261212-015127-06`    |
| 57   | 与平泽唯贴贴         | `hug-hirasawa-yui/20261212-162131-09`      |
| 58   | 与 cronfox 贴贴      | `hug-cronfox/20261212-190901-04`           |
| 59   | 与飞飞贴贴           | `hug-feifei/20261213-002528-10`            |
| 60   | 与飞飞贴贴（滑稽版） | `hug-feifei-mask/20261213-011748-01`       |
| 61   | 与雨伞贴贴           | `hug-umbrella/20261215-160038-05`          |
| 62   | 与楠理子贴贴         | `hug-kusunoki-riko-alt/20261215-170208-05` |
| 63   | 与 Klarkxy 贴贴      | `hug-klarkxy/20261225-005338-10`           |

### 2. 同步贴纸元数据

在 `src/data/stickers-generated.ts` 手写 8 个条目，emoji、替代文字和标签沿用已有贴贴贴纸的写法；60 用 `🫂😏` 和「滑稽」标签。用到的 Twemoji 图标都已存在，不需要下载。

## 验证

```bash
pnpm install --frozen-lockfile
# 通过

pnpm build
# 通过；5 page(s) built

git diff --check
# 通过

git lfs fsck
# Git LFS fsck OK
```

- 素材与元数据一致：59 entries、59 assets，无 missing / orphan；8 张新图与导出的 `1024.png` SHA-256 相同。
- `astro preview` 实际打开首页：全部 59、普通 31、贴贴 28，贴贴分类下 28 张图全部加载成功，8 张新图与名称对应。

未运行 `pnpm generate-metadata`：元数据手写，避免 Gemini 付费调用。

## 提交

```txt
b4d3d7b feat(stickers): add 8 hug stickers
```
