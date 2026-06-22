## River discharge modeling and visualization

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

I then generated the same models for the Ob river.

    Ob_DJF_linmod<-lm(DJF_KM3~YEAR, data=Ob_river_data)
    summary(Ob_DJF_linmod)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3 ~ YEAR, data = Ob_river_data)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -10.1040  -3.9316  -0.0171   2.5810  15.1833 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -261.48587   44.97831  -5.814 9.89e-08 ***
    ## YEAR           0.15177    0.02271   6.683 2.14e-09 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 5.58 on 87 degrees of freedom
    ##   (1 observation deleted due to missingness)
    ## Multiple R-squared:  0.3392, Adjusted R-squared:  0.3316 
    ## F-statistic: 44.66 on 1 and 87 DF,  p-value: 2.136e-09

    confint(Ob_DJF_linmod)

    ##                    2.5 %       97.5 %
    ## (Intercept) -350.8851256 -172.0866050
    ## YEAR           0.1066331    0.1969147

    Ob_MAM_linmod<-lm(MAM_KM3~YEAR, data=Ob_river_data)
    summary(Ob_MAM_linmod)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3 ~ YEAR, data = Ob_river_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -36.221 -12.825  -0.663   8.722  48.993 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -580.36249  136.92448  -4.239 5.53e-05 ***
    ## YEAR           0.32573    0.06913   4.712 9.12e-06 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 17.04 on 88 degrees of freedom
    ## Multiple R-squared:  0.2015, Adjusted R-squared:  0.1924 
    ## F-statistic:  22.2 on 1 and 88 DF,  p-value: 9.122e-06

    confint(Ob_MAM_linmod)

    ##                    2.5 %       97.5 %
    ## (Intercept) -852.4711165 -308.2538716
    ## YEAR           0.1883433    0.4631075

    Ob_JJA_linmod<-lm(JJA_KM3~YEAR, data=Ob_river_data)
    summary(Ob_JJA_linmod)

    ## 
    ## Call:
    ## lm(formula = JJA_KM3 ~ YEAR, data = Ob_river_data)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -105.080  -29.235   -0.655   31.554  107.385 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) 462.2382   341.2195   1.355    0.179
    ## YEAR         -0.1220     0.1723  -0.708    0.481
    ## 
    ## Residual standard error: 42.46 on 88 degrees of freedom
    ## Multiple R-squared:  0.00567,    Adjusted R-squared:  -0.005629 
    ## F-statistic: 0.5018 on 1 and 88 DF,  p-value: 0.4806

    confint(Ob_JJA_linmod)

    ##                    2.5 %      97.5 %
    ## (Intercept) -215.8637634 1140.340175
    ## YEAR          -0.4643966    0.220323

    Ob_SON_linmod<-lm(SON_KM3~YEAR, data=Ob_river_data)
    summary(Ob_SON_linmod)

    ## 
    ## Call:
    ## lm(formula = SON_KM3 ~ YEAR, data = Ob_river_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -39.055 -13.729  -2.708   8.341  63.850 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) 114.51273  168.58089   0.679    0.499
    ## YEAR         -0.01716    0.08511  -0.202    0.841
    ## 
    ## Residual standard error: 20.98 on 88 degrees of freedom
    ## Multiple R-squared:  0.0004619,  Adjusted R-squared:  -0.0109 
    ## F-statistic: 0.04067 on 1 and 88 DF,  p-value: 0.8406

    confint(Ob_SON_linmod)

    ##                    2.5 %    97.5 %
    ## (Intercept) -220.5063665 449.53182
    ## YEAR          -0.1863086   0.15198

For the Ob river, the linear relationship between annual discharge and
the year was significant for DJF and MAM but was not significant for JJA
or SON.

For the Yenisei River, I needed to split the data into two dataframes
because the time period between 1963 and 1979 contained many NA values
for the DJF, MAM, and SON seasons and thus held an inconsistent record
of discharge.

    Yenisey_dataset_A<-Yenisey_river_data%>%
    filter(YEAR <= 1962)
    Yenisey_dataset_B<-Yenisey_river_data%>%
    filter(YEAR >= 1980)

    Yenisey_DJF_A_linmod<-lm(DJF_KM3~YEAR, data=Yenisey_dataset_A)
    summary(Yenisey_DJF_A_linmod)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3 ~ YEAR, data = Yenisey_dataset_A)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -5.1193 -1.8201  0.1863  2.0150  4.5436 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) 187.83965  126.67874   1.483    0.151
    ## YEAR         -0.07743    0.06500  -1.191    0.245
    ## 
    ## Residual standard error: 2.631 on 25 degrees of freedom
    ## Multiple R-squared:  0.05372,    Adjusted R-squared:  0.01587 
    ## F-statistic: 1.419 on 1 and 25 DF,  p-value: 0.2447

    confint(Yenisey_DJF_A_linmod)

    ##                  2.5 %       97.5 %
    ## (Intercept) -73.060092 448.73939896
    ## YEAR         -0.211294   0.05643067

    Yenisey_DJF_B_linmod<-lm(DJF_KM3~YEAR, data=Yenisey_dataset_B)
    summary(Yenisey_DJF_B_linmod)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3 ~ YEAR, data = Yenisey_dataset_B)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -19.108  -5.066   1.009   5.402  18.725 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -811.19717  200.01143  -4.056 0.000201 ***
    ## YEAR           0.43988    0.09988   4.404  6.7e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 8.993 on 44 degrees of freedom
    ## Multiple R-squared:  0.306,  Adjusted R-squared:  0.2902 
    ## F-statistic:  19.4 on 1 and 44 DF,  p-value: 6.701e-05

    confint(Yenisey_DJF_B_linmod)

    ##                     2.5 %       97.5 %
    ## (Intercept) -1214.2937274 -408.1006072
    ## YEAR            0.2385863    0.6411708

    Yenisey_MAM_A_linmod<-lm(MAM_KM3~YEAR, data=Yenisey_dataset_A)
    summary(Yenisey_MAM_A_linmod)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3 ~ YEAR, data = Yenisey_dataset_A)
    ## 
    ## Residuals:
    ##    Min     1Q Median     3Q    Max 
    ## -70.75 -29.02 -14.11  24.63  73.48 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept) 3714.6743  1856.8177   2.001   0.0564 .
    ## YEAR          -1.8551     0.9527  -1.947   0.0628 .
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 38.56 on 25 degrees of freedom
    ## Multiple R-squared:  0.1317, Adjusted R-squared:  0.09697 
    ## F-statistic: 3.792 on 1 and 25 DF,  p-value: 0.06282

    confint(Yenisey_MAM_A_linmod)

    ##                   2.5 %       97.5 %
    ## (Intercept) -109.513443 7538.8620342
    ## YEAR          -3.817261    0.1069636

    Yenisey_MAM_B_linmod<-lm(MAM_KM3~YEAR, data=Yenisey_dataset_B)
    summary(Yenisey_MAM_B_linmod)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3 ~ YEAR, data = Yenisey_dataset_B)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -59.690 -32.785  -1.962  20.040 125.533 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept) -1835.9899   960.6222  -1.911   0.0625 .
    ## YEAR            0.9853     0.4797   2.054   0.0460 *
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 43.19 on 44 degrees of freedom
    ## Multiple R-squared:  0.08749,    Adjusted R-squared:  0.06675 
    ## F-statistic: 4.218 on 1 and 44 DF,  p-value: 0.04596

    confint(Yenisey_MAM_B_linmod)

    ##                     2.5 %     97.5 %
    ## (Intercept) -3.771997e+03 100.017029
    ## YEAR         1.847844e-02   1.952026

    Yenisey_JJA_linmod<-lm(JJA_KM3~YEAR, data=Yenisey_river_data)
    summary(Yenisey_JJA_linmod)

    ## 
    ## Call:
    ## lm(formula = JJA_KM3 ~ YEAR, data = Yenisey_river_data)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -131.636  -20.545   -0.106   29.126  107.696 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) 1904.8171   372.2933   5.116 1.81e-06 ***
    ## YEAR          -0.8026     0.1880  -4.270 4.93e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 46.33 on 88 degrees of freedom
    ## Multiple R-squared:  0.1716, Adjusted R-squared:  0.1622 
    ## F-statistic: 18.23 on 1 and 88 DF,  p-value: 4.926e-05

    confint(Yenisey_JJA_linmod)

    ##                   2.5 %       97.5 %
    ## (Intercept) 1164.962279 2644.6718325
    ## YEAR          -1.176108   -0.4290331

    Yenisey_SON_A_linmod<-lm(SON_KM3~YEAR, data=Yenisey_dataset_A)
    summary(Yenisey_SON_A_linmod)

    ## 
    ## Call:
    ## lm(formula = SON_KM3 ~ YEAR, data = Yenisey_dataset_A)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -16.8846  -6.3827  -0.6917   5.6270  30.7319 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept) 975.0859   473.3794   2.060   0.0500 *
    ## YEAR         -0.4482     0.2429  -1.845   0.0768 .
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 9.83 on 25 degrees of freedom
    ## Multiple R-squared:  0.1199, Adjusted R-squared:  0.08469 
    ## F-statistic: 3.406 on 1 and 25 DF,  p-value: 0.07685

    confint(Yenisey_SON_A_linmod)

    ##                  2.5 %       97.5 %
    ## (Intercept)  0.1427758 1.950029e+03
    ## YEAR        -0.9484532 5.199358e-02

    Yenisey_SON_B_linmod<-lm(SON_KM3~YEAR, data=Yenisey_dataset_B)
    summary(Yenisey_SON_B_linmod)

    ## 
    ## Call:
    ## lm(formula = SON_KM3 ~ YEAR, data = Yenisey_dataset_B)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -47.169 -10.032  -0.072  13.313  33.679 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept) -2062.7707   417.3965  -4.942 1.17e-05 ***
    ## YEAR            1.0869     0.2084   5.215 4.73e-06 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 18.77 on 44 degrees of freedom
    ## Multiple R-squared:  0.382,  Adjusted R-squared:  0.3679 
    ## F-statistic: 27.19 on 1 and 44 DF,  p-value: 4.729e-06

    confint(Yenisey_SON_B_linmod)

    ##                     2.5 %       97.5 %
    ## (Intercept) -2903.9779965 -1221.563363
    ## YEAR            0.6668639     1.507003

Of the 7 discharge vs year trends investigated for the Yenisei river,
the following trends were statistically significant compared to the
horizontal line at the mean of Yenisei’s annual discharge:

- DJF, for the 1980-2025 time interval

- MAM, for the 1980-2025 time interval

- JJA, for the entire 1936-2025 time interval

- SON, for the 1980-2025 time interval

For the Kolyma River, which spans the period from 1978 to 2025, I needed
to split the data into two dataframes because the time period between
1995 and 1998 (inclusive) contained many NA values for all seasons and
thus held an inconsistent record of discharge. Also, the time period
between 1978 and 1981 (inclusive) contained many NA values.

    Kolyma_dataset_A<-Kolyma_river_data%>%
    filter(YEAR >= 1982 & YEAR <= 1994)

    Kolyma_dataset_B<-Kolyma_river_data%>%
    filter(YEAR >= 1999)

    Kolyma_DJF_A_linmod<-lm(DJF_KM3~YEAR, data=Kolyma_dataset_A)
    summary(Kolyma_DJF_A_linmod)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3 ~ YEAR, data = Kolyma_dataset_A)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -0.90761 -0.28407  0.04136  0.16535  0.97290 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)  
    ## (Intercept) -221.10435   76.38120  -2.895   0.0146 *
    ## YEAR           0.11240    0.03842   2.925   0.0138 *
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.5183 on 11 degrees of freedom
    ## Multiple R-squared:  0.4376, Adjusted R-squared:  0.3865 
    ## F-statistic: 8.559 on 1 and 11 DF,  p-value: 0.0138

    confint(Kolyma_DJF_A_linmod)

    ##                     2.5 %     97.5 %
    ## (Intercept) -389.21823857 -52.990459
    ## YEAR           0.02783662   0.196965

    Kolyma_DJF_B_linmod<-lm(DJF_KM3~YEAR, data=Kolyma_dataset_B)
    summary(Kolyma_DJF_B_linmod)

    ## 
    ## Call:
    ## lm(formula = DJF_KM3 ~ YEAR, data = Kolyma_dataset_B)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -2.18580 -1.00367 -0.09234  1.03179  2.71141 
    ## 
    ## Coefficients:
    ##               Estimate Std. Error t value Pr(>|t|)   
    ## (Intercept) -217.46468   72.62370  -2.994  0.00647 **
    ## YEAR           0.10989    0.03609   3.045  0.00575 **
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 1.454 on 23 degrees of freedom
    ##   (2 observations deleted due to missingness)
    ## Multiple R-squared:  0.2873, Adjusted R-squared:  0.2563 
    ## F-statistic: 9.271 on 1 and 23 DF,  p-value: 0.00575

    confint(Kolyma_DJF_B_linmod)

    ##                     2.5 %      97.5 %
    ## (Intercept) -367.69825738 -67.2311012
    ## YEAR           0.03523372   0.1845552

    Kolyma_MAM_A_linmod<-lm(MAM_KM3~YEAR, data=Kolyma_dataset_A)
    summary(Kolyma_MAM_A_linmod)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3 ~ YEAR, data = Kolyma_dataset_A)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -4.3277 -2.6731  0.1008  0.6907  6.4763 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) -831.6864   570.1761  -1.459    0.173
    ## YEAR           0.4214     0.2868   1.469    0.170
    ## 
    ## Residual standard error: 3.869 on 11 degrees of freedom
    ## Multiple R-squared:  0.1641, Adjusted R-squared:  0.08808 
    ## F-statistic: 2.159 on 1 and 11 DF,  p-value: 0.1697

    confint(Kolyma_MAM_A_linmod)

    ##                     2.5 %    97.5 %
    ## (Intercept) -2086.6354908 423.26279
    ## YEAR           -0.2098323   1.05269

    Kolyma_MAM_B_linmod<-lm(MAM_KM3~YEAR, data=Kolyma_dataset_B)
    summary(Kolyma_MAM_B_linmod)

    ## 
    ## Call:
    ## lm(formula = MAM_KM3 ~ YEAR, data = Kolyma_dataset_B)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -8.9164 -4.1324 -0.0997  2.3962 15.5777 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) -221.9929   301.3478  -0.737    0.469
    ## YEAR           0.1154     0.1498   0.771    0.449
    ## 
    ## Residual standard error: 6.035 on 23 degrees of freedom
    ##   (2 observations deleted due to missingness)
    ## Multiple R-squared:  0.02518,    Adjusted R-squared:  -0.0172 
    ## F-statistic: 0.5941 on 1 and 23 DF,  p-value: 0.4487

    confint(Kolyma_MAM_B_linmod)

    ##                    2.5 %      97.5 %
    ## (Intercept) -845.3783651 401.3926498
    ## YEAR          -0.1943679   0.4252331

    Kolyma_JJA_A_linmod<-lm(JJA_KM3~YEAR, data=Kolyma_dataset_A)
    summary(Kolyma_JJA_A_linmod)

    ## 
    ## Call:
    ## lm(formula = JJA_KM3 ~ YEAR, data = Kolyma_dataset_A)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -33.460  -7.648  -6.803   5.543  57.121 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) 2975.692   3329.931   0.894    0.391
    ## YEAR          -1.463      1.675  -0.873    0.401
    ## 
    ## Residual standard error: 22.6 on 11 degrees of freedom
    ## Multiple R-squared:  0.06483,    Adjusted R-squared:  -0.02018 
    ## F-statistic: 0.7626 on 1 and 11 DF,  p-value: 0.4012

    confint(Kolyma_JJA_A_linmod)

    ##                    2.5 %       97.5 %
    ## (Intercept) -4353.436246 10304.820881
    ## YEAR           -5.149435     2.223921

    Kolyma_JJA_B_linmod<-lm(JJA_KM3~YEAR, data=Kolyma_dataset_B)
    summary(Kolyma_JJA_B_linmod)

    ## 
    ## Call:
    ## lm(formula = JJA_KM3 ~ YEAR, data = Kolyma_dataset_B)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -30.709 -12.294  -5.662  13.118  43.226 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) -519.3266  1032.2570  -0.503    0.619
    ## YEAR           0.2926     0.5130   0.570    0.574
    ## 
    ## Residual standard error: 20.76 on 25 degrees of freedom
    ## Multiple R-squared:  0.01284,    Adjusted R-squared:  -0.02664 
    ## F-statistic: 0.3252 on 1 and 25 DF,  p-value: 0.5736

    confint(Kolyma_JJA_B_linmod)

    ##                     2.5 %      97.5 %
    ## (Intercept) -2645.2997936 1606.646509
    ## YEAR           -0.7640606    1.349217

    Kolyma_SON_A_linmod<-lm(SON_KM3~YEAR, data=Kolyma_dataset_A)
    summary(Kolyma_SON_A_linmod)

    ## 
    ## Call:
    ## lm(formula = SON_KM3 ~ YEAR, data = Kolyma_dataset_A)
    ## 
    ## Residuals:
    ##    Min     1Q Median     3Q    Max 
    ## -8.528 -4.272  0.441  1.607 15.538 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept)  356.4631  1066.0811   0.334    0.744
    ## YEAR          -0.1697     0.5363  -0.316    0.758
    ## 
    ## Residual standard error: 7.235 on 11 degrees of freedom
    ## Multiple R-squared:  0.009017,   Adjusted R-squared:  -0.08107 
    ## F-statistic: 0.1001 on 1 and 11 DF,  p-value: 0.7577

    confint(Kolyma_SON_A_linmod)

    ##                    2.5 %      97.5 %
    ## (Intercept) -1989.965538 2702.891749
    ## YEAR           -1.349945    1.010643

    Kolyma_SON_B_linmod<-lm(SON_KM3~YEAR, data=Kolyma_dataset_B)
    summary(Kolyma_SON_B_linmod)

    ## 
    ## Call:
    ## lm(formula = SON_KM3 ~ YEAR, data = Kolyma_dataset_B)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -12.6591  -5.2430  -0.6147   5.8695  11.3035 
    ## 
    ## Coefficients:
    ##              Estimate Std. Error t value Pr(>|t|)
    ## (Intercept) -358.9430   364.8485  -0.984    0.335
    ## YEAR           0.1905     0.1813   1.050    0.304
    ## 
    ## Residual standard error: 7.307 on 23 degrees of freedom
    ##   (2 observations deleted due to missingness)
    ## Multiple R-squared:  0.04577,    Adjusted R-squared:  0.004285 
    ## F-statistic: 1.103 on 1 and 23 DF,  p-value: 0.3045

    confint(Kolyma_SON_B_linmod)

    ##                    2.5 %      97.5 %
    ## (Intercept) -1113.689559 395.8035237
    ## YEAR           -0.184632   0.5655325

Of the 8 linear discharge vs year trends investigated for the Kolyma
river, only the DJF trends were statistically significant compared to
the horizontal line at the mean of Kolyma’s annual discharge.

Using these linear trends, I proceeded to create 4-panel line plots of
annual discharge vs year for each river, faceted by season. I started
with the Lena river.

    year <- 1935:2024

    DJF <- Lena_river_data$DJF_KM3_YR
    MAM <- Lena_river_data$MAM_KM3_YR
    JJA <- Lena_river_data$JJA_KM3_YR
    SON <- Lena_river_data$SON_KM3_YR


    par(mfrow=c(2,2),      # 2x2 layout
        mar=c(4,5,2,1),    # margins
        oma=c(0,0,0,0))    # outer margin

    ### PANEL A — DJF
    plot(year, DJF, type="l", col="black",
         xlab="Year", ylab= expression(Discharge~(km^3)))

    fit <- Lena_DJF_linear_model
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1980, 0.95*max(DJF), 
         paste0("y = ", round(eq[2],3)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("DJF")
    mtext("A", side=3, line=0.5, adj=0, font=2)

    ##Panel B -- MAM

    plot(year, MAM, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <- Lena_MAM_linear_model
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1985, 0.95*max(MAM),
         paste0("y = ", round(eq[2],3)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("MAM")
    mtext("B", side=3, line=0.5, adj=0, font=2)

    #Panel C -- JJA

    plot(year, JJA, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <- Lena_JJA_linear_model
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1960, 0.98*max(JJA),
         paste0("y = ", round(eq[2],2)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("JJA")
    mtext("C", side=3, line=0.5, adj=0, font=2)

    #Panel D -- SON

    plot(year, SON, type="l", col="black",
         xlab="Year", ylab= expression(Discharge~(km^3)))

    fit <- Lena_SON_linear_model
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1980, 0.95*max(SON, na.rm=TRUE),
         paste0("y = ", round(eq[2],2)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("SON")
    mtext("D", side=3, line=0.5, adj=0, font=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-6-1.png)

    Lena_time_series_plot<-recordPlot()
    Lena_time_series_plot

Generating the same plot for the Ob river’s streamflow:

    year <- 1935:2024

    DJF <- Ob_river_data$DJF_KM3
    MAM <- Ob_river_data$MAM_KM3
    JJA <- Ob_river_data$JJA_KM3
    SON <- Ob_river_data$SON_KM3

    par(mfrow=c(2,2),      # 2x2 layout
        mar=c(4,5,2,1),    # margins
        oma=c(0,0,0,0))    # outer margin

    ### PANEL A — DJF
    plot(year, DJF, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <-Ob_DJF_linmod
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1986, 0.94*max(DJF, na.rm=TRUE), 
         paste0("y = ", round(eq[2],3)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("DJF")
    mtext("A", side=3, line=0.5, adj=0, font=2)

    ##Panel B -- MAM

    plot(year, MAM, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <-Ob_MAM_linmod
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1962, 0.95*max(MAM),
         paste0("y = ", round(eq[2],3)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("MAM")
    mtext("B", side=3, line=0.5, adj=0, font=2)

    #Panel C -- JJA

    plot(year, JJA, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <- Ob_JJA_linmod
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(2000, 0.96*max(JJA),
         paste0("y = ", round(eq[2],2)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("JJA")
    mtext("C", side=3, line=0.5, adj=0, font=2)

    #Panel D -- SON

    plot(year, SON, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit <- Ob_SON_linmod
    abline(fit, lwd=2)

    eq <- coef(fit)
    text(1978, 0.97*max(SON),
         paste0("y = ", round(eq[2],2)," x ",
                ifelse(eq[1]>0,"+ ","- "),
                abs(round(eq[1],0))))

    title("SON")
    mtext("D", side=3, line=0.5, adj=0, font=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-7-1.png)

Generating the same plot for Yenisei River’s streamflow:

    year <- 1935:2024

    DJF <- Yenisey_river_data$DJF_KM3
    MAM <- Yenisey_river_data$MAM_KM3
    JJA <- Yenisey_river_data$JJA_KM3
    SON <- Yenisey_river_data$SON_KM3

    par(mfrow=c(2,2),      
        mar=c(4,5,2,1),    
        oma=c(0,0,0,0)) 

    ### PANEL A — DJF
    plot(year, DJF, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Yenisey_DJF_A_linmod
    x_range_1<-c(1936,1962)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1955, 0.54*max(DJF, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))))

    fit2<- Yenisey_DJF_B_linmod
    x_range_2<-c(1980,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2000, 0.51*max(DJF, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))))


    title("DJF")
    mtext("A", side=3, line=0.5, adj=0, font=2)

    #PANEL B -- MAM

    plot(year, MAM, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Yenisey_MAM_A_linmod
    x_range_1<-c(1936,1962)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1960, 0.8*max(MAM, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))))

    fit2<- Yenisey_MAM_B_linmod
    x_range_2<-c(1980,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2005, 0.2*max(MAM, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))))


    title("MAM")
    mtext("B", side=3, line=0.5, adj=0, font=2)

    #Panel C -- JJA

    plot(year, JJA, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Yenisey_JJA_linmod
    x_range_1<-c(1936,2025)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1990, 0.95*max(JJA, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))))


    title("JJA")
    mtext("C", side=3, line=0.5, adj=0, font=2)

    #Panel D -- SON

    plot(year, SON, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Yenisey_SON_A_linmod
    x_range_1<-c(1936,1962)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1955, 0.88*max(SON, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))))

    fit2<- Yenisey_SON_B_linmod
    x_range_2<-c(1980,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2000, 0.95*max(SON, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))))


    title("SON")
    mtext("D", side=3, line=0.5, adj=0, font=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-8-1.png)

Generating the same plot for the Kolyma river’s streamflow:

    year <- 1978:2025

    DJF <- Kolyma_river_data$DJF_KM3
    MAM <- Kolyma_river_data$MAM_KM3
    JJA <- Kolyma_river_data$JJA_KM3
    SON <- Kolyma_river_data$SON_KM3

    par(mfrow=c(2,2),      
        mar=c(4,5,2,1),    
        oma=c(0,0,0,0)) 

    plot(year, DJF, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Kolyma_DJF_A_linmod
    x_range_1<-c(1982,1994)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1990, 0.6*max(DJF, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))), cex=0.8)

    fit2<- Kolyma_DJF_B_linmod
    x_range_2<-c(1999,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2010, 0.95*max(DJF, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))), cex=0.8)

    title("DJF")
    mtext("A", side=3, line=0.5, adj=0, font=2)

    #Panel B: MAM

    plot(year, MAM, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Kolyma_MAM_A_linmod
    x_range_1<-c(1982,1994)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1990, 0.6*max(MAM, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))), cex=0.8)

    fit2 <-Kolyma_MAM_B_linmod
    x_range_2<-c(1999,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2018, 0.8*max(MAM, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))), cex=0.8)

    title("MAM")
    mtext("B", side=3, line=0.5, adj=0, font=2)

    #Panel C: JJA


    plot(year, JJA, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Kolyma_JJA_A_linmod
    x_range_1<-c(1982,1994)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1997, 0.8*max(JJA, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))), cex=0.8)

    fit2 <-Kolyma_JJA_B_linmod
    x_range_2<-c(1999,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2016, 0.93*max(JJA, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))), cex=0.8)

    title("JJA")
    mtext("C", side=3, line=0.5, adj=0, font=2)

    #Panel D: SON

    plot(year, SON, type="l", col="black",
         xlab="Year", ylab=expression(Discharge~(km^3)))

    fit1 <-Kolyma_SON_A_linmod
    x_range_1<-c(1982,1994)
    y_range=coef(fit1)[1]+coef(fit1)[2]*x_range_1
    lines(x_range_1, y_range, lwd=2)
    eq1 <- coef(fit1)
    text(1988, 0.98*max(SON, na.rm=TRUE), 
         paste0("y = ", round(eq1[2],3)," x ",
                ifelse(eq1[1]>0,"+ ","- "),
                abs(round(eq1[1],0))), cex=0.8)

    fit2 <-Kolyma_SON_B_linmod
    x_range_2<-c(1999,2025)
    y_range=coef(fit2)[1]+coef(fit2)[2]*x_range_2
    lines(x_range_2, y_range, lwd=2)
    eq2 <- coef(fit2)
    text(2014, 0.97*max(SON, na.rm=TRUE), 
         paste0("y = ", round(eq2[2],3)," x ",
                ifelse(eq2[1]>0,"+ ","- "),
                abs(round(eq2[1],0))), cex=0.8)


    title("SON")
    mtext("D", side=3, line=0.5, adj=0, font=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-9-1.png)

## River discharge anomaly visualization

After creating these four discharge plots, I used Microsoft Excel to
average each river’s annual discharge by season over the time interval,
then subtracted each year’s discharge from that average to obtain
anomalies. I then calculated a centered 5-year running average for the
anomalies by averaging the anomalies between 2 years before and 2 years
after each respective year (inclusive), with the first two years and
last two years of the time interval having NA values for the running
average, by definition.

With these calculated columns, I created 4-panel bar graphs for each
river’s streamflow anomaly faceted by season, with the 5-year running
averages as a line graph overlaid onto each barplot, starting with the
Lena river.

    library(tidyverse)

    Lena_anomalies<-read_csv("~/Desktop/Ghatak_research_project/River project work/Anomaly data CSVs/Lena_anomaly_data.csv")

    ## Rows: 90 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, anomaly_DJF, anomaly_MAM, anomaly_JJA, anomaly_SON
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Lena_5_year_running_averages<-read_csv("~/Desktop/Ghatak_research_project/River project work/Running averages CSV files/Lena_river_running_averages.csv")

    ## Rows: 90 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, DJF_5_yr_avg, MAM_5_yr_avg, JJA_5_yr_avg, SON_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    year <- 1936:2025

    DJF <- Lena_anomalies$anomaly_DJF
    MAM <- Lena_anomalies$anomaly_MAM
    JJA <- Lena_anomalies$anomaly_JJA
    SON <- Lena_anomalies$anomaly_SON

    par(mfrow=c(2,2),      # 2x2 layout
        mar=c(4,4,2,1),    # margins
        oma=c(0,0,0,0))    # outer margin

    ### PANEL A — DJF
    barplot(DJF, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936,seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="DJF")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Lena_5_year_running_averages$DJF_5_yr_avg, lwd=2)

    ##Panel B -- MAM

    barplot(MAM, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="MAM")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("B", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Lena_5_year_running_averages$MAM_5_yr_avg, lwd=2)

    #Panel C -- JJA

    barplot(JJA, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="JJA")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("C", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Lena_5_year_running_averages$JJA_5_yr_avg, lwd=2)

    #Panel D -- SON

    barplot(SON, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="SON")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("D", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Lena_5_year_running_averages$SON_5_yr_avg, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-10-1.png)

    Lena_anomaly_plot<-recordPlot()

    Lena_anomaly_plot

Relatively high anomalies in the post-2000 period were noted for the
DJF, MAM, and SON period (JJA anomalies do not appear to exhibit any
clear trend).

Generating the same anomaly plot for the Ob river:

    Ob_anomalies<-read_csv("~/Desktop/Ghatak_research_project/River project work/Anomaly data CSVs/Ob_anomaly_data.csv")

    ## New names:
    ## Rows: 90 Columns: 25
    ## ── Column specification
    ## ──────────────────────────────────────────────────────── Delimiter: "," dbl
    ## (5): YEAR, anomaly_DJF, anomaly_MAM, anomaly_JJA, anomaly_SON lgl (20): ...6,
    ## ...7, ...8, ...9, ...10, ...11, ...12, ...13, ...14, ...15, ...
    ## ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    ## Specify the column types or set `show_col_types = FALSE` to quiet this message.
    ## • `` -> `...6`
    ## • `` -> `...7`
    ## • `` -> `...8`
    ## • `` -> `...9`
    ## • `` -> `...10`
    ## • `` -> `...11`
    ## • `` -> `...12`
    ## • `` -> `...13`
    ## • `` -> `...14`
    ## • `` -> `...15`
    ## • `` -> `...16`
    ## • `` -> `...17`
    ## • `` -> `...18`
    ## • `` -> `...19`
    ## • `` -> `...20`
    ## • `` -> `...21`
    ## • `` -> `...22`
    ## • `` -> `...23`
    ## • `` -> `...24`
    ## • `` -> `...25`

    Ob_5_year_running_averages<-read_csv("~/Desktop/Ghatak_research_project/River project work/Running averages CSV files/Ob_running_averages.csv")

    ## New names:
    ## Rows: 90 Columns: 6
    ## ── Column specification
    ## ──────────────────────────────────────────────────────── Delimiter: "," dbl
    ## (5): YEAR, DJF_5_yr_avg, MAM_5_yr_avg, JJA_5_YR_AVG, SON_5_YR_AVG lgl (1): ...6
    ## ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    ## Specify the column types or set `show_col_types = FALSE` to quiet this message.
    ## • `` -> `...6`

    #Panel A: DJF

    year <- 1936:2025

    DJF <- Ob_anomalies$anomaly_DJF
    MAM <- Ob_anomalies$anomaly_MAM
    JJA <- Ob_anomalies$anomaly_JJA
    SON <- Ob_anomalies$anomaly_SON

    par(mfrow=c(2,2),      
        mar=c(4,4,2,1),    
        oma=c(0,0,0,0))

    barplot(DJF, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936,seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="DJF")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Ob_5_year_running_averages$DJF_5_yr_avg, lwd=2)

    #Panel B: MAM

    barplot(MAM, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="MAM")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Ob_5_year_running_averages$MAM_5_yr_avg, lwd=2)

    #Panel C: JJA

    barplot(JJA, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="JJA")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Ob_5_year_running_averages$JJA_5_YR_AVG, lwd=2)

    #Panel D: SON

    barplot(SON, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="SON")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Ob_5_year_running_averages$SON_5_YR_AVG, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-11-1.png)

    Ob_anomaly_plot<-recordPlot()

    Ob_anomaly_plot

Relatively high anomalies for the 21st century were again noted, but
only for the DJF and MAM seasons (JJA and SON anomalies do not appear to
exhibit any clear trend).

Generating the same anomaly plot for the Yenisei river:

    Yenisey_anomalies<-read_csv("~/Desktop/Ghatak_research_project/River project work/Anomaly data CSVs/Yenisei_anomaly_data.csv")

    ## Rows: 90 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, anomaly_DJF, anomaly_MAM, anomaly_JJA, anomaly_SON
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Yenisei_5_year_running_averages<-read_csv("~/Desktop/Ghatak_research_project/River project work/Running averages CSV files/Yenisei_running_averages.csv")

    ## Rows: 90 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): DJF_5_YR_AVG, MAM_5_YR_AVG, JJA_5_YR_AVG, SON_5_YR_AVG
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Yenisei_5_year_running_averages<-Yenisei_5_year_running_averages%>%
    mutate(YEAR=seq(1936,2025,1))

    year <- 1936:2025

    DJF <- Yenisey_anomalies$anomaly_DJF
    MAM <- Yenisey_anomalies$anomaly_MAM
    JJA <- Yenisey_anomalies$anomaly_JJA
    SON <- Yenisey_anomalies$anomaly_SON

    par(mfrow=c(2,2),      
        mar=c(4,4,2,1),    
        oma=c(0,0,0,0))

    barplot(DJF, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="DJF")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Yenisei_5_year_running_averages$DJF_5_YR_AVG, lwd=2)

    #Panel B: MAM

    barplot(MAM, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="MAM")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Yenisei_5_year_running_averages$MAM_5_YR_AVG, lwd=2)

    #Panel C: JJA

    barplot(JJA, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="JJA")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Yenisei_5_year_running_averages$JJA_5_YR_AVG,  lwd=2)

    #Panel D: SON

    barplot(SON, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="SON")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Yenisei_5_year_running_averages$SON_5_YR_AVG, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-12-1.png)

    Yenisey_anomaly_plot<-recordPlot()
    Yenisey_anomaly_plot

Relatively high anomalies for the 21st century were again noted, but
only for the DJF, MAM, and SON seasons (JJA anomalies appear to exhibit
a negative trend).

Generating the same anomaly plot for the Kolyma river:

    Kolyma_anomalies<-read_csv("~/Desktop/Ghatak_research_project/River project work/Anomaly data CSVs/Kolyma_anomaly_data.csv")

    ## Rows: 48 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, anomaly_DJF, anomaly_MAM, anomaly_JJA, anomaly_SON
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Kolyma_5_year_running_averages<-read_csv("~/Desktop/Ghatak_research_project/River project work/Running averages CSV files/Kolyma_5_year_running_averages.csv")

    ## Rows: 48 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (5): YEAR, DJF_5_YR_AVG, MAM_5_YR_AVG, JJA_5_YR_AVG, SON_5_YR_AVG
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    year <- 1978:2025

    DJF <- Kolyma_anomalies$anomaly_DJF
    MAM <- Kolyma_anomalies$anomaly_MAM
    JJA <- Kolyma_anomalies$anomaly_JJA
    SON <- Kolyma_anomalies$anomaly_SON

    #Panel A: DJF

    par(mfrow=c(2,2),      
        mar=c(4,4,2,1),    
        oma=c(0,0,0,0))

    barplot(DJF, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="DJF")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Kolyma_5_year_running_averages$DJF_5_YR_AVG, lwd=2)

    #Panel B: MAM

    barplot(MAM, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="MAM")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Kolyma_5_year_running_averages$MAM_5_YR_AVG, lwd=2)

    #Panel C: JJA

    barplot(JJA, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="JJA")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Kolyma_5_year_running_averages$JJA_5_YR_AVG, lwd=2)

    #Panel D: SON

    barplot(SON, border="black", col="grey", space=0, axes=FALSE)
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="SON")
    mtext("km^3", side=2, line=3)
    mtext("YEAR", side=1, line=3)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year)), Kolyma_5_year_running_averages$SON_5_YR_AVG, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-13-1.png)

    Kolyma_anomaly_plot<-recordPlot()
    Kolyma_anomaly_plot

Relatively high recent anomalies were noted for DJF and SON seasons. MAM
and JJA anomaly trends are less clear.

Since winter and spring linear streamflow trends were consistently
positive and significant (with the exception of Kolyma’s spring
streamflow trends), My professor and I decided to only showcase the
winter and spring anomaly plots in the paper.

Generating the spring (MAM) 4-panel anomaly plots, faceted by river:

    #Panel 1: Ob
    year1 <- 1936:2025
    year2 <- 1978:2025

    LEN <- Lena_anomalies$anomaly_MAM
    OB <- Ob_anomalies$anomaly_MAM
    YEN <- Yenisey_anomalies$anomaly_MAM
    KOL <- Kolyma_anomalies$anomaly_MAM

    par(mfrow=c(2,2),      
        mar=c(4,5,2,1),    
        oma=c(0,0,0,0))

    barplot(OB, border="black", col="grey", space=0, axes=FALSE, ylim=c(-40, 60), xlab="Year", ylab=expression("Discharge anomaly"~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="OB")
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Ob_5_year_running_averages$MAM_5_yr_avg, lwd=2)


    #Panel B: Yenisei

    barplot(YEN, border="black", col="grey", space=0, axes=FALSE, ylim=c(-100, 150), xlab="Year", ylab=expression("Discharge anomaly"~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="YENISEI")
    mtext("B", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Yenisei_5_year_running_averages$MAM_5_YR_AVG, lwd=2)


    #Panel C: Lena

    barplot(LEN, border="black", col="grey", space=0, axes=FALSE, ylim=range(-40, 100), xlab="Year", ylab=expression("Discharge anomaly"~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="LENA")
    mtext("C", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Lena_5_year_running_averages$MAM_5_yr_avg, lwd=2)


    #Panel D: Kolyma

    barplot(KOL, border="black", col="grey", space=0, axes=FALSE, ylim=c(-10,20), xlab="Year", ylab=expression("Discharge anomaly"~(km^3)))
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year2)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="KOLYMA")
    mtext("D", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year2)), Kolyma_5_year_running_averages$MAM_5_YR_AVG, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-14-1.png)

    Spring_anomaly_plot<-recordPlot()
    Spring_anomaly_plot

Generating the winter (DJF) streamflow anomaly plots, faceted by river:

    year1 <- 1936:2025
    year2 <- 1978:2025

    LEN <- Lena_anomalies$anomaly_DJF
    OB <- Ob_anomalies$anomaly_DJF
    YEN <- Yenisey_anomalies$anomaly_DJF
    KOL <- Kolyma_anomalies$anomaly_DJF

    par(mfrow=c(2,2),      
        mar=c(4,5,2,1),    
        oma=c(0,0,0,0))

    barplot(OB, border="black", col="grey", space=0, axes=FALSE, ylab=expression(Discharge~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="OB")
    mtext("Year", side=1, line=2.5)
    mtext("A", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Ob_5_year_running_averages$DJF_5_yr_avg, lwd=2)
    Ob_5_year_running_averages

    ## # A tibble: 90 × 6
    ##     YEAR DJF_5_yr_avg MAM_5_yr_avg JJA_5_YR_AVG SON_5_YR_AVG ...6 
    ##    <dbl>        <dbl>        <dbl>        <dbl>        <dbl> <lgl>
    ##  1  1936        NA           NA          NA           NA     NA   
    ##  2  1937        NA           NA          NA           NA     NA   
    ##  3  1938        -7.99       -14.9        -3.89       -15.9   NA   
    ##  4  1939        -8.58       -14.2        11.8         -5.22  NA   
    ##  5  1940        -7.03       -11.5        14.4         -3.63  NA   
    ##  6  1941        -6.50       -11.7        10.3         -3.46  NA   
    ##  7  1942        -7.17        -7.58        6.82        -0.731 NA   
    ##  8  1943        -6.31        -8.91        2.99         4.28  NA   
    ##  9  1944        -4.75        -6.30       -0.898        1.05  NA   
    ## 10  1945        -5.94         2.46        4.93         9.59  NA   
    ## # ℹ 80 more rows

    #Panel B: Yenisei

    barplot(YEN, border="black", col="grey", space=0, axes=FALSE, ylab=expression(Discharge~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="YENISEI")
    mtext("Year", side=1, line=2.5)
    mtext("B", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Yenisei_5_year_running_averages$DJF_5_YR_AVG, lwd=2)


    #Panel C: Lena

    barplot(LEN, border="black", col="grey", space=0, axes=FALSE, ylab=expression(Discharge~(km^3)))
    axis(2)
    ticks <- c(1936, seq(1945, 2025, 10))
    tick_pos <- match(ticks, year1)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="LENA")
    mtext("Year", side=1, line=2.5)
    mtext("C", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year1)), Lena_5_year_running_averages$DJF_5_yr_avg, lwd=2)


    #Panel D: Kolyma

    barplot(KOL, border="black", col="grey", space=0, axes=FALSE, ylab=expression(Discharge~(km^3)), ylim=range(-2,5))
    axis(2)
    ticks <- c(1978, seq(1985, 2025, 10))
    tick_pos <- match(ticks, year2)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="KOLYMA")
    mtext("Year", side=1, line=2.5)
    mtext("D", side=3, line=0.5, adj=0, font=2)
    lines((1:length(year2)), Kolyma_5_year_running_averages$DJF_5_YR_AVG, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-15-1.png)

    Winter_anomaly_plot<-recordPlot()
    Winter_anomaly_plot

## Precipitation anomaly visualization

My professor then sent me annual preciptiation data (in millimeters) for
each river. I am unsure of the source of the data, but it was not from
the same site as the discharge data. The precipitation data spans the
period from 1940-2025, inclusive.

I used the data to calculate precipitation anomalies and 5-year running
averages in Excel, as I did with the discharge data. I then generated
4-panel precipitation anomaly plots, faceted by river, for the DJF and
MAM seasons.

Making the DJF precipitation anomaly plot:

    library(tidyverse)
    Lena_DJF_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Lena_DJF_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, DJF_avg, DJF_anomaly, DJF_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Ob_DJF_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Ob_DJF_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, DJF_avg, DJF_anomaly, DJF_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Yenisei_DJF_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Yenisei_DJF_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, DJF_avg, DJF_anomaly, DJF_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Kolyma_DJF_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Kolyma_DJF_precip_data.csv")                                  

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, DJF_avg, DJF_anomaly, DJF_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    par(mfrow=c(2,2),      
        mar=c(4,4,2,1),    
        oma=c(0,0,0,0))

    year <- 1940:2025

    LEN_2 <- Lena_DJF_precip_data$DJF_anomaly
    OB_2 <- Ob_DJF_precip_data$DJF_anomaly
    YEN_2 <- Yenisei_DJF_precip_data$DJF_anomaly
    KOL_2 <- Kolyma_DJF_precip_data$DJF_anomaly

    #Panel 1: Ob

    barplot(OB_2, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="OB")
    mtext("mm", side=2, line=3)
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Ob_DJF_precip_data$DJF_5_yr_avg, lwd=2)

    #Panel 2: Yenisei

    barplot(YEN_2, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="YENISEI")
    mtext("mm", side=2, line=3)
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Yenisei_DJF_precip_data$DJF_5_yr_avg, lwd=2)

    #Panel 3: Lena

    barplot(LEN_2, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="LENA")
    mtext("mm", side=2, line=3)
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Lena_DJF_precip_data$DJF_5_yr_avg, lwd=2)

    #Panel 4: Kolyma

    barplot(KOL_2, border="black", col="lightgrey", space=0, axes=FALSE)
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="KOLYMA")
    mtext("mm", side=2, line=3)
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Kolyma_DJF_precip_data$DJF_5_yr_avg, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-16-1.png)

    DJF_precip_anomaly_plot<-recordPlot()
    DJF_precip_anomaly_plot

Making the MAM precipitation anomaly plot:

    library(tidyverse)
    Lena_MAM_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Lena_MAM_precipitation_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, MAM_avg, MAM_anomaly, MAM_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Ob_MAM_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Ob_MAM_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, MAM_avg, MAM_anomaly, 5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Yenisei_MAM_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Yensiei_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, MAM_avg, MAM_anomaly, MAM_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Kolyma_MAM_precip_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Precipitation data/Kolyma_precip_data.csv")

    ## Rows: 86 Columns: 4
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (4): YEAR, MAM_avg, MAM_anomaly, MAM_5_yr_avg
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    colnames(Ob_MAM_precip_data)=c("YEAR", "MAM_avg", "MAM_anomaly", "MAM_5_yr_avg")
    par(mfrow=c(2,2),      
        mar=c(4,5,2,1),    
        oma=c(0,0,0,0))

    year <- 1940:2025

    LEN <- Lena_MAM_precip_data$MAM_anomaly
    OB <- Ob_MAM_precip_data$MAM_anomaly
    YEN <- Yenisei_MAM_precip_data$MAM_anomaly
    KOL <- Kolyma_MAM_precip_data$MAM_anomaly

    ##Panel 1: Ob

    barplot(OB, border="black", col="lightgrey", space=0, axes=FALSE, ylim=c(-4000, 4000), ylab=expression("Precipitation anomaly"~(mm)))
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="OB")
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Ob_MAM_precip_data$MAM_5_yr_avg, lwd=2)


    ##Panel 2: Yenisei

    barplot(YEN, border="black", col="lightgrey", space=0, axes=FALSE, ylim=c(-2000,2000), ylab=expression("Precipitation anomaly"~(mm)))
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="YENISEI")
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Yenisei_MAM_precip_data$MAM_5_yr_avg, lwd=2)

    #Panel 3: Lena

    barplot(LEN, border="black", col="lightgrey", space=0, axes=FALSE, ylim=c(-2000,2000), ylab=expression("Precipitation anomaly"~(mm)))
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="LENA")
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Lena_MAM_precip_data$MAM_5_yr_avg, lwd=2)

    #Panel 4: Kolyma

    barplot(KOL, border="black", col="lightgrey", space=0, axes=FALSE, ylim=c(-1000,1000), ylab=expression("Precipitation anomaly"~(mm)))
    axis(2)
    ticks <- seq(1940, 2025, 5)
    tick_pos <- match(ticks, year)

    axis(1, at=tick_pos, labels=ticks, cex.axis=0.8)
    abline(h=0, lty=2)
    title(main="KOLYMA")
    mtext("Year", side=1, line=2.5)
    lines((1:length(year)), Kolyma_MAM_precip_data$MAM_5_yr_avg, lwd=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-17-1.png)

    MAM_precip_anomaly_plot<-recordPlot()
    MAM_precip_anomaly_plot

Finally, I generated line graphs of spring temperature data (in degrees
C) for each river. I did this using daily temperature data sent by my
professor and averaging the data by month across each year in Excel,
then plotting the monthly averages as separate lines.

    Spring_temperature_data<-read_csv("~/Desktop/Ghatak_research_project/River project work/Temperature data/MAM_temperature_data.csv")

    ## Rows: 44 Columns: 13
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## dbl (13): YEAR, Lena_Mar_mean, Lena_Apr_mean, Lena_May_mean, Ob_Mar_mean, Ob...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

    Lena_spring_temp_data<-Spring_temperature_data%>%
    select(c(1,2,3,4))
    Ob_spring_temp_data<-Spring_temperature_data%>%
    select(c(1,5,6,7))
    Yenisei_spring_temp_data<-Spring_temperature_data%>%
    select(c(1,8,9,10))
    Kolyma_spring_temp_data<-Spring_temperature_data%>%
    select(c(1,11,12,13))


    year <- 1979:2022

    LEN_Mar <- Lena_spring_temp_data$Lena_Mar_mean
    LEN_Apr <- Lena_spring_temp_data$Lena_Apr_mean
    LEN_May <- Lena_spring_temp_data$Lena_May_mean
    Ob_Mar <- Ob_spring_temp_data$Ob_Mar_mean
    Ob_Apr <- Ob_spring_temp_data$Ob_Apr_mean
    Ob_May <- Ob_spring_temp_data$Ob_May_mean
    YEN_Mar <- Yenisei_spring_temp_data$YEN_Mar_mean
    YEN_Apr<-Yenisei_spring_temp_data$YEN_Apr_mean
    YEN_May<-Yenisei_spring_temp_data$YEN_May_mean
    KOL_Mar <- Kolyma_spring_temp_data$KOL_Mar_mean
    KOL_Apr <- Kolyma_spring_temp_data$KOL_Apr_mean
    KOL_May <- Kolyma_spring_temp_data$KOL_May_mean


    #Panel 1: Ob

    year <- 1979:2022

    par(mfrow=c(2,2),      
        mar=c(4,4,2,1),    
        oma=c(0,0,0,0)) 

    plot(year, Ob_Mar, type="l", col="black",
         ylim=range(c(Ob_Mar, Ob_Apr, Ob_May)),
         xlab="Year", ylab=expression(degree*C))

    lines(year, Ob_Apr, lty=2)
    lines(year, Ob_May, lty=3)

    title("OB")
    mtext("A", side=3, line=0.5, adj=0, font=2)

    #Panel B: Yenisei

    plot(year, YEN_Mar, type="l", col="black",
         ylim=c(-20,10),
         xlab="Year", ylab=expression(degree*C))

    lines(year, YEN_Apr, lty=2)
    lines(year, YEN_May, lty=3)

    title("YENISEI")
    mtext("C", side=3, line=0.5, adj=0, font=2)

    #Panel C: Lena

    plot(year, LEN_Mar, type="l", col="black",
         ylim=range(c(LEN_Mar, LEN_Apr, LEN_May)),
         xlab="Year", ylab=expression(degree*C))

    lines(year, LEN_Apr, lty=2)
    lines(year, LEN_May, lty=3)

    title("LENA")
    mtext("B", side=3, line=0.5, adj=0, font=2)

    #Panel D: Kolyma

    plot(year, KOL_Mar, type="l", col="black",
         ylim=range(c(KOL_Mar, KOL_Apr, KOL_May)),
         xlab="Year", ylab=expression(degree*C))

    lines(year, KOL_Apr, lty=2)
    lines(year, KOL_May, lty=3)

    title("KOLYMA")
    mtext("D", side=3, line=0.5, adj=0, font=2)

![](River_streamflow_analysis_code_files/figure-markdown_strict/unnamed-chunk-18-1.png)

    Temperature_data_plot<-recordPlot()
    Temperature_data_plot

In these plots, March average temperature is the solid line, April
average temperature is the dashed line, and May average temperature is
the dotted line. March and April average temperatures appear to have
exhibited a gradual but clear upward trend for each river.

All of these analyses and visualizations were combined with snow
coverage and snow volume analyses and visualizations produced by other
students (not shown in this code file but will be shown in the
publication file).
