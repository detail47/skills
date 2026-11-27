# Skills

本目录按单一仓库管理多个 skill：每个一级子目录对应一个独立 skill。

## 当前技能

| Skill | 说明 |
| --- | --- |
| [adaptive-wallpaper](adaptive-wallpaper/SKILL.md) | 根据图片特质选择艺术风格并生成壁纸，支持构图、细节、明暗与主题色控制。 |
| [travel-postcard](travel-postcard/SKILL.md) | 根据参考照片生成钢笔淡彩旅行明信片，保留原图比例，包含氛围融合底色、四色色卡及英文手写标题与短句。 |

## 目录约定

```text
Skills/
  README.md
  <skill-name>/
    SKILL.md
    references/  # 可选：需要随技能分发的参考资料
    scripts/     # 可选：技能调用的脚本
    assets/      # 可选：技能使用的素材
```

- 每个技能单独放在一个一级子目录中，目录名使用小写 kebab-case。
- 每个技能目录必须在根部包含 `SKILL.md`，并在 front matter 中声明 `name` 和 `description`；`name` 与目录名保持一致。
- 仅在技能实际需要时添加 `references/`、`scripts/` 或 `assets/`，并使用相对路径引用仓库内文件。
- 新增或移除技能时同步更新上方索引。
