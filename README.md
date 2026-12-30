# Bitcoin-bot

Here is the README for Bitcoin Bot Arena, based on your HTML, CSS and JavaScript implementation.

# ₿ Bitcoin Bot Arena

**Bitcoin Bot Arena** is an interactive Bitcoin trading simulation where users can compete against an automated trading bot in a simulated BTC/USD market.

The application generates artificial Bitcoin price movements, visualises market trends, and allows users to buy and sell simulated Bitcoin while an AI-inspired bot makes trading decisions using moving averages and the Relative Strength Index (RSI).

It also includes a simulated South African bank withdrawal feature that converts game cash from USD to ZAR.

> **Disclaimer:** This is an educational trading simulation. It does not connect to cryptocurrency exchanges, execute real trades, or transfer real money.

## Features

### 1. Simulated Bitcoin Market

- Starts with a simulated Bitcoin price of $60,000.
- Generates artificial market movements automatically.
- Updates the market every 700 milliseconds.
- Displays the current BTC/USD price.
- Tracks market price history.
- Displays price movements on an interactive canvas chart.

### 2. Personal Trading Account

Users start with $10,000 in simulated cash.

Available actions:

- Buy 25% of available cash in Bitcoin.
- Sell 25% of current Bitcoin holdings.
- Monitor available cash.
- Track Bitcoin holdings.
- Monitor total portfolio value.
- Compare portfolio performance against the bot.

### 3. Automated AI Trading Bot

The automated bot starts with the same $10,000 balance as the user.

Its trading strategy uses:

- **5-period Simple Moving Average (SMA):** Fast moving average.
- **15-period Simple Moving Average (SMA):** Slow moving average.
- **Relative Strength Index (RSI):** Momentum indicator.

The bot identifies potential trading opportunities based on moving-average crossovers and RSI conditions.

Its trading behaviour includes:

- Buying when a bullish crossover occurs and RSI is below 70.
- Selling when a bearish crossover occurs or RSI exceeds 78.
- Buying with 60% of available cash.
- Selling its entire Bitcoin position when a sell signal occurs.

### 4. Interactive Trading Chart

The application uses HTML Canvas to display:

| Chart Element | Meaning |
|---|---|
| Blue line | Bitcoin price |
| Amber line | 5-period moving average |
| Grey line | 15-period moving average |
| Green ▲ | Bot buy transaction |
| Red ▼ | Bot sell transaction |

The chart automatically updates as new simulated prices are generated.

### 5. Trade Log

The trade log records trading activity, including:

- User purchases.
- User sales.
- Bot purchases.
- Bot sales.
- Withdrawal transactions.

The log displays the latest 40 transactions.

### 6. South African Withdrawal Simulation

Users can simulate withdrawing available USD cash into South African rand.

Supported banks include:

- FNB
- Standard Bank
- Absa
- Nedbank
- Capitec
- Discovery Bank
- TymeBank
- African Bank
- Investec

The application uses a fixed demonstration exchange rate:

`1 USD = R18.20`

Withdrawal features include:

- Bank selection.
- Withdrawal amount input.
- Available cash display.
- Maximum withdrawal option.
- Live ZAR conversion preview.
- Withdrawal validation.
- Total withdrawn amount tracking.

**Important:** The withdrawal feature is purely simulated. No bank account information is collected and no real funds are transferred.

## Technologies Used

- **HTML5:** Application structure.
- **CSS3:** Styling, responsive layouts and theme support.
- **JavaScript:** Trading simulation, bot strategy and application logic.
- **HTML Canvas:** Market chart rendering.
- **Bootstrap 5.3.3:** External CSS framework reference, with custom inline styling and Bootstrap-compatible utility classes.

The application does not require a backend server or database.

## Getting Started

### Requirements

- A modern web browser.
- A text editor such as Visual Studio Code.
- Internet access if you want to load the external Bootstrap stylesheet.

### Installation

1. Download or clone the project.
2. Save the HTML file as `index.html`.
3. Open the project folder in Visual Studio Code.
4. Launch the application using a browser or Live Server.

Alternatively, open `index.html` directly in your browser.

## How to Use

### Step 1: Start the Market

Click **Start** to begin generating simulated Bitcoin prices.

The market updates automatically, and the bot begins analysing price movements.

### Step 2: Trade Bitcoin

Use the trading controls:

- **Buy 25%:** Invest 25% of available cash into Bitcoin.
- **Sell 25%:** Sell 25% of your current Bitcoin holdings.

### Step 3: Monitor Performance

Compare your portfolio value with the AI Bot's portfolio.

The leading portfolio is highlighted automatically.

### Step 4: Withdraw Simulated Funds

1. Click **Withdraw**.
2. Select a South African bank.
3. Enter the USD withdrawal amount.
4. Review the ZAR conversion.
5. Click **Confirm**.

The simulated withdrawal is deducted from available cash and added to the withdrawn total.

### Step 5: Stop or Reset

- Click **Stop** to pause the simulation.
- Click **Reset** to restore the original balances and restart the market from its initial state.

## Trading Logic

### Market Price Simulation

The market uses random price changes combined with a periodically updated trend component.

The generated prices are artificial and do not represent actual Bitcoin market data.

### Moving Average Strategy

The bot compares short-term and longer-term moving averages to identify potential market direction.

- Fast SMA above slow SMA: Potential bullish trend.
- Fast SMA below slow SMA: Potential bearish trend.

### RSI Strategy

The RSI indicator measures recent upward and downward price movements.

The bot uses an RSI threshold above 78 as an additional sell condition.

## Project Structure

```text
Bitcoin-Bot-Arena/
│
├── index.html
└── README.md
```

The application is self-contained, with its HTML, CSS, JavaScript and trading logic included in one file.

## Design and Interface

The application uses a clean trading-dashboard design.

Features include:

- Responsive layout.
- Light and dark theme support.
- Portfolio comparison cards.
- Market price chart.
- Trading buttons.
- Withdrawal modal.
- Live trade activity log.

The colour scheme uses green for positive trading activity, red for negative activity, blue for Bitcoin price movements and amber for moving averages.

## Future Improvements

Possible enhancements include:

- Integrating live BTC/USD market data.
- Adding more sophisticated trading strategies.
- Introducing configurable bot difficulty levels.
- Adding additional technical indicators such as MACD and Bollinger Bands.
- Saving trading history and performance statistics.
- Introducing multiple competing trading bots.
- Adding leaderboards and trading competitions.
- Supporting adjustable starting balances.
- Adding configurable trading fees and transaction costs.
- Integrating secure authentication and persistent user accounts.
- Adding historical market replay.

## Important Security and Financial Notes

This project is a simulation, not a financial service.

- No real cryptocurrency is purchased or sold.
- The Bitcoin price is randomly generated.
- The bot is rule-based and does not use machine learning.
- The USD/ZAR conversion rate is fixed at R18.20.
- Withdrawals do not connect to banking infrastructure.
- Portfolio performance does not represent actual investment returns.

Any future integration with real exchanges or banking services would require secure backend infrastructure, appropriate authentication, regulatory review and proper transaction verification.

## Author

**Created by:** Lona Matshingana
**Location:** Republic of South Africa
**Year:** 2026
**Contact:** matshinganalona@gmail.com

---

*Bitcoin Bot Arena — Trade the simulation. Challenge the bot. Master the market.*

Code correction before publishing: Your Bootstrap CDN `<link>` tag is malformed. Use:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
```

Also, the current bot is a rule-based automated trading bot, rather than a machine-learning AI.
