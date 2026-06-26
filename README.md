# Master's thesis repo by Beer

This repo contains the code for the master's thesis titled: *How Crypto Sentiment Affects New Investors: A Quantitative Analysis at the Global and Dutch Level*. The code is distributed over five Jupyter notebooks:

* `1_data_glassnode_processing.ipynb`: processes the global Glassnode data;
* `2_data_amdax_processing.ipynb`: processes the proprietary data of a Dutch crypto platform;
* `3_data_modelling.ipynb`: conducts the main modelling/regressions;
* `4_modelling_expansion.ipynb`: conducts further modelling; and
* `5_appendix`: contains code for simple data analysis and experiments belonging to the Appendix.
 
To run the code, data from both Glassnode and the Dutch crypto platform are required. Data from Glassnode is obtainable through: 

* https://studio.glassnode.com/charts/transactions.TransfersVolumeExchangesNet?a=BTC&c=usd
* https://studio.glassnode.com/charts/market.Mvrv?a=BTC&resolution=24h
* https://studio.glassnode.com/charts/market.BtcDominance?a=BTC
* https://studio.glassnode.com/charts/indicators.FearGreed?a=BTC
* https://studio.glassnode.com/charts/market.RealizedVolatilityAll?a=BTC
* https://studio.glassnode.com/charts/addresses.NewNonZeroCount?a=BTC
* https://studio.glassnode.com/charts/market.PriceUsdClose?a=BTC
* https://studio.glassnode.com/charts/derivatives.DvolOhlc?a=BTC&resolution=24h
* https://studio.glassnode.com/charts/derivatives.FuturesFundingRatePerpetual?a=BTC

while the other data is private/only available upon request.

For running the code, run the following:

```bash
python -m venv env
source env/bin/activate # on Windows: env\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Then run the notebooks in order (1 through 5). For a reproducible environment with pinned dependencies, replace `requirements.txt` with `requirements-lock.txt` in the aforementioned pip command.

## License

Copyright (c) 2026 · All Rights Reserved.
Unauthorized use, reproduction, or distribution of this code is strictly prohibited.