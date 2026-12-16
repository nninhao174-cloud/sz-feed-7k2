# 山寨猎手 feed.json 数据格式（schemaVersion 1）

App 每隔 N 秒（默认 60）读取一次 feed.json。所有时间都是带 +08:00 的 ISO 字符串（UTC+8），金额单位 USDT（U），缺失为 null。
生成器：build_feed.py（只读调用 Bitget 统一账户 v3 接口），加 --bundle 同时生成 App 内置快照 web/feed.js。

## 顶层字段
- schemaVersion：固定 1
- generatedAt / generatedAtMs：生成时间，App 显示为“数据更新于 HH:mm”
- timezone："UTC+8"；source：数据来源说明
- bot：工位状态 { name, status: "working"|"idle", task, statusUpdatedAt }，来自 status.json
- account：{ equity 账户权益, usdtAvailable 可用, unrealizedPnl 浮动盈亏, positionMargin 持仓保证金, currency }
- positions[]：{ symbol, coin, side(long/short), qty, avgPrice, markPrice, value(数量×标记价), margin, leverage, marginMode(isolated/crossed), unrealizedPnl, pnlRate(小数), liqPrice, tp, sl, rr 盈亏比, tpPnl 止盈可赚U, slPnl 止损会亏U(负), openedAt }
- openOrders[]：{ orderId, symbol, coin, side, posSide, orderType, price, qty, value, tp, sl, createdAt, status }
- today：{ date, placed 下单, filled 成交, cancelled 撤单, closed 平仓笔数, wins, losses, grossProfit, grossLoss(负), netPnl, fees, winRate(0~1|null) }
- months[]（新的在前）：同 today 的统计字段 + month("YYYY-MM") + daily[{ date, netPnl, trades }] + uncountedCancels（撤单时间未记录的撤单数）
- trades[]（已平仓，新的在前）：{ positionId, symbol, coin, side, entry, exit, qty, value(入场价×数量), realizedPnl, fees, funding, netPnl(含手续费/资金费), tp, sl, rr, exitType(止盈/止损/手动平仓/其他), marginMode, openedAt, closedAt, openOrderId, closeOrderId }
- orders[]（全部开仓订单，新的在前）：{ orderId, symbol, coin, posSide, orderType, price, qty, status(filled/open/cancelled), placedAt, filledAt, cancelledAt, cancelledBy, source(bitget/补记/自动检测), backfilled, note }
- equityCurve[]（时间升序）：{ t, equity, kind: "realized"|"snapshot" }。realized 按已平仓净盈亏从当前余额回推（不含转入转出），snapshot 是生成器每次运行时记录的真实权益
- events[]（最近 50 条，新的在前）：{ id, type: "fill"|"tp"|"sl"|"close"|"cancel", t, symbol, text }。App 记住看过的 id，新出现的 tp/fill 放彩带，sl 闪红并震动
- notes[]：口径说明

## status.json（山寨猎手自己更新）
{"state":"working","task":"扫描 Bitget 涨幅榜","updatedAt":"2026-12-16T17:15:00+08:00"}
working：小人打字、屏幕滚 K 线；idle：喝咖啡 / 打盹。

## 统计口径
- 下单数按下单时间、成交数按成交时间、撤单数按撤单时间计入当天；输赢按每笔平仓净盈亏正负。
- 历史来自 /api/v3/trade/history-orders、/api/v3/position/history-position、/api/v3/trade/fills（全币种，最近 90 天，每段 30 天）。
- 当前状态来自 /api/v3/account/assets、/api/v3/position/current-position、/api/v3/trade/unfilled-orders、/api/v3/trade/unfilled-strategy-orders。
- Bitget 历史订单不返回已撤单，所以用本地 cancel_ledger.json 记账：上次还在挂单、这次消失且没有成交的订单自动记为撤单；之前的撤单标“补记”。
