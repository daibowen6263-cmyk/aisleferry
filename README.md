# AisleFerry

Offline blind stocktake and inventory reconciliation for small physical retailers using Shopify.

[Download releases](https://github.com/daibowen6263-cmyk/aisleferry/releases)

## What it does

- Split a location's Shopify inventory CSV into standalone, blinded count sheets for staff.
- Collect count returns, enter counts manually or using keyboard-style barcode scanners, request recounts and approve differences.
- Compare against a fresh inventory export before generating a candidate changes CSV.
- Work locally without an account, background service subscription, or automatic store writes.

## Quick start

1. Download and extract the portable ZIP from Releases.
2. Open `AisleFerry.html` with a current desktop browser. The optional Windows x64 launcher opens the same interface.
3. Choose **Try a sample count** before using real stock data. Read `START-HERE.txt` and the included terms.

The app has English and Simplified Chinese interfaces. The synthetic sample flow passed browser end-to-end tests; an x64 Windows launch and self-check succeeded. Live Shopify imports, real scanner hardware, and real merchant workflows have not been independently verified. Back up and preview every proposed inventory change before manually importing it. The Windows launcher is unsigned; use the HTML if Windows blocks it, without disabling security protections.

## 中文说明

面向 Shopify 实体商户的本地离线盘点工具。店长可以为员工分发不含账面库存的独立盘点页，集中收集结果、复点和审核，并生成待手动导入的库存变更 CSV。

无需登录，不直接连接或自动修改店铺。请先用内置样例体验。本仓库用于发布可试用的发行包；完整开发工程未公开。

Independent product, not affiliated with Shopify. Distribution and evaluation terms are included with the package.
