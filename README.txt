supplementary package
===========================

This package contains the numerical material supporting the revised manuscript and Appendix.

Directory
---------
data/raw_indicators.csv              nine indicators, three cities, three-year means (Table 1)
data/annual_observations.csv         2022-2024 annual observations whose means equal Table 1
data/indicator_definitions.csv       composition, sub-variable weights and source records
data/composite_indicator_formulas.csv five composite-index formulas and aggregation weights
data/source_records.csv              yearbook names, years, verified table numbers and official electronic locators
data/correction_log.csv              two missing-value substitutions and two entry corrections
data/perturbations_100k.csv          fixed independent perturbation matrix (seed 202611)
outputs/table1_weights.csv           Table 1 in the manuscript
outputs/table2_scores.csv            Table 2 in the manuscript
outputs/table3_methods.csv           Table 3 in the manuscript (corrected alternative-method values)
outputs/normalized_matrix.csv        Appendix 2, Table A2
outputs/weighted_matrix.csv          Appendix 2, Table A3
outputs/ideal_solutions.csv          Appendix 2, Table A4 (positive and negative ideal solutions)
outputs/distance_matrix.csv          Appendix 2, Table A4 (distances and closeness)
outputs/ahp_judgment_matrix.csv      Appendix 2, Table A7
outputs/ahp_priority.csv             Appendix 2, Table A8
outputs/ahp_consistency.csv          Appendix 2, Table A8 (lambda-max, CI, RI, CR)
outputs/vikor_intermediates.csv      Appendix 2, Table A9 (S, R, Q)
outputs/vikor_ratio_matrix.csv       Appendix 2, weighted normalised ratios
outputs/vikor_ideal_values.csv       Appendix 2, best and worst indicator values
outputs/gra_coefficients.csv         Appendix 2, Table A10 (relational coefficients)
outputs/gra_grades.csv               Appendix 2, Table A10 (aggregated grades)
outputs/bounds.csv                   analytic bounds under bounded weight perturbations
outputs/critical_radius.csv          critical radii for rank preservation
outputs/mc_summary.csv               100,000-replication simulation summary
outputs/fig3_weights_data.csv        Figure 2 data in the manuscript
outputs/fig4_multidim_data.csv       Figure 3 data in the manuscript
outputs/protocol_*.csv               normalised matrices, ideal solutions and reweighted entropy (Appendix 2, Table A11)
figures/figure1_framework.png        structural diagram source for Figure 1
figures/figure2_weights.png          high-resolution source for Figure 2
figures/figure3_multidim.png         high-resolution source for Figure 3
figures/figure1_framework.pdf        vector PDF of Figure 1 (selectable English Times New Roman text)
figures/figure2_weights.pdf          vector PDF of Figure 2 (selectable English Times New Roman text)
figures/figure3_multidim.pdf         vector PDF of Figure 3 (selectable English Times New Roman text)
code/00_calculate.R                  entropy weights, distances, bounds and simulation
code/00_figure1_framework.R          Figure 1 framework with corrected feedback direction
code/01_figures.R                    plots matching Figures 2 and 3 of the manuscript
code/02_alternative_methods.R        AHP, VIKOR and GRA intermediate calculations
code/03_data_checks.R                annual-mean and correction-log checks

Usage
-----
Run from the package root:
  Rscript code/00_calculate.R
  Rscript code/00_figure1_framework.R
  Rscript code/01_figures.R
  Rscript code/02_alternative_methods.R
  Rscript code/03_data_checks.R

Licence
-------
The data and scripts may be reused with attribution to the corresponding author and this article.
