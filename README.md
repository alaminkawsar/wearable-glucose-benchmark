# Wearable-Based Glucose Estimation: Literature Review & Methodological Benchmark

## Research Goal

Investigate whether reported performance of non-invasive glucose estimation models using wearable sensor data reflects genuine generalization or is potentially inflated by:

- Subject leakage
- Random epoch-level train/test splitting
- Limited temporal context
- Weak or missing baseline comparisons
- Insufficient personalization evaluation
- Lack of external validation

The objective is to critically evaluate existing studies and develop a reproducible benchmarking framework for wearable-based glucose estimation.

---

## 1. Research Questions

- **RQ1:** How much does the evaluation strategy affect reported glucose estimation performance?
- **RQ2:** Do wearable-based glucose estimation models generalize to previously unseen individuals?
- **RQ3:** Does random epoch-level splitting produce overly optimistic performance?
- **RQ4:** Does incorporating temporal context improve glucose estimation?
- **RQ5:** Do complex ML models outperform simple population-level and personalized baselines?
- **RQ6:** How much data is required for personalization or calibration?
- **RQ7:** Which wearable modalities provide meaningful incremental predictive value?

---

## 2. Literature Reading Strategy

### Level 1: Screening (All 15 Papers)

Read the following sections:

- Abstract
- Introduction
- Dataset
- Methodology
- Results
- Limitations
- Conclusion

**Goal:** Identify the dataset, experimental setup, evaluation strategy, and potential methodological weaknesses.

Target time: 15–25 minutes per paper.

### Level 2: Deep Reading (5 Core Papers)

Read carefully:

- Introduction
- Related work
- Dataset and participant information
- Data preprocessing
- Feature engineering
- Train/test splitting
- Model architecture
- Hyperparameter tuning
- Baselines
- Evaluation metrics
- Results
- Discussion
- Limitations

**Goal:** Understand the complete experimental design and determine whether reproduction is feasible.

### Level 3: Technical Inspection (Selected Papers)

Inspect when necessary:

- Source code
- Supplementary materials
- Dataset documentation
- Signal processing implementation
- Feature engineering implementation
- Hyperparameter search
- Data splitting implementation
- Statistical analysis
- Participant-level results

**Goal:** Verify methodological details and reproduce selected experiments.

---


## 3. Paper Selection

### Tier 1: Core Papers

- [ ] **Paper 1:** [Development of Non-Invasive Continuous Glucose Prediction Models Using Multi-Modal Wearable Sensors in Free-Living Conditions (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12115526/)
- [ ] **Paper 2:** [PhysioCGM Multimodal Physiological Dataset (2025)](https://www.nature.com/articles/s41597-025-06090-6)
- [ ] **Paper 3:** [Noninvasive Interstitial Glucose Estimation Using Wearables and Machine Learning (2026)](https://mhealth.jmir.org/2026/1/e91724)
- [ ] **Paper 4:** [Enhanced Blood Glucose Levels Prediction With a Smartwatch (2024)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0307136)
- [ ] **Paper 5:** [Non-invasive Blood Glucose Monitoring Using PPG Signals and Deep Learning/TinyML (2025)](https://www.nature.com/articles/s41598-024-84265-8)

### Tier 2: Methodological Comparison

- [ ] **Paper 6:** [Deep Sparse Capsule Network for Non-Invasive Blood Glucose Estimation Using PPG (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11945921/)
- [ ] **Paper 7:** [Differential Absorbance and PPG-Based Glucose Measurement Using Spatiotemporal Multimodal LSTM (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12431362/)
- [ ] **Paper 8:** [EMD-Based Noninvasive Glucose Estimation Using PPG (2024)](https://www.mdpi.com/2076-3417/14/4/1406)
- [ ] **Paper 9:** [Wearable Sensor System and Data Analytic Framework for Glucose Prediction (2024)](https://www.nature.com/articles/s41598-024-59744-7)
- [ ] **Paper 10:** [Elevated Glucose Assessment Using Wearable PPG and Machine Learning (2024)](https://pubmed.ncbi.nlm.nih.gov/38875549/)

### Tier 3: Additional Literature

- [ ] **Paper 11:** [Green Light PPG-Based Non-Invasive Glucose Estimation (2026)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12953498/)
- [ ] **Paper 12:** [Wearable Finger PPG-Based Blood Glucose Monitor (2025)](https://pubmed.ncbi.nlm.nih.gov/40685463/)
- [ ] **Paper 13:** [Personalized Wearable ML Models for Hypoglycemia Detection (2025)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0325956)
- [ ] **Paper 14:** [Glucose Estimation Using Non-Invasive Wearable Device Data (2023)](https://pubmed.ncbi.nlm.nih.gov/37387018/)
- [ ] **Paper 15:** [Systematic Review of AI-Based Wearable Glucose Prediction (2023)](https://www.jmir.org/2023/1/e40259)


### Tier 2: Methodological Comparison

- [ ] Paper 6: Deep Sparse Capsule Network for Non-Invasive Blood Glucose Estimation Using PPG (2025)
- [ ] Paper 7: Differential Absorbance and PPG-Based Glucose Measurement Using Spatiotemporal Multimodal LSTM (2025)
- [ ] Paper 8: EMD-Based Noninvasive Glucose Estimation Using PPG (2024)
- [ ] Paper 9: Wearable Sensor System and Data Analytic Framework for Glucose Prediction (2024)
- [ ] Paper 10: Elevated Glucose Assessment Using Wearable PPG and Machine Learning (2024)

### Tier 3: Additional Literature

- [ ] Paper 11: Green Light PPG-Based Non-Invasive Glucose Estimation (2026)
- [ ] Paper 12: Wearable Finger PPG-Based Blood Glucose Monitor (2025)
- [ ] Paper 13: Personalized Wearable ML Models for Hypoglycemia Detection (2025)
- [ ] Paper 14: Glucose Estimation Using Non-Invasive Wearable Device Data (2023)
- [ ] Paper 15: Systematic Review of AI-Based Wearable Glucose Prediction (2023)

> Paper selection and publication details must be verified before finalizing the literature review. Papers should be prioritized based on data availability, relevance, methodological transparency, and reproducibility.

---

## 4. Paper Reading Checklist

### A. Dataset

- [ ] Dataset name and source
- [ ] Number of participants
- [ ] Participant demographics
- [ ] Diabetes status
- [ ] Monitoring duration
- [ ] Sampling frequency
- [ ] Wearable device
- [ ] Glucose reference device
- [ ] Dataset publicly available?
- [ ] Code publicly available?

### B. Sensors and Modalities

- [ ] PPG/BVP
- [ ] Heart rate
- [ ] HRV
- [ ] EDA/GSR
- [ ] Skin temperature
- [ ] Accelerometer
- [ ] ECG
- [ ] Other modalities

Questions:

- Which modalities are used?
- Are modalities synchronized?
- Are modalities combined or evaluated independently?
- Are ablation experiments performed?

### C. Preprocessing

- [ ] Missing data handling
- [ ] Filtering
- [ ] Signal normalization
- [ ] Outlier removal
- [ ] Synchronization
- [ ] Resampling
- [ ] Windowing
- [ ] Feature extraction

Questions:

- Is preprocessing performed before or after data splitting?
- Could preprocessing introduce information leakage?
- Are normalization statistics calculated using training data only?
- Are windows overlapping?
- Can overlapping windows cross train/test boundaries?

### D. Evaluation Protocol

Record the exact splitting strategy.

- [ ] Random sample split
- [ ] Random epoch split
- [ ] Chronological split
- [ ] Subject-independent split
- [ ] Grouped cross-validation
- [ ] Leave-one-subject-out (LOSO)
- [ ] External validation

Questions:

- Are the same participants present in training and testing?
- Are adjacent or overlapping windows split between training and testing?
- Are test periods chronologically later than training periods?
- Are preprocessing and feature selection fitted only on training data?
- Is the evaluation performed on unseen participants?
- Is the evaluation performed on unseen time periods?

### E. Model

- [ ] Linear Regression
- [ ] Ridge Regression
- [ ] Random Forest
- [ ] XGBoost
- [ ] Gradient Boosting
- [ ] LSTM
- [ ] GRU
- [ ] CNN
- [ ] TCN
- [ ] Transformer
- [ ] Other

Questions:

- Why was this model selected?
- How were hyperparameters tuned?
- Was tuning performed using training data only?
- Was feature selection performed without access to test data?
- Is the model more complex than necessary?

### F. Baselines

- [ ] Global mean prediction
- [ ] Global median prediction
- [ ] Time-of-day baseline
- [ ] Personal mean prediction
- [ ] Personal median prediction
- [ ] Demographic baseline
- [ ] Persistence baseline (when task definition permits)
- [ ] Simple linear model

Questions:

- Are simple models included?
- Are personalized baselines included?
- Is calibration data separated from evaluation data?
- Does the proposed model demonstrate meaningful improvement over simple baselines?

### G. Temporal Context

- [ ] Single-point features
- [ ] Short window
- [ ] Long window
- [ ] Multiple window lengths
- [ ] Historical wearable features
- [ ] Glucose history used
- [ ] Temporal model

Questions:

- What is the window length?
- Is temporal information preserved?
- Are trends and changes captured?
- Is temporal context compared experimentally?

### H. Metrics

- [ ] RMSE
- [ ] MAE
- [ ] MARD
- [ ] R²
- [ ] Clarke Error Grid
- [ ] Parkes Error Grid
- [ ] Bland-Altman analysis
- [ ] Per-subject metrics

Questions:

- Are multiple metrics reported?
- Are metrics calculated across all epochs or participants?
- Are results averaged across participants?
- Are confidence intervals reported?
- Is error distribution analyzed?

### I. Personalization

- [ ] No personalization
- [ ] Subject-specific model
- [ ] Calibration
- [ ] Fine-tuning
- [ ] Personalized normalization
- [ ] Personalized baseline

Questions:

- How much calibration data is required?
- Does calibration improve performance?
- Is calibration data separate from test data?
- Does personalization improve performance consistently across subjects?

### J. Potential Methodological Issues

- [ ] Possible subject leakage
- [ ] Random epoch splitting
- [ ] Temporal leakage
- [ ] Overlapping window leakage
- [ ] Weak baselines
- [ ] Missing personalized baselines
- [ ] Limited temporal context
- [ ] Insufficient participants
- [ ] Missing external validation
- [ ] Missing per-subject evaluation
- [ ] Unclear preprocessing
- [ ] Possible overfitting
- [ ] Missing confidence intervals
- [ ] Unclear reproducibility

---

## 5. Literature Comparison Table

The paper numbers follow the order in [Section 3](#3-paper-selection). The numbered notes follow a different order and are linked by title. NR means the detail was not reported or could not be verified from the accessible source. N/A means the field does not apply. Error values retain the units used in the source when those units are clear. Subject overlap describes the primary evaluation and is marked possible when repeated records could share folds but the authors do not report participant IDs by fold.

| Paper | Year | Participants | Sensors | Window | Split | Subject Overlap | Model | Baselines | Metrics | Personalization | External Validation | Code/Data | Potential Issues |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. [Karunarathna & Liang](https://www.mdpi.com/1424-8220/25/10/3207) · [note](notes/paper-01.md) | 2025 | 16 adults in BIG IDEAs with high-normal or prediabetic HbA1c, monitored about 8–10 days | Empatica E4 wrist BVP/PPG, HR, EDA, temperature and acceleration, plus behavioral, demographic and clock features. Dexcom G6 reference | Five-minute wearable epoch preceding each CGM reading | 80/20 split of pooled epochs (21,104 train and 5,276 test), repeated with 20 seeds. Five-fold tuning. Feature selection used training data | Possible. Participant grouping and overlap counts NR | XGBoost on 30 selected engineered features | Linear and ridge regression, RF. Mean, clock-only and persistence baselines NR | XGBoost RMSE 11.9 ± 0.3 mg/dL, R² 0.73 ± 0.01, MARD 7.1 ± 0.1%, Clarke A+B 99.4% | Pooled model with demographics | NR | [Public BIG IDEAs data](https://physionet.org/content/big-ideas-glycemic-wearable/1.1.2/). Model code link NR | Pooled evaluation leaves new-person performance open. Narrow glycemic range and correlated same-person epochs |
| 2. [Quamer et al., PhysioCGM](https://www.nature.com/articles/s41597-025-06090-6) | 2025 | 10 adults with type 1 diabetes, up to 17 days of ambulatory wear. Eight shown in the classifier comparison | E4 wrist PPG, EDA, temperature and motion. Zephyr chest ECG, respiration, HR and motion. Dexcom G6 reference | Synchronized 5-minute clips at CGM cadence | Stratified 5-fold CV within participant, with hypoglycemic and euglycemic classes | Yes, by design | Modality-specific neural classifiers for ECG, PPG and EDA, with logistic-regression fusion | Single-modality models and chance-level reference | Fig. 9 reports per-person accuracy at equal error rate. Fusion improves significantly over ECG alone in 5 of 8 evaluated people. Endpoint is hypoglycemia classification | Subject-dependent classifiers | NR | [Public raw and processed data](https://doi.org/10.6084/m9.figshare.28136294) and [preprocessing and validation code](https://github.com/PSI-TAMU/PhysioCGM) | Small T1D cohort, class imbalance and variable signal quality. The dataset can support a new regression benchmark |
| 3. [Schmelter et al.](https://mhealth.jmir.org/2026/1/e91724) · [note](notes/paper-02.md) | 2026 | 74 recruited (34 healthy, 40 metabolically at risk). 73 in combined Empatica analysis, with 14 days of free-living wear | Empatica EmbracePlus PPG/HR-derived features, acceleration, EDA and temperature. Fitbit Sense 2 also evaluated. FreeStyle Libre 3 reference | 15-, 30- and 60-minute intervals tested. Best Empatica setup used the preceding 30-minute wearable interval | Leave-one-subject-out CV with training-fold scaling | None between training and test | LSTM on handcrafted wearable and context features | iTransformer, device comparison and modality ablations. Simple clock-only baseline NR | Empatica mean MAE 15.98 ± 7.19 and RMSE 21.04 ± 8.32 mg/dL, MAPE 18%, consensus error grid zone D 1.7%. Fitbit RMSE 23.49 mg/dL | Pooled and cohort-specific models, with demographics | Second device evaluated in the study cohort | Data requests considered by authors. Model code proprietary | Closest unseen-person wearable benchmark in this table. Cohort and device differences matter. Per-person error varied widely |
| 4. [Pikulin et al., Gludict](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0307136) · [note](notes/paper-03.md) | 2024 | 12 people, mostly students, one with type 1 diabetes. About 10 days each | TicWatch Pro 2020 HR, steps and motion, plus activity logs. Dexcom G6 history is a predictor and future Dexcom glucose the reference | 30, 60 and 90 minutes of history. Best history length 60 minutes. Forecast horizons 5–60 minutes | Nested CV separately for each person. Chronological separation or a gap between folds NR | Yes, by design | ROCKET with CGM history, HR and step-detector data | CGM-only inputs, Prophet, LSTM, ResNet and Inception, plus a reproduced prior method | About 4–10 mg/dL RMSE across horizons for best input combination. Clarke error grid also reported | Separate models trained on each person's history | NR | [Public Gludict data](https://doi.org/10.6084/m9.figshare.25939312.v1). Full training code link NR | Depends on recent CGM. Sliding windows can share source readings if folds are not separated in time |
| 5. [Zeynali et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC11698867/) · [note](notes/paper-04.md) | 2025 | VitalDB source database has 6,388 cases. MUST test describes 23 subjects and 67 raw PPG records. Unique VitalDB participants used NR | Perioperative pulse-oximeter PPG in VitalDB and PPG in MUST. Paired reference glucose measurements | 10-second segments versus peak-centered 1-second segments derived around reference measurements | VitalDB 70/15/15 train/validation/test. Separate MUST test for the selected model | VitalDB case or participant disjointness NR. MUST is a separate dataset | One-second ResNet34, also tested for STM32 deployment | VGG16, CNN–LSTM–attention, and 10-second variants | Table 4 VitalDB RMSE 27.48, MAE 18.54 mg/dL, MARD 15.53%. Table 6 MUST RMSE 19.7, MAE 14.8 mg/dL, MARD 12.8% | Pooled model | Yes, tested on MUST | [Code](https://github.com/mahdinet1/BGL-Estmiation-from-PPG-Signal), [VitalDB](https://vitaldb.net/) and MUST dataset cited in the paper | Many segments per reference value. Check case IDs and time alignment. Fingertip/perioperative data differ from free-living wrist PPG |
| 6. [Chellamani et al.](https://www.mdpi.com/1424-8220/25/6/1868) · [note](notes/paper-05.md) | 2025 | Collection algorithm describes 835 subjects with fasting and nonfasting measurements. Exact link between independent subjects and modeled records needs clarification | Custom PPG prototype, 115.2 Hz. Paired fasting and nonfasting glucose | 1,700 samples per segment, about 14.8 seconds at the stated rate. Acquisition sessions described as about 3 minutes | 80/20 train–test split reported. Split unit and separate validation allocation NR | Possible because each person can contribute multiple records | Deep sparse capsule network with self-attention and engineered PPG features | Capsule model without attention, DNN, 1D CNN and XGBoost comparisons | Test RMSE 0.062, MAE 0.050, MSE 0.058, MAPE 3.022 and R² 0.98 as reported. Metric units and consistency need verification | Per-person calibration NR | NR | Authors point to article data. Downloadable participant-level data and training code links NR | Reported RMSE and MSE do not reconcile as a single error scale. Verify split unit, label counts and scale before ranking |
| 7. [Cheng et al.](https://www.mdpi.com/1424-8220/25/17/5260) · [note](notes/paper-06.md) | 2025 | Initial optical dataset 18 people (15 without diabetes, 3 with T2D), 805 samples. Continuous experiment 4 people without diabetes, 272 samples over 16 days | Custom visible/NIR differential absorbance and PPG, plus a glucose lag. Reference blood glucose | One-step lag during training. Multistep validation feeds back prior model estimates alongside new optical features | Eight-fold CV on the four-person continuous dataset, two days per fold | Cross-fold participant overlap NR. CV assignment described by days, with person-level separation unverified | Spatiotemporal multimodal fused LSTM (STMF-LSTM) | MLP, SVR, RF, XGBoost and optical/glucose-input ablations | Continuous CV RMSE 0.811 mmol/L, MAE 0.620 mmol/L, r 0.678, Parkes A+B 100% | Per-person fitting NR. Glucose lag is part of the protocol | Additional continuous cohort for method development and CV. Frozen external evaluation NR | Data restricted for privacy or ethics. Code link NR | Four-person continuous CV, limited reference range and potential error propagation in recursive estimates |
| 8. [Satter et al.](https://www.mdpi.com/2076-3417/14/4/1406) · [note](notes/paper-07.md) | 2024 | 34 participants with repeated paired measurements | Wrist RGB reflective PPG (TMD3719), 24 Hz. Paired reference glucose | 30-second segments, 720 samples per wavelength | 15% internal test holdout. Leave-one-out CV in training. Grouping unit NR | Possible. The paper does not establish that leave-one-out refers to people | CatBoost on 20 waveform and 30 empirical-mode-decomposition features | RF, XGBoost, LightGBM and alternative feature sets | r 0.96, R² 0.92, MAE 8.01 and MSE 0.08 as reported. Clarke zone A 100% for CatBoost | Per-person calibration NR | NR | Authors state that the private dataset was unpublished. Public training code link NR | Verify metric scales, participant grouping and whether feature ranking was fitted inside training folds |
| 9. [Rajeswari & Vijayakumar](https://www.nature.com/articles/s41598-024-59744-7) · [note](notes/paper-08.md) | 2024 | 101 volunteers with and without diabetes, measured seated | Custom niGLUC-2.0v wrist and finger sensors with a 940 nm emitter. Invasive glucometer reference | Controlled spot measurements. Model input window duration NR | Participant-disjoint held-out protocol NR | Unclear | Ridge regression with sensor correction for factors such as skin color | Finger versus wrist, prior prototype and alternative regressors | Wrist reported R² score 99.96%, MAE 0.06, MSE 0.006. Finger 99.02%, 0.15 and 0.22. Clarke zone A 100% reported | Skin-color correction. Individual glucose calibration protocol NR | NR | Data on reasonable request. Code link NR | Verify the error scale and whether the fitting and evaluation records were separate. Seated spot measurements leave free-living performance open |
| 10. [Shi et al.](https://ai.jmir.org/2023/1/e48340) · [note](notes/paper-09.md) | 2023 | 500 recruited. Most measured before and after a 75 g sugary drink | Actxa Spark+ Series 2 wrist PPG at 50 Hz, plus demographics. Accu-Chek Performa capillary reference | Five-minute HRV frame. HR summaries use 10-second intervals | Stratified 10-fold CV. Participant grouping NR | Possible because most people contributed pre/post measurements | RBF SVM for elevated glucose ≥7.8 mmol/L | Naive Bayes, KNN, logistic regression, RF, XGBoost and LightGBM | Accuracy 84.7%, sensitivity 81.05%, specificity about 88.3%, precision 87.51%, F1 84.03% | Pooled classifier with demographics | NR | Feature details in supplement. Public participant-level data and training code links NR | Threshold classification in a controlled screening protocol. Published year is 2023, as stated by the journal |
| 11. [Khan et al.](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1705086/full) · [note](notes/paper-10.md) | 2026 | 80 participants. Paper reports 160 profiles from a fasting/post-glucose protocol, with exclusions from the glucose challenge | Green-light fingertip PPG with Arduino Uno. Paired capillary glucose | 15-second seated PPG recordings, with heartbeat-derived features | Random 50/50 split of 160 records, 80 per set. Separate validation set NR | Possible. The split is described by records | RF regression on selected waveform and derivative features | Decision tree, XGBoost, KNN, SVR and linear regression | RMSE 6.1 mg/dL, MAE 4.8 mg/dL, R² 0.92 | Pooled regression | NR | Paper and supplements contain supporting material. Raw-data and training-code links NR | Check whether paired records crossed the split and whether scaling and feature selection used training records only |
| 12. [Wang et al.](https://link.springer.com/article/10.1007/s10439-025-03809-9) · [note](notes/paper-11.md) | 2025 | Cohort size and independent test count NR in accessible abstract | Wearable finger PPG at 660 and 880 nm. Reference instrument NR in abstract | Signal input window NR. Separate 24-hour tracking demonstration described | Training parameters compared. Split construction NR in abstract | NR | MLP on dual-wavelength PPG intensity | MLP training-parameter variants. Simple baselines NR in abstract | Clarke zones A+B 99.33%. Numeric MAE/RMSE NR in accessible abstract | Calibration requirement NR | Independence of 24-hour demonstration NR | Publisher says data available on request. Code link NR | Full methods needed to establish cohort, calibration, reference alignment and whether the 24-hour evaluation used an unseen person |
| 13. [Mohamed et al.](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0325956) · [note](notes/paper-13.md) | 2025 | 18 adults with T1D recruited, 11 analyzed. About 10 days of monitoring | Apple Watch Series 8 HR, HRV, steps, energy expenditure, respiratory rate and SpO₂, plus time and meal/insulin diary features. Blinded Dexcom G6 reference | One-minute time grid. Hypoglycemia defined as glucose below 4 mmol/L for at least 15 minutes | Within-person CV holding out whole event-containing days or nights. Remaining periods used for training | Yes, by design | Personalized XGBoost classifiers for waking and sleeping | Day/night and feature-importance comparisons. Simple time-only/event-rate model NR | Mean AUROC 0.74 ± 0.08, sensitivity 0.71 ± 0.15, specificity 0.76 ± 0.18. 60.4% of eligible events detected at any time during the event | Per person and wake/sleep state | NR | [Code](https://github.com/YMM-0/smartwatch_hypo_detection) and [public data](https://doi.org/10.5281/zenodo.15309060) | Event-conditioned testing affects interpretation of false alarms on ordinary days. Endpoint is binary event detection |
| 14. [Aziz et al.](https://journals.sagepub.com/doi/pdf/10.3233/SHTI230484) · [note](notes/paper-12.md) | 2023 | 13 people aged 9–77, 16,800 data points. Participants wore devices for about three months, according to the paper | Riversong Wave O2 Colored band and dataset features including HR, SpO₂, blood pressure, temperature, sweating and shivering. FreeStyle Libre Pro CGM reference | Model input window NR. The paper says non-diabetic glucose data include only five-day averages | Separate 80/20 train–test splits for age ≤18 and age >18. Split unit NR | Possible. Participant IDs by split NR | Linear regression, Elastic Net, Lasso, decision tree, gradient boosting and adaptive neuro-fuzzy inference (ANFIS) | Linear regressors compared with nonlinear models | Abstract RMSE 0.181–0.271 and MAE 0.093–0.142. Error units NR. Figures 1–2 report by age group | Age-stratified models. Individual calibration NR | NR | IEEE DataPort dataset cited in reference 9. Public training code link NR | Small cohort, unclear split unit and error scale. Reference aggregation differs by diabetes status |
| 15. [Ahmed et al., systematic review](https://www.jmir.org/2023/1/e40259) · [note](notes/paper-14.md) | 2023 | 12 included studies. Participant counts and populations vary by study | Varied wearable modalities and reference methods, including wrist PPG and near-infrared systems | Varies by included study | Narrative synthesis and adapted QUADAS-2 assessment. Train/test procedures vary by study | Varies or is unclear by study | Reviews classical ML and deep learning, including tree ensembles | Study-dependent | Clarke grid used in 7/12 studies and RMSE in 5/12. No pooled accuracy estimate | Varies by study | Varies by study | [Published review and supplements](https://www.jmir.org/2023/1/e40259). Primary data availability varies | Heterogeneous cohorts, sensor inputs, validation protocols and endpoints limit cross-study ranking |

---

## 6. Benchmark Experimental Plan

### Experiment E0: Random Epoch-Level Split

Objective:

Reproduce a conventional evaluation protocol used in selected papers.

- Random epoch split
- Same participants potentially present in training and testing
- Record performance

Purpose:

Establish a reference performance level, not a claim of generalization.

### Experiment E1: Subject-Independent Evaluation

Objective:

Test generalization to unseen individuals.

Methods:

- GroupKFold
- Leave-One-Subject-Out (LOSO)

Rules:

- Participants in the test set must not appear in the training set.
- Preprocessing must be fitted using training data only.
- Feature selection must be fitted using training data only.

### Experiment E2: Chronological Within-Subject Evaluation

Objective:

Test future-period generalization for individuals whose historical data is available.

Method:

- Earlier data for training
- Later data for testing
- Chronological separation

### Experiment E3: Personal Calibration

Objective:

Investigate whether a limited amount of personal data improves estimation.

Evaluate:

- Zero calibration
- Short calibration
- Moderate calibration
- Longer calibration

Calibration data must not overlap with the evaluation period.

### Experiment E4: Temporal Context

Objective:

Investigate the effect of temporal information.

Compare:

- Short-window features
- Medium-window features
- Long-window features
- Multi-scale features
- Sequence models

### Experiment E5: Baseline Comparison

Objective:

Determine whether complex models outperform simple baselines.

Compare:

- Global mean
- Global median
- Time-of-day baseline
- Personal mean
- Personal median
- Linear Regression
- Ridge Regression
- Random Forest
- XGBoost
- Temporal models

### Experiment E6: Modality Ablation

Objective:

Measure the incremental predictive value of each wearable modality.

Evaluate:

- PPG/BVP only
- HR/HRV only
- EDA only
- Temperature only
- ACC only
- PPG + HR
- Multimodal combination

---

## 7. Leakage Prevention Rules

- Split participants or time periods before model fitting.
- Never use test data for feature selection.
- Never fit normalization statistics using test data.
- Never fit imputation models using test data.
- Never tune hyperparameters on test data.
- Ensure overlapping windows do not cross split boundaries.
- Prevent future information from entering the features.
- Separate calibration data from evaluation data.
- Report the exact splitting strategy.
- Report participant overlap explicitly.

---

## 8. Statistical Analysis

Report:

- Overall RMSE
- Overall MAE
- Participant-level RMSE
- Participant-level MAE
- Median participant performance
- Confidence intervals
- Paired comparison across evaluation protocols
- Performance variation across participants

Recommended:

- Bootstrap confidence intervals at participant level
- Paired comparisons between evaluation protocols
- Effect size reporting
- Error distribution analysis

Avoid treating thousands of epochs from a small number of participants as thousands of independent subjects.

---

## 9. Expected Research Contributions

1. A systematic methodological analysis of recent wearable-based glucose estimation studies.
2. An investigation of the impact of subject leakage and random epoch splitting.
3. A subject-independent benchmarking framework.
4. A chronological evaluation framework for within-subject generalization.
5. A comparison of complex models against simple baselines.
6. An investigation of temporal context.
7. An investigation of personalization and calibration.
8. A modality ablation study.
9. Reproducible experimental protocols and recommendations for future research.

---

## 10. Proposed Research Workflow

### Phase 1: Literature Review

- [ ] Screen 15 papers
- [ ] Deeply read 5 core papers
- [ ] Build comparison table
- [ ] Identify datasets
- [ ] Identify methodological weaknesses
- [ ] Finalize research questions

### Phase 2: Dataset Preparation

- [ ] Select dataset
- [ ] Verify data access
- [ ] Understand sensor signals
- [ ] Understand glucose reference measurements
- [ ] Check sampling frequency
- [ ] Check participant structure
- [ ] Check timestamps
- [ ] Check missing data

### Phase 3: Benchmark Implementation

- [ ] Implement preprocessing
- [ ] Implement feature extraction
- [ ] Implement baseline models
- [ ] Implement random split
- [ ] Implement subject-independent split
- [ ] Implement chronological split
- [ ] Implement calibration experiments
- [ ] Implement temporal models
- [ ] Implement modality ablation

### Phase 4: Analysis

- [ ] Compare evaluation protocols
- [ ] Compare model complexity
- [ ] Analyze per-subject performance
- [ ] Analyze temporal context
- [ ] Analyze personalization
- [ ] Analyze modality contribution
- [ ] Statistical analysis

### Phase 5: Writing

- [ ] Introduction
- [ ] Related Work
- [ ] Methodological Issues in Existing Studies
- [ ] Benchmark Framework
- [ ] Experimental Setup
- [ ] Results
- [ ] Discussion
- [ ] Limitations
- [ ] Recommendations
- [ ] Conclusion

---

## 11. Working Principle

The goal is not to prove that existing models are wrong.

The goal is to determine whether reported performance remains strong under more rigorous, reproducible, and realistic evaluation protocols.

**Research focus: Generalizability, reproducibility, temporal validity, and meaningful baselines.**
