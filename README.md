# How Much Data Does an Optimized Portfolio Need to Beat 1/N?

**Final project for ESE 4020, University of Pennsylvania, Fall 2026**

A mean–variance portfolio is optimal when expected returns and covariances are known, but with estimated inputs it often loses to simply splitting money equally across assets (1/N). This project asks: **for each way of estimating the inputs, how many months of history does a mean–variance portfolio need before its Sharpe ratio beats that of 1/N?** We study ten US industry portfolios using a Monte Carlo simulation in which the true parameters are known, a sensitivity analysis of the assumed truth, and a rolling backtest on 100 years of real data.

## Summary

**The sample mean–variance portfolio needs about 42 years of monthly data to beat 1/N. Shrinking the means toward their common average cuts this to about 14 years.** Covariance shrinkage barely helps, and forecasting returns, including with flexible machine-learning models, makes it worse. The error that makes optimization lose to 1/N lies in the means, not the covariance. On real data, no method significantly beats 1/N.

## Motivation

Mean–variance theory (Markowitz, 1952) holds weights proportional to $\Sigma^{-1}\mu$, where $\mu$ and $\Sigma$ are the assets' expected excess returns and covariance matrix. In practice both are estimated from past returns, and the optimizer treats sampling noise as signal. DeMiguel, Garlappi and Uppal (2009) found that none of fourteen optimized strategies consistently beat 1/N out of sample. Whether an investor should optimize therefore depends on how much history they have.

![Estimation error](figures/estimation_error.png)

The ten industries' mean excess returns lie between 0.53% and 0.91% per month, while their monthly volatility is 4.6% to 8.3%. With 5 years of data, each mean's 95% interval is wider than the spread between the industries, and even 20 years of data cannot tell them apart.

## Data

Monthly value-weighted returns of 10 US industry portfolios and the one-month Treasury bill rate from [Kenneth French's Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html), July 1926 to October 2026 (1,204 months). The notebook downloads both files directly, so no data are stored in this repository.

![Growth of $1 by industry](figures/industry_growth.png)

| Component | Definition |
|---|---|
| Returns | Monthly excess returns (industry return minus the T-bill rate) of 10 industries |
| Simulated truth | Full-sample mean and covariance of the real returns |
| Simulated histories | 1,000 per length, 18 lengths from 60 to 3,840 months |
| Backtest windows | Rolling 60, 120 and 240 months |

French rebuilds the portfolios from the latest CRSP data every month, so a later download can shift the numbers slightly. The results below use the October 2026 release.

## Methodology

Every optimized method estimates $\hat\mu$ and $\hat\Sigma$ from a history of returns and holds $\hat w = \hat\Sigma^{-1}\hat\mu$. The methods differ only in how they estimate the two inputs:

| Method | Mean | Covariance |
|---|---|---|
| Sample (baseline) | Sample mean | Sample covariance |
| Ridge forecast | Ridge forecast of next month | Sample covariance |
| Random forest | Random forest forecast | Sample covariance |
| Neural network (MLP) | MLP forecast | Sample covariance |
| Ledoit–Wolf | Sample mean | Shrunk toward a scaled identity |
| Mean shrinkage | Means shrunk toward their average | Sample covariance |
| Mean shrinkage + LW | Means shrunk toward their average | Shrunk toward a scaled identity |

Every tuned quantity is chosen by time-ordered cross-validation inside the history, so no method sees the future.

- **Monte Carlo simulation.** Histories are drawn from a normal distribution with known parameters. Each method is fit on a history and scored with the true parameters, which gives its exact Sharpe ratio. The **crossover** is the history length at which a method's average Sharpe ratio first exceeds that of 1/N. Intervals come from 5,000 bootstrap resamples of the simulated histories.
- **Rolling backtest.** Each month, every method is fit on the previous 60, 120 or 240 real months and held for the next month, with weights scaled to one unit of predicted volatility. Intervals come from a 12-month circular block bootstrap.

## Results

### Months of History Needed to Beat 1/N

| Method | Crossover (months) | 95% interval | Change vs. sample (95% interval) |
|---|---|---|---|
| Sample (baseline) | 508 | (491, 524) | — |
| Ridge forecast | 546 | (525, 564) | +37 (+21, +58) |
| Random forest | 1,447 | (1,329, 1,567) | +939 (+825, +1,067) |
| Neural network (MLP) | 576 | (539, 613) | +67 (+39, +109) |
| Ledoit–Wolf | 492 | (473, 507) | −16 (−27, −11) |
| **Mean shrinkage** | **166** | **(155, 182)** | **−342 (−362, −320)** |
| Mean shrinkage + LW | 160 | (148, 175) | −348 (−368, −326) |

Every change relative to the sample portfolio is statistically significant (paired bootstrap).

![Gap vs. history length](figures/gap_vs_length.png)

With known parameters the mean–variance portfolio earns a monthly Sharpe ratio of 0.181 against 0.143 for 1/N, so optimization can gain at most 0.038. Every method starts well below 1/N and approaches that bound, but at very different speeds. With 5 years of data the sample portfolio trails 1/N by 0.076, twice what perfect knowledge could gain. Mean shrinkage closes most of that gap, while Ledoit–Wolf, which only improves the covariance, barely moves the curve. The simulated moments of the sample portfolio match the closed-form formulas of Kan and Zhou (2007) at every length (largest deviation 2.0 standard errors).

![Forecasters vs. history length](figures/forecasters_gap_vs_length.png)

All three forecasters need more data than the sample portfolio, and the more flexible the model, the more data it needs. In the simulation, returns are independent from month to month, so the extra parameters only fit noise.

### Is the Result Robust?

| Simulated truth | Sample | Mean shrinkage |
|---|---|---|
| Full sample, main seed | 508 | 166 |
| Full sample, two new seeds | 489 and 513 | 167 and 172 |
| First half, 1926–1976 | 312 | 207 |
| Second half, 1976–2026 | 368 | 110 |
| 20 resampled truths, median (5th, 95th percentile) | 248 (120, 678) | 171 (92, 686) |

![Sensitivity](figures/sensitivity.png)

New seeds move the crossovers by at most about 20 months. The level of each crossover depends strongly on the assumed truth: truths with more signal $\theta^2 = \mu^\top\Sigma^{-1}\mu$ need less data. The ranking does not change. Mean shrinkage needs significantly less data than the sample portfolio in every setting with 1,000 histories, and less in 18 of the 20 resampled truths.

### Real Data

Sharpe ratio gap to 1/N in the rolling backtest (monthly, 95% block-bootstrap intervals; * marks an interval that excludes zero):

| Method | W = 60 | W = 120 | W = 240 |
|---|---|---|---|
| 1/N Sharpe ratio | 0.148 | 0.167 | 0.169 |
| Sample (baseline) | −0.088 (−0.171, −0.007)* | −0.071 (−0.144, −0.001)* | −0.043 (−0.100, +0.012) |
| Ridge forecast | −0.063 (−0.140, +0.012) | −0.061 (−0.139, +0.015) | −0.012 (−0.076, +0.051) |
| Random forest | −0.088 (−0.168, −0.008)* | −0.075 (−0.146, −0.004)* | −0.041 (−0.099, +0.019) |
| Neural network (MLP) | −0.085 (−0.168, −0.005)* | −0.079 (−0.152, −0.010)* | −0.031 (−0.090, +0.028) |
| Ledoit–Wolf | −0.061 (−0.139, +0.014) | −0.052 (−0.121, +0.014) | −0.041 (−0.095, +0.011) |
| Mean shrinkage | −0.024 (−0.103, +0.051) | −0.036 (−0.102, +0.026) | −0.006 (−0.058, +0.042) |
| **Mean shrinkage + LW** | **−0.010 (−0.082, +0.060)** | **−0.022 (−0.084, +0.037)** | **−0.004 (−0.051, +0.042)** |

![Backtest](figures/backtest.png)

No method significantly beats 1/N in any window. The sample portfolio significantly trails 1/N with 60- and 120-month windows, and the random forest and MLP do worst. Mean shrinkage + LW comes closest to 1/N in every window and significantly beats the sample portfolio with a 60-month window (+0.078). This agrees with the simulation: every window is far shorter than the sample portfolio's crossover. None of the forecasters predicts next month's returns better than the window mean; no out-of-sample $R^2$ is significantly above zero.

## Running the Code

All code is in [main.ipynb](main.ipynb). It installs its packages, downloads the data, runs every experiment and produces every table and figure. No GPU is needed, and all random number generators are seeded.

To run it locally:

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows; use source .venv/bin/activate on macOS and Linux
pip install -r requirements.txt
```

Then open the notebook, select the `.venv` kernel and run all cells. It also runs in Google Colab without any setup.

The random forest and MLP simulation is by far the slowest part, because it tunes both models by cross-validation in 36,000 simulated histories. The notebook runs on up to 12 CPU cores (`N_JOBS`, about 300 MB of memory each), so a machine with many cores is much faster than Colab, which has two. Finished chunks are saved to `cache/`, so an interrupted run resumes where it stopped.

## Repository Structure

```
├── main.ipynb          # all code, with saved outputs
├── requirements.txt    # Python packages
├── figures/            # figures produced by the notebook
└── paper/              # final report (LaTeX source and PDF)
```

## References

1. V. DeMiguel, L. Garlappi and R. Uppal. Optimal versus naive diversification: How inefficient is the 1/N portfolio strategy? *Review of Financial Studies*, 22(5):1915–1953, 2009.
2. P. Jorion. Bayes–Stein estimation for portfolio analysis. *Journal of Financial and Quantitative Analysis*, 21(3):279–292, 1986.
3. R. Kan and G. Zhou. Optimal portfolio choice with parameter uncertainty. *Journal of Financial and Quantitative Analysis*, 42(3):621–656, 2007.
4. O. Ledoit and M. Wolf. Honey, I shrunk the sample covariance matrix. *Journal of Portfolio Management*, 30(4):110–119, 2004.
5. H. Markowitz. Portfolio selection. *Journal of Finance*, 7(1):77–91, 1952.

## Authors

Aditya Bajoria, Mrinaal Mallaiah Shivakumar, Hari Raman

[Paper (PDF)](paper/paper.pdf) · [5-minute video](https://drive.google.com/file/d/1KYxD-33fUI4gqlN2MlagGmv18mRRRn9r/view?usp=sharing)
