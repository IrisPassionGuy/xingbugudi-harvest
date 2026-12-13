# 🌱 星布谷地 · 工具站

《星布谷地》（Petit Planet）个人工具静态站：烹饪模拟、菜谱图鉴、花朵杂交路径、花朵图鉴。
（2026-12-13 起剔除原收获日记板块；逐日记录改存 `D:\Dev\Agent-Memory\games\xingbugudi-playbook\daily-log.md`。）

线上地址：`https://irispassionguy.github.io/xingbugudi-harvest/`

## 文件结构

```
index.html   唯一页面（CSS/JS/数据全部内联）
assets/      历史官方素材图片（保留备用）
README.md    本说明
```

## 功能与数据

- 侧边栏四面板：烹饪模拟 / 菜谱图鉴 / 杂交路径 / 花朵图鉴。
- 菜谱数据：BWIKI 烹饪页 2026-12-04 版，153 条（常驻119/秘方25/自由9）。
- 花朵数据：BWIKI 杂交页 2026-12-12 版，93 花（51 需杂交/自交）；递归路径＋可作亲本反查。
- 解锁管理：图鉴卡片单个切换，或粘贴名单批量解锁/锁定（未识别名回报）。
- 本地缓存：背包 / 菜谱解锁 / 花朵解锁 / 炉灶 / 当前面板存浏览器 localStorage（key `xbgd_rc_v1`），多人打开互不影响；「载入 12-08 示例」恢复站主快照，「清空我的数据」重置。
- 口径声明见页脚：分类归属与自由什锦档位（最低品质定档）为推断，以游戏内为准。

## 更新与部署

1. 改 `index.html` 内联数据区（`RECIPES` / `FLOWERS` 数组）。
2. `git add . && git commit -m "..." && git push`（或者 GitHub 网页编辑）。
3. 约 1 分钟 Pages 自动部署；验证抓取需绕过缓存（crawl_only）。
- 同步约定：每次汇报成果后自动更新并 push（用户 2026-12-08 授权），无需逐次确认。
- 验证方式：node + jsdom 实跑页面脚本（`rcverify/verify.js` 模式）；Edge/Chrome headless 于 2026-12-13 失效。

## 说明

- 本站为粉丝自制工具页，非官方；游戏名称与美术素材版权归米哈游所有。