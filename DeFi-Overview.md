# Decentralized Finance

There are a lot of projects called themselves **DeFi (Decentralized Finance)**.

However, **DeFi** is a complex definition relating to multiple components.

There are some essential components included such as Automated Market Maker, Order Book or Liquidity Pool.

Each component might cover other ones in some specific implementation (Unique Selling Point).


# Abbreviation

* Decentralized Finance -> **DeFi**
* Automated Market Maker -> **AMM**
* Decentralized Exchange -> **DEX**


# Story

As the previous article [Blockchain-The-Easyway](https://github.com/sirhung1993/hodler-pool/wiki/Blockchain-The-Easy-Way), there are several issues relate to centralized finance system such as information manipulation or cheats.

In addition, centralized finance is not accessible for anyone. It does require the identity information and accessibility to the local finance-service providers.

There is a demand to **"migrate"** conventional Centralized Finance Businesses to Decentralized ones such as lending or stock exchanging in order to provide more utilities/features in the Blockchain Networks.

[[/static/ecosystem.jpeg|Cardano Ecosystem Infographic]]
`(source : https://twitter.com/Cardians_/status/1419477237217120256/photo/1)`

Furthermore, there is still a centralized point in **Blockchain/Crypto Currencies** world is the **Crypto Exchanges**. As of September 2021 the asset/liquidity in the exchanges is about 10-15% of market volume.

For trading crypto asset, the users must transfer their asset to **Exchange's Wallet** -> lose the asset ownership and suffer the risk of being hacked without any insurance.

**DeFi** could be an alternative exchange to solve this, there are a lot of **DeFi** implementations (as the image above).

Let's investigate about several **DeFi components**


# Components

## Order Book

[[/static/Order_book_depth_chart.gif| Order book animation]]
`source https://en.wikipedia.org/wiki/File:Order_book_depth_chart.gif`

*Order Book* is a core component in centralized Exchanges such as Binance or Coinbase.

* Recording all Buy/Sell bid
* The price is calculated by the equilibirum range between Buy and Sell bids

## AMM

### Liquidity

[[/static/DeFi_liquidity.png | Liquidity example]]

Liquidity is an asset characteristic. It defines how ease to convert asset to another ones or cash.

In most of the case, cash is the most liquid asset (without high inflation-rate).

Quantitative metrics are:

* Required duration to convert asset (how quickly)
* Slippage (how much)

Take the image above as an example :

1. Hung want to trade home for gold.
2. **P_hc** is the home price in cash and this step cost **T_hc** days to complete
3. **P_cg** the the gold price in cash and this step cost **T_cg** hours to complete
4. Liquidity is calculated by how much slippage of gold in the interval **T_hc + T_cg**

Practically liquidity calculation is based on how quickly the asset is converted to cash with a small slippage.

### Liquidity Pool 

This is a core component in almost **DeFi** projects. **Total Value Locked** is the metrics to measure how big the pool is.

[[/static/DeFi_liquidity_pool.png|liquidity pool diagram]]

* **Liquidity Provider** transfer their asset to the pool -> **Yield Farming** by collecting fee and reward
* **Trader** trade/swap asset from the pool with a small fee
* **Lender** lock their collateral to the **DeFi** -> fixed the position with a specific asset 

# References

1. [coin68.com](https://coin68.com/top-cac-amm-auto-market-maker-cua-crypto-nam-2021/)
2. [Bitcoin statistic](https://coinmarketcap.com/currencies/bitcoin/markets/)
3. [Liquidity Pool](https://academy.binance.com/en/articles/what-are-liquidity-pools-in-defi)