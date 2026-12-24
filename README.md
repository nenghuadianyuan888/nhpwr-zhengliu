# 整流电源 · zhengliu.nhpwr.com

可控硅相控、高频开关与 IGBT 三条技术路线，6 V–200 kV、10 mA–30 kA，覆盖电解铝、铜锌电积、氯碱、水电解制氢、电镀、阳极氧化、晶体生长、军工试验等直流整流场景。

本仓库是 `zhengliu.nhpwr.com` 的纯静态站点源码（生成产物直接提交，无构建步骤），部署在 GitHub Pages。

## 结构

```
index.html                 首页
products/                  产品中心（6 条产品线，10000 个型号详情页）
solutions/                 应用方案（6 个行业）
news/                      资讯中心（500 篇，6 个栏目）
about/ contact/ faq/       公司页
en/                        英文站（如已生成）
sitemap.xml                sitemap 索引 → sitemap-pages/products/news.xml
robots.txt · llms.txt · rss.xml · 2fecfdbe0fb96a1b5c0c0b67cca3430e.txt
.github/workflows/deploy.yml   GitHub Pages 自动发布
scripts/indexnow.py        IndexNow 推送
scripts/baidu_push.py      百度主动推送
```

## 发布步骤

1. 新建仓库（Public），把本目录内容推到 `main` 分支：
   ```bash
   git init && git add -A && git commit -m "init zhengliu.nhpwr.com"
   git branch -M main
   git remote add origin git@github.com:<你的账号>/nhpwr-zhengliu.git
   git push -u origin main
   ```
2. 仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。
3. 仓库 Settings → Pages → Custom domain 填 `zhengliu.nhpwr.com`，勾选 Enforce HTTPS。
4. 在西部数码 DNS 添加记录：
   - 类型 `CNAME`，主机名 `zhengliu`，记录值 `<你的账号>.github.io.`
   - 若使用 apex 域或需要 CDN，可改为 Cloudflare 接管 DNS（保持 CNAME 不变）。
5. 等待证书签发（通常 10–30 分钟），访问 `https://zhengliu.nhpwr.com/` 验证。

## 索引推送

```bash
python3 scripts/indexnow.py           # Bing / Yandex / Seznam / Naver 即时推送
BAIDU_TOKEN=xxxx python3 scripts/baidu_push.py   # 百度主动推送（每日配额）
```

搜索引擎侧需手动提交 sitemap（每站一次）：
- Google Search Console：`https://zhengliu.nhpwr.com/sitemap.xml`
- Bing Webmaster：同上（IndexNow 已覆盖）
- 百度搜索资源平台 / 头条搜索站长平台 / 360 / 神马：提交 sitemap 与主动推送 token

## 维护

- 内容更新：重新生成后 `git add -A && git commit -m "update" && git push`，Actions 自动发布。
- 站点数据索引（页脚 AI/GEO 区块）随生成自动更新，无需手改。
