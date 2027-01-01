# 防误触 0.1.3 界面自检

0.1.2 日志只证实登记与设置已生效。增加前台场景主窗口回退和独立的单按钮自检，默认关闭，不读取联系人、不创建授权、不调用发送或拨号。按功能首次进入确认逻辑时仅记录功能类别，不输出对象、消息或参数。模拟覆盖前后台、备用窗口、无窗口、关闭自检、超时及按钮回调，尚未真机验证拦截效果。

# 防误触 0.1.2 拍一拍类型兼容

0.1.1 的实测日志显示两个拍一拍入口都被非零返回值长度检查排除，尚不知道具体类型。0.1.2 在拍一拍入口额外接受编码 B 且长度为 1 的布尔类型，未授权时显式返回 false，避免未定义返回值触发默认调用。原操作的返回值在授权后原样传递。其他非空类型及无法识别的情况仍跳过，只记录固定类别。未改通话逻辑。

模拟覆盖无返回值、布尔、类型和长度不符、整数、对象、未知类型、取消、超时、换人、换群和重复操作。尚未证实设备上的类型或实际调用路径。

# 防误触 0.1.1 兼容性检查

0.1.0 的测试模拟了候选入口存在的情况，没有验证微信实际走这些入口。0.1.1 保持动作逻辑不变。启动、切换插件或改变设置时只记录选项状态、匹配数和固定原因，不输出异常原文、联系人及聊天内容。已模拟组件不可用、入口未匹配、返回值不兼容、回调不可用、类型检查异常与登记失败。尚未真机验证。

# 微信防误触 0.1.0 测试记录

- 参考 [WeChatLite](https://github.com/boshao1996/jinsb-wechatlite/blob/main/source/tweaks/WeChatLite/tweak.js) 的候选入口，并对照 [0.1 分支版本](https://github.com/pgttnjrdyz-hue/jinsb-wechatlite/blob/main/packages/com.boshao.wechatlite-0.1.json)。两者都有延迟调用原操作的风险。对照 [JinSB 2.6.0](https://github.com/34306/jinsb/blob/2.6.0/jinsb/resident.js#L400-L412)，改成只放行用户新发起的一次同步操作。
- 参考 John Herry 收录的 [DoubleTapLock](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/main/source/tweaks/DoubleTapLock_3/tweak.js) 的短时防重复和 [WeChatAntiGroup](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/main/source/tweaks/WeChatAntiGroup/tweak.js) 的按对象去重思路。未引入其后台操作。
- 只考虑无返回值的候选方法。临时在内存匹配当前页面、动作、接收对象和适用的群标识。无主动网络请求、文件写入或联系人日志。仅记录入口数量及固定错误类别。取消或过期无法授权。未覆盖入口不受保护，识别失败也可能阻止正常操作。
- Node 模拟验证开关、允许一次、取消、超时、旧弹窗、快速重复、对象变化和群变化。模拟值不代表实际匹配数。未在真机验证接口、弹窗和手势。

# 微信隐私更新

语音转发 2.0-zh2 与防撤回 1.1.1-zh2 分别移除 28 和 8 处脚本日志调用，避免输出收件标识、消息编号、时长和异常详情。保留原引擎要求和业务逻辑。宿主日志和已产生的记录不受影响。整合包 0.2.2 只执行 `void 0;`，用于替换旧版，不能清理已在运行的旧代码。已做静态比对与语法检查，未真机测试。以下为历史记录。

# 微信原包核查记录

旧版整合插件注入后有黑屏反馈，未确认具体原因。已撤下旧包，原包也可能与当前微信、iOS 或 JinSB 版本不兼容。

下列链接固定到 [John Herry 收录版本](https://github.com/minhdepzai11200-hash/John-Herry-Repo/tree/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2)。仅确认与该仓库原文件一致，无法证明与作者最初发布的文件一致。中文版使用本仓库的包文件和新的 SHA-256。打包时核对上游 SHA-256，并逐字节比对解析后的脚本。仅本地化界面并追加 -zh1 更新标记，保留设置键、默认值及顺序。防撤回颜色名称与原脚本的中文映射一致。已检查包标识、版本、应用标识、校验值和 JavaScript 语法。未执行这些脚本，未真机测试或抓包。

- [朋友圈原图 2.2](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.momentsoriginal-2.2.json)　改变朋友圈选图及图片压缩行为。
- [防撤回提示 1.1.1](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatantirevoke-1.1.1.json)　会读取消息并在本地显示撤回内容。
- [双侧滑动返回 1.3](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatswipeback-1.3.json)　保留左侧原生手势，右侧新增返回手势，可能冲突。
- [语音转发 2.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatvoiceforward-2.0.json)　会复制音频、调用微信重发并记录收件标识，谨慎安装。

防撤回默认显示原文，可在插件设置中关闭 showContent。语音转发会在微信内进行本地文件读写和重发，可能在日志中留下会话标识。不要分享原始日志。原包可能输出设备或运行信息。静态筛查未见直接 HTTP 外发调用，不代表脚本安全或不会经微信发送数据。请尊重消息发送者的隐私。

其余四款应用沿用原版本，历史审查见[此前记录](https://github.com/miketoryan/JinSB-Fusion/blob/3859649a2e578a97969e12c7acaa523d3ea874f5/REVIEW.md)。

## 新增四包审查

本次只做静态审查、语法检查与部分模拟。没有在真机验证兼容性、操作效果或进行抓包。旧 QQ127 四包不变。

### 微信

- [boshao1996 原包](https://github.com/boshao1996/jinsb-wechatlite/tree/69c17025e26251c980c952068b68aed9eb88f946)。头像与语音包保留原有头像视图、时间显示、可见语音转写及进度逻辑。删除消息收发拦截、最近会话缓存、日志、广泛匹配 UIImageView、文件操作及防撤回。每两秒扫描有关视图，可能增加耗电。转写调用微信服务，不能保证音频只在本地处理。播放进度尝试读取播放器，可能无法覆盖所有语音。
- 未纳入拍一拍与通话确认。原实现等弹窗返回后调用 orig，JinSB 驻留引擎会拒绝在回调结束后调用它。没有改写这一机制。未纳入复读、语音另存、图片转表情。上游 [变更记录](https://github.com/boshao1996/jinsb-wechatlite/commit/dbadec2b8e09d94cc1e2445cab0d7ee5be7aa22a) 移除了对应开关，残留实现可能错误使用最近一条消息或无法取得图片。
- 微信 Lite 的 adBlock 无对应运行代码。过滤包改用 [cz2028 与 abox.plus 的实现](https://github.com/cz2028/jinsb-wechat-adblocker/tree/b182b49dbff8e8e03f1c9bfde8d2620a5c204df5) 中五项原规则及开关，删除开屏、环境伪装、网页调试、数据库和全局链接拦截等逻辑。两个精简包独立编号，避免覆盖原版。
- 新增微信脚本未发现主动网络请求、日志、直接读写文件、发送消息或动态加载代码。模拟检查了注册、开关、头像尺寸计算、时间格式和播放器回调。模拟无法证明屏蔽效果。

### Instagram 与 Spotify

[SK-sep 上游固定版本](https://github.com/SK-sep/sk-jinsbrepo/blob/5d40b135d51778c761c5875cd64ee7861e4db972/stable.json)，作者 eskaseptian。按独立包发布，中文名称、说明和偏好标题，脚本、版本、应用标识及开关默认值不变。上游针对 Instagram 460.0.0 和 Spotify 9.2.10 做了 iPad 测试，未确认 iPhone。

- Instagram 通过临时网络会话访问媒体链接，使用临时文件，可合并音视频并转码至 HEVC 以写入相册。分辨率受可用资源和转码结果限制。原包还会尝试重建异常窗口，存在黑屏或闪退风险。未见向独立服务器上传媒体的显式代码。
- Spotipi 发送播客单集标识哈希的前五位及勾选类别至 sponsor.ajay.app，服务端可见请求来源。日志可能包含完整单集标识。每半秒检查播放状态，依赖社区片段标记。会拦截部分网络请求，可能影响统计或故障上报。保留 Spotify 自有事件。[GPL-3.0 许可](LICENSE-Spotipi.txt)。
