# 📊 Session Liquidity Levels

## 📌 Overview

A custom TradingView indicator developed using Pine Script v6 to automate the identification, calculation, and visualization of key trading session liquidity levels.

This project combines quantitative analysis, financial market data processing, and automation to reduce manual chart analysis.

## 📸 Indicator Preview

Demo Trade
![Demo Trade](./screenshots/demo-trade.png)
Settings
![Settings](./screenshots/settings.png)

## ✨ Features

- Automated New York and overnight trading session detection.
- Previous Day High and Low (PDH/PDL).
- Overnight High and Low (ONH/ONL).
- New York Session High and Low (NYH/NYL).
- Real-time tracking of developing session ranges.
- Customizable session times, colors, line styles, and visibility settings.
- Dynamic price labels and chart visualization.

## 🛠️ Technologies Used

- Pine Script v6
- TradingView

## ⚙️ Technical Implementation

- Time-based session detection using the America/New_York time zone.
- Quantitative calculations using historical and real-time price data.
- Persistent variables for tracking and storing session highs and lows.
- Conditional logic for detecting session transitions and updating price levels.
- Reusable functions for automated chart rendering and label management.

## 🚀 Installation and Usage

1. Open TradingView and navigate to the Pine Editor.
2. Copy the source code from `session-liquidity-levels.pine`.
3. Paste the code into the Pine Editor.
4. Save the script and select **Add to chart**.
5. Customize the indicator settings as needed.

## 👩‍💻 Author

Developed by Lindsey H.
