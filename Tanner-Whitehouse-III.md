In contrast to the other final height prediction methods, the Tanner-Whitehouse III method relies on a bone age scored the Tanner-Whitehouse way. The Tanner-Whitehouse III method removes the carpal bones from the original Tanner-Whitehouse II twenty bone score, to leave the 'RUS' or Radius, Ulna and Small bones (7 bones in total, scored from A-I to generate a raw score that then is used to look up a 'bone age' from the tables).

> Tanner JM, Whitehouse RH, Marshall WA, Carter BS. Prediction of adult height from height, bone age, and occurrence of menarche, at ages 4 to 16 with allowance for midparent height. Arch Dis Child. 1975 Jan;50(1):14-26. doi: 10.1136/adc.50.1.14. PMID: 164838; PMCID: PMC1544488.\
[Download Paper](https://github.com/eatyourpeas/endocrinologist/blob/main/references/final_height/%23%20TWIII%20original%20method.pdf)

Published in 1975, this comes after Bayley Pinneau and the original RWT methods, but before the revised RWT. The reference group are 116 boys and 95 girls from the Harpenden Growth Study and the London group of the International Children's Centre longitudinal study. The authors say that the bone age alone is accurate to +/- 7cm for boys aged 4-12 y, and from 13-14 y olds, within +/- 6 cm. Premenarcheal girls it predicts within 5 cm for 12y olds, 4cm for 13 y olds. For postmenarcheal girls, it is accurate to +/- 4 y for 12 y olds, and +/- 3 cm for 13y olds. The addition of midparental height to bone age improves accuracy further, though as the authors themselves say, in their cohort of reference children, measured parental heights were few and therefore this aspect of the data is less certain. The mean midparental height in the sample was 168 cm, and they calculated that ~1/3 of the difference between the midparental height and the mean can be subtracted or added to the final height prediction.

## Methodology

Again, the first step is to choose the correct chart based on sex of the child. Then, the coefficients are derived from the relevant table based on age. As before, interpolation is performed for ages that fall between rows, though this is not explicitly documented in the paper.

Here is a worked example from the paper:
>Suppose a boy is referred who
is worried about his short stature. He is aged 12.5 years
and has a height of 136.0 cm, a little below the 3rd
centile. His RUS bone age turns out to be 11.0 'years'.
His parents heights are 170.0 cm (5' 6") and 160.0 cm
(5' 3"). He is thus a typical case of the small/delay
diagnosis (Tanner, 1973). From Table V, his predicted height is given as
136.0 x 1.03 - 12.5 x 3.4 - 11.0 x 3.2 + 103.0 = 165.3
cm. This is at about the 10th centile of adult height; the
parents however are at the 25th centile and 30th centile;
thus midparent height is 165.0 cm which is 3.0 cm below
the local average of 168.0. Thus 1/3 of 3.0 cm = 1.0cm
should be subtracted to allow for parents' heights. The final prediction is therefore 164.3 cm (5'5"). The limits
of accuracy are given by twice the residual standard
deviation at age 12.5 which is 3.5 cmin Table V. The
report should read: 'most likely final adult height is
estimated as 164.3 cm (5' 5') with possible limits of
157.3 cm (5' 2") and 171.3 cm (5' 8").' This implies
that his centile position at referral is extremely unlikely to
be worsened, and most probably will be increased to
about the 10th, with just a chance of reaching the 40th.
On this basis reassurance is possible.

## Reference Data

### Boys
|sex               |age |heightCoefficient|chronologicalAgeCoefficient|boneAgeCoefficient|constant|residualSD|r   |
|------------------|----|-----------------|---------------------------|------------------|--------|----------|----|
|male              |4, 5, 6, 7+|1.29             |-7.3                       |0.0               |82      |4.0       |0.84|
|male              |8.0 |1.22             |-7.2                       |-0.4              |82      |3.6       |0.89|
|male              |8.5 |1.23             |-7.0                       |-0.7              |82      |3.6       |0.89|
|male              |9.0 |1.22             |-6.8                       |-0.8              |82      |3.6       |0.89|
|male              |9.5 |1.21             |-6.5                       |-0.8              |82      |3.6       |0.89|
|male              |10.0|1.2              |-6.2                       |-1.0              |83      |3.6       |0.89|
|male              |10.5|1.19             |-5.9                       |-1.2              |84      |3.6       |0.89|
|male              |11.0|1.16             |-5.5                       |-1.6              |89      |3.5       |0.89|
|male              |11.5|1.13             |-5.1                       |-2.0              |94      |3.5       |0.89|
|male              |12.0|1.08             |-4.2                       |-2.6              |98      |3.5       |0.88|
|male              |12.5|1.03             |-3.4                       |-3.2              |103     |3.5       |0.88|
|male              |13.0|0.98             |-2.6                       |-3.8              |108     |3.1       |0.89|
|male              |13.5|0.94             |-1.9                       |-4.4              |113     |3.1       |0.89|
|male              |14.0|0.9              |-1.4                       |-4.5              |114     |2.9       |0.9 |
|male              |14.5|0.87             |-1.0                       |-4.6              |114     |2.9       |0.9 |
|male              |15.0|0.84             |-0.8                       |-3.8              |104     |2.5       |0.92|
|male              |15.5|0.82             |-0.6                       |-3.1              |94      |2.5       |0.92|
|male              |16.0|0.88             |-0.4                       |-2.4              |71      |2.0       |0.96|
|male              |16.5|0.94             |-0.3                       |-1.8              |48      |2.0       |0.96|
|male              |17.0|0.96             |-0.2                       |-1.2              |34      |0.8       |0.99|
|male              |17.5|0.98             |-0.1                       |-0.7              |19      |0.8       |0.99|

### Girls
|sex               |age |heightCoefficient|chronologicalAgeCoefficient|boneAgeCoefficient|constant|residualSD|r   |menarchealStatus|
|------------------|----|-----------------|---------------------------|------------------|--------|----------|----|----------------|
|female            |4, 5+|0.95             |-6.5                       |0.0               |93      |3.5       |0.85|                |
|female            |6.0 |0.95             |-6.0                       |-0.4              |93      |3.0       |0.86|                |
|female            |6.5 |0.95             |-5.5                       |-0.8              |93      |3.0       |0.86|                |
|female            |7.0 |0.94             |-5.1                       |-1.0              |94      |3.2       |0.85|                |
|female            |7.5 |0.93             |-4.7                       |-1.1              |94      |3.2       |0.85|                |
|female            |8.0 |0.92             |-4.4                       |-1.5              |95      |2.9       |0.89|                |
|female            |8.5 |0.92             |-4.0                       |-1.9              |96      |2.9       |0.89|                |
|female            |9.0 |0.92             |-3.8                       |-2.3              |99      |2.8       |0.85|                |
|female            |9.5 |0.91             |-3.6                       |-2.7              |102     |2.8       |0.85|                |
|female            |10.0|0.89             |-3.2                       |-3.2              |106     |2.9       |0.85|                |
|female            |10.5|0.87             |-2.7                       |-3.6              |109     |2.9       |0.85|                |
|                  |    |                 |                           |                  |        |          |    |                |
|female            |11.0|0.83             |-2.6                       |-3.6              |114     |2.9       |0.82|premenarcheal   |
|female            |11.5|0.82             |-2.5                       |-3.6              |115     |2.9       |0.82|premenarcheal   |
|female            |12.0|0.83             |-2.4                       |-3.4              |111     |2.7       |0.87|premenarcheal   |
|female            |12.5|0.83             |-2.3                       |-3.3              |108     |2.7       |0.87|premenarcheal   |
|female            |13.0|0.85             |-2.0                       |-3.1              |98      |2.2       |0.92|premenarcheal   |
|female            |13.5|0.87             |-1.8                       |-3.0              |90      |2.2       |0.92|premenarcheal   |
|female            |14.0|0.91             |-1.6                       |-2.8              |79      |1.2       |0.94|premenarcheal   |
|female            |14.5|0.95             |-1.4                       |-2.5              |67      |1.2       |0.94|premenarcheal   |
|                  |    |                 |                           |                  |        |          |    |                |
|female            |11.0|0.87             |-2.3                       |-3.3              |100     |2.6       |0.87|postmenarcheal  |
|female            |11.5|0.89             |-1.9                       |-3.3              |91      |2.6       |0.87|postmenarcheal  |
|female            |12.0|0.91             |-1.4                       |-3.2              |82      |2.1       |0.89|postmenarcheal  |
|female            |12.5|0.93             |-1.0                       |-2.7              |67      |2.1       |0.89|postmenarcheal  |
|female            |13.0|0.95             |-0.9                       |-2.2              |55      |1.6       |0.94|postmenarcheal  |
|female            |13.5|0.96             |-0.9                       |-1.8              |48      |1.6       |0.94|postmenarcheal  |
|female            |14.0|0.96             |-0.8                       |-1.4              |40      |1.2       |0.97|postmenarcheal  |
|female            |14.5|0.97             |-0.8                       |-1.3              |37      |1.2       |0.97|postmenarcheal  |
|                  |    |                 |                           |                  |        |          |    |                |
|female            |15.0|0.98             |-0.6                       |-1.1              |30      |0.8       |0.99|unknown         |
|female            |15.5|0.99             |-0.4                       |-0.7              |20      |0.8       |0.99|unknown         |


