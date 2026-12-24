# 电商商品快照采集器

保存 FastMoss 中文商品详情页的已渲染数据，按商品 ID 更新记录。

[下载 ZIP](https://github.com/AISKILLEcommerce/commerce-collector/archive/refs/heads/main.zip) · [全部项目导航](https://github.com/AISKILLEcommerce/ai-commerce-suite)

## 安装与准备

1. 下载上方 ZIP 并解压，打开解压后的项目目录。
2. 安装 Node.js 24 和 Chrome，在根目录执行 npm ci。使用专用 Chrome 配置，在 chrome://inspect/#remote-debugging 启用本地调试。

## 使用示例

打开获准访问的商品详情页，执行 node collect.mjs，检查 products.csv、products.json 和 products.sqlite。完成后关闭调试。

[原版说明与详细参数](README.original.md)

## 版本与范围

来自[综合仓库的原始目录](https://github.com/AISKILLEcommerce/ai-commerce-suite/tree/5d9ee0f3beda1d0b57b24b16563bf70e483dd46f/tools/commerce-collector)。公开快照不含个人配置及运行数据。未在全新环境完成端到端验证。
