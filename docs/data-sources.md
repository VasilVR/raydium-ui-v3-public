# Raydium Swap Data Sources

## Candlestick Chart
- The swap page chart requests OHLCV candles from Birdeye via the helper `birdeyeKlineApiAddress`, which targets the Raydium-hosted Birdeye proxy (`https://birdeye-proxy.raydium.io`).
- `useFetchPoolKLine` builds the URL with the selected base/quote mints, timeframe, and range, then fetches and merges pages of candles using SWR. The hook maps the response into `CandlestickData` objects and derives the latest close and 24h change.
- `CandleChart` consumes that hook, pushing the data into the `lightweight-charts` instance and surfacing the latest price/change to the UI.

## Current Price Display
- The current price shown above the chart is simply the last candle close returned by `useFetchPoolKLine`, exposed as `currentPrice` alongside the 24h percentage change.

## Swap Quote / Exchange Rate
- `useSwap` calls Raydium's swap-compute REST endpoint (`${SWAP_HOST}${SWAP_COMPUTE}swap-base-in|swap-base-out`) whenever both mints and a non-zero amount are present.
- The request includes the input/output mint addresses, amount (scaled to base units), slippage basis points, and desired transaction version. The API responds with a quote containing `inputAmount`, `outputAmount`, `priceImpactPct`, and the route plan.
- `SwapPanel` consumes that quote to populate the "From" and "To" token fields, converting the on-chain amounts back into UI decimals. This output amount is the effective exchange rate users see for buy/sell operations.

## Official References
- Source code for the swap charting hook lives in Raydium's open UI repository: [`src/hooks/pool/useFetchPoolKLine.ts`](https://github.com/raydium-io/raydium-ui-v3-public/blob/main/src/hooks/pool/useFetchPoolKLine.ts).
- The swap quote logic is implemented in [`src/features/Swap/hooks/useSwap.ts`](https://github.com/raydium-io/raydium-ui-v3-public/blob/main/src/features/Swap/hooks/useSwap.ts) within the same repository.
- Raydium's public API endpoints, including `swap-compute`, are documented in the official docs at [docs.raydium.io](https://docs.raydium.io/developer-and-api/raydium-api/swap-and-liquidity#swap).
