# Vultr退款和支付宝付款：余额能不能退、怎么提工单、怎么充值

**Vultr退款的规定很简单：服务不退款，充进去的余额和送的赠金也不退；要少花钱，只能少充、及时删除不用的服务器。** 付款可以用支付宝、PayPal 或信用卡，信用卡能只绑卡不充钱；还没有账号的先 [注册 Vultr](https://www.vultr.com/?ref=8985760)。下面每一条规定都对过 Vultr 自己的文档，出处网址列在本组织的仓库 **[vultr-vps-refund](https://github.com/vultr-refund/vultr-vps-refund)** 里。

**目录**：[**怎么少花冤枉钱**](#vultr退款推荐先按小时试少充钱) · [能不能退](#vultr能退款吗服务余额赠金都不退) · [停止扣费](#怎么停止扣费关机照样扣删除才停) · [扣错钱提工单](#扣错钱怎么提工单) · [支付宝充值](#vultr支付宝怎么充值) · [关闭账号](#怎么关闭-vultr-账号) · [出处对照表](#规定出处对照表和检查脚本) · [常见问题](#常见问题)

## Vultr退款推荐：先按小时试、少充钱

**钱退不回来，所以第一台服务器先开小一点的按小时试，合适再长期用；拿不准开哪款就选 1 核 2 GB，每月 $10。** 三款都按小时计费，开错了删掉只付用掉的小时：

> [!TIP]
> **拿不准就选性价比优先的 1 核 2 GB：每月 $10，装宝塔、跑一个网站够用，按小时计费，开错了删掉也就几美分。** 只想试试线路选 1 核 1 GB；要放几个网站选 2 核 4 GB，[领 $300 试用赠金注册](https://www.vultr.com/?ref=9644905-9J)，先用赠金试，新账号 30 天内有效，赠金用不完不退也不能提现。

<!-- 推荐方案三款表：由 businesses/vultr/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 性价比优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">普通型 1 核 1 GB</td><td align="center"><b>普通型 1 核 2 GB</b></td><td align="center">普通型 2 核 4 GB</td></tr>
<tr><td align="center">$5&nbsp;/&nbsp;月</td><td align="center"><b>$10&nbsp;/&nbsp;月</b></td><td align="center">$20&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">1 GB 内存 · 25 GB SSD</td><td align="center"><b>2 GB 内存 · 55 GB SSD</b></td><td align="center">4 GB 内存 · 80 GB SSD</td></tr>
<tr><td align="center">每月 1 TB 流量</td><td align="center"><b>每月 2 TB 流量</b></td><td align="center">每月 3 TB 流量</td></tr>
<tr><td align="center">试线路，用完就删</td><td align="center"><b>装宝塔、跑一个网站</b></td><td align="center">先用赠金试一个月</td></tr>
<tr><td align="center"><a href="https://www.vultr.com/?ref=8985760">注册开通</a></td><td align="center"><b><a href="https://www.vultr.com/?ref=8985760">👉 注册开通</a></b></td><td align="center"><a href="https://www.vultr.com/?ref=9644905-9J">领 $300 赠金开通</a></td></tr>
</tbody>
</table>

价格以 Vultr 购买页为准。充值按要用的金额充：一台 $10 的服务器开一个月就是 $10，先充一两个月的就够。

## Vultr能退款吗：服务、余额、赠金都不退

**不能退。Vultr 的退款规定写的是服务不退款、付过的钱是最终的、余额（credit）不退。** 具体到常见情况：

<table>
<thead>
<tr><th width="320" align="left">情况</th><th width="696" align="left">能不能退</th></tr>
</thead>
<tbody>
<tr><td align="left">充了钱没用完</td><td align="left">不退，留在余额里，以后开服务器继续用</td></tr>
<tr><td align="left">服务器开了几天不想要</td><td align="left">不退已经扣的小时费；删掉以后不再扣</td></tr>
<tr><td align="left">$300 试用赠金没用完</td><td align="left">不退、不能提现，到期作废</td></tr>
<tr><td align="left">加密货币充值</td><td align="left">文档单独写了不退</td></tr>
<tr><td align="left">扣错钱、重复扣款</td><td align="left">属于账单问题，开工单让客服查，见下一节</td></tr>
</tbody>
</table>

## 怎么停止扣费：关机照样扣，删除才停

**关机（Stop）不停止计费，因为 CPU、内存、硬盘、IP 还给你留着；要停止扣费，只能删除（Destroy）服务器。**

<p align="center"><img src="images/stop-billing.svg" width="100%" alt="Vultr 关机、删除、关账号的区别：关机照样扣费，删除才停"></p>
<p align="center">图 1：关机、删除、关账号，钱怎么算</p>

- 按小时计费，最少算 1 小时；普通服务器每月最多算 672 小时，满了这个月就不再加钱。
- 每月 1 日出上个月的账单。删除前先在 Billing 页看 Charges This Month（本月已产生的费用）。
- 服务器以外的东西也要删：快照每 GB 每月 $0.05，保留 IP、块存储也单独计费，不用就一起删掉。
- 删除会把硬盘数据一起删掉，要留的先下载到自己电脑，或者先做快照（快照也收费）。

关机、删除、注销账号的更多细节见 [Vultr 能退款吗](https://www.vultr-cn.com/tuikuan/?f=gh-refund)。

## 扣错钱怎么提工单

**觉得扣错了，先在 Billing 页看账单历史，对清楚是哪台服务器、哪一项；还是不对，开工单（Support → Open Ticket）让客服查。** 账单上意外的费用，常见原因是：还有服务在跑、关机了但没删除、流量超了套餐。

工单用英文写，写清这几样：

```text
Subject: Billing question about invoice <月份>
Hi, I was charged $<金额> on <日期> for <服务器名或 IP>.
I destroyed this server on <日期>, so I believe this charge is incorrect.
Could you please check it? Thank you.
```

- 金额、日期、服务器名在账单详情里都有，可以下载 PDF 或 CSV 版账单附上。
- 客服的回复在后台 Support 的工单列表里看。

## Vultr支付宝怎么充值

**Vultr支付宝充值在 Billing 下的 Make a Payment 里选 Alipay，选好金额点 Pay with Alipay，跳到支付宝付款；充进去的钱同样不退。**

<p align="center"><img src="images/alipay-steps.svg" width="100%" alt="Vultr 支付宝充值 6 步"></p>
<p align="center">图 2：支付宝充值的 6 步</p>

1. 登录后台，点顶栏的组织名，在 Billing 下点 **Make a Payment**。
2. 左边选 **Alipay**。还没有任何付款方式的，先填姓名和账单地址。
3. 选一个金额，或者点 Other 自己填；Other 里默认填的是欠款金额。
4. 提示同意服务条款的就勾上，点 **Pay with Alipay**，登录支付宝付款。
5. 回到后台看账单历史里有没有这笔。

不想先充钱的，可以用信用卡只绑卡：在 Credit Card 里勾“I just want to link my credit card - $0.00 deposit”。绑卡时看到一笔小额扣款，是银行的预授权，过几个工作日自动释放，不是真扣。支付宝付不了、银联卡怎么付，见 [Vultr 怎么用支付宝付款](https://www.vultr-cn.com/zhifubao/?f=gh-refund)。

## 怎么关闭 Vultr 账号

**先把所有服务删掉、结清欠款，再在后台的注销页关闭，或者开工单选 Account Cancellation；关闭以后账号和数据都不能恢复，余额也不退。**

1. 删除所有服务器、快照、保留 IP、块存储。
2. 在 Billing 页确认没有欠款。
3. 打开注销页（Billing 里的账户注销），点 Continue Closing Account，填原因，点 Close Account。
4. 或者开工单，类别选 Account Cancellation。

绑过的卡想删掉：Billing 页里卡片旁边的菜单能删，但账号里只剩一张卡时不让删，要先加一种别的付款方式。我们自己试过，提示是“You cannot remove this payment method without adding another one first.”

## 规定出处对照表和检查脚本

**上面每一条规定都对应 Vultr 文档里的一篇，17 条出处列在仓库 [vultr-vps-refund](https://github.com/vultr-refund/vultr-vps-refund) 的 `data/sources.csv` 里；`check_sources.py` 一条命令就能查这些文档还在不在、说法变没变。**

```bash
git clone https://github.com/vultr-refund/vultr-vps-refund.git
cd vultr-vps-refund
python3 check_sources.py      # 逐条检查 17 条出处
python3 check_sources.py 1 9  # 只查第 1、第 9 条
```

- 只用 Python 自带的库。每条出处取一次 Vultr 文档，看里面还有没有那条说法的关键词。
- 关键词找不到，说明那篇文档改过，要重新读原文再用这条说法。

## 常见问题

**Vultr退款多久到账？**
没有到账这回事，Vultr 不退款。扣错钱的，客服查实后怎么处理以工单回复为准。

**余额可以提现吗？**
不能。余额不退，只能留在账号里开服务器用。

**支付宝付款失败怎么办？**
先确认支付宝那边扣没扣钱；扣了没到账，开工单附上支付宝的付款记录。

**账号很久没用，开服务器提示要验证付款？**
我们遇到过这个提示：“Due to account inactivity, please verify your payment details”。要先用付款方式付一笔钱验证，之后才能开服务器。

**关机放着不用，会扣光余额吗？**
会。关机照样按小时扣费，扣到余额不够还会欠费。不用就删除。

[↑ 回到怎么少花冤枉钱](#vultr退款推荐先按小时试少充钱)
