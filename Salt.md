Hyponatraemia is a common referral reason to paediatric endocrinology.

Occasionally the endocrinologist needs to know how much fluid to give to lift the plasma Na level by a given amount (assuming the clinical picture supports this intervention).

## Methodology

The underlying equation is: \
`(infusateSodiumConcentration - plasmaSodium) / (totalBodyWater + 1)`

This is taken from this reference:
> Baran D, Hutchinson TA. The outcome of hyponatremia in a general hospital population. Clin Nephrol. 1984;22:72–76.

Total body water is calculated in the under 11s using an equation and a lookup table from this publication. 

Total body water in children is not easy to calculate - the best reference for this is:
> Wells JC, Fewtrell MS, Davies PS, Williams JE, Coward WA, Cole TJ. Prediction of total body water in infants and children. Arch Dis Child. 2005 Sep;90(9):965-71. doi: 10.1136/adc.2004.067538. PMID: 16113134; PMCID: PMC1720559.

The equation requires the constants taken from the table below:
```dart
  // Wells JC, Fewtrell MS, Davies PS, Williams JE, Coward WA, Cole TJ. Prediction of total body water in infants and children. Arch Dis Child. 2005 Sep;90(9):965-71. doi: 10.1136/adc.2004.067538. PMID: 16113134; PMCID: PMC1720559.
  double constant = -2.952;
  double lnWt = 0.551;
  double lnHt = 0.796;
  double femaleConstant = -0.047;
  double ageConstant = 0.008;

  double lnTotalBodyWeight = constant + lnWt * Math.log(weight) + lnHt * Math.log(height) + ageConstant * age;
  if (sex == Sex.female) {
    lnTotalBodyWeight += femaleConstant;
  }

  return Math.exp(lnTotalBodyWeight);
```

The two worked out examples in the paper include:
> Boy aged 4.4 years, weight 17.0 kg, height 106 cm, sex scored as zero:\
lnTBW = -2.952 + (0.551 x ln17) + (0.796 x ln106) + (0.008 x 4.4) = 2.36\
TBW (l) = 10.55

> Girl aged 0.23 years, weight 5.95 kg, length 62 cm, sex scored as 1:\
lnTBW = -2.952 + (0.551 x ln5.95) + (0.796 x ln62) - 0.047 + (0.008 x 0.23) = 1.27\
TBW (l) = 3.56

## Total Body Water Reference

| Predictor | Coefficient | SE of coefficient | t | p | Standard error of the estimate | r² |
|---|---|---|---|---|---|---|
| Constant | -0.427 | 0.012 | -34.1 | <0.0001 | 0.095 | 0.985 |
| LnWT | 0.963 | 0.005 | 194 | <0.0001 | | |
| | | | | | | |
| Constant | -7.329 | 0.052 | -140 | <0.0001 | 0.112 | 0.980 |
| LnHt | 2.093 | 0.012 | 181 | <0.0001 | | |
| | | | | | | |
| Constant | -3.12 | 0.18 | -17.3 | <0.0001 | 0.082 | 0.989 |
| LnWT | 0.593 | 0.025 | 23.9 | <0.0001 | | |
| LnHt | 0.812 | 0.054 | 15.0 | <0.0001 | | |
| | | | | | | |
| Constant | -2.952 | 0.175 | -16.8 | <0.0001 | 0.078 | 0.990 |
| LnWT | 0.551 | 0.025 | 22.1 | <0.0001 | | |
| LnHt | 0.796 | 0.052 | 15.4 | <0.0001 | | |
| | | | | | | |
| Female sex | -0.047 | 0.006 | -7.7 | <0.0001 | | |
| Age | 0.008 | 0.002 | 4.4 | <0.0001 | | |

## Reference Infusates

| g/100ml | infusate name | Sodium concentration (mmol/L) |
|---|---|---|
| 0.18 | Fifth normal saline | 31 |
| 0.45 | Half normal saline | 77 |
| 0.9 | Normal saline | 154 |
| 1.8 | Twice normal saline | 308 |
| 2.7 | 2.7% percent saline | 462 |
| 3 | 3% percent saline | 513 |
| 0.6 | Hartmann's (Compound Lactate) | 131 |
| 0.526 | Plasma-Lyte 148 | 140 |
| 0.526 | Plasma-Lyte A | 140 |