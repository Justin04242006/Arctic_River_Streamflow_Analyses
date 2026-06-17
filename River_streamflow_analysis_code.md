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

- JJA

- SON, for the 1980-2025 time interval
