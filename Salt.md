Hyponatraemia is a common referral reason to paediatric endocrinology.

Occasionally the endocrinologist needs to know how much fluid to give to lift the plasma Na level by a given amount (assuming the clinical picture supports this intervention).

## Methodology

The underlying equation is: \
`(infusateSodiumConcentration - plasmaSodium) / (totalBodyWater + 1)`

This is taken from this reference:
> Baran D, Hutchinson TA. The outcome of hyponatremia in a general hospital population. Clin Nephrol. 1984;22:72–76.

Total body water calculation in children is complicated. Equations developed from studies in the 1970s[[1|Total Body Water#reference-note-1]], [[2|Total Body Water#reference-note-2]] are less accurate due to the obesity epidemic. The gold standard for measuring total body water is using deuterium dilution, though other studies use the less invasive bioimpedance. The references used here include:


> Wells JC, Fewtrell MS, Davies PS, Williams JE, Coward WA, Cole TJ. Prediction of total body water in infants and children. Arch Dis Child. 2005 Sep;90(9):965-71. doi: 10.1136/adc.2004.067538. PMID: 16113134; PMCID: PMC1720559.

>Chumlea WC, Schubert CM, Reo NV, Sun SS, Siervogel RM. Total body water volume for white children and adolescents and anthropometric prediction equations: the Fels Longitudinal Study. Kidney Int. 2005 Nov;68(5):2317-22. doi: 10.1111/j.1523-1755.2005.00692.x. PMID: 16221235.

Wells et al. examined 672 white English children from Cambridge (265 infants aged 1 year; 407 children and adolescents aged 1–19 years) during the period 1990–2003 and report accuracy up to 12y. Chumlea et al. report mixed longitudinal data were from 124 white boys
and 116 white girls 8 to 20 years of age from Ohio, USA. Both studies used the deuterium dilution method.

For the under 12s, the constants recommended by Wells et al (see full table below):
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

For the over 12s, Chumlea et al recommend:\
TBW = −25.87 + 0.23 (stature) + 0.37(weight) for boys\
TBW = −14.77 + 0.18 (stature) + 0.25(weight) for girls.

## Total Body Water Reference
>Wells JC, Fewtrell MS, Davies PS, Williams JE, Coward WA, Cole TJ. Prediction of total body water in infants and children. Arch Dis Child. 2005 Sep;90(9):965-71. doi: 10.1136/adc.2004.067538. PMID: 16113134; PMCID: PMC1720559.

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

#### Reference Note 1
Mellits ED, Cheek DB. The assessment of body water and fatness from infancy to adulthood. Monogr Soc Res Child Dev. 1970 Oct;35(7):12-26. PMID: 5508380.

#### Reference Note 2
Morgenstern BZ, Mahoney DW, Warady BA. Estimating total body water in children on the basis of height and weight: a reevaluation of the formulas of Mellits and Cheek. J Am Soc Nephrol. 2002 Jul;13(7):1884-8. doi: 10.1097/01.asn.0000019920.30041.95. PMID: 12089384.