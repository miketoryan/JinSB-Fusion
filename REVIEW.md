# 微信原包核查记录

旧版整合插件注入后有黑屏反馈，未确认具体原因。已撤下旧包，原包也可能与当前微信、iOS 或 JinSB 版本不兼容。

下列链接固定到 [John Herry 收录版本](https://github.com/minhdepzai11200-hash/John-Herry-Repo/tree/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2)。仅确认与该仓库原文件一致，无法证明与作者最初发布的文件一致。中文版使用本仓库的包文件和新的 SHA-256。打包时核对上游 SHA-256，并逐字节比对解析后的脚本。仅本地化界面并追加 -zh1 更新标记，保留设置键、默认值及顺序。防撤回颜色名称与原脚本的中文映射一致。已检查包标识、版本、应用标识、校验值和 JavaScript 语法。未执行这些脚本，未真机测试或抓包。

- [朋友圈原图 2.2](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.momentsoriginal-2.2.json)　改变朋友圈选图及图片压缩行为。
- [防撤回提示 1.1.1](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatantirevoke-1.1.1.json)　会读取消息并在本地显示撤回内容。
- [双侧滑动返回 1.3](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatswipeback-1.3.json)　保留左侧原生手势，右侧新增返回手势，可能冲突。
- [语音转发 2.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechatvoiceforward-2.0.json)　会复制音频、调用微信重发并记录收件标识，谨慎安装。

防撤回默认显示原文，可在插件设置中关闭 showContent。语音转发会在微信内进行本地文件读写和重发，可能在日志中留下会话标识。不要分享原始日志。原包可能输出设备或运行信息。静态筛查未见直接 HTTP 外发调用，不代表脚本安全或不会经微信发送数据。请尊重消息发送者的隐私。

其余四款应用沿用原版本，历史审查见[此前记录](https://github.com/miketoryan/JinSB-Fusion/blob/3859649a2e578a97969e12c7acaa523d3ea874f5/REVIEW.md)。
