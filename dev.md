# 构建环境

- Node.js: 已验证 v22（`package.json` 里 `engines.node >= 20.19`，Hexo 8 的要求）
- 安装: `npm install`（锁文件是 `package-lock.json`；旧的 `yarn.lock` 里记录的
  `registry.npm.taobao.org` 证书已过期，已删除）
- 冒烟测试: `npm test`（`./test.sh`：`hexo clean && hexo generate`，并断言
  1. `public/` 下没有 0 字节文件
  2. `index.html / CNAME / search.xml / atom.xml / sitemap.xml` 非空
  3. `sitemap.xml` 覆盖所有生成的文章页 + tag/category 归档页
  4. 文章页里有标题锚点（`.heading-anchor`），且 `css/main.css` 里有对应样式
  5. 主题版本 = `THEME_VERSION`（默认 7.8.0）
  6. 安装的 Hexo 与 `package.json` 里 `hexo.version` 一致
  7. generate 输出里没有 `load failed`（脚本/插件加载失败）
  8. 文章页的著者标签是 `著者`，全站不出现 `合著者`（`source/_data/languages.yml`
     覆盖生效，见 `scripts/theme-i18n.js`）
  9. 文章页内每个 `href="#..."` 都能在同页找到对应 `id`（锚点 id 断链防线）
- 本地预览: `npm run server`
- 部署: `./deploy.sh`（= `npm run build && npm run deploy`，hexo-deployer-git 推到 master）

## 当前版本

| 组件 | 版本 | 备注 |
|---|---|---|
| Hexo | 8.1.2 | 6/7 的 API 兼容，配置无需改动 |
| 主题 NexT | 7.8.0（子模块） | `theme-next` 组织已迁到 `next-theme/hexo-theme-next`，v8.x 需迁移配置，未做 |
| Markdown 渲染 | `hexo-next-imarkdown@0.1.7` | 见下方「别删」说明 |

## 历史坑（别回退）

- `hexo@4.1.0` 在 Node >= 14 下会「成功但写出 0 字节文件」：`hexo-util@1.6.1`
  的 `CacheStream` 与新版 stream 语义不兼容，官方只在 4.2.1 修，不回溯 4.1.x。
  `npm test` 的第 1 条断言就是为它加的。
- `hexo-theme-next-anchor@1.0.3` 已于 2022-09-13 从 npm 下架（`ENOVERSIONS`），
  而且 Hexo 7+ 的插件加载器直接跳过 `hexo-theme-*` 包名 —— 站点 `_config.yml` 里的
  `theme_config.anchor.enable: true` 其实一直是死的。现已由
  `scripts/heading-anchor.js` + `styles/heading-anchor.styl` 取代（不依赖 cheerio，
  用正则处理 `<hN id=...>`）。
- **`scripts/` 里只能放 JS**：Hexo 的脚本加载器（`hexo/dist/hexo/load_plugins.js`
  的 `loadScripts`）递归遍历 `scripts/`，对**每个**文件调 `ctx.loadPlugin()`
  当 JS 执行（不看扩展名）。曾经把 `heading-anchor.styl` 放在 `scripts/` 里，
  `hexo server/g` 会报 `ERROR Script load failed: scripts/heading-anchor.styl`
  （`SyntaxError: Unexpected token '.'`）。样式已移到 `styles/`，`test.sh` 加了
  「generate 输出里不得出现 `load failed`」的断言防回退。
- `hexo-inject`（已停止维护）已移除：注入点是 NexT 自带的
  （`themes/next/scripts/events/lib/injects.js` + `source/_data/*.swig`）。
- `hexo-generator-seo-friendly-sitemap`（0.0.25/0.2.1）会带进硬 pin 的
  `ejs@2.6.1` / `lodash@4.17.12` / `moment@2.24.0`（多个 CVE），已换成官方
  `hexo-generator-sitemap@3`。差异：只输出一个扁平 `sitemap.xml`，不再有
  `post-sitemap.xml` 等子 sitemap 和 `sitemap.xsl`。
- **Markdown 渲染由 `hexo-next-imarkdown` 提供**（它注册 renderer；Hexo 5+ 自带渲染器
  不含 Markdown），删掉它会导致全站空白。
- **不要在正文里手写目录**：标题锚点 id 由 imarkdown 的 anchors 插件经 `limax` 生成，
  中文被转成拼音（`## 1. 引言` -> `id="1-yin-yan"`），所以手写目录里形如
  `](#1-引言)` 的 href 全是死链（`looped_transformer_research.md` 里 10 条全断，已删）。
  层级目录由 NexT 侧栏自动生成（`_config.yml` 的 `theme_config.toc:`，`max_depth: 6`），id 与页面同源，
  不会漂移。`test.sh` 第 9 条断言防回退。
- **Hexo 8 里 `generateBefore` 时 `source/_data/` 还没进 data 模型**：
  `hexo.locals.get('data')` 在 `generateBefore` 时是空的（`keys=[]`），到
  `before_generate` 才有 `body-end/coauthors/head/languages/next`。NexT 在
  `themes/next/scripts/events/lib/config.js` 里合并 `_data/next.yml` 和
  `_data/languages.yml` 都挂在这个时机上，所以两者默认都不生效：
  - `source/_data/next.yml`（910 行）改任何主题配置都没用，实际走的是
    `_config.yml` 的 `theme_config:` 分支，见 `TODO.md` 第 5 节（含探针证据）
  - `source/_data/languages.yml`（把 `coauthor` 覆盖成 `著者`）同样落空，
    页面上一直是插件自带的 `合著者`；已由 `scripts/theme-i18n.js` 在
    `before_generate`（Data 模型已就绪、且早于 `template_locals` 冻结 `__()`）
    重做这次合并修好，`test.sh` 第 8 条断言防回退
- `source/_data/*.swig`（`head.swig`、`body-end.swig`）**是生效的**：它们走
  `theme_config.custom_file_path`，在渲染期按路径读取，不依赖 data 模型。
- `package.json` 必须保留 `"hexo": {"version": "x.y.z"}` 对象：hexo-cli 靠它识别站点
  目录，缺了就只打印 usage 且不报错。

## packages/ 目录

`packages/` 下是几个 fork 的源码副本：

- `markdown-it-interactive/`、`markdown-it-highlightjs/`：已入库（对应 npm 上的
  `markdown-it-interactive`、`markdown-it-highlight-i`）。
- `hexo-next-imarkdown/`：npm 包的参考副本，与 `node_modules` 里的版本一致，已
  `.gitignore`（1.8 MB，npm 有发布，不必入库）。要改它时再 vendor 成
  `"hexo-next-imarkdown": "file:packages/hexo-next-imarkdown"`。
- 注意这三个目录里都嵌了一个多余的 `.git`（是主仓库的克隆，`git submodule status`
  报错的根源之一）。要彻底清掉：`rm -rf packages/*/.git`。

## 已知未修的 CVE（都来自停更的 hexo-next-* / imarkdown 依赖链）

`npm audit` 还剩 1 critical / 8 high / 3 moderate / 8 low，全部来自：

- `hexo-next-imarkdown` → `limax` → `pinyin` → `nodejieba` → `@mapbox/node-pre-gyp` → `tar`（critical，构建期原生模块）
- `hexo-next-imarkdown` → `markdown-it@10`、`highlight.js@9`
- `next-util` / `hexo-next-share` → `js-yaml@3`、`lodash`（lodash 官方无 4.x 修复）
- `hexo-util` → `deepmerge`（low，上游未修）

要清就得接手 `hexo-next-imarkdown`（升到 markdown-it 14 + emoji 2 + 换掉 limax 的
CJK slug 方案），见 `packages/hexo-next-imarkdown/`。
