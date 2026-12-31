# RulesForQuantumultX

Quantumult X 专用规则集：**分流（Filter）+ 重写（Rewrite）**，按 App 归档。规则均来自 iPhone 真机抓包实测，文件头写明依据、误杀风险与放行说明。

## 规则清单

| App | 版本 | 分流 Filter | 重写 Rewrite（含自动 MITM） |
| --- | --- | --- | --- |
| 酷安 Coolapk | 16.7.7 | [Filter/Advertising/Coolapk.list](Filter/Advertising/Coolapk.list) | [Rewrite/Coolapk.conf](Rewrite/Coolapk.conf) |
| 豆瓣 Douban | 7.140.0 | [Filter/Advertising/Douban.list](Filter/Advertising/Douban.list) | [Rewrite/Douban.conf](Rewrite/Douban.conf) |

### 汇总文件（全部 App 合并）

不想逐个引用单 App 文件时，可直接用汇总文件，内容等价于上表全部规则去重合并：

| 汇总 | 路径 | 内容 |
| --- | --- | --- |
| 分流汇总 | [Filter/Advertising/Advertising.list](Filter/Advertising/Advertising.list) | 15 条（Coolapk 11 + Douban 12，去重 8 条） |
| 重写汇总 | [Rewrite/Advertising.conf](Rewrite/Advertising.conf) | 11 条规则 + 12 个自动 MITM 主机（两 App 去重合并） |

> 汇总文件是静态合并产物：新增或修改单 App 规则后需重新生成。各 App 的可选/调优注释项只保留在单 App 文件里。

## 使用方法

Raw 直链格式（`main` 分支，更新后链接不变）：

```text
https://raw.githubusercontent.com/Qpmzppqam/RulesForQuantumultX/main/<路径>
```

### 配置文件引用

```ini
[filter_remote]
https://raw.githubusercontent.com/Qpmzppqam/RulesForQuantumultX/main/Filter/Advertising/Coolapk.list, tag=Coolapk Ad, enabled=true
https://raw.githubusercontent.com/Qpmzppqam/RulesForQuantumultX/main/Filter/Advertising/Douban.list, tag=Douban Ad, enabled=true

[rewrite_remote]
https://raw.githubusercontent.com/Qpmzppqam/RulesForQuantumultX/main/Rewrite/Coolapk.conf, tag=Coolapk Rewrite, enabled=true
https://raw.githubusercontent.com/Qpmzppqam/RulesForQuantumultX/main/Rewrite/Douban.conf, tag=Douban Rewrite, enabled=true
```

也可以在 QX 的「分流 / 重写 → 引用 → 添加远程资源」里直接填上面四条 Raw 链接。

> 重写文件末尾的 `hostname = ...` 行会被 QX 自动并入 MITM，无需手动改 `[mitm]`；只需保持 QX 的**重写**和**MitM**开关打开，并已安装信任证书。

## 注意事项

- QX 规则**全局生效、不分 App**：用了相同广告 SDK 的其他 App 也会一并去广告；依赖激励视频发奖励的 App 会失效。
- 分流文件只拦第三方广告联盟域名，**主接口、图片 CDN、登录与风控域名均未列入**（见各文件头部 `NOTE`），不要自行扩大。
- 重写里的 `reject-dict` 依赖 App 对空 JSON `{}` 的容忍度，**首次启用请实测**；若出现页面空白、加载失败或开屏卡白屏，先注释对应重写行再验证（分流规则可保留）。
- 豆瓣的 `feed_ad`、`movie/ad`、`app_ads` 三条 `reject-dict` 是最需要真机确认的；异常时改 `reject-array` 或放行该条。

## 文件约定

```text
Filter/Advertising/<App>.list      QX 远程分流资源，行格式：HOST-SUFFIX,domain,reject
Rewrite/<App>.conf        QX 远程重写资源，行格式：正则 url reject[-dict|-img|-200]，末尾 hostname = 自动 MITM 列表
```
