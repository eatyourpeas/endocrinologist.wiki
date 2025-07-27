
<img width="150" height="150" alt="foreground" src="https://github.com/user-attachments/assets/e5b27296-b585-4002-a203-85400f383057" />

# Endocrinologist

This is an app for paediatric endocrinologists everywhere. The 'paediatric' (rather than 'pediatric') is not exclusive, but I am a UK-based clinician so the language and focus is for the UK, but if others prefer different language or ideas, please post them in the issues and I will accommodate. Clinical medicine should be inclusive and collaborative above all.

The tools here are not exhaustive and include:

## Glucose Infusion Rate
this is more useful that what is online mostly as it has a list of proprietary milks with their % glucose content, and the interface allows the milk as well as any intravenous glucose to be included. The milk can be added as continuous feed or as bolus feeds that are evenly spaced (hourly, 2/3/4 hrly etc)

## Steroid calculator
This accepts a body surface area and then uses it to calculate the maintenance and sick day oral hydrocortisone dose to the nearest 1.25 mg hydrocortisone. If the child is on other steroids (there is a drop down list with the potencies) these are converted to hydrocortisone equivalents and subtracted from the total dose advised. It will tend to round up rather than round down. It has the BSPED sick day guideline baked in.

## Auxology
This has several tools within it:
- *Body Surface Area*
This allows the user to calculate the body surface area from weight and height, and choose a calculation method (Mosteller, Boyd, Du Bois, Gehan & George). 
- *Stretched Penile Length / Clitoral Length / Clitoral Width*
This includes normative values of micropenis/clitoromegaly, and draws on published studies and graphs results / returns SDS based on those values. There are ranges for neonates as well as children. Agreement about which references to use, or other references to use are gratefully received - so far only a Bulgarian and an Indian reference are included. Please post in the issues if so.
- *Final height prediction*: this implements the Bayley-Pinneau tables: here the child's height in inches and the bone age (G&P) are used in a look up table to retrieve the predicted final height. There are 3 sets of tables for each sex, those where the bone age is within a year of chronological age, one where the bone age is more than a year advanced and one where the bone age is a more than a year delayed. This implementation ingests all the tables which I have put [here](https://github.com/rcpch/growth-references/tree/main/bayley-pinneau) (since I could not find them anywhere and had to manually transcribe the data tables from the paper!) 

## Sodium
There is currently only one sodium tool here, but for sure there is scope to broaden this. This has a list of commonly used fluids (normal saline, hartmann's etc) and allows the user to to calculate for a given Na concentration in the bag, what the expected rise in plasma Na would be.

<img width="270" height="606" alt="image" src="https://github.com/user-attachments/assets/c266df6f-66f3-4316-999d-e8bce8b527bb" />
