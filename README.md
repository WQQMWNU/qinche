# 秦彻 · N109 区 开机动画

**AwesomeJulie · 一个给 DSH（DeepSeek Harness）网页端用的开机动画插件**

打开 Harness 网页时，先播一段全屏开场：黑场 → 乌鸦胸针浮现 → 睁眼 → 「钥匙认证通过 · N109 区 已开放」→ 淡出，然后才露出对话框。不装任何依赖，动画全部在浏览器里跑。

![扫描环](docs/preview-1-scan.png)
![认证通过](docs/preview-2-access.png)
![睁眼](docs/preview-3-eyes.png)

---

## 功能

- **自动播放**：打开 Harness 网页即全屏播放，播完自动退场
- **每标签页一次**：同一个标签页只播一次，刷新不重播；关掉标签页重新打开才会再播
- **可以跳过**：按 `Esc`、点右下角 `SKIP`，或点击画面任意处立即收场
- **背景音乐（可选）**：设置 → 通用 → 秦彻 · N109 开机动画，可上传本地音频，也可粘贴音频链接或网易云歌曲页链接（自动转成外链播放），音乐存在 IndexedDB，刷新和重启都在
- **手动预览**：同一设置行里有「预览开机动画」按钮，不用刷新页面就能看
- **中英双语**：跟随 Harness 的界面语言自动切换

## 安装

需要本机已装好 `dsh` 命令行（DeepSeek Harness）。

```bash
git clone https://github.com/WQQMWNU/qinche.git
cd qinche
dsh plugin --profile web add .
```

没有 git 的话，直接下载压缩包解压到一个文件夹，终端进入该文件夹后执行同一条 `add` 命令即可。

装好后：

1. 重启 `dsh web`
2. 浏览器强制刷新清缓存（macOS `Cmd + Shift + R`，Windows `Ctrl + Shift + R`）
3. 刷新后会看到整页开场动画

## 卸载

```bash
dsh plugin --profile web remove awesomejulie-dsh-plugin-qinche-n109-boot
```

## 目录结构

| 路径 | 作用 |
| --- | --- |
| `boot.html` | 开机动画本体（单文件，素材已 base64 内嵌） |
| `cordis.patch.yml` | 插件注入声明，告诉 DSH 装哪个模块 |
| `package.json` | 包信息、入口、`dsh` 字段（bundle / client 注入） |
| `dist/index.js` | 宿主半，服务端不做任何事 |
| `dist/client.js` | 浏览器半，打包后的成品（真正被加载的文件） |
| `src/index.ts` | 宿主半源码 |
| `src/client/index.ts` | 播放逻辑、设置项、音乐存储、国际化 |
| `src/client/boot-html.ts` | 由 `boot.html` 生成的内嵌字符串 |
| `src/client/styles.ts` | 设置行样式 |
| `scripts/` | 两个构建脚本 |
| `docs/` | README 截图 |
| `使用说明.txt` | 纯文本版安装说明 |

> `dist/` 是运行时必需目录，不要删，也不要加进 `.gitignore`。

## 开发

修改 `boot.html` 或 `src/client/index.ts` 之后重新打包：

```bash
npm i -D esbuild
npm run build
```

`npm run build` 会依次做两件事：

1. `gen-boot-html.mjs`：把 `boot.html` 读成字符串写进 `src/client/boot-html.ts`
2. `wrap-client.mjs`：用 esbuild 把 `src/client/index.ts` 打成 CJS，再包成 DSH 的 `window.__ModuleLoader__` 双模式，输出 `dist/client.js`

改完记得同时更新 `dist/client.js`，否则装上去的还是旧动画。

## 实现要点

- 动画通过 `iframe.srcdoc` 全屏挂载，`z-index` 顶到最上层，播完靠 `postMessage` 通知父页面淡出移除
- 播放状态记在 `sessionStorage`，所以是「每标签页一次」而不是「每次刷新一次」
- 设置项注入到 `settings.general.item` 插槽，`inject: ['slots', 'locale']` 两个服务缺一不可
- 音乐以 `{ blob | url, name }` 存进 IndexedDB，和 iframe 同源共享

## 协议与素材声明

- **代码**：MIT，见 [LICENSE](LICENSE)
- **素材**：角色形象、动画画面、配音与相关美术资源版权归 **叠纸游戏 / 《恋与深空》** 所有。本项目为个人非商业同人作品，与官方无关，仅供学习与自用；**请勿商用，也不要把素材单独提取再分发**。
- 若要二次使用代码，请自行替换素材，仅保留实现逻辑。