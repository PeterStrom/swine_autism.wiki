# Analysis Plan
**Aim:** To estimate the effect of H1N1 vaccine during pregnancy on childhood autism in the offspring.

**Authors:** Jonas Ludvigsson (jonasludvigsson@yahoo.com) PI  
Peter Ström (peter.strom@ki.se) programming

**Date:** This document was written 6 Mars 2018, any changes will be motivated and documented. 

**Background:** Swedish residents were offered vaccination between 12 October 2009 and 31 December 2010 (<1% of the vaccinations were performed after April 2010).

**Data:** _Cohort with vaccination data_ of all women from 7 Swedish health care regions (61% of Sweden’s population including Kalmar, Östergötland, Stockholm, Värmland, Norrbotten, Västra Götaland, and Skåne), together with their offsprings. These data also contain some variables adjusted for in the analyses. _In- and out patient registers_ for outcome defined by ICD-10 codes (see below). _Medical birth register_ with date of birth and variables adjusted for in the analyses. _Cause of death register_ for death censoring information.

**Outcome and exposure:** Exposure of a child is defined as the mother taking the H1N1 vaccine during the pregnancy. Outcome is defined as an ICD-10 diagnosis (either in- or out patient) as (F84.0-F84.5, F84.8, and F84.9).

**Additional covariates:** current smoking habits (0, 1 to 9, or ≥10 cigarettes per day), parity (1, 2, or ≥3), body mass index (<18.5, 18.5 to <25, 25 to <30, and ≥30 kg/m2), education (high school or less: Yes or No), income (<$25000: Yes or No), birth country (Sweden: Yes or No), sex (Male vs Female), maternal age at delivery (<19, 19-24, 25-29, 30-34, >=35).

**Exclusion criteria:** we exclude all children with adverse comorbidity (definition according to [Ludvigsson, 2016]: chromosomal aberrations, genetic syndromes, microdeletions, and congenital viral infections, and additionally congenital heart disease, oral cleft, and limb deficiency) from all analyses. We also exclude participants not residing in the counties before September 30, 2009 or inconsistent migration information). Finally, we exclude preterm births before week 37 (i.e. exclude gestational age <= 252 days).

**Null hypothesis:** H1N1 vaccination during pregnancy is not associated with autism in offspring during childhood.

**Analyses:**
1. Time to event analysis of children from the cohort born between Oct 2009 to Oct 2011, with outcome, exposure and adjusted for additional covariates as defined above. No restriction to follow-up other than end date of in- and out patient registers.
2. Sibling analysis, in this analysis we compare a child with vaccination during the pregnancy to the siblings. This is an analysis conditional on family and only including those families where there is at least one case of autism. Because of the conditioning we do not need to adjust for the family constant variables above. However, parity and mother’s age may affect outcome, and since typically the vaccinated sibling is the oldest (a natural artefact of the study cohort), we not only adjust for these but also restrict follow-up time to 5 years.

Common to both analyses is that they are done as vaccination at any time during pregnancy, and also stratified by each trimester. Cox regression will be used, and for sibling analysis stratified Cox by mother’s ID. Censoring at death.

**Subanalyses:**
1. Remove all mothers with autism (defined by the same ICD-10 codes as for the offsprings) or severe comorbidity (the same definition as in [Ludvigsson, 2016]).
2. Only consider one ICD-10 code (F84.0 “infant autism”)
3. Remove the three counties (Kalmar, Värmland, and Norrbotten) with somewhat uncertain vaccine data.

