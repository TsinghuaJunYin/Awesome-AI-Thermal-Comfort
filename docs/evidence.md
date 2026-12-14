# Study comparisons

Methods and reported conditions are paired with concrete experimental comparisons. The comparison column describes proposed study designs.

## Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.scs.2026.108061) · Publication / issue: 2026-11-15

Combines LightGBM, an MLP, and logistic regression with operation mode, climate, season, and building type; preprocessing and calibration stay inside training folds.

**Study setting:** Uses 20,078 records and building-grouped five-fold evaluation. Balanced accuracy is 0.695 for building grouping and 0.540 for strict geographical holdout.

**Comparison:** Separate building-grouped, geographical, operation-mode, and seasonal tests; fit calibration and thresholds inside training.

## Addressing data sparsity in thermal comfort evaluation: A dynamic constraint relaxation framework using large language models

[Paper](https://doi.org/10.1016/j.buildenv.2026.115106) · Publication / issue: 2026-10-01

Agentic retrieval converts language or software requests into queries, relaxes constraints dynamically, and computes cohort TSV probability distributions.

**Study setting:** Retrieval coverage, cohort size, distribution shift, and individual prediction are distinct quantities. The energy example uses a sensitivity surrogate.

**Comparison:** Compare strict retrieval and successive relaxation at fixed minimum cohort size, measuring cohort shift and distribution quality.

## Thermal comfort prediction with limited local data utilizing heterogeneous external sources via federated learning

[Paper](https://doi.org/10.1016/j.jobe.2026.117022) · Publication / issue: 2026-07

FedEL evaluates client updates with target-host data and aggregates updates according to their host-specific predictive utility.

**Study setting:** Host labels used for fitting, update selection, and final testing have separate budgets. Institution, person, and building holdouts define different transfers.

**Comparison:** Allocate host labels separately to fitting, update selection, and final testing; add person and building holdouts.

## Personalized thermal comfort prediction using occupant features from video recordings

[Paper](https://doi.org/10.1016/j.buildenv.2026.114321) · Publication / issue: 2026-06-01

An LSTM combines RGB pose and clothing features with temperature and humidity for three-class TPV, reporting weighted F1 87.8% and AUC 0.92.

**Study setting:** The experiment lasts ninety minutes per participant; vote events and derived minute-level samples retain separate units. LOSO and cross-season/building tests have different scopes.

**Comparison:** Group original vote events before frame/minute expansion, then test unseen people and a later season.

## From seven points to probabilities: Ordinal learning for risk-aware thermal comfort prediction

[Paper](https://doi.org/10.1016/j.buildenv.2026.114426) · Publication / issue: 2026-05

Uses cumulative-link ordinal learning to produce class probabilities, evaluating error distance, calibration, and cross-corpus behavior.

**Study setting:** Calibration, tail errors, decision thresholds, and ordinary classification performance each retain their evaluation quantity.

**Comparison:** Fix target scale and calibration budget; compare class accuracy, large-distance mistakes, and thresholded decision risk.

## Benchmarking zero-shot vision-language models against supervised learning for concurrent metabolic rate and clothing insulation estimation

[Paper](https://doi.org/10.1016/j.buildenv.2026.114408) · Publication / issue: 2026-04

Compares supervised multitask models and zero-shot vision-language models on 2,250 synthetic videos with expert MET/CLO parameter labels, including inference latency.

**Study setting:** Synthetic parameter labels, measured human metabolism, and subjective comfort are separate reference sources and downstream targets.

**Comparison:** Pair synthetic parameter labels with an independent real-human parameter-estimation test under matched sensing conditions.

## Understanding how data preprocessing pipelines affect machine learning models on feature-rich thermal comfort prediction

[Paper](https://doi.org/10.1016/j.jobe.2026.115771) · Publication / issue: 2026-03-15

Compares 672 preprocessing configurations across RF, XGBoost, SVM, and ANN, varying balancing, scaling, dimensionality reduction, and order.

**Study setting:** Pipeline selection belongs inside training validation. Participants, configuration trials, and external tests have separate denominators.

**Comparison:** Select the full preprocessing pipeline inside nested training folds; report participant-level uncertainty.

## Leveraging ordinal information to improve thermal comfort prediction with deep learning models

[Paper](https://doi.org/10.1016/j.jobe.2026.115654) · Publication / issue: 2026-03-01

Combines cumulative binary decomposition and cost-sensitive decisions across conventional ML, DNN, MLP, and Transformer models.

**Study setting:** The experimental corpus has 1,954 records and twelve variables; the CTCD office subset has 4,314 records and thirteen variables. Each corpus retains its task and scoring protocol.

**Comparison:** Separate ordinal representation, probability calibration, and decision costs with fixed data and tuning budgets.

## Multi-source domain adaptation for personalized thermal comfort prediction using wearable sensors

[Paper](https://doi.org/10.1016/j.enbuild.2025.116718) · Publication / issue: 2026-01

SMAT extracts CNN–LSTM features and uses LMMD to select and align similar source participants using unlabeled target-person observations.

**Study setting:** The field setting contains sixteen people and 1,919 valid samples, with another twelve-person chamber evaluation. Target-data access and target-label access have separate budgets.

**Comparison:** Compare zero target access, deployment-prefix unlabeled adaptation, and whole-sequence unlabeled adaptation.

## Vision-based personal thermal comfort modeling under facial occlusion scenarios

[Paper](https://doi.org/10.1016/j.enbuild.2025.115566) · First online: 2025-03-04 · Publication / issue: 2025-05

YOLOv8 and FaceMesh identify occlusion and visible regions; aligned infrared temperatures feed random-forest subjective-response models.

**Study setting:** The cleaned set contains 3,029 samples with a 21/5/2 participant split. Detection and classification retain their original component and combined metric definitions.

**Comparison:** Track every capture attempt through detection and prediction; report per-person coverage beside conditional classification.

## A generalized thermal comfort model using thermographic images and compact convolutional transformers: Towards scalable and adaptive occupant comfort optimization

[Paper](https://doi.org/10.1016/j.buildenv.2024.112118) · Publication / issue: 2024-12

Uses CCT image features with leave-one-subject-out and leave-one-group-out tests for thermal sensation.

**Study setting:** Person identity, mask condition, acquisition device, and room coverage accompany image-level results and cross-person comparisons.

**Comparison:** Hold people and mask conditions consistently and compare acquisition coverage under the same imaging device.

## Development of the ASHRAE Global Thermal Comfort Database II

[Paper](https://doi.org/10.1016/j.buildenv.2018.06.022) · Publication / issue: 2018-09

Combines measured indoor environmental conditions with contemporaneous subjective thermal votes and contextual fields.

**Study setting:** Rows, people, buildings, and source studies are separate units. Historical publication and maintained data versions retain their own field coverage and missingness.

**Comparison:** Group by source study, building, participant, and vote event; preserve missingness and database version.

## Personalized thermal comfort inference using RGB video images for distributed HVAC control

[Paper](https://doi.org/10.1016/j.apenergy.2018.02.049) · Publication / issue: 2018-06-15

Combines skin/face extraction and Eulerian video magnification to infer thermoregulatory changes from RGB facial signals.

**Study setting:** The 20 °C and 30 °C settings yield sixteen successes among eighteen salient cases. This case-based denominator accompanies the signal interpretation.

**Comparison:** Retain all participants and temperature conditions when reporting signal extraction and subjective prediction.

## Towards unsupervised learning of thermal comfort using infrared thermography

[Paper](https://doi.org/10.1016/j.apenergy.2017.11.021) · Publication / issue: 2018-02

Uses a three-state HMM and discretized facial temperature sequences to infer cold discomfort, comfort, and warm discomfort from 457 votes.

**Study setting:** Four infrared point sensors are mounted on glasses. Study-fitted distributions, discomfort specificity, and overall three-class performance retain distinct definitions.

**Comparison:** Freeze emission parameters before future-day or new-person testing and count calibration observations.

## Subject-specific baseline correction for multimodal physiological sensing: Revealing distinct physiological associations of thermal sensation, comfort, and preference

[Paper](https://doi.org/10.1016/j.buildenv.2026.114914) · Publication / issue: 2026-09

Uses EEG, ECG, and EDA changes relative to a person's neutral resting baseline to study TSV, TCV, and TPV associations.

**Study setting:** The study covers young healthy participants in a cold-region context and 15–27 °C conditions. Calibration time and measured channels form adaptation resources.

**Comparison:** At fixed calibration time, compare raw values, population baselines, and personal neutral-baseline differences.

## Multimodal fusion-based dynamic thermal comfort prediction for cross-subject generalization

[Paper](https://doi.org/10.1016/j.buildenv.2026.115092) · Publication / issue: 2026-10-01

Combines whole-body infrared images with ambient temperature and compares feature/fusion mechanisms including CBAM and FiLM.

**Study setting:** There are 2,005 paired samples. Participants, complete exposure events, devices, seasons, and real offices define successive generalization tests.

**Comparison:** Hold complete people and exposure events out; compare snapshot, past-only sequence, and fusion models.

## Personal thermal comfort models with wearable sensors

[Paper](https://doi.org/10.1016/j.buildenv.2019.106281) · First online: 2019-07-18 · Publication / issue: 2019-09

Collects skin temperature, heart rate, environmental signals, and feedback; compares personal models and sensor/feedback choices.

**Study setting:** Repeated cross-validation evaluates within-person data. Future blocks, unseen people, acquisition burden, and device costs extend the deployment test.

**Comparison:** Compare repeated within-person folds with a complete future block at the same feedback and sensor budget.

## Data-efficient comfort modeling: Active transfer learning for predicting personal thermal comfort using limited data

[Paper](https://doi.org/10.1016/j.enbuild.2024.114507) · First online: 2024-07-03 · Publication / issue: 2024-09-15

Combines CNN–LSTM transfer with committee disagreement to request informative target feedback for preference, acceptability, and air movement.

**Study setting:** A 9.8% target-feedback budget is about two training votes per person, one each for AC/NV; ten test observations per person are randomly held out. Preference accuracy is 0.668 versus 0.675 for the full-data reference.

**Comparison:** Match total feedback and AC/NV coverage for random versus active queries; add a future-period test.

## Personalized thermal comfort elicitation for human-centric building environments with low-cognitive-load conversational AI

[Paper](https://doi.org/10.1016/j.buildenv.2026.114586) · Publication / issue: 2026-06-01

LTPref-BOUNCE combines language agents, active questions, and Bayesian uncertainty reduction to infer neutral temperature and sensitivity.

**Study setting:** Approximately four-turn convergence comes from 1,680 simulated cases; fifteen human participants supply controlled satisfaction and interaction-burden evidence.

**Comparison:** At equal questions compare fixed questionnaires, non-language active selection, and dialogue, including human time.

## A graph attention-based framework for explainable thermal comfort prediction using infrared facial landmarks

[Paper](https://doi.org/10.1016/j.buildenv.2026.115349) · Publication / issue: 2026-12-01

Extracts landmarks from grayscale thermograms, forms an anatomical graph, and combines regional temperature differences, pose, and global features with a multi-head GAT.

**Study setting:** Four-class accuracy is 0.97 for mixed samples and 0.69 for LOSO, with LOSO XGBoost 0.61. Detection coverage and conditional classification have separate denominators.

**Comparison:** Keep detection failures in the end-to-end denominator and compare graph versus non-graph models under LOSO.

## Feature selection-based adaptive sensor deployment for indoor thermal comfort prediction

[Paper](https://doi.org/10.1016/j.buildenv.2026.114510) · Publication / issue: 2026-05-15

Uses XGBoost, SHAP, and sensor-combination analysis to organize context-dependent fixed-sensor priorities and activation strategies.

**Study setting:** Filtering the large source database yields about 1,900 complete air-conditioned office records. The 84.51% result belongs to that analytic subset.

**Comparison:** Freeze complete-case selection before model fitting; compare missingness and operation-mode strata explicitly.

## Personal comfort models based on a 6‐month experiment using environmental parameters and data from wearables

[Paper](https://doi.org/10.1111/ina.13160) · First online: 2022-11-25 · Publication / issue: 2022-11

Collects environmental signals, wearables, and momentary questionnaires, comparing seven model families and feedback learning curves.

**Study setting:** The open longitudinal setting supports within-person data-budget analysis. Complete future intervals and new people provide additional test units.

**Comparison:** Use deployment-date training cutoffs and participant-level resampling for future-block performance.

## Physics-Informed Neural Networks for robust thermal comfort prediction: Overcoming data quality limitations through physiological constraints

[Paper](https://doi.org/10.1016/j.buildenv.2025.113588) · Publication / issue: 2025-11-01

Uses Gagge/JOS-3 outputs such as core/skin temperatures and wettedness with TSV, adding energy-balance and range constraints.

**Study setting:** Calculated intermediate physiology and independent human measurements are separate references. The formal correction is part of the publication's version history.

**Comparison:** Pair unconstrained, calculated-physiology constrained, and measured-physiology models at equal tuning budgets.

## Limitations of widely used machine learning algorithms for modeling personal thermal preferences

[Paper](https://doi.org/10.1016/j.enbuild.2025.116889) · Publication / issue: 2026-02-15

Compares ten common algorithms and ComfortGPT for unseen environmental ranges, preference drift, and limited-data setpoint prediction.

**Study setting:** The target is a thermostat setpoint proxy. User count, selected experiments, schedules, equipment, and shared-space effects define its interpretation.

**Comparison:** Separate environmental-range extrapolation, temporal drift, and few-shot adaptation; retain actual thermostat context.

## Spatiotemporal prediction of thermal comfort in open-plan offices: A data-efficient framework integrating machine learning and modified PMVst model

[Paper](https://doi.org/10.1016/j.buildenv.2025.114167) · Publication / issue: 2026-02-15

Combines environmental time-series forecasts, sparse spatial interpolation, and a modified PMVst index.

**Study setting:** Environmental R² and subjective-response scores retain separate targets. New positions, future periods, people, and buildings define different transfers.

**Comparison:** Hold future times, unseen positions, and external buildings out as separate tasks.

## A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions

[Paper](https://doi.org/10.1016/j.buildenv.2026.114663) · Publication / issue: 2026-06-25

Compares six learning families for separate thermal and visual outputs in a naturally ventilated hospital.

**Study setting:** Records, people, questionnaire targets, training-only feature selection, and external hospitals are distinct evaluation units.

**Comparison:** Use training-only feature selection and separate thermal/visual labels, people, and external-hospital tests.

## Visual determinants of outdoor thermal comfort: integrating explainable AI and perceptual assessments

[Paper](https://doi.org/10.1016/j.buildenv.2026.114322) · Publication / issue: 2026-04-01

Uses visual models, maximum-clique selection, perceptual ratings, and random forests to analyze visual features and perceived warmth.

**Study setting:** Image-viewing responses, measured outdoor exposure, and intervention effects are distinct layers that can be paired at the same place and time.

**Comparison:** Collect matched photographs, radiation exposure, and independent human votes at the same places and times.

## Modeling and prediction of thermal comfort in outpatient hospital settings based on multimodal field-measured data

[Paper](https://doi.org/10.1016/j.enbuild.2025.116794) · Publication / issue: 2026-02-01

Uses CNN–LSTM–MAML with 11,088 valid records for short-horizon prediction and reduced-input comparisons.

**Study setting:** The thirty-minute forecast requires explicit input visibility, patient grouping, dates, and lag structure. Records retain their own unit beside unique people.

**Comparison:** Freeze input visibility at forecast time and group repeated records by patient and date.

## Thermal comfort prediction under summer overheating conditions in naturally ventilated residential buildings in cold regions: A long-term tracking study

[Paper](https://doi.org/10.1016/j.jobe.2026.115981) · Publication / issue: 2026-04-01

Compares aPMV and eight learning approaches with long-term environmental/questionnaire data, including outdoor-temperature inputs.

**Study setting:** The 7,926 records contain repeated observations. Objective overheating, subjective responses, home grouping, and future periods are separate tests.

**Comparison:** Keep home, household/person, and future-period holdouts separate while preserving the label source.

## Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing

[Paper](https://doi.org/10.1016/j.jobe.2026.117019) · Publication / issue: 2026-07

Uses a Markov occupancy model and environmental, physiological, behavioral, and spatiotemporal features for thermal sensation.

**Study setting:** Each season includes sixteen people; cross-season identity is preserved explicitly. Occupancy, sensation, and training-only resampling form separate stages.

**Comparison:** Preserve cross-season identity and train-fold-only resampling; test occupancy and sensation modules separately.

## Deciphering thermal sensation under winter demand response: Physiological-psychological drivers and prediction models

[Paper](https://doi.org/10.1016/j.enbuild.2026.117461) · Publication / issue: 2026-06-15

Examines steady, preheating, holding, and cooling phases, using LASSO-selected history and random forests for TSV.

**Study setting:** Holding temperatures are 25/27/29 °C. One-, three-, and five-minute histories are past inputs within the defined winter protocol.

**Comparison:** Hold complete exposures out and use only earlier observations when forming thermal-history features.

## A dual-path model for predicting local thermal sensation of the elderly in cold environments: integrating thermal history and cold load

[Paper](https://doi.org/10.1016/j.enbuild.2026.117428) · Publication / issue: 2026-06

Builds nonlinear cooling and rewarming pathways using thermal history and cooling load.

**Study setting:** Local thermal sensation, whole-body comfort, path-specific dynamics, aggregate fits, and new-person tests retain separate outcomes.

**Comparison:** Compare cooling and rewarming paths with held-out people and the same local response scale.

## A co-simulation methodology for integrating data-driven thermal sensation models with building energy control

[Paper](https://doi.org/10.1016/j.enbuild.2025.116745) · Publication / issue: 2026-02

Connects PMV, LightGBM, and PINN–VAE to bounded discrete setpoint search to compare comfort-energy trade-offs.

**Study setting:** Action space, supervisory logic, model fitting feedback, and computed PMV constraints define the simulated comparison.

**Comparison:** First substitute predictors under fixed control logic, then change the controller under a fixed predictor.

## Data-driven control of split heat-pump system based on thermal preference prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.118039) · First online: 2026-08-03 · Publication / issue: 2026-11

Combines wearable/environmental features for thermal preference and integrates predictions into a real split heat-pump workflow.

**Study setting:** Random-split accuracy is 96.36% and chronological accuracy 65.6%. Physical integration, future predictive reliability, and long-term net energy have separate measurements.

**Comparison:** Use an untouched future block to choose adaptation schedules, then evaluate actions and net energy separately.

## VisionMRT: Physics-based outdoor thermal exposure and comfort modeling using photographs and 3D reconstruction

[Paper](https://doi.org/10.1016/j.scs.2026.108016) · Publication / issue: 2026-11-01

VisionMRT combines six-direction photographs, semantic segmentation, monocular geometry, surface-energy balance, and radiation calculations for MRT/PET/UTCI.

**Study setting:** The validation has 132 locations and 1,174 records. Radiation-temperature errors retain physical units; contemporaneous subjective votes can add a human-response layer.

**Comparison:** Stratify physical exposure errors by shade, view, weather, and new locations; add matched human responses.

## On-site measurement and machine learning prediction of age-specific outdoor thermal and humidity comfort in urban microclimates in summer

[Paper](https://doi.org/10.1016/j.buildenv.2026.114199) · Publication / issue: 2026-02-15

Combines environment, physiology, and votes with Bayesian tuning and class resampling for age-group thermal comfort and humidity sensation.

**Study setting:** Six younger and six older participants provide exploratory groups. Repeated records, outcome-specific samples, and person-level uncertainty have separate counts.

**Comparison:** Resample people and retain outcome-specific records; compare age groups with equal feature budgets.

## Transient thermal sensation of pedestrians at sun-shade boundaries: response patterns, predictive factors, and process modeling

[Paper](https://doi.org/10.1016/j.buildenv.2026.115169) · Publication / issue: 2026-11-01

Identifies three response patterns for bidirectional sun/shade transitions and reconstructs trajectories from amplitude, settling time, and steady response.

**Study setting:** Participant-grouped pattern accuracies 0.79/0.69 refer to response modes. Local/whole-body labels and seven-level TSV use distinct scoring.

**Comparison:** Evaluate full sun/shade trajectories with participant holdouts and direction-specific errors.

## Cross-load thermal comfort prediction in stratified Micro-environments: model enhancement and real-time control

[Paper](https://doi.org/10.1016/j.enbuild.2026.117931) · Publication / issue: 2026-10

Jointly selects sensors and tunes PMV models across six loads and twenty-one supply conditions, with Python–Fluent rule control.

**Study setting:** There are 430 candidate sensor locations. Locations, simulation scenarios, and human participants retain separate units.

**Comparison:** Separate sensor-location search from held-out loads and evaluate actual actuation after simulation tests.

## Conversational preference learning for personalized thermal comfort control with a lightweight large language model

[Paper](https://doi.org/10.1016/j.enbuild.2026.117181) · Publication / issue: 2026-04

Fine-tunes Gemma-2-2B with LoRA to map feedback histories and language to preferred target temperature.

**Study setting:** The source selects 411 usable trajectories from 450 originals. All sessions, persistent-discomfort exclusions, missing logs, human burden, and selected-trajectory error have separate denominators.

**Comparison:** Report every initiated session, retained-trajectory error, persistent discomfort, missing logs, and user burden.

## Dynamic thermal sensation model during speaking behaviours of occupants using machine learning

[Paper](https://doi.org/10.1016/j.enbuild.2025.116702) · Publication / issue: 2026-01-15

Compares models for silence, presenting, and conversation, testing explicit activity input and cross-behavior transfer.

**Study setting:** Temperatures are 20/24/28 °C. Silent-trained DRF accuracy is 79% within silence, 43% for presenting, and 45.3% for conversation; cross-person testing is a separate axis.

**Comparison:** Cross participant holdouts with silence/presentation/conversation shifts and explicit activity recognition.

## Development of an indoor adaptive thermal comfort model using the causal diagram method

[Paper](https://doi.org/10.1016/j.enbuild.2026.118097) · Publication / issue: 2026-11-01

Uses a causal graph and simplified identification problem to examine indoor exposure in adaptation and construct an adaptive model.

**Study setting:** Graph assumptions, exposure timing, adjustment variables, and sensitivity support interpretation. The 19–28 °C interval uses SET units.

**Comparison:** Specify the exposure, causal graph, time scale, and sensitivity analysis before comparing predictive importance and effects.

## Climatic, environmental and personal determinants of thermal sensation in naturally-ventilated classrooms: Evidence from a multi-season field study using explainable machine learning

[Paper](https://doi.org/10.1016/j.enbuild.2026.118138) · Publication / issue: 2026-11-01

Compares neutral/comfort ranges and uses XGBoost–SHAP for climatic, environmental, and personal predictors.

**Study setting:** The corpus has 1,605 records. Season collection, season holdout, independent participants, predictive attribution, and causal effects have distinct meanings.

**Comparison:** Add held-out seasons and people, preserving the difference between prediction attribution and exposure effects.

## A physics-guided hybrid model for core body temperature estimation: Thermoregulation model with residual learning

[Paper](https://doi.org/10.1016/j.eswa.2026.133001) · Publication / issue: 2026-11-01

Uses heart rate and head skin temperature with an explicit two-node thermoregulation model and a lightweight neural residual; tests heart-rate noise.

**Study setting:** The output is core temperature for heat-health monitoring. Measured physiology, subjective comfort, residual correction, and equation-loss PINNs are distinct targets/methods.

**Comparison:** Use participant holdouts and measured physiological references, then vary realistic sensor-noise conditions.

## Thermal sensation and comfort models for non-uniform and transient environments: Part I: Local sensation of individual body parts

[Paper](https://doi.org/10.1016/j.buildenv.2009.06.018) · Publication / issue: 2010-02

Models local sensation from local and mean skin temperatures and dynamic physiological changes.

**Study setting:** The extended nine-level local scale and stimulus conditions define this part of the 2010 series. Whole-body seven-level TSV retains a separate label space.

**Comparison:** Retain local scale anchors and compare physiological, subjective-mapping, and aggregation errors separately.

## Thermoregulation model JOS-3 with new open source code

[Paper](https://doi.org/10.1016/j.enbuild.2020.110575) · Publication / issue: 2021-01

Simulates skin/core temperature and sweating across seventeen body segments with nonuniform and transient boundary conditions.

**Study setting:** Person parameters, clothing, activity, boundaries, and code version determine the physiological output. Subjective sensation/preference mappings retain their own measured labels.

**Comparison:** Record person parameters and boundary inputs, then compare physiological output with independent measurements.


## Adaptation, labels and control interfaces

| Study | Representation and mechanism | Controlled comparison |
| --- | --- | --- |
| [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022) | Anti-interference perception, identity tracking, multimodal features, LLM semantic checks and online feedback form a robotic monitoring chain. Personal bias, temporal weighting and sliding windows support adaptation. | Hold out dates and identities. Match feedback budgets across perception, identity repair and online updates; report frame coverage, mismatches, vote prediction and correction costs. |
| [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350) | TCMLPMixer models factor interactions, selects similar transfer sources and adapts fine-tuning to target data availability. Behavior-derived pseudo-labels support online updates. | Split by person and date. Match feedback budgets while ablating source selection, interaction modeling and pseudo-labels; use independently collected votes to assess calibration and cumulative errors. |
| [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545) | Local skin-temperature derivatives define strongly and weakly dynamic modes, with a joint sun–wind correction. The model connects local temperatures, overall sensation and multiple subjective scales during cooling. | Hold out people and complete cooling events. Compare temperature level, derivatives and sun–wind corrections; report peaks, recovery and scale-specific changes over time, alongside warming events. |
| [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972) | Separate pipelines extract EEG spectra, HRV frequency features and EDA characteristics. Three modality-specific networks undergo Bayesian optimization before prediction and resource comparison. | Match participant splits and search budgets across modalities. Report acquisition time, burden, latency, calibration and Macro-F1, then quantify gains from combinations. |
| [Development of a D-centred thermal comfort classification model based on the ASHRAE global thermal comfort database II: an Indian case study](https://doi.org/10.1016/j.buildenv.2026.114324) | DC3 encodes sensation, preference and acceptability into 21 states centered on neutrality. Random forests combine environmental inputs and subjective feedback, retaining diagnostic and adjustment directions. | Separate physical-only, active-query and observed-feedback budgets. Evaluate state prediction and action suggestions under each, holding out source studies and buildings. |
| [A Thermal Comfort Index for Healthy Indoor Environments: An Interpretable, Simulation-Based Mixture-of-Experts Model](https://doi.org/10.1155/ina/3317919) | A neutrality-offset gate blends shape-constrained additive experts. Whole-body drivers, local nonuniformity and exposure dynamics produce a bounded score and three classes. | Separate standard-derived labels from independent occupant feedback. Under matched perturbations, compare response direction and calibration, then test warm/cool gating and local penalties by population and space. |
| [Probabilistic lookahead HVAC control for thermal comfort](https://doi.org/10.1016/j.enbuild.2026.118273) | A POMDP tracks latent thermal and occupant states through particle beliefs and POUCT planning. Greedy shares the action catalogue and reward; PID-PMV supplies a feedback baseline. | Fix actions, initial states and rewards while increasing missing observations, noise and occupant changes. Compare planning depth, compute, comfort and smoothness; evaluate physical energy with an equipment model. |
| [Personal multi-zone body thermal management via residual adaptation of physiological-based reinforcement learning](https://doi.org/10.1016/j.enbuild.2026.117961) | A SAC baseline controls six coupled regions, and DAgger trains a bounded residual layer for regional targets. Baseline reuse and target-profile adaptation are evaluated separately. | Share the baseline across full retraining and residual adaptation. Evaluate tracking, occupant votes and heating power separately, recording regional allocation and adaptation data. |
| [From Thermal Preference Prediction to Adaptive Thermal Intervention: A Reinforcement Learning Approach Using Physiological and Environmental Sensing](https://arxiv.org/abs/2608.20423) | Participant-specific Comfort Oracles predict cooler, unchanged and warmer preferences, then contextual bandits, Q-learning and DQN compare intervention magnitude and stability. | Hold the predictor and feedback budget fixed while adding calibrated dynamics and actuation. Report preference probability, actions, measured temperature and electricity to connect proxy outcomes with physical responses. |
| [From Heat Stress to Perception: Interpretable Data-Driven Models of Human Thermal Sensation](https://arxiv.org/abs/2607.25850) | PCE surrogates enable Sobol decomposition, while an MLP classifies five sensation levels. Shared meteorological inputs compare drivers and interactions of PET, SET, UTCI and reported votes. | Compare sensitivities under common weather ranges and reweighted distributions, then hold out cities and seasons. Map airflow, shading and humidity interventions to both stress metrics and subjective votes. |


## Components, editing and verification

| Study | Representation and mechanism | Controlled comparison |
| --- | --- | --- |
| [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669) | Field-trained personal comfort models coordinate individual radiant panels and background HVAC.Occupant feedback and EnergyPlus cooling loads form separate evaluation stages. | Fix the personal model, actuator limits and weather across centralized, local and coordinated control; report person-level satisfaction, vote coverage, actions and measured electricity alongside simulated loads. |
| [Mixed-effects and clustering approaches to thermal comfort in Indian university buildings](https://doi.org/10.1016/j.buildenv.2026.114958) | Linear mixed-effects models separate building/session variation. PCA organizes thermal load, air movement and humidity perceptions, and K-means identifies three session-level profiles. | Hold out sessions, buildings and seasons across fixed effects, random intercepts and personal calibration. Compare added humidity/air-movement information over matched temperature ranges with hierarchical uncertainty. |
| [Quantifying the consistency and informativity of thermal sensation votes for comfort-driven building control](https://doi.org/10.1016/j.buildenv.2025.114170) | Preference votes represent desired adjustment direction. Jensen–Shannon distance compares sensation/preference temperature distributions, and logic-aware information gain compares three- and seven-point scales. | Fix response counts and controller while crossing three-point sensation, seven-point sensation and direct preference; compare conditional information gain, direction errors, repeatability and response time under person/source holdouts. |
| [Enhancing thermal comfort in shared building spaces: A group thermal preference framework and optimization strategies](https://doi.org/10.1016/j.buildenv.2025.113906) | Optimal temperature, sensitivity and maximum satisfaction characterize groups. Stochastic compositions vary group size and preference diversity; SAR evaluates outcomes relative to group-achievable satisfaction. | Fix personal preference curves and energy budgets; compare mean satisfaction, worst-group outcomes, SAR and group size. Vary zoning or seating and report achievable ceilings and attained fractions. |
| [Explainable inverse design of indoor air supply for thermal comfort using reinforcement learning and decision trees](https://doi.org/10.1016/j.buildenv.2026.114626) | A CFD-trained MLP surrogate supports GA and three DDPG strategies for supply speed/temperature. Decision trees distill optimization trajectories, and local Jacobians analyze coupling in rule-based closed loops. | Fix CFD cases and evaluation budgets while varying search method, trajectory selection and tree depth. Test new initial states and loads for target error, rule fidelity, calls and convergence. |
| [A probabilistic framework for predicting spatiotemporal intensity and variability of outdoor thermal comfort](https://doi.org/10.1016/j.buildenv.2025.114102) | Ground weather and remote-sensing descriptors feed K-means, XGBoost and Monte Carlo procedures to predict PET intensity and standard deviation, with distributions supporting acceptable-period assessment. | Fix weather distributions and location splits across mean-only, mean/variance and distributional surrogates; report calibration, interval coverage and tail exposure, and connect to sensation with independent occupant votes. |
| [A data-driven approach to cluster-specific greening strategies: Optimizing outdoor thermal comfort in traditional village lanes with field measurement, parametric simulation, and interpretable machine learning](https://doi.org/10.1016/j.buildenv.2026.114664) | Four hundred LHS designs are simulated with Ladybug. Random forests and SHAP describe lane/greenery interactions; tree position, crown size and coverage sensitivities organize design clusters. | Fix weather and lane constraints across uniform and cluster-specific greening. Hold out lane morphologies, verify through simulation and field microclimate, and add pedestrian exposure and independent preference surveys. |
| [Resource-aware Comfort-Credit control for workstation-differentiated thermal comfort in HVAC–PV–battery office systems](https://doi.org/10.1016/j.buildenv.2026.114922) | Workstation PMV-proxy deviations form directional priorities for centralized supply-air and energy coordination. Measured FLEXLAB Cells A/B provide references for calibrated virtual-Cell-C replay. | Fix centralized actuation and weather while ablating priorities and PV/battery resources. Report desk-level comfort duration, worst deviation, Gini, electricity and net imports across preference heterogeneity. |
| [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778) | UTCI, environmental variables and skin-temperature rates support a dynamic sensation model across building shade, tree shade and sun, with PMV, DTS and Lai-model comparisons. | Match routes and relative wind while crossing shade order and cycling speed. Hold out people and rides; ablate skin level, derivatives and environmental compensation, and score direction, peaks, recovery and TSV trajectories. |
| [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780) | RuleFit learns bedroom thermal perception. H-statistics and ALE describe main/interaction effects of temperature, humidity, air movement, clothing and metabolism across feature combinations. | Hold out residents, cities and seasons with fixed features/search budgets across additive, RuleFit and explicit-interaction models. Report errors and interaction stability for frequent and rare combinations. |
| [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242) | Four field datasets cross summer/winter and underground/aboveground spaces. Optuna tunes six model families, with five-fold stratified cross-validation for sensation classification and class imbalance. | Match class counts and search budgets across within-context CV, cross-space and cross-season transfer; report Macro-F1, calibration, class recall and physical temperature stability. |


## Dynamic experience and control interfaces

| Study | Mechanism | Comparison design |
| --- | --- | --- |
| [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494) | Tracked environments, metabolism and sensation inform a history index based on adjacent-location temperature changes and cumulative same-direction transitions, producing a corrected RWI-TEH model. | Split participants and complete routes; hold current conditions fixed while adding prior changes, durations and transition counts. Evaluate TSV error, turning-point delay and route transfer. |
| [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991) | Four local-radiation levels are crossed with constant, warming and cooling conditions. Skin temperatures, overall sensation and comfort votes inform empirical response relationships and staged heating. | Match total heat while comparing continuous, staged and adaptive local heating. Retain person-level trajectories and measure comfort delay, local overheating, overall votes and switching. |
| [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434) | Body heat storage represents accumulated thermal state across transitions; regime-dependent relationships with comfort votes connect temporal order and spatial microclimates. | Fix waypoint conditions and vary order and dwell time. Hold out people and seasons, recording heat-storage trajectories, pleasure/comfort peaks, recovery and route acceptance. |
| [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109) | Airflow sensation, thermal sensation, acceptance, face/neck temperatures and local discomfort connect supply intensity with local experience. | Cross temperature and velocity within people, retaining body-region responses and dryness ratings. Report thermal/airflow acceptance, local discomfort and device power to define individual operating ranges. |
| [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372) | Base, Cozy and Industrial versions of one office are compared through sensation, global comfort and preferences, alongside skin temperature and heart rate. | Balance scenario order and hold out participants; model visual quality, exposure time and preceding scenario jointly. Evaluate subjective effects, physiological responses and cross-scenario calibration separately. |
| [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794) | Bayesian analysis relates thermal-stress reduction, repetition and personal control to sensation, pleasure, relief, hand temperature and heart-rate variability. | Retain person/sequence hierarchy and cross relief magnitude, rhythm and control. Model sensation, pleasure and relief separately, recording subsequent choices and adaptive-control preferences. |
| [ThermoForce: A Physics-Structured Interventional World Model for Building HVAC Control](https://arxiv.org/abs/2607.03942) | A frozen time-series backbone supplies free response; a 195-parameter monotone forced-response operator learns actuation effects and connects to MPC. Intervention and factual forecasting are evaluated separately. | Fix backbone, excitation days and control budgets; compare covariate models and free/forced decomposition through effect sign, intervention error, closed-loop violations and energy. |
| [Online Optimization for Controlling HVAC Systems](https://arxiv.org/abs/2611.07777) | Economic MPC compares gradient descent with a custom projection and projected primal–dual updates, connecting per-step compute budgets with tracking and temperature constraints. | Fix model, initial states and disturbances; sweep iterations and wall-clock budgets, reporting suboptimality, violation magnitude/duration, tracking and energy. |
| [Hierarchical Control Framework Integrating LLMs with RL for Decarbonized HVAC Operation](https://arxiv.org/abs/2603.26050) | A fine-tuned language model generates state-dependent action masks; value-based RL learns within the reduced joint action space, connecting semantic priors, exploration and comfort–energy objectives. | Match language/RL models and interactions; compare fixed and state-dependent masks across disturbances and occupancy through exploration, feasible-action coverage, PPD and cost. |
| [ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context](https://arxiv.org/abs/2606.22911) | A Brick-style spatial graph and recent history ground prompts for five-zone heating/cooling plans. Parsing, bounds and rule fallback precede execution of the current step. | Fix models and call budgets; ablate graph, history and horizon, reporting PMV violations, electricity, latency, fallback and applied-model-action rates separately. |


## Thermal baselines,coupling and event-level design

| Study | Mechanism | Comparison design |
| --- | --- | --- |
| [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764) | An indoor world model predicts held-action thermal baselines and occupancy. BDQ scores branch-wise advantages against this baseline; Held-Action TD-λ connects delayed responses to learning, alongside action-smoothness regularization. | Fix world models, interactions and disturbances; cross held-action baselines, history encodings and TD targets. Record occupancy prediction error, PPD, kWh and fan-mode changes while sweeping horizons and smoothness weights. |
| [Model Predictive Control for Dynamic Hydraulic Balancing in Building Radiator Heating Systems: Modeling, Design, and Experimental Validation](https://arxiv.org/abs/2609.08708) | A grey-box model couples rooms, envelope, radiators, valves and a shared hydraulic network. MPC jointly adjusts supply temperature and zone setpoints while an EKF tracks hidden states. | Match valve authority, weights, observers and warm-up while comparing hydraulic coupling with nominal-flow models. Separate paired simulations from field nights; report sampled violation sums, maxima and supply-temperature trajectories. |
| [Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model](https://arxiv.org/abs/2609.25953) | UT&C connects with Gaussian processes, expected improvement and augmented Tchebycheff scalarization to optimize peak air temperature, post-hot-day nighttime minimum and peak UTCI. Pareto surfaces link heat storage, shading and evapotranspiration. | Share forcing, orientation, physical-evaluation budgets and hypervolume reference points when comparing adaptive sampling with LHS. Hold out complete heat events/canyons and report all three objectives, uncertainty, water scenarios and construction cost. |
| [Distributionally Robust Chance-Constrained Reinforcement Learning for Home Energy Management under Electric Vehicle Uncertainty](https://arxiv.org/abs/2610.25151) | A2-Wasserstein ambiguity set structures trajectory chance constraints. Tightened expectation budgets, distributional cost critics and Lagrangian SAC train the policy; one-step temperature/reachability projections precede execution within actuator limits. | Fix travel scenarios, forecast error and power limits; cross budget tightening, adversarial augmentation and projection. Record violation hours, degree-hours, budget-exceedance probability, EV targets and cost; separate training-time and deployment-only guards. |
