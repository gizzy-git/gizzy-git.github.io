# Gizzy — 个人博客（Jekyll + GitHub Pages + Pages CMS）

- 网站：<https://gizzy-git.github.io>
- GitHub 仓库应为：`gizzy-git/gizzy-git.github.io`
- 可视化写作后台：<https://app.pagescms.org>

## 1. 创建网站仓库

登录 GitHub 新账号 `gizzy-git`，前往 <https://github.com/new>，新建 **Public** 仓库，名称必须是 `gizzy-git.github.io`。不需要初始化 README。

## 2. 上传博客文件

把本 ZIP 解压，进入 `gizzy-blog-starter`，**上传文件夹里面的所有文件和文件夹到仓库根目录**（不要上传 ZIP 本身，也不要让仓库里出现一层额外的 `gizzy-blog-starter`）。

Mac Finder 隐藏以点开头的文件。按 `Command + Shift + .` 显示隐藏文件，确认上传了 `.pages.yml`、`.gitignore`，并确认 `_config.yml` 和 `index.html` 位于仓库根目录。

## 3. 启用 GitHub Pages

仓库 `Settings → Pages → Build and deployment`，选择：

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/(root)`

保存并查看 `Actions` 的部署状态。成功后访问 <https://gizzy-git.github.io>。

## 4. 像 Substack 一样写文章

1. 访问 <https://app.pagescms.org>，以 `gizzy-git` GitHub 账号登录。
2. 根据提示授权 Pages CMS GitHub App，仅选中仓库 `gizzy-git.github.io`。
3. 打开仓库的 `main` 分支。根目录的 `.pages.yml` 提供 **文章** 和 **关于 Gizzy** 两个编辑入口。
4. 文章 → 新建，填写标题、分类、标签和正文，上传图片，保存。
5. `发布到网站` 开关默认关闭，打开后保存会使文章出现在博客；GitHub Pages 将自动重新部署。

注意：**公开仓库中的草稿不是私密的**。即使 `published: false` 不会在网站显示，GitHub 上的文件内容仍可被查看。真正私密的内容建议写在本地或私有笔记中。

## 5. 个性化

- `_config.yml`：网站标题、描述和正式 URL
- `index.html`：主页文字及文章列表
- `about.md`：关于页面，可在 Pages CMS 中编辑
- `assets/css/style.css`：颜色、字体、版式
- `_posts/`：文章 Markdown 文件（Pages CMS 会为新文章自动创建）
- `.pages.yml`：可视化编辑器的配置

示例文章 `2026-11-06-welcome.md` 公开发布，仅用于测试；可以从 Pages CMS 删除或修改。

## 参考资料

- GitHub Pages: <https://docs.github.com/en/pages>
- Pages CMS: <https://pagescms.org/docs/quick-start/>
- Jekyll: <https://jekyllrb.com/docs/posts/>
