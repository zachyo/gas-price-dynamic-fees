# Gas Price Dynamic Fees Hook

This project implements a Uniswap v4 hook that dynamically adjusts LP fees based on network gas prices. The goal is to incentivize swaps during periods of high gas prices by lowering fees, and to capitalize on periods of low gas prices by increasing fees.

## How it works

The `GasPriceFeesHook` contract maintains a simple moving average of the gas price. This average is updated after every swap.

The moving average is calculated using the following formula:
`New Average = ((Old Average * Number of Swaps) + Current Gas Price) / (Number of Swaps + 1)`

Before each swap, the hook's `getFee` function is called. This function compares the current transaction's gas price (`tx.gasprice`) to the calculated moving average and adjusts the LP fee:

-   **High Gas Price:** If the current gas price is more than 10% *above* the moving average, the fee is halved (Base Fee / 2). This is intended to incentivize trading when network costs are high.
-   **Low Gas Price:** If the current gas price is more than 10% *below* the moving average, the fee is doubled (Base Fee * 2). This allows LPs to earn more during periods of low network congestion.
-   **Normal Gas Price:** If the gas price is within 10% of the moving average, the standard `BASE_FEE` (0.5%) is used.

The fee for the swap is then overridden with this newly calculated dynamic fee.

## Hook Implementation Details

The `GasPriceFeesHook` leverages several key Uniswap V4 hook functions:

-   **Constructor**: Upon deployment, the constructor initializes the `BaseHook` and immediately calls `updateMovingAverage()` to set an initial moving average gas price based on the `tx.gasprice` at the time of deployment.
-   **`getHookPermissions()`**: This function explicitly enables `beforeInitialize`, `beforeSwap`, and `afterSwap` to allow the hook to interact with these specific pool lifecycle events.
-   **`_beforeInitialize()`**: This hook is triggered before a new pool is initialized. It ensures that the pool is configured to use dynamic fees by checking the `key.fee` parameter. If the `DYNAMIC_FEE_FLAG` is not set, the initialization will revert.
-   **`_beforeSwap()`**: This hook is called before any swap operation. It's responsible for calculating the dynamic fee using the `getFee()` function and then overriding the pool's LP fee for the current swap using `LPFeeLibrary.OVERRIDE_FEE_FLAG`.
-   **`_afterSwap()`**: This hook is executed after a swap is completed. Its primary role is to call `updateMovingAverage()` to incorporate the gas price of the just-completed transaction into the moving average calculation, ensuring the dynamic fee remains responsive to current network conditions.

## Foundry

This project uses Foundry for development and testing.

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```