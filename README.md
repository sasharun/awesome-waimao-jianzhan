# 外贸建站资源大全 | Awesome Waimao Website Building

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg) [![Stars](https://img.shields.io/github/stars/sasharun/awesome-waimao-jianzhan?style=social)](https://github.com/sasharun/awesome-waimao-jianzhan) ![Last update](https://img.shields.io/badge/last%20update-2026--12-blue.svg)

> 一份精选并**长期更新**的**外贸建站**资源清单,聚焦**外贸网站建设、外贸网站制作、外贸网站设计**全流程。无论你想做**外贸独立站**、**询盘型 B2B 站**还是**工厂官网**,都能在这里找到趁手的**外贸建站系统**、主题模板、必备功能与插件、**外贸建站公司**与服务商、托管域名、Google SEO 与多语言方案,以及避坑指南和真实案例。面向工厂老板、贸易公司与外贸 SOHO,看完这一份,基本不用再到处翻。

---

## 📮 关于本清单

由 **Gavin**（[模酷科技 ModalCube](https://modalcube.com/?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) 主理人，做外贸站和谷歌 SEO）维护，长期更新。下面的资源都能自己 DIY；想找人做，看文末 [需要人帮你做？](#-需要人帮你做)。

开源配套：
- [nextjs-export-starter](https://github.com/sasharun/nextjs-export-starter) — Next.js 外贸/工厂询盘站模板
- [dulizhan-inquiry-checklist](https://github.com/sasharun/dulizhan-inquiry-checklist) — 有流量没询盘自查清单

下面是我整理的精选资源,长期更新,欢迎 Star ⭐ / PR。

---

## ⚡ 建站路线 30 秒

| 目标 | 推荐 | 备注 |
|------|------|------|
| 快速卖货 / 测品 | Shopify | 运维最少 |
| 内容 SEO + 可控成本 | WordPress / Woo | 要会维护 |
| B2B 询盘 / 工厂站 | Next.js 或轻量 WP | [starter](https://github.com/sasharun/nextjs-export-starter) |
| 华语一站式 | SHOPLINE / Shoplazza | 深度定制弱 |

详细独立站工具栈 → [awesome-waimao-dulizhan](https://github.com/sasharun/awesome-waimao-dulizhan)

---

## 📑 目录

- [📮 关于本清单](#-关于本清单)
- [🧭 建站方案对比与选型](#-建站方案对比与选型)
- [🛠️ 外贸建站系统与平台](#️-外贸建站系统与平台)
- [🎨 主题模板与页面构建器](#-主题模板与页面构建器)
- [🧩 外贸站必备功能与插件](#-外贸站必备功能与插件)
- [🌍 多语言与本地化](#-多语言与本地化)
- [🔍 Google SEO 与关键词工具](#-google-seo-与关键词工具)
- [🚀 托管、域名与加速](#-托管域名与加速)
- [💳 支付、客服与表单](#-支付客服与表单)
- [⚡ 性能、速度与安全](#-性能速度与安全)
- [🏢 外贸建站公司与服务商](#-外贸建站公司与服务商)
- [📚 教程、社区与设计灵感](#-教程社区与设计灵感)
- [❓ 常见问题(FAQ)](#-常见问题faq)
- [🧰 补充资源包](#-补充资源包)
- [🔗 相关清单](#-相关清单)
- [🤝 贡献](#-贡献)
- [📈 Star History](#-star-history)
- [📜 License](#-license)
- [🙋 需要人帮你做？](#-需要人帮你做)

---

## 🧭 建站方案对比与选型

先想清楚用什么程序做,再动手。这一节帮你在自建、WordPress、Shopify、SaaS 之间做决策。

| 方案 | 上手难度 | 定制 / SEO | 长期成本 | 适合谁 |
|---|---|---|---|---|
| **WordPress + WooCommerce** | 中 | 最高 | 低 | 看重 SEO 与询盘的 B2B / 工厂站,首选 |
| **Shopify** | 最低 | 中高 | 中(月费 + 佣金) | 想快速上线的 B2C 跨境卖家 |
| **国产 SaaS(店匠 / UeeShop 等)** | 低 | 中 | 中 | 要中文支持、快速起步的外贸团队 |
| **Next.js 等自定义自建** | 高 | 最高 | 长期最低 | 有开发资源、追求极致性能的品牌 |

- [LoySEO 外贸建站知识库](https://loyseo.com/) — 中文外贸视角,系统拆解 WordPress、主机、SEO 与维护成本,选型前值得通读。
- [Shopify 官方电商软件指南](https://www.shopify.com/zh/blog/ecommerce-software) — Shopify 官方对各类建站软件的横向梳理,帮你看清 SaaS 思路与边界。
- [自己建站 vs 花钱外包：算一笔账](https://modalcube.com/blog/diy-vs-outsource-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) — 时间、钱和返工风险摆一起比，纠结要不要外包时看。

## 🛠️ 外贸建站系统与平台

- 🌟 [nextjs-export-starter](https://github.com/sasharun/nextjs-export-starter) — 开源 Next.js 询盘站，适合工厂/B2B 先上线索站。

主流的**外贸建站系统**,从开源自建到托管 SaaS 都在这里。

- [WordPress](https://wordpress.org/) — 开源 CMS,W3Techs 统计约 37.7% 的网站在用(2026-12),配 WooCommerce 是外贸独立站最常用组合。
- [WooCommerce](https://woocommerce.com/) — WordPress 官方电商插件,免费开源,适合做 B2B 询盘站与跨境 B2C。
- [Shopify](https://www.shopify.com/) — 最成熟的电商 SaaS,开箱即用、App 生态庞大,B2C 跨境首选。
- [Shoplazza 店匠](https://www.shoplazza.com/) — 国产跨境 SaaS,支持 AI 建站、多语言多币种,适合预算有限的新手。
- [UeeShop](https://www.ueeshop.com/) — 经营多年的国产外贸建站平台,中文界面、一对一支持,自带 B2B 询盘与 B2C 商城系统。
- [Adobe Commerce(Magento)](https://business.adobe.com/products/magento/magento-commerce.html) — 企业级电商系统,适合大 SKU、多品牌、多仓的大型出口企业。
- [BigCommerce](https://www.bigcommerce.com/) — 海外主流电商 SaaS,内置功能较多,适合中型跨境业务。

## 🎨 主题模板与页面构建器

**外贸网站设计**从主题和页面构建器开始,优先选轻量、代码干净、对 SEO 友好的。

- [Astra](https://wpastra.com/) — 百万级安装的轻量 WordPress 主题,加载快、易定制,外贸站常用。
- [GeneratePress](https://generatepress.com/) — 极致轻量、代码干净的主题,速度与 SEO 党的最爱。
- [Kadence](https://www.kadencewp.com/kadence-theme/) — 现代块主题,内置模板库,搭 WooCommerce 做电商页很顺手。
- [Blocksy](https://creativethemes.com/blocksy/) — 面向 Gutenberg 与 WooCommerce 优化的免费现代主题。
- [Flatsome](https://flatsome.com/) — ThemeForest 上的常青 WooCommerce 主题,电商页面成熟、销量长期靠前。
- [WoodMart](https://woodmart.xtemos.com/) — 大量预制电商演示站、一键导入,适合快速起站。
- [Avada](https://avada.com/) — 老牌多用途建站主题,功能全、模板多,适合一站搞定展示站。
- [Elementor](https://elementor.com/) — 最流行的可视化拖拽页面构建器,无代码做出专业外贸首页与产品页。

## 🧩 外贸站必备功能与插件

一个能收询盘的外贸站,这些功能基本是标配。

- [WooCommerce](https://woocommerce.com/) — 产品目录、购物车、变体与价格管理的电商内核。
- [WPForms](https://wpforms.com/) — 拖拽式表单插件,自带验证码与反垃圾,做询盘表单防垃圾邮件首选。
- [Contact Form 7](https://contactform7.com/) — 经典免费表单插件,简单询价够用,配反垃圾插件更稳。
- [WP Mail SMTP](https://wpmailsmtp.com/) — 解决 WordPress 询盘邮件收不到的问题,通过正规 SMTP 把邮件发到你邮箱。
- [Rank Math](https://rankmath.com/) — 功能全面的 SEO 插件,标题 / 元描述 / 结构化数据 / sitemap 一站配置。
- [Yoast SEO](https://yoast.com/) — 老牌 SEO 插件,内容可读性与关键词优化引导清晰,新手友好。
- [外贸独立站搭建流程与 10 项验收标准](https://modalcube.com/blog/export-website-build-process?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) — 要准备哪些资料、4 周每周做什么、上线时逐项核对什么。
- [dulizhan-inquiry-checklist](https://github.com/sasharun/dulizhan-inquiry-checklist) — 上线后有流量没询盘,照这份开源清单逐项自查表单、信任和速度。

## 🌍 多语言与本地化

做多市场就绕不开多语言与多币种,hreflang 配错会直接伤 SEO。

- [WPML](https://wpml.org/) — 企业级多语言插件,深度集成 WooCommerce,多语言 / 多币种 / hreflang 完整。
- [Polylang](https://polylang.pro/) — 轻量免费的多语言方案,Pro 版集成 DeepL 机器翻译(需自备 DeepL API key),对速度影响小。
- [WooCommerce Multilingual(WCML)](https://wpml.org/documentation/related-projects/woocommerce-multilingual/) — 配合 WPML 翻译产品、分类与订单邮件,多币种按地区切换。
- [TranslatePress](https://translatepress.com/) — 所见即所得的前端翻译插件,直接在页面上点着翻,直观易用。

## 🔍 Google SEO 与关键词工具

外贸站靠 Google 自然流量带询盘,关键词与技术 SEO 是地基。

- [Google Search Console](https://search.google.com/search-console/about) — 免费,监控收录、索引、点击与多语言抓取,外贸站必装。
- [Google Keyword Planner](https://ads.google.com/home/tools/keyword-planner/) — 免费关键词工具,按国家看搜索量,做外贸选词的起点。
- [Ahrefs](https://ahrefs.com/) — 关键词库与外链分析极强,适合深挖国际长尾词与竞品。
- [Semrush](https://www.semrush.com/) — SEO + 广告全套工具,电商关键词与竞品分析强,SEM 一起做很方便。
- [Google Trends](https://trends.google.com/trends/) — 免费看关键词与品类在各国的热度趋势,验证选品与选词方向。
- 🌟 关于 Google SEO 的系统玩法,我单独整理了一份 [外贸 Google SEO 与询盘获客资源大全](https://github.com/sasharun/awesome-waimao-seo),需要深入的可以去看。

## 🚀 托管、域名与加速

海外打开速度直接影响排名和询盘转化,服务器尽量选海外节点。

- [Hostinger](https://www.hostinger.com/) — 价格友好、全球数据中心覆盖,WordPress 托管入门首选。
- [SiteGround](https://www.siteground.com/) — 性能与客服口碑好的海外主机,WordPress 官方推荐之一。
- [Cloudflare](https://www.cloudflare.com/) — 免费 CDN + WAF + DDoS 防护,全球边缘节点多,几乎是外贸站标配。
- [Vercel](https://vercel.com/) — Next.js 原生平台,免费静态托管 + 边缘网络,适合现代前端站点。
- [Namecheap](https://www.namecheap.com/) — 性价比高的域名注册商,续费透明,带免费隐私保护。
- [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) — 按成本价注册域名、不加价,适合长期持有 .com。

## 💳 支付、客服与表单

收款与即时沟通到位,海外买家才敢下单和发询盘。

- [PayPal](https://www.paypal.com/) — 海外买家最信任的钱包,跨境收款标配,覆盖国家与地区广。
- [Stripe](https://stripe.com/) — 开发者友好的信用卡处理,支持多币种,适合自定义结账与订阅。
- [PingPong](https://www.pingpongx.com/) — 面向中国卖家的跨境收款平台,本地收款账户、汇率成本低。
- [Tawk.to](https://www.tawk.to/) — 永久免费的在线客服 widget,坐席不限,适合预算紧的站点。
- [Crisp](https://crisp.chat/) — 一体化客服平台,带 AI 机器人与多渠道收件箱,适合规模化运营。

## ⚡ 性能、速度与安全

海外打开慢直接影响 Google 排名;安全没做好可能被挂马或丢询盘。

- [Google PageSpeed Insights](https://pagespeed.web.dev/) — 免费,基于 Core Web Vitals 给页面打分,与 SEO 排名信号相关。
- [GTmetrix](https://gtmetrix.com/) — 多地区测速 + 瀑布图,定位拖慢页面的资源很直观。
- [WP Rocket](https://wp-rocket.me/) — 口碑很好的 WordPress 缓存插件,开箱即可显著提速。
- [Wordfence](https://www.wordfence.com/) — 主流 WordPress 安全插件,防火墙 + 恶意扫描,守住站点安全。
- [WebPageTest](https://www.webpagetest.org/) — 专业测速工具,可指定全球节点测试真实海外加载体验。

## 🏢 外贸建站公司与服务商

不想自己折腾的,可以找服务商。下面是面向外贸独立站的服务方,合作前自己核一下口碑和方案。

- [LoySEO](https://loyseo.com/) — 教程出身、SEO 导向,提供询盘型页面与插件配置等外贸建站服务,自学资料也很丰富。
- [悦然跨境出海](https://www.1hxm.com/) — 提供 WordPress 成品模板与建站服务,配套大量录播课与免费模板下载。
- [UeeShop](https://www.ueeshop.com/) — 平台自带建站与运营支持,适合想要中文一对一服务的外贸团队。
- [Shoplazza 店匠](https://www.shoplazza.com/) — SaaS 自助 + 服务支持,支持 AI 建站快速起步。
- [模酷科技 ModalCube](https://modalcube.com/waimao-jianzhan?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) — 本清单维护者的工作室,做 Next.js 外贸询盘站 + 谷歌 SEO,价格在官网公开。

## 📚 教程、社区与设计灵感

自学路线、踩坑经验、设计参考,都在这里。

- [LoySEO 外贸建站教程](https://loyseo.com/tutorial/wordpress/) — 中文最全的免费教程之一,从域名主机到 SEO 上线全程实操。
- [悦然跨境出海课程](https://www.1hxm.com/wordpresskecheng) — WordPress 外贸建站录播视频,主题、Elementor、服务器配置一条龙。
- [知乎"外贸独立站"相关内容](https://www.zhihu.com/search?type=content&q=外贸独立站) — 大量实战长文与真实案例,适合边学边问。
- [Awwwards · WooCommerce 获奖站](https://www.awwwards.com/websites/woocommerce/) — 看高端电商站的视觉与交互,找设计灵感。
- [Land-book · 电商设计画廊](https://land-book.com/design/ecommerce) — 大量电商落地页设计参考,快速借鉴布局与配色。

---

## ❓ 常见问题(FAQ)

### 外贸网站用什么程序做好?

看目标。**以 Google SEO 拿询盘为主的 B2B / 工厂站**,首选 **WordPress + WooCommerce**:SEO 可控、数据自有、长期成本低。**想快速上线的 B2C 跨境卖家**,选 **Shopify** 更省心。要中文一对一支持就看国产 SaaS(店匠 / UeeShop)。有开发资源、追求极致性能的品牌,可考虑 Next.js 自建。拿不准可以 [把需求发给我](https://modalcube.com/contact?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) 按你的场景给建议。

### 外贸建站大概多少钱?

价格跨度很大。自己用 WordPress:域名约 10-20 美元/年 + 海外主机几十到一两百美元/年,主题插件可免费可付费,一年几百到几千元能搞定。Shopify 月费数十美元起 + 交易佣金 + App 费用,长期累计更高。找服务商做**外贸网站制作**则从几千到数万元不等,取决于功能、设计与多语言要求。警惕"几百元全包成品站",往往后台改不了、不利于 SEO。想看一个工厂站逐项的年度花费,可参考 [工厂外贸站一年要花多少钱](https://modalcube.com/blog/export-website-annual-cost?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan)。

### 外贸建站为什么不建议用国内服务器?

海外买家访问国内服务器普遍较慢,且未备案域名在国内主机上易受限。**外贸网站建设**应选**海外节点**(香港、新加坡、美西、法兰克福等)或 Hostinger / SiteGround 这类海外主机,再叠加 **Cloudflare CDN** 全球加速,把海外打开速度尽量控制在 2-3 秒内,对排名和转化都有帮助。

### WordPress 和 Shopify,外贸站到底选哪个?

简单说:**重 SEO、重内容、做询盘 → WordPress**;**重速度上线、做 B2C 投广告 → Shopify**。WordPress 自由度和 SEO 上限更高、长期更省钱,但需要一点维护;Shopify 托管省心、生态好,但有月费和佣金,URL 结构等 SEO 细节也受限。很多团队会先用 WordPress 把内容站做起来,再视情况扩展。

### 外贸网站怎么收到询盘不进垃圾箱?

两件事:一是表单端用 **WPForms** 这类插件,加上 **CAPTCHA(reCAPTCHA / hCaptcha)** 和黑名单,挡掉机器人垃圾询盘;二是发信端装 **WP Mail SMTP**,通过正规 SMTP 发信,避免询盘邮件被判垃圾或直接丢失。上线后务必真实测试一遍"提交表单 → 邮箱收到"的全链路。

### 做外贸站需要做多语言吗?

看市场。如果主要面向英语市场,先把英文站做扎实即可;要进多个非英语市场(德、法、西、阿等),再上 **WPML** 或 **Polylang** 做多语言,并正确配置 **hreflang**,否则可能被搜索引擎判为重复内容。建议先用英文跑通询盘,再按订单来源决定加哪些语言。

### 没有技术基础,能自己做外贸网站吗?

能,但要投入时间。跟着 LoySEO、悦然跨境出海这类中文教程,零基础一般几天到一两周能搭出一个像样的询盘站。如果你时间宝贵、想一步到位拿到 SEO 友好且可长期维护的**外贸网站制作**结果,也可以 [找人做](#-需要人帮你做),省下踩坑和返工的成本。

### 外贸建站后多久能有询盘?

建站只是起点,询盘靠的是后续的 **Google SEO + 内容 + 外链**(或配合 Google Ads)。一般纯 SEO 的新站,在内容和技术 SEO 到位的情况下,**3-6 个月**开始有自然流量与零星询盘是常见节奏;投广告则可以更快验证。指望"上线就来单"不现实,把站当成长期资产来运营。

### 选外贸建站公司要注意什么?

三点:① 数据归属——网站、域名、内容能不能完全归你,后续能否迁移,别被绑死在某个平台;② SEO 与速度——是否输出干净的 HTML 结构、能否过得了 Core Web Vitals,而不是堆特效;③ 交付与售后——是否真实测试过询盘链路、上线后改动如何收费。**外贸建站公司**报价差异大,先看交付内容再比价格。

---

## 🧰 补充资源包

### 官方 / 稳定资源

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) — 外贸站 SEO 的官方基础校对表。
- [Google 多语言 / hreflang 文档](https://developers.google.com/search/docs/specialty/international/localized-versions) — 多语言站上线前必须对照检查。
- [Cloudflare Turnstile Docs](https://developers.cloudflare.com/turnstile/) — 表单防垃圾询盘，适合替代强打扰验证码。
- [Google 电商站最佳实践](https://developers.google.com/search/docs/specialty/ecommerce) — 有目录、产品、价格或库存页面时，用来校对站点结构。

### 可复制模板

| 模板 | 直接复制的字段 |
|---|---|
| 外贸建站 Brief | 目标国家、目标客户、产品类目、语言版本、参考站、询盘方式、内容素材、上线时间 |
| 页面清单 | 首页、分类页、产品页、About、认证/案例、FAQ、Contact、隐私政策、Terms |
| 插件/应用审计 | 插件名、用途、是否必需、价格、性能影响、替代方案、续费日期、负责人 |
| 上线检查 | GSC、GA4、站点地图、robots、hreflang、表单收信、Turnstile、备份、移动端速度 |

---

## 🔗 相关清单

- [询盘转化清单](https://github.com/sasharun/dulizhan-inquiry-checklist)

- [Next.js 询盘 Starter](https://github.com/sasharun/nextjs-export-starter)

- [出海建站与品牌出海资源大全](https://github.com/sasharun/awesome-chuhai-jianzhan)
- [外贸独立站资源大全](https://github.com/sasharun/awesome-waimao-dulizhan)
- [外贸 Google SEO 与询盘获客资源大全](https://github.com/sasharun/awesome-waimao-seo)
- [工厂官网与制造业出海建站资源大全](https://github.com/sasharun/awesome-gongchang-website)
- [工厂获客与制造业出海获客资源大全](https://github.com/sasharun/awesome-gongchang-huoke)
- [找中国供应商与工厂核验资源大全](https://github.com/sasharun/awesome-china-supplier-sourcing)

---

## 🤝 贡献

欢迎 PR 补充优质资源!请遵循以下格式提交:

```
- [名称](真实URL) — 一句中文说明(20-40 字,讲清它解决什么)
```

要求:资源真实、当前可用,链接为官方 / 原始地址;说明客观、不含夸大营销。发现失效或重复的条目,也欢迎提 Issue 指出。

---

## 📈 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=sasharun/awesome-waimao-jianzhan&type=Date)](https://star-history.com/#sasharun/awesome-waimao-jianzhan&Date)

---

## 📜 License

本清单内容采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) 释出,可自由复制、修改与分发,无需署名。

---

## 🙋 需要人帮你做？

上面的资源够你自己搭起来。不想折腾的话,模酷可以帮你做,价格公开(以[官网价格页](https://modalcube.com/jiage?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan)为准):

| 服务 | 价格 / 周期 |
|---|---|
| 标准外贸站(英文独立站,域名和源码归你) | 15,000 元含税,交齐资料后约 4 周上线 |
| 老站技术整改(收录、速度、robots、sitemap 等,不重建) | 3,800 元 |
| 谷歌 SEO 基础(月报看 Search Console 数据,可随时停) | 2,000 元/月 |

> 先免费用:[查自己网站的谷歌排名](https://modalcube.com/check?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) · [《外包建站避坑指南》](https://modalcube.com/jianzhan-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan)
>
> 联系:[提交项目询单](https://modalcube.com/contact?utm_source=github&utm_medium=readme&utm_campaign=awesome-waimao-jianzhan) · 📧 qigaoxin@modalcube.com · 💬 微信 gav1nq

扫码加微信或关注公众号,有问题随时聊 👇

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="assets/qr-fuwuhao.png" width="170" alt="模酷科技微信"><br><b>模酷科技 · 微信</b><br><sub>建站咨询 · 案例 · 服务对接</sub></td>
    <td align="center" width="50%"><img src="assets/qr-gongzhonghao.png" width="170" alt="模酷科技服务号"><br><b>模酷科技 · 服务号</b><br><sub>外贸建站 · Google SEO · 出海干货</sub></td>
  </tr>
</table>

欢迎 PR 一起把它做得更好。
