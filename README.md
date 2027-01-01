# JinSB-Fusion

第三方 JinSB 插件订阅源。当前提供 TikTok US Lite 0.1.0 测试版，尚未在美区客户端真机验证。

## 添加订阅

在 JinSB 的 Sources 中添加以下目录地址，保留末尾的斜线。

```text
https://raw.githubusercontent.com/miketoryan/JinSB-Fusion/main/
```

在源内安装 TikTok US Lite，然后在 Apps 中选择 TikTok，启用插件并点 Inject。彻底关闭 TikTok 后需要重新注入。

## 功能与验证

目标应用为 `com.zhiliaoapp.musically`。插件尝试过滤 For You 推荐流中明确标记为广告的视频。遇到无法识别的数据或整批均为广告时保留原列表。插件不修改地区设置。

- `[TT-US] removed=2` 表示本批过滤了两条广告。
- `[TT-US] skipped incompatible response` 表示数据不兼容，本批跳过。
- 没有日志时无法仅凭注入成功判断过滤是否生效。

插件只记录过滤数量或固定错误提示，不上传日志。若出现异常，关闭 TikTok 后正常重开，暂不注入。

[订阅索引](repo.json) · [插件包](packages/io.github.miketoryan.tiktokuslite-0.1.0.json) · [JinSB 官方插件接口参考](https://github.com/34306/jinsb/tree/2.3.2/source/tweaks/TikTokLite)
