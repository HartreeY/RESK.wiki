`(n_gens_burnin=DEF_N_GENS_BURNIN, n_gens_exp=DEF_N_GENS_EXP, n_re=1; x_max_burnin=DEF_X_MAX_BURNIN, x_max_exp=DEF_X_MAX_EXP, migr_mode=DEF_MIGR_MODE, startfill_range=NaN,
    data_to_generate=DEF_DATA_TO_GENERATE, name=Dates.format(Dates.now(), dateformat"yyyy-mm-dd_HH-MM-SS"), bottleneck=NaN, distributed=true, wld_ms1=NaN, wld_ms2=NaN, wld_stats=NaN)`

Simulates a range expansion `n_re` times in 1D, starting from one side of a segment space.

Changes from `rangeexp`:

`x_max_burnin`: the outward x-coordinate bound for migration during burn-in \
`x_max_exp`: the outward x-coordinate bound for migration during the expansion