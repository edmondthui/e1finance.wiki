# MVP List
E1 Finance is a M1 Finance clone, a finance and investing platform that provides tech-enabled investing tools to help investors build long term wealth.
## Hosting on Heroku
## Account Creation, Login, Authentication, and Guest / Demo Login
* Users can sign up, sign in, and log out
* Users can use a demo login to login without signing up
* Users can only create a pie or buy / sell a stock when logged in
## Dashboard and Profile
* Users will have a private dashboard showing their portfolio
* The dashboard will show the total portfolio value and a value graph
* The profile will allow you to see your different investment portfolios (Brokerage, Roth IRA, ... etc)
* The dashboard will allow you to see your pie/investments
## Pies and Investments Details
* Each portfolio will be made up of many pies and stocks totalling to 100%
* Each pie is made up of slices which can be other pies or stocks
* Users can allocate to whatever pies and stocks they want through an edit page to add/remove 
* Users will be able to share their pies with a show page
* This show page will show the historical performance of the pie/stock they shared
* Other users can "favourite/like" a pie and this allows them to search for that pie and add it to their portfolio
## Research, Search Stocks, Favorited Items, and News
* There will be a research page linked in the nav bar and nested inside will be the news, stocks, and other pies
* Default research page will have a sidebar showing SPY which tracks the S&P 500, the DIA which tracks the Dow Jones, and QQQ which tracks the NASDAQ 100 and the day's top news as the main content
* Users will be able to search through stock tickers and pies and favourite them to easily add them to their portfolio through the portfolio edit page
* Favorited stocks and pies will show up on the top of the search page
## Buy Stocks, Sell Stocks, Rebalance
* Users will start off with $1,000,000 and once they set up a pie they can press buy or sell
* This will automatically allocate the money to the percentages they set in their pie
* If the user changes their pie the actual stocks they hold will not change 
* Have a separate rebalance button that buys / sells stocks to automatically balance the portfolio to the new allocation
## Activity History
* All buys / sells will show up in activity history