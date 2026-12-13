# 德州撲克勝率計算機 Poker Equity

單一 HTML 檔、零外部依賴的德州撲克勝率工具（繁體中文、手機優先）。

## 功能
- 完整 7 張牌型評估器：九大牌型類別、踢腳牌 tiebreaker、wheel 順子（A-2-3-4-5）、皇家同花順
- 選牌器：底牌 2 張 + 公共牌 Flop/Turn/River，含預設情境與隨機發牌
- Monte Carlo 勝率模擬：對 1–9 位隨機對手，2k/10k/50k 次，勝/平分/敗與 equity
- 補牌 Outs 計算：依提升後牌型分組、下一張與到 River 命中率
- 最終牌型分佈圖（canvas + 條列）
- 底池賠率 Pot Odds 與跟注 EV 計算

## 免責聲明
教育與機率學習用途的模擬工具；勝率為 Monte Carlo 估計值，對手假設隨機均勻分佈，不構成賭博或財務建議。

## 測試
`window.__app` 暴露 `evaluate`、`simulateEquity`、`calculateOuts`、`potOdds` 等核心邏輯，
jsdom 測試見 `~/workspace/tests-tmp/test-poker-equity.js`。
