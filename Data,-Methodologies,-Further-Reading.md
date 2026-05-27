### TTTs(ahur) pmo

# I used the following sources of informatics for this project: 

1. Simulated SNP Dataset (1,000 individuals and 100 SNPs): This dataset was programmatically generated to serve as a high-noise proxy for a GWAS. SNPs are encoded using an additive model (0: homozygous wild-type, 1: heterozygous, 2: homozygous mutant). 8 SNPs were assigned true causal weights with a logit link function to simulate disease status, while the remaining 92 SNPs acted as genetic noise.

2. Clinical and Genetic Data (4,611 total entries with 52 distinct clinical features): We merged the clinical features from a US healthcare Kaggle dataset with our simulated genetic risk (PRS). This allows us to observe how clinical risk factors like Age or BMI interact with genetic predisposition.

3. GCK-rs1799884 and T2DM Risk in Iraq (227 total entries): Pathogenic variants in the glucokinase (GCK)  gene are known to cause a monogenic form of T2D from birth by impacting pancreatic efficiency. To enhance biological validity and hone in on a more specific target, we integrated frequency data from a Kaggle dataset specifically studying Type 2 Diabetes risk in Iraq. Using available data, this real-world MAF was used to calibrate our second-stage simulations, moving away from uniform distributions to Hardy-Weinberg frequencies to approximate realistic genotype distribution.



# Three machine learning models (Logistic Regression, Random Forest, and Gradient Boosting) were evaluated on a simulated additive genetic model. 
In ML, Area Under the Curve (AUC) represents the probability that a binary classifier will correctly make discernments across all thresholds. Gradient Boosting and Logistic Regression demonstrated superior discriminative power with an AUC of 0.75, while Random Forest achieved the highest classification accuracy (0.85). 

1. Logistic Regression
Logistic Regression serves as the statistical baseline for genetic association studies. It models the probability of an outcome (disease v.s. no disease) using a logistic function. In the context of SNPs, it treats each genotype (0, 1, or 2) as a categorical predictor to estimate the log-odds of disease. Its strength here comes from high interpretability as the coefficients (betas) directly correspond to the effect size of each allele. It effectively captures the additive genetic model where risk increases linearly with the number of risk alleles.

2. Random Forest
Random Forest is an ensemble learning method that constructs a multitude of decision trees during training. It uses a technique called 'Bagging' (Bootstrap Aggregating) to train different trees on different subsets of the data and features. It is excellent at capturing non-linear relationships and feature interactions (e.g., epistasis, where the effect of one SNP depends on another) without prior assumptions. Its application here provided the highest classification accuracy, likely due to its robustness against the noise in the simulated dataset.

3. Gradient Boosting (GBM)
Gradient Boosting is another ensemble technique, but unlike Random Forest, it builds trees sequentially. Each new tree attempts to correct the residuals made by the previous trees using a gradient descent optimization process. GBM often provides superior predictive power (AUC) because it focuses on 'hard' cases that previous models misclassified. Here, it matched Logistic Regression for the highest AUC, demonstrating accurate ability to classify individuals by their genetic risk probability.


# This is for educational purposes only or something

Honestly I ran into a lot of errors while making this and my uploaded databases seemed to be missing some details and I couldn't fix the printed data without breaking the code. Sue me, I ragequit Python class when I was 10 after my parents made me take ts hosted in the same building as a previous "etiquette class" my mom made me take where I had to dance with some French Canadian guy 4 years older than me. Then I just spent the four weeks in that class making madlibs until my dad was like "okay this is a waste of time" and withdrew me (I don't think he got a refund). He did the same thing a year later where he enrolled me into expensive AMC8 prep and then made me drop out of the competition last minute because I thought I'd get slimed by, I don't even know, perimeter optimization? 

Okay I digress. Yes, I'm aware that an AUC of 0.75 is pretty chopped. This setup was meant to be complimentary to a literature based paper I was writing to provide a simple guide to these workflows. If you guys would like to read some papers with more rigorous implementation of similar computational methodologies, I recommend the following:

- Choi, S. W., Mak, T. S. H., & O'Reilly, P. F. (2020). Tutorial: A guide to performing polygenic risk score analyses. Nature Protocols, 15(9), 2759–2772. https://doi.org/10.1038/s41596-020-0353-1
- Artificial intelligence tools help scientists decode genomic disorders and communicate genomic risks. (2024). National Human Genome Research Institute.[ https://www.genome.gov/news/news-release/artificial-intelligence-tools-help-scientists-decode-genomic-disorders-and-communicate-genomic-risks](https://www.genome.gov/news/news-release/artificial-intelligence-tools-help-scientists-decode-genomic-disorders-and-communicate-genomic-risks)
- Bashyam, M. D., et al. (2005). Array-based comparative genomic hybridization in constitutional and cancer genomics. Journal of Human Genetics, 50(10), 1–9.[ https://pmc.ncbi.nlm.nih.gov/articles/PMC509276/](https://pmc.ncbi.nlm.nih.gov/articles/PMC509276/)
- Chiang, C., et al. (2021). Genomic medicine and artificial intelligence applications. Frontiers in Genetics, 12.[ https://pmc.ncbi.nlm.nih.gov/articles/PMC8756521/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8756521/)
GCK gene. (n.d.). MedlinePlus Genetics.[ https://medlineplus.gov/genetics/gene/gck/](https://medlineplus.gov/genetics/gene/gck/)
- Hippisley-Cox, J., et al. (2025). Artificial intelligence and risk prediction in type 2 diabetes. BMJ, 388.[ https://www.bmj.com/content/388/bmj-2024-082505](https://www.bmj.com/content/388/bmj-2024-082505)
- McCarthy, M. I. (2024). Genomics, type 2 diabetes, and precision medicine. Diabetologia, 67.[ https://link.springer.com/article/10.1007/s00125-024-06248-8](https://link.springer.com/article/10.1007/s00125-024-06248-8)

Have fun!

