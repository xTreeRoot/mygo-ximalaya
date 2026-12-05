# mygo-ximalaya

面向 [MyGo Music](https://github.com/egoist/mygo-music) 的独立喜马拉雅插件，无需额外服务。

需要 **MyGo Music 0.1.20 或更新版本**。当前兼容版为 `0.1.8`，基于 [specialhua/mygo-ximalaya](https://github.com/specialhua/mygo-ximalaya)。桌面、iOS 与 Android 使用同一份脚本和安装包。

## 功能

- 在 MyGo 搜索的「歌曲」标签搜索声音，「播客」标签搜索节目专辑。
- 在搜索框粘贴喜马拉雅专辑/单集链接；也支持 `album:专辑ID`、`sound:单集ID`。
- 浏览专辑，按正序分页播放单集。
- 打开喜马拉雅官方网页登录窗口，使用手机 App 扫码确认；会话保存在本机。
- 「我的订阅」分页读取账号订阅，不修改喜马拉雅订阅。
- 「已购专辑」分页读取单独购买的专辑；VIP 权益内容通过搜索或订阅打开。
- 首页展示在线推荐，以及登录后的订阅和已购专辑预览。
- 「最近收听」读取网页版的云端历史，按今天、昨天、更早分组，支持翻页；单集描述显示上次听到的时间。
- 「本机记录」另行保存此设备最近 50 集；首页保存浏览过的最近 20 个专辑。
- 通过官方网页播放器接口取得音频地址，交给 MyGo 原生播放器播放。

已完成公开接口实测：声音和专辑搜索、专辑两页、单集链接解析、免费 M4A 音频 Range 读取。
已使用扫码后保存的真实会话验证：首页推荐、1 条真实订阅、该订阅的两页单集、第一集 M4A 音频 Range 读取，以及已购列表的正常空状态。
**非空已购列表、不同付费/VIP专辑的完整播放仍需进一步验收。**

实现会检查取流响应的授权状态，拒绝已知试听地址。付费专辑中的免费单集可按服务端权限播放；账号拥有的付费/VIP内容是否能播放，以实际接口响应为准。

## 安装

本插件已公开发布，可直接从 GitHub 安装。需要 MyGo Music 0.1.20 或更新版本。

1. 打开 MyGo Music → 设置 → 插件 → `+` → 从 GitHub 安装。
2. 输入 `xTreeRoot/mygo-ximalaya`，确认安装。
3. 在来源选择器切换到「喜马拉雅」，点击登录，在弹出的官方网页中扫码。

已安装 MyGo Music 时，也可使用 [一键安装](mygo-music://install-plugin?repo=xTreeRoot/mygo-ximalaya)。

也可以下载 [源码 ZIP](https://github.com/xTreeRoot/mygo-ximalaya/archive/refs/heads/main.zip)，解压后从本地文件夹安装包含 `plugin.json` 的目录。

仓库已包含构建后的 `index.js`，使用插件不需要安装 Node、Python 或依赖。

更新时，在 MyGo Music → 设置 → 插件中检查并安装更新。

`0.1.1` 修复登录窗口二维码空白：改用 `passport.ximalaya.com` 登录入口。
`www.ximalaya.com/page/web/login` 虽然能显示页面，其相对路径二维码接口却返回 404。

`0.1.2` 修复真实订阅响应使用 `page`、插件却检查 `pageNum` 的解析错误；增加已购专辑及首页在线推荐。订阅数为 0 时显示正常空状态。

`0.1.3` 接入网页版云端历史，「最近收听」展示云端记录，原有本地历史移到「本机记录」。云端历史列表是只读的，读取历史不等于回写播放进度或自动断点续播。

`0.1.4` 同音质档位优先选择 MP3，避免部分专辑的 M4A 实为 HE-AACv2（SBR/PS）、超出 MyGo AAC-LC 解码器支持范围而报 `go-aac/pcm: unsupported stream`。已确认「魔鬼积木」有这一编码差异。

`0.1.5` 修复山海 iOS 全局选择无损后，喜马拉雅单集缺少 FLAC 而无法播放：由插件按已返回的可用格式自动降级，同音质档位仍优先 MP3。

`0.1.6` 支持宿主取消登录后丢弃迟到的扫码结果；当前 Android 宿主未接网页扫码桥接，缺少桥接时仍保留公开搜索与播放。插件只提供音频，不声明视频播放；喜马拉雅会话未验证可以跨设备迁移，不导出凭据。

## 开发

需要 Node.js 22 或更新版本；ZIP 打包另需 Python 3。

```sh
npm ci
npm run build
npm run check
npm test
npm run smoke
npm run pack
```

`npm test` 使用模拟接口验证错误处理、会话并发、分页、授权、地址校验，并在 QuickJS 中验证打包模块与 AES 解码。它不访问网络。

`npm run smoke` 是手动运行的公开接口检查：不读取真实用户会话、不登录、不修改服务端数据。它验证公开长单集重新解析后能读取非零字节区间，不覆盖真实账号或 VIP 权限测试。

```text
src/index.js       MyGo 导出和首页
src/auth.js        官方网页登录、账号验证
src/session.js     Cookie 保存、更新及失效
src/client.js      请求、超时、业务错误
src/catalog.js     搜索、节目分页、订阅、本地历史
src/models.js      MyGo 数据模型转换
src/playback.js    播放权限、地址解码和格式选择
scripts/          构建、公开接口检查、ZIP 打包
tests/            Node 和 QuickJS 测试
index.js          构建生成的独立插件入口
plugin.json       MyGo 插件清单
```

修改 `src/` 后运行构建；同步提交生成的 `index.js`。运行时没有 npm 模块加载需求。

## 当前边界

- 网络验证或接口变更可能导致功能暂不可用。出现验证提示时，重新登录并在官方网页确认访问正常。
- 只向喜马拉雅 API 发送会话 Cookie，不把 Cookie 附加给音频 CDN。
- 会话使用 MyGo 的本地 JSON 存储，不是系统钥匙串；请勿上传会话、日志中的凭证或 Cookie。
- 退出只清除本插件的会话，不注销其他客户端；本地浏览和收听记录保留，云端历史不会混入本机列表。
- 支持读取云端历史；不回写云端播放进度，不自动跳转到云端断点。MyGo 当前的流媒体插件回调只有单集 ID，没有持续播放位置回调。
- 不支持在线订阅修改、评论写入、购买或离线批量下载。
- 请求无损时优先选择 FLAC；单集未提供 FLAC 时自动降为高音质，再降为可用的标准音质，返回实际音质。
- 同档位优先选择 MP3。若服务只提供 HE-AAC 的 M4A/AAC，仍可能受 MyGo 解码器限制；本插件不自带转码服务。
- 首版以 macOS 为验收目标；Windows/Linux 的网页登录窗口仍需分别验证。

## 许可

AGPL-3.0-only。依赖和协议参考见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 0.1.9

新增主播主页，展示头像、介绍、作品和节目专辑；作品支持触底分页，正确转换官网时长。

### 0.1.10

“我喜欢的声音”接入平台列表与红心。播放器和歌曲列表可以将单集真正添加到喜马拉雅账号的这个列表；也可取消喜欢。使用官网公开的 `/revision/my/getLikeTracks` 分页和 `/revision/like/setLikeTrack`、`cancelLikeTrack` 表单合同（已对照官网脚本 1e1a58.js 和 96cb09.js）。该系统列表不可改名或删除，但声明 `addable` 允许宿主添加。当前未实现 App 自建听单的创建与编辑，不使用会公开发布内容的转载专辑接口冒充。真实账号写入尚未验收。

## 四端通用包

桌面、iOS、Android 和 NAS 使用同一个 `id`、版本和 `dist/plugin-universal.zip`。NAS 在运行山海的设备端执行同一份插件，不在浏览器存储账号；账号、设置和下载仍各自隔离。安装和更新代码不搬运其他设备的 Cookie，也不删除原有私有数据。不同宿主仅按已实现能力开放登录、BT 和解码入口。

构建：`python3 scripts/package-universal.py --esbuild /absolute/path/to/esbuild`。输出仅包含公开源码构建结果、清单、许可证和说明；`UNIVERSAL.json` 记录四端目标及每个文件的 SHA-256。真实账号和会员内容需分别验收，不以离线合同测试代替。
