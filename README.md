# How Much Data Does an Optimized Portfolio Need to Beat 1/N?

**Final project for ESE 4020, University of Pennsylvania, Fall 2026**

A mean–variance portfolio is optimal when expected returns and covariances are known, but with estimated inputs it often loses to simply splitting money equally across assets (1/N). This project asks: **for each way of estimating the inputs, how many months of history does a mean–variance portfolio need before its Sharpe ratio beats that of 1/N?** We study ten US industry portfolios using a Monte Carlo simulation in which the true parameters are known, a sensitivity analysis of the assumed truth, and a rolling backtest on 100 years of real data.

## Summary

**The sample mean–variance portfolio needs about 43 years of data to beat 1/N. Shrinking the means toward their common average cuts this to about 14 years.** Covariance shrinkage barely helps, and forecasting returns, including with flexible machine-learning models, makes it worse. The error that makes optimization lose to 1/N lies in the means, not the covariance. On real data, no method significantly beats 1/N.

## Motivation

Mean–variance theory (Markowitz, 1952) holds weights proportional to $\Sigma^{-1}\mu$, where $\mu$ and $\Sigma$ are the assets' expected excess returns and covariance matrix. In practice both are estimated from past returns, and the optimizer treats sampling noise as signal. DeMiguel, Garlappi and Uppal (2009) found that none of fourteen optimized strategies consistently beat 1/N out of sample. Whether an investor should optimize therefore depends on how much history they have.

![Estimation error](figures/estimation_error.png)

The ten industries' mean returns lie between 0.54% and 0.91% per month, but monthly volatility is 4.6% to 8.3%. With 5 years of data each mean's 95% interval is about ±1.5%, much wider than the differences between industries, and even 20 years cannot tell them apart.

## Data

Monthly value-weighted returns of 10 US industry portfolios and the one-month Treasury bill rate from [Kenneth French's Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html), July 1926 to September 2026 (1,203 months). The notebook downloads both files directly.

| Component | Definition |
|---|---|
| Returns | Monthly excess returns (industry return minus the T-bill rate) of 10 industries |
| Simulated truth | Full-sample mean and covariance of the real returns |
| Simulated histories | 1,000 per length, 18 lengths from 60 to 3,840 months |
| Backtest windows | Rolling 60, 120 and 240 months |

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

- **Monte Carlo simulation.** Histories are drawn from a normal distribution with known parameters. Each method is fit on a history and scored with the true parameters, which gives its exact Sharpe ratio. The **crossover** is the history length at which a method's average Sharpe ratio first exceeds that of 1/N.
- **Rolling backtest.** Each month, every method is fit on the previous 60, 120 or 240 real months and held for the next month, with weights scaled to one unit of predicted volatility.

## Results

### Months of History Needed to Beat 1/N

| Method | Crossover (months) | 95% interval | Change vs. sample |
|---|---|---|---|
| Sample (baseline) | 519 | (503, 539) | — |
| Ridge forecast | 559 | (535, 578) | +38 |
| Random forest | 1,517 | (1,394, 1,657) | +998 |
| Neural network (MLP) | 592 | (565, 632) | +73 |
| Ledoit–Wolf | 503 | (481, 518) | −16 |
| **Mean shrinkage** | **164** | **(153, 178)** | **−355** |
| Mean shrinkage + LW | 158 | (145, 172) | −361 |

![Gap vs. history length](figures/gap_vs_length.png)

Every method starts well below 1/N and approaches the gain of 0.038 that known parameters would give, but at very different speeds. With 5 years of data the sample portfolio trails 1/N by 0.076, twice what perfect knowledge could gain. Mean shrinkage closes most of that gap, while Ledoit–Wolf, which only improves the covariance, barely moves the curve. The simulated moments of the sample portfolio match the closed-form formulas of Kan and Zhou (2007) at every length.

![Forecasters vs. history length](figures/forecasters_gap_vs_length.png)

All three forecasters need more data than the sample portfolio, and the more flexible the model, the more data it needs. In the simulation, returns are independent from month to month, so the extra parameters only fit noise.

### Is the Result Robust?

| Simulated truth | Sample | Mean shrinkage |
|---|---|---|
| Full sample, main seed | 519 | 164 |
| Full sample, two new seeds | 504 and 522 | 163 and 171 |
| First half, 1926–1976 | 315 | 206 |
| Second half, 1976–2026 | 380 | 110 |
| 20 resampled truths, median (5th, 95th percentile) | 285 (139, 1,020) | 162 (99, 651) |

![Sensitivity](figures/sensitivity.png)

The level of each crossover depends on the assumed truth: truths with more signal $\theta^2 = \mu^\top\Sigma^{-1}\mu$ need less data. The ranking does not change. Mean shrinkage needs significantly less data than the sample portfolio in every setting with 1,000 histories, and less in 19 of the 20 resampled truths.

### Real Data

![Backtest](figures/backtest.png)

On real data no method significantly beats 1/N in any window. The sample portfolio significantly trails 1/N with 60- and 120-month windows, and the random forest and MLP do worst. Mean shrinkage + LW comes closest to 1/N in every window and significantly beats the sample portfolio with a 60-month window. This agrees with the simulation: every window is much shorter than the sample portfolio's crossover. None of the forecasters predicts next month's returns better than the window mean (out-of-sample $R^2 \le 0$ in every window).

## Running the Code

All code is in [main.ipynb](main.ipynb). Open it in Jupyter or Google Colab and select **Run all**. The notebook installs its packages, downloads the data, runs every experiment and produces every table and figure. No GPU is needed. All random number generators are seeded.

The random forest and MLP simulation is by far the slowest part, because it tunes both models by cross-validation in 36,000 simulated histories. It runs on up to 12 CPU cores (`N_JOBS`), so a machine with many cores is much faster than Colab, which has two. Finished chunks are saved to `cache/`, so an interrupted run resumes where it stopped.

## References

1. V. DeMiguel, L. Garlappi and R. Uppal. Optimal versus naive diversification: How inefficient is the 1/N portfolio strategy? *Review of Financial Studies*, 22(5):1915–1953, 2009.
2. P. Jorion. Bayes–Stein estimation for portfolio analysis. *Journal of Financial and Quantitative Analysis*, 21(3):279–292, 1986.
3. R. Kan and G. Zhou. Optimal portfolio choice with parameter uncertainty. *Journal of Financial and Quantitative Analysis*, 42(3):621–656, 2007.
4. O. Ledoit and M. Wolf. Honey, I shrunk the sample covariance matrix. *Journal of Portfolio Management*, 30(4):110–119, 2004.
5. H. Markowitz. Portfolio selection. *Journal of Finance*, 7(1):77–91, 1952.

## Authors

Aditya Bajoria, Mrinaal Mallaiah Shivakumar, Hari Raman

[Paper (PDF)](paper/paper.pdf) · [5-minute video](https://drive.google.com/file/d/1KYxD-33fUI4gqlN2MlagGmv18mRRRn9r/view?usp=sharing)
