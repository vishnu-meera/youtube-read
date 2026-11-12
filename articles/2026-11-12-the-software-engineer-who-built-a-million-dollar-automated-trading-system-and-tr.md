# The Software Engineer Who Built a Million-Dollar Automated Trading System (and Trades Just 10 Minutes a Day)

Imagine making nearly a million dollars in just six months, all while dedicating a mere 10 minutes a day to your craft. Sounds like a fantasy, right? For Malik, a full-time software engineer and systematic trader, it's his reality. His journey from novice trader to building a fully automated system generating substantial profits offers a masterclass in leveraging technology and discipline to conquer the markets.

## Malik's Trading Odyssey: From Frustration to Automation

Malik's path into trading began back in 2016, a common story filled with initial enthusiasm and subsequent setbacks. Like many, he started with no concrete plan, diving into day trading individual stocks. The results were predictable: he quickly lost 30% of his initial $20,000 account.

This early failure wasn't a deterrent but a catalyst. He shifted to **discretionary swing trading**, a slightly longer-term approach, and began to diligently study market structure. While he eventually broke even, consistent profitability remained elusive. He realized a critical flaw: his strategies lacked a robust process for selling and risk management. He found himself constantly "strategy hopping," jumping from one idea to the next without true conviction.

### The Hard Truths: Why Discretionary Trading Failed

By 2019, Malik was deeply frustrated. Despite accumulating a broad knowledge of trading concepts, the profits weren't materializing. This led to a period of intense introspection, forcing him to ask difficult questions: "Am I truly progressing, or just spinning my wheels? What does it *really* take to make money in these markets?"

This soul-searching led to a profound realization: successful trading isn't about guesswork or intuition; it requires three fundamental elements: **Edge, Conviction, and Process.** Crucially, for Malik, there was **absolutely no place for psychology** in his trading. Emotions, he understood, were the enemy of consistent returns.

### The Three Pillars of Systematic Trading

1.  **Defining Your Edge: What You're Truly Good At**
    Malik understood that every successful trader, like Warren Buffett with his deep fundamental analysis, plays to their unique strengths. His own background as a software engineer for over two decades at companies like Microsoft and Salesforce gave him an innate advantage in data analysis, strategy creation, and building robust systems. His edge wasn't about predicting the news; it was about identifying **timeless market tendencies** like momentum and mean reversion.

2.  **Unshakeable Conviction: The Power of Data-Driven Belief**
    An edge alone isn't enough; you need unshakeable conviction in it. This isn't blind faith but a belief forged in the fires of **rigorous backtesting**. By analyzing 42 years of historical data, Malik discovered the precise conditions under which his strategies made money and, just as importantly, when they lost money. This deep understanding allows him to "grind through tough drawdowns," knowing that his system's profitability will eventually reassert itself.

3.  **Building the Machine: Why Automation is Non-Negotiable**
    Malik's core limitation was consistency in execution during trading hours. With a full-time job and family, he couldn't sit in front of a screen all day making emotionally detached decisions. This weakness transformed into his greatest strength: the need to build an automated system. A machine, he reasoned, has no emotions, no fatigue, and can execute flawlessly, day in and day out. This necessity led to the birth of "WhiteLight."

## WhiteLight in Action: A Glimpse Behind the Algorithm

WhiteLight, Malik's proprietary automated trading system, is the embodiment of his three pillars. It's designed to consistently backtest, develop, and deploy strategies based on market data.

### The Simplicity Behind the Strategy: Decoding Market Tendencies

Malik's core strategies, while rigorously tested, are surprisingly simple. He uses classic moving averages to identify market trends.

*   **Identifying Trends with Moving Averages:**
    Imagine two lines on a stock chart: a **50-day moving average** (representing short-term price action) and a **250-day moving average** (representing long-term trends).
    *   When the price is above the 250-day moving average, and especially when the 50-day moving average is also above the 250-day, it signals a strong uptrend. This is when Malik's system looks to be "long" (buying).
    *   When the trend breaks – for example, the price falls below these moving averages – it signals an exit or a shift to a "short" position.

This isn't about predicting exact tops or bottoms; it's about riding the large, sustained trends. Malik demonstrates how simply following this rule on the Nasdaq 100 over decades would have generated significant wealth, without the need for complex indicators or emotional "bottom-fishing."

### The Daily Grind (or Lack Thereof): How WhiteLight Trades in Just 10 Minutes

Malik's system is remarkably hands-off. It only needs to run for the last 10-15 minutes of the trading day to make its decisions. This is how it works:

1.  **Data Acquisition:** WhiteLight downloads the latest market data for the chosen instruments (TQQQ, SQQQ, NDX) from Polygon.io. It also locally caches historical data for robustness.
2.  **Strategy Execution:** The system runs its seven internal strategies (a mix of trend-following and mean-reversion, for both long and short positions).
3.  **Position Sizing:** Based on the strategy's output, WhiteLight determines the optimal position size. For instance, if the market is bullish, it might decide to hold 30% of the portfolio in TQQQ and 0% in SQQQ. If bearish, it reverses.
4.  **Order Management:** WhiteLight connects to Malik's brokerage accounts (Fidelity and Alpaca) to execute the necessary buy or sell orders to adjust positions.
5.  **Fault Tolerance and Alerts:** The system is designed with robustness in mind. If a data source is down, it can fall back to cached data. If a broker rejects an order, it will retry. Crucially, it sends telemetry and alerts directly to Malik's phone, so he only intervenes if there's a critical issue requiring human oversight.

Here's a simplified look at the *logic* WhiteLight executes (not actual code, but an illustrative representation):

```python
# Simplified Logic of WhiteLight's Daily Decision-Making

def run_trading_strategy():
    # Step 1: Download/Load Latest Market Data
    # WhiteLight gets data for TQQQ, SQQQ, NDX
    latest_ndx_data = load_data("NDX") 
    latest_tqqq_data = load_data("TQQQ")
    latest_sqqq_data = load_data("SQQQ")

    # Step 2: Calculate Moving Averages (Example for NDX)
    # This is a core part of identifying the trend
    ndx_50_ma = calculate_moving_average(latest_ndx_data, period=50)
    ndx_250_ma = calculate_moving_average(latest_ndx_data, period=250)
    
    # Step 3: Determine Market Tendency & Strategy Output
    # Based on price relative to MAs, and other internal strategy rules
    current_market_trend = analyze_trend(latest_ndx_data.close, ndx_50_ma, ndx_250_ma)

    if current_market_trend == "BULLISH":
        target_tqqq_position_percent = 0.30 # e.g., 30% of portfolio in TQQQ
        target_sqqq_position_percent = 0.00
    elif current_market_trend == "BEARISH":
        target_tqqq_position_percent = 0.00
        target_sqqq_position_percent = 0.30 # e.g., 30% of portfolio in SQQQ
    else: # Sideways or uncertain
        target_tqqq_position_percent = 0.10 # Reduced exposure
        target_sqqq_position_percent = 0.00

    # Step 4: Connect to Brokerage Accounts & Execute Trades
    # WhiteLight checks current holdings and places orders to match target positions
    connect_to_brokerage("Fidelity")
    connect_to_brokerage("Alpaca")

    # For each account, adjust positions
    for account in active_accounts:
        current_tqqq_shares = get_shares(account, "TQQQ")
        current_sqqq_shares = get_shares(account, "SQQQ")
        portfolio_value = get_portfolio_value(account)

        # Calculate shares needed based on target percentage
        target_tqqq_shares = (portfolio_value * target_tqqq_position_percent) / latest_tqqq_data.close
        target_sqqq_shares = (portfolio_value * target_sqqq_position_percent) / latest_sqqq_data.close

        # Place orders (simplified: sells if too much, buys if too little)
        if current_tqqq_shares > target_tqqq_shares:
            sell_shares(account, "TQQQ", current_tqqq_shares - target_tqqq_shares)
        elif current_tqqq_shares < target_tqqq_shares:
            buy_shares(account, "TQQQ", target_tqqq_shares - current_tqqq_shares)
        
        # Similar logic for SQQQ
        if current_sqqq_shares > target_sqqq_shares:
            sell_shares(account, "SQQQ", current_sqqq_shares - target_sqqq_shares)
        elif current_sqqq_shares < target_sqqq_shares:
            buy_shares(account, "SQQQ", target_sqqq_shares - current_sqqq_shares)
        
        # Send alerts for any significant actions or errors
        send_telemetry_alert(f"Strategy executed for {account.name}. New positions: TQQQ={target_tqqq_shares}, SQQQ={target_sqqq_shares}")

    return "Daily strategy complete."
```

## Scaling Success: Beyond the Million-Dollar Mark

Malik's current goal is to continue scaling his system. He sees his current 7-figure portfolio as just the beginning, with the potential to reach 10 figures due to the system's inherent scalability. Because it's fully automated and operates on timeless market principles rather than individual stock picks or complex, overfitting indicators, WhiteLight isn't constrained by manual effort or the limitations of human psychology.

## Your Path to Systematic Trading: A Call to Action

Malik's journey highlights a powerful blueprint for aspiring traders, particularly those with a technical background:

1.  **Gain Market Experience (Manual Trading):** Before automating anything, get your hands dirty. Trade manually (even with small amounts) to understand market dynamics, feel the "pain and happiness" of trades, and develop an intuitive sense for price action.
2.  **Discover Your Edge:** What unique skills or insights do you possess? For Malik, it was combining his coding ability with recognizing basic market tendencies. Don't chase complex strategies if simple, robust ones work. Test hundreds of ideas if you must, but be critical: only a few will truly have an edge.
3.  **Learn to Code and Automate:** If you have a technical background, leverage it. Learn a language like Python, C#, or Java to model and backtest your ideas. This is where you build conviction through rigorous data analysis, seeing how your strategy performs across diverse market conditions over decades.
4.  **Build Your Process (or Use Existing Tools):** Develop the infrastructure to execute your strategies consistently. While Malik built WhiteLight from scratch due to the lack of options, tools exist today that can help with backtesting and automated execution, even connecting to brokerage accounts.
5.  **Embrace Conviction Over Emotion:** Your system will have drawdowns. Conviction, born from thorough testing, is what allows you to "grind" through these periods without abandoning a profitable system. Trust the math, not your gut.

As Malik puts it, "Don't believe everything whatever is there, especially on Twitter. Most of those strategies look good on maybe some specific periods of time, but they don't look great over a long period of time." His success is a testament to identifying a simple, robust edge and building a system that executes it flawlessly, leaving emotions out of the equation.

If you're intrigued by Malik's journey and want to explore his strategies further, you can find his public signals on [Collective2](https://collective2.com/details/129759328).