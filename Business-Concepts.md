# Business concepts

## Strategies
The position sizing calculation also takes in consideration the strategy that is being used by the user to take a trade and the indicators used in this strategy.

Currently, the strategies are:

Bounce
Impulse Pull Back
Bollinger Band Mean Reversal
Capitulation

## Indicators
The position sizing calculation also takes in consideration the strategy that is being used by the user to take a trade and the indicators used in this strategy.

And the indicators are the following:
- ATR
- Stochastics
- Bollinger Band
- Simple Moving Average
- Exponential moving average
- Relative Strength
- Volume


## Risk Management
### Position Sizing
The position sizing is calculated based on the following variables:

- Current account size: 
  This is the current balance of the account, this value is updated when a trade is closed it may increase if there is a WIN or decrease if that is a loss.
  
- Risk per trade(%)
  This is the percentage from the user capital that will be used to calculate the position size. This should be a global configuration, and will be used for all strategies. The maximum value should be 3%.
  
- Entry price:
  This is the price where the user will enter the trade.
  
  How to calculate:
  High of the last candle + cents by stock price range(The range is define below)
  
Cents to add by stock range price table:

| **Min($)**|**Max($)**|**Cents($)**|
|---|---|---|
|0|5|0.01|
|5|10|0.02|
|10|50|0.03|
|50|100|0.05|
|100|100+|0.10|
	
- Entry limit price:
  This is the most the user is willing to pay to enter the trade. If the stock goes above/below this prices the buy/sell order will not be executed.
  
  How to calculate:
  Entry price + cents(The number of cents to add will depend on the strategy and should be configurable)

- Stop loss price:
  This is the price where the trade will be closed as a loss.
  
  How to calculate:
  Low of the last candle or previous candle  -  (0,02 cents or ATR(Depending on the strategy))
  
- Target price:
  This is the price where the trade is closed as a win.
  
  How to calculate:
  Entry Price + (Entry Price - Stop Loss Price) * Risk To Return Ratio
  
- Profit per share
  The profit per share in $
  
  How to calculate:
  Target Price - Entry Price
  
- Stop loss per share
  The loss per share in $ 
  
  How to calculate:
  Entry price - Stop Loss
  
- Risk to return ratio
  The current risk that user is willing to take in order to enter a trade. This value will have to be configurable depending on the strategy the user is using
  
- Number of shares
  This will define the number of shares that the user has to buy/sell in order to have the pretended return
  
- Return on account size(%)
  This the % that the capital will grow if the user has a win

## Stock

## Sectors

## Industries

## Account

## Trade

### Trade Status

### Journal and history
