# MVP List
E1 Finance is a M1 Finance clone, a finance and investing platform that provides tech-enabled investing tools to help investors build long term wealth.
## Hosting on Heroku (0.5 Day)
**11/16/2020**
* Setup hosting on Heroku
## Account Creation, Login, Authentication, and Guest / Demo Login (1.5 days)
**11/16/2020 - 11/17/2020**
* Users can sign up, sign in, and log out
* Users can use a demo login to login without signing up
* Users can only create a pie or buy/sell a stock when logged in
## Dashboard and Profile (1 day)
**11/18/2020**
* Users will have a private dashboard showing their portfolio
* The dashboard will show the total portfolio value and a value graph
* The profile will allow you to see your different investment portfolios (Brokerage, Roth IRA, ... etc)
* The dashboard will allow you to see your pie/investments
## Pies and Investments Details (1.5 days)
**11/19/2020, 11/24/2020**
* Each portfolio will be made up of many pies and stocks totalling to 100%
* Each pie is made up of slices which can be other pies or stocks
* Users can allocate percentages of their portfolio to pies and stocks through an edit page 
* Users will be able to share their pies with a show page
* This show page will show the historical performance of the pie/stock they shared
## Research, Search Stocks, and News (0.5 day)
**11/20/2020**
* There will be a research page linked in the navbar and nested inside will be the news, stocks, and other pies
* Default research page will have a sidebar showing SPY which tracks the S&P 500, the DIA which tracks the Dow Jones, and QQQ which tracks the NASDAQ 100 and the day's top news as the main content
* Users will be able to search stock tickers and pies and select multiple choices to add to their portfolio through the portfolio edit page
## Buy Stocks, Sell Stocks, Rebalance, Autobuy, Withdraw, and Deposit (1.5 days)
**11/20/2020, 11/25/2020**
* Users will start off with $1,000,000 and once they set up a pie they can press buy or sell
* Buying or selling will automatically allocate the money to the percentages they set in their pie by buying underweight stocks and selling overweight stocks
* Users can also buy/sell individual stocks or slices of their pie manually
* If the user changes their pie the actual stocks they hold will not change, and vice versa
* Have a separate rebalance button that buys/sells stocks to balance the portfolio to the set allocation
* Auto buy feature that automatically divides the user's buying power to the current pie's stock allocation percentages
* Users can deposit increasing user buying power and withdraw decreasing user buying power
## Fetch Stock Prices (BONUS) (.5 day)
**11/23/2020**
* Allow app to update portfolio value with stock data fetched from IEX Stock API by saving latest stock prices in the database
* Allow users to add new stock tickers to the database which will populate the rest of the necessary information with an API fetch
## Activity History and Account Holdings (BONUS) (.5 day)
**11/23/2020**
* All activities (buying stock, selling stock, rebalancing, auto-buying, withdrawals, deposits) will show up in activity history
* All stocks held by the user will show up in the holdings page
## Production README (.5 day)
**11/24/2020**