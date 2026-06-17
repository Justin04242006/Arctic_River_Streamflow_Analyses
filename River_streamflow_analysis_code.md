The original river discharge data I received from my professor, which
came from
[arcticgreatrivers.org](https://arcticgreatrivers.org/discharge/),
contained daily river discharge in cubic meters. I used Microsoft Excel
to perform monthly aggregation of this raw data, divided each monthly
aggregation by 1 billion, and multiplied each quotient by the number of
seconds in each month (based on the number of days in the month). This
resulted in monthly discharge values in cubic kilometers, as desired by
my professor.

After calculating monthly discharge values in cubic kilometers, I loaded
in a dataframe of the discharge values and began my analyses.

    ## Warning: package 'ggplot2' was built under R version 4.4.3

    ## Warning: package 'tibble' was built under R version 4.4.3

    ## Warning: package 'tidyr' was built under R version 4.4.3

    ## Warning: package 'readr' was built under R version 4.4.3

    ## Warning: package 'purrr' was built under R version 4.4.3

    ## Warning: package 'dplyr' was built under R version 4.4.3

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.0     ✔ readr     2.1.6
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.2     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.4     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.1     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors
    ## New names:
    ## Rows: 90 Columns: 11
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, DJF_KM3_YR, MAM_KM3_YR, JJA_KM3_YR, SON_KM3_YR
    ## lgl (6): ...6, ...7, ...8, ...9, ...10, ...11
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
    ## New names:
    ## Rows: 90 Columns: 26
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl  (5): YEAR, DJF_KM3, MAM_KM3, JJA_KM3, SON_KM3
    ## lgl (21): ...6, ...7, ...8, ...9, ...10, ...11, ...12, ...13, ...14, ...15, ...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
    ## Rows: 90 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, DJF_KM3, MAM_KM3, JJA_KM3, SON_KM3
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
    ## Rows: 48 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, DJF_KM3, MAM_KM3, JJA_KM3, SON_KM3
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

My analysis began by calculating simple linear regression models of
annual streamflow against year for each river basin, starting with Lena
(which had reliable streamflow data from 1936-2025).

    Lena_DJF_linear_model<-lm(DJF_KM3_YR~YEAR, data=Lena_river_data)
    summary(Lena_DJF_linear_model)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3_YR ~ YEAR, data = Lena_river_data)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -17.7281  -2.6646  -0.0856   2.5299  11.8947 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -331.41809   34.54818  -9.593 2.47e-15 ***
    ## YEAR           0.17922    0.01744  10.275  < 2e-16 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 4.299 on 88 degrees of freedom
    ## Multiple R-squared:  0.5454, Adjusted R-squared:  0.5402 
    ## F-statistic: 105.6 on 1 and 88 DF,  p-value: < 2.2e-16

    confint(Lena_DJF_linear_model)

    ##                    2.5 %       97.5 %
    ## (Intercept) -400.0753425 -262.7608350
    ## YEAR           0.1445514    0.2138787

    Lena_MAM_linear_model<-lm(MAM_KM3_YR~YEAR, data=Lena_river_data)
    summary(Lena_MAM_linear_model)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3_YR ~ YEAR, data = Lena_river_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -39.412 -16.081  -5.304   9.853  78.158 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -1.221e+03  1.893e+02  -6.451 5.83e-09 ***
    ## YEAR         6.347e-01  9.556e-02   6.642 2.47e-09 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 23.55 on 88 degrees of freedom
    ## Multiple R-squared:  0.3339, Adjusted R-squared:  0.3263 
    ## F-statistic: 44.11 on 1 and 88 DF,  p-value: 2.474e-09

    confint(Lena_MAM_linear_model)

    ##                     2.5 %       97.5 %
    ## (Intercept) -1597.0710129 -844.8233502
    ## YEAR            0.4447521    0.8245466

    Lena_JJA_linear_model<-lm(JJA_KM3_YR~YEAR, data=Lena_river_data)
    summary(Lena_JJA_linear_model)

    ## 
    ## Call:
    ## lm(formula = JJA_KM3_YR ~ YEAR, data = Lena_river_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -97.078 -31.713  -0.558  23.477 127.899 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) 289.40173  387.62067   0.747    0.457
    ## YEAR          0.04053    0.19570   0.207    0.836
    ## 
    ## Residual standard error: 48.23 on 88 degrees of freedom
    ## Multiple R-squared:  0.0004871,  Adjusted R-squared:  -0.01087 
    ## F-statistic: 0.04289 on 1 and 88 DF,  p-value: 0.8364

    confint(Lena_JJA_linear_model)

    ##                    2.5 %      97.5 %
    ## (Intercept) -480.9128948 1059.716350
    ## YEAR          -0.3483872    0.429445

    Lena_SON_linear_model<-lm(SON_KM3_YR~YEAR, data=Lena_river_data)
    summary(Lena_SON_linear_model)

    ## 
    ## Call:
    ## lm(formula = SON_KM3_YR ~ YEAR, data = Lena_river_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -49.082 -19.003   1.291  16.654  67.645 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)   
    ## (Intercept) -505.0785   215.4772  -2.344  0.02133 * 
    ## YEAR           0.3134     0.1088   2.881  0.00498 **
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 26.81 on 88 degrees of freedom
    ## Multiple R-squared:  0.08618,    Adjusted R-squared:  0.07579 
    ## F-statistic: 8.299 on 1 and 88 DF,  p-value: 0.004982

    confint(Lena_SON_linear_model)

    ##                     2.5 %      97.5 %
    ## (Intercept) -933.29424008 -76.8628414
    ## YEAR           0.09720314   0.5295979

At alpha=0.05, a significant linear relationship exists between Lena
river’s discharge and the year for the DJF, MAM, and SON seasons. The
linear relationship is not significant for the JJA season.
