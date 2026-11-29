# Calibration report 2026-11-29 05:33 CST

- Games simulated against: 286 (this season's real schedule, injuries off)
- Decision: gap to full sim fit now (-0.0071, -0.004) vs (-0.0065, 0.005) at fit -> no drift: keep model
- Runtime: full_sim_fit_s 15.9, formula_apply_s 0.43, total_s 22.9

All rows are BBGM GameSim re-runs of the season so far (8 x 4 reps) with the given ratings, scored against the real
2026-27 per-36 lines (players with 200+ min) and team point differential.

| stat | blend only | full sim fit | formula (current model) |
|---|---|---|---|
| pts36 r / RMSE | 0.897 / 2.675 | 0.957 / 1.79 | 0.952 / 1.92 |
| orb36 r / RMSE | 0.818 / 0.761 | 0.84 / 0.725 | 0.84 / 0.724 |
| drb36 r / RMSE | 0.848 / 1.106 | 0.891 / 0.937 | 0.896 / 0.918 |
| ast36 r / RMSE | 0.852 / 1.254 | 0.891 / 1.039 | 0.924 / 0.895 |
| stl36 r / RMSE | 0.648 / 0.407 | 0.738 / 0.344 | 0.747 / 0.347 |
| blk36 r / RMSE | 0.824 / 0.407 | 0.84 / 0.384 | 0.846 / 0.381 |
| tov36 r / RMSE | 0.708 / 0.779 | 0.845 / 0.582 | 0.868 / 0.589 |
| fga36 r / RMSE | 0.847 / 1.998 | 0.904 / 1.619 | 0.912 / 1.561 |
| fgp r / RMSE | 0.573 / 0.064 | 0.613 / 0.061 | 0.631 / 0.061 |
| tpar r / RMSE | 0.78 / 0.17 | 0.809 / 0.161 | 0.815 / 0.161 |
| tpp r / RMSE | 0.173 / 0.117 | 0.076 / 0.12 | 0.157 / 0.117 |
| ftr r / RMSE | 0.627 / 0.108 | 0.767 / 0.09 | 0.765 / 0.09 |
| ftp r / RMSE | 0.702 / 0.084 | 0.855 / 0.064 | 0.846 / 0.066 |
| mpg r / RMSE | 0.825 / 4.628 | 0.825 / 4.566 | 0.825 / 4.571 |
| team net r / RMSE | 0.933 / 2.45 | 0.923 / 2.6 | 0.927 / 2.53 |
| team win% r | 0.907 | 0.909 | 0.901 |
| score (mean r excl. 3P%, team r) | (0.7653, 0.933) | (0.8288, 0.923) | (0.8359, 0.927) |

## Model in use (fitted 2026-11-23 18:55 CST, 27250 training rows, offsets on)
Forward-model R^2 vs simulated stats: pts36 0.891, orb36 0.901, drb36 0.919, ast36 0.863, stl36 0.751, blk36 0.818, tov36 0.802, fga36 0.885, fgp 0.514, tpar 0.891, tpp 0.324, ftr 0.769, ftp 0.721, mpg 0.92
