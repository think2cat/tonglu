# 童路近邻 · tonglu

童路近邻是深圳学校查询助手，帮助用户按地址或小区了解地图范围内的学校、学校资料和招生范围参考。真实查询在微信小程序中进行，官网提供产品介绍、交互示意与使用指引。信息仅作参考，不构成招生资格或录取承诺。

本仓库维护童路近邻官网静态页面和部署配置。

## 入口

- 官网：[tonglu.21ido.com](https://tonglu.21ido.com/)
- API 仓库：[think2cat/tonglu_api](https://github.com/think2cat/tonglu_api)
- 小程序仓库：[think2cat/tonglu_mp](https://github.com/think2cat/tonglu_mp)

### 小程序码
![童路近邻小程序码]([./web/assets/miniprogram-code.png])

官网已接入用户提供的正式小程序码与 LOGO。所有小程序入口打开扫码弹窗，支持保存原始小程序码、微信扫一扫及名称复制搜索。小程序码原图不裁剪、不重绘；手机浏览器下载行为因平台而异，也可长按图片保存。

## 官网功能

- 响应式产品介绍页：桌面双栏首屏、手机纵向布局、吸顶导航。
- 原创 SVG 邻里地图示意：地图标记与学校列表同步选中，支持切换招生范围标记示意。
- 功能说明：地址搜索、地图联动、本地最近搜索、模糊定位、学校资料、上报错误与意见建议。
- 招生范围说明：区分周边学校与范围命中；宝安已提供查询，龙华随新版小程序提供，以实际发布状态为准。
- 使用指引弹窗、名称复制、原生折叠 FAQ、键盘操作、焦点恢复和减少动态效果支持。
- 基础 SEO：标题、描述、canonical、Open Graph 和品牌图标。

官网不请求学校 API，不加载完整学校数据，也不请求地图服务。演示中 A/B/C 学校及地图均为明确标注的功能示意，不是真实地址或招生判断。页面不包含统计 SDK、Cookie 或后台密钥；仅用户点击复制按钮时写入剪贴板，不读取剪贴板。

## 本地预览

无需安装前端依赖或构建。用任意静态 HTTP 服务将 `web/` 作为根目录，例如 `python -m http.server 8080 --directory web`，浏览器访问 `http://localhost:8080/`。资源使用站点根路径，不建议直接以 `file://` 打开。

## 部署文件

- `web/index.html`：官网页面
- `web/assets/site.css`：响应式样式
- `web/assets/site.js`：功能示意、微信指引与复制交互
- `web/assets/logo.png`、`web/assets/favicon.png`：正式 LOGO 与由其缩小生成的浏览器图标
- `web/assets/miniprogram-code.png`：正式小程序码原图
- `web/assets/neighborhood.svg`：原创地图示意素材
- `deploy/nginx-tonglu.conf`：Nginx 站点配置
- `deploy/README.md`：部署与验证说明

## 版本历史

2026-11-13 发布官网产品介绍页。

| 日期 | 版本/提交 | 更新内容 |
|---|---|---|
| 2026-11-13 | 官网产品页 | 替换建设中页面，增加响应式布局、地图列表演示、范围说明、使用指引与 FAQ |
| 2026-10-15 | `156bf37` | 增加敏感文件忽略规则，准备公开仓库 |
| 2026-10-14 | `c09ee4e` | 初始化官网建设中页面、Nginx 配置和部署说明 |

## 说明

学校数据 API 由 `tonglu_api` 仓库独立维护。官网部署仅更新静态页面，不修改数据库、不重启 API、不改动 `/api/` 与 `/admin` 代理规则。具体备份、部署、回滚与验证见 `deploy/README.md`。
