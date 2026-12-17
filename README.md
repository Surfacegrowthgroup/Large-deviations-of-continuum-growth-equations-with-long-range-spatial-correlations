# Large deviations of continuum stochastic interface growth in the presence of long-range spatial correlations


## Contents
Original data for the paper "Large-deviations of height and width fluctuations in kinetic roughening driven by spatially correlated noise"

## Respository folders
- Distribution datasets are two-column arrays: the first column is the horizontal axis value and the second is the probability density.
- The six suffixes `000`, `005`, `015`, `025`, `035`, `045` represent the spatial correlation exponent are 0, 0.05, 0.15, 0.25, 0.35, 0.45, respectively.
- `H` is the one-point height; `w` is the logarithmic interface width. `Sbar` and `Kbar` are error bars of skewness and kurtosis.

### Files
| File | Contents |
| --- | --- |
| `fig_1/` | Data for the process to reconstruct the distribution. Includes the original, reweighted, and standardized data. EW height distributions used to show the procedure to construct the final distribution: `fig1a_th*` gives the biased distribution, `fig1b_th*` the reweighted distribution, and `fig1c_th*` segments of the final standardized distribution. `*` is one of `0`, `12`, `24`, `36`, `m12`, `m24`, `m36`; `thN` means the bias parameter N and `thmN` means it is minus N.|
| `fig_2/`| EW one-point height distributions for different correlation exponent values. The first column is the rescaled `H` and the second column is standardized `P(H)`.|
| `fig_3/`| Skewness `S` and kurtosis `K` data with error bars for the height distribution of EW growth. `rho` is the corresponding correlation exponent; an example is `errorbar(rho,Fig3_S,Fig3_Sbar)` to plot the data.|
| `fig_4/`| One-point height distributions for the KPZ growth. The first column is the rescaled `H` and the second column is the standardized `P(H)`.|
| `fig_5/`| Negative and positive large-deviation tails of the KPZ height distribution, `Fig5a_*` (negative) and `Fig5b_*` (positive), where `*` is the correlation exponent. The first column is the rescaled `H` and the second column is the standardized `P(H)`. To plot in large-deviation form, the probability needs to be taken logarithmically, and a double-log scale should be used. |
| `fig_6/`| Skewness `S` and kurtosis `K` data with error bar for the height distribution of KPZ growth. |
| `fig_7/`| Logarithmic interface width distributions for EW and KPZ growth: `EW_Width_000`–`EW_Width_045` and `KPZ_Width_000`–`KPZ_Width_045`. The first column is the rescaled logarithmic interface width `w` and the second column is the standardized `P(w)`.|
| `fig_8/`| Skewness `S` and kurtosis `K` data with error bars for the logarithm of the interface width distribution of EW and KPZ growth. `Fig8_EW_*` and `Fig8_KPZ_*` are respect to data of EW and KPZ growth.|

