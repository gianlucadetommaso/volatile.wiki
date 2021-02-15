In order to argue whether the information provided by Volatile were any useful in the past, we offer the possibility to run a "tournament", where a set of bots trades daily according to some pre-fixed strategies, which are described further below. Please mind that the tournament is a *simplified* market scenario where bots are allowed to buy and sell once a day, only and exactly at adjusted closing prices. Price variations intra-trading session, transaction fees, slippage and dividends are currently not simulated. You can run the tournament as follows:
```ruby
python tournament.py
```
By default, the tournament runs over the last month. However, you can change approximate start and end date by adding corresponding flags to the command above , e.g.: `--start 2020-12-01` and `--end 2021-01-26`. Furthermore, bots start with an initial capital of 100000 USD; if you instead wanted, let us say, 5000 EUR, you can add the flags `--capital 5000` and `--currency EUR`. 

While the tournament is running, you will be able to see its current state parsed in your shell. For example:

<img width="1013" alt="Screenshot 2021-02-01 at 19 57 11" src="https://user-images.githubusercontent.com/32386694/106504791-54d97280-64bf-11eb-8acc-4675eeb2d3e1.png">

For every day of the tournament and each bot, you can see its total capital, how much of it is invested and uninvested, a list of stock the bot owns and a portfolio risk measure (see technical section). When the tournament is over, plots of capitals and risks over time like the following ones are respectively saved in the current directory as `tournament_capitals.png` and `tournament_risks.png`.

<img width="1154" alt="Screenshot 2021-02-01 at 19 48 58" src="https://user-images.githubusercontent.com/32386694/106504137-75ed9380-64be-11eb-8087-f1ce5d694468.png">
<img width="1141" alt="Screenshot 2021-02-01 at 19 49 12" src="https://user-images.githubusercontent.com/32386694/106504140-771ec080-64be-11eb-9229-75076744b3bc.png">

In this case, Betty and Eddy lead the way, but they also own the most risky portfolios.