Users can execute a swap privately or publicly. Users can supply liquidity privately or publicly. However, they interact with the liquidity pool which is in public (so people can track the volume, TVL). So, in each case, your contract needs to enqueue a public function that updates the pool with the new amounts of tokens. So this design would leak the amounts of tokens swapped but not the account that performed the swap. 

Uniswap v2 translated to Aztec.nr 

Pool exists publicly e.g. what tokens are in the pool, how many of each tokens
Trades and liquidity provision end up in public land to track metrics like volume and be up to date with pool TVL.
Swap privately or publicly
If swapping privately, you have to then enqueue a public function call that can update the pool with new amounts, so everyone can see the volume and new TVL of the pool. So, in public, one could see which tokens are being swapped and what amount but not who is swapping
The public swap would create a “transparent note” ([similar to what happens if you want to shield a public note](https://docs.aztec.network/developers/tutorials/writing_token_contract#shield))
The user has to later redeem this note in private to redeem their swapped amount
Supply liquidity privately or publicly.
Same as swap. enqueue a public function call that can update the pool with the new amounts, so everyone can see the current TVL of the pool
Emits a note corresponding to the LP-Token (if the user wanted to supply liquidity privately). Use the [transparent note paradigm](https://docs.aztec.network/developers/tutorials/writing_token_contract#shield)

Importantly, in public, people would know which pool (which tokens) and amount of tokens supplied but not who supplied it
Need authwits (approval) to let AMM swap your tokens. 
Stretch Goal: Add the following functionality. If only two pools exist: WETH/USDC and USDC/DAI, you can still swap WETH/DAI.