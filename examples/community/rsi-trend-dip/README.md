# RSI trend dip

Buys oversold dips only while price holds above the slow EMA trend filter.
Mean reversion against the trend loses money; this strategy only fades dips
inside an uptrend.

- Market: SIM BTCUSDT, 1 minute bars (synthetic sample catalog, 5000 bars)
- Entry: RSI(14) below 42 AND price above EMA(50), flat only
- Size: fixed 0.2 BTC
- Exit: 1.5% stop, 3% target, 240 bar time stop (risk.exit bracket)
- Starting balance: 100,000 USDT

## Reproduce

```sh
dotnet run --project examples/Bytex.Examples -- write-sample-catalog ./catalog 5000
dotnet run --project src/Bytex.Cli -- documents validate --document examples/community/<dir>/strategy.json
dotnet run --project src/Bytex.Cli -- backtest --config examples/community/<dir>/backtest.json --output ./reports
```

## Result (result.json)

5000 bars, 2025-01-01 to 2025-01-04. Orders 4, positions 1 closed.
End balance 100,065.25 USDT, realized PnL +65.25 USDT, fees 20.96 USDT,
max drawdown 87.31 USDT. One trade only: the synthetic series trends hard
and rarely dips below RSI 42 while above EMA(50). Reported as run, not tuned
to look better.

AI disclosure: AI tools drafted the document and this README; the validator
and backtest were run locally and the figures above are the engine output.
