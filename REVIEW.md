# 国内插件 0.1.0 审查记录

2027-01-01。范围为下列 12 个发布包及 16 个上游候选包的静态筛查。未审计 JinSB 本体、目标应用、手机环境或上游全部插件，未运行上游脚本。未进行真机、抓包、账号风控或耗电测试。

## 发布版本

- 根据公开接口名称重新编写，未打包上游脚本或加载第三方依赖。11 个包只注册固定返回值及开关，抖音只检查列表项的 isAds 标记。国内版本不写日志，不发起网络请求，不读写文件、剪贴板、账号凭据、聊天消息或定位，不提供远程加载、动态执行或自动点击。此描述只涵盖新增脚本自身。
- 微信不启用网页调试、环境伪装、防撤回、语音转发或隐藏联系人。微博不改导航、默认时间线、回复或窗口。小红书不安装诊断探针。抖音不改画质、下载、青少年模式或水印。
- 四个通用包只尝试阻止指定第三方开屏组件加载，无定位处理。拦截加载可能导致等待超时。所有规则使用非公开应用接口，版本不符可能导致无效、内容缺失或崩溃。注入存在账号与稳定性风险。
- 本地模拟检查了 13 个索引项的元数据和 SHA-256，国内插件开关、58 个固定返回值注册点、缺失接口异常、抖音混合列表、空列表、全广告、异常项及关闭后的放行。模拟不能验证原生接口签名或实际广告命中。校验值只检验文件一致性，无法独立保证发布者身份。

## 来源与筛选

参考 [JinSB 脚本接口](https://github.com/34306/jinsb/tree/main/source_template)、[cz2028 微信和抖音](https://github.com/cz2028/jinsb-wechat-adblocker)、[boshao1996 微信增强](https://github.com/boshao1996/jinsb-wechatlite) 和 [John Herry 1.7 索引](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/repo.json)。下列候选原包的 SHA-256 均与该次读取的索引相符。仅参考明确广告相关的接口，未直接分发原包。

- [com.34306.dyyy-lite-mini 2.6](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.34306.dyyy-lite-mini-2.6.json) · DYYY Lite 精简版（移植自 huami1314/DYYY 3.0.0） · 抖音
- [com.mingzi.jinsb.nosplash.ctrip 1.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.mingzi.jinsb.nosplash.ctrip-1.0.json) · mingzi88066 · 携程旅行
- [com.xiaom.chinatelecom.adloc 1.13](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.xiaom.chinatelecom.adloc-1.13.json) · 小m · 中国电信
- [com.xiaom.quarkdrive.adloc 1.13](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.xiaom.quarkdrive.adloc-1.13.json) · 小m · 夸克网盘
- [com.xiaom.baidunetdisk.adloc 1.13](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.xiaom.baidunetdisk.adloc-1.13.json) · 小m · 百度网盘
- [com.xiaom.meitu.adloc 1.13](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.xiaom.meitu.adloc-1.13.json) · 小m · 美图秀秀
- [com.jq.douyinlite 3.3-zh1](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.jq.douyinlite-3.3-zh1.json) · JQ · 007over汉化 · 排除混淆脚本
- [com.mingzi.jinsb.drive 1.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.mingzi.jinsb.drive-1.0.json) · mingzi88066 · 驾校一点通
- [com.mingzi.jinsb.fliggy 1.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.mingzi.jinsb.fliggy-1.0.json) · mingzi88066 · 飞猪旅行
- [com.ephs.wbnoads 2.0.6](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.ephs.wbnoads-2.0.6.json) · EPHS · 微博
- [com.abox.wechatadblocker 1.1.8](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.abox.wechatadblocker-1.1.8.json) · abox.plus、cz2028 · 微信
- [com.laoda.wechathelper 1.3](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.laoda.wechathelper-1.3.json) · 神话 · 排除聊天相关功能
- [my.source.wechathelper 3.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/my.source.wechathelper-3.0.json) · QQ127 · 排除消息增强
- [com.ephs.xhsnoads 1.0.2](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.ephs.xhsnoads-1.0.2.json) · EPHS · 小红书
- [com.mingzi.jinsb.yiqizuoye 1.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.mingzi.jinsb.yiqizuoye-1.0.json) · mingzi88066 · 本批未选用
- [com.mingzi.jinsb.youdao 1.0](https://github.com/minhdepzai11200-hash/John-Herry-Repo/blob/f4ebbd0315b2796ce804e9a1e01e4c5dd9017bc2/packages/com.mingzi.jinsb.youdao-1.0.json) · mingzi88066 · 有道翻译官

原包中 com.abox.wechatadblocker 默认开启 webdebug，四款小m通用脚本默认开启 fakeloc，com.jq.douyinlite 含混淆代码。这些情况不单独证明恶意。后续更新应重新审查差异，不自动合并上游脚本。
