# Awesome AI for Thermal Comfort Prediction

**Papers · Code · Datasets · Metrics · Research Insights**

Personal feedback, visual and physiological sensing, ordinal probabilities, dynamic exposure, and occupant-centered control.  

[Research synthesis](docs/research-brief.md) · [Study comparisons](docs/evidence.md) · [Data and metrics](docs/benchmarks.md) · [Paper notes](docs/papers.md) · [Theory and versions](docs/theory-and-versions.md) · [Code and data](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)
 
[![From occupant sensing to building actuation](assets/figures/wearable-sensing-actuation-review-2026-fig-11.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-11.png)

**From occupant sensing to building actuation.** The review organizes studies into acquisition, feature integration, personal comfort modeling and building actuation, showing coverage at each stage.

Figure 11 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](docs/benchmarks.md) · [Author code and implementations](docs/software.md) · [Source index](docs/by-source.md)

## Contents

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [Reviews](#reviews)
  - [Theory and field observations](#theory-and-field-observations)
  - [Personal models and adaptation](#personal-models-and-adaptation)
  - [Visual and physiological sensing](#visual-and-physiological-sensing)
  - [Probabilistic and ordinal learning](#probabilistic-and-ordinal-learning)
  - [Environmental intervention and control](#environmental-intervention-and-control)

## Data and metrics

[Data and metrics](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![Research coverage of physiological signals](assets/figures/wearable-sensing-actuation-review-2026-fig-09.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-09.png)

**Research coverage of physiological signals.** Signal occurrence counts in the reviewed corpus help compare input modalities and measurement burden.

Figure 9 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## Code and data

[Code and data](docs/software.md) · [Publication index](docs/by-source.md)


## News


- **2026-12-13:** Added 4 attributed paper figures connecting methods, results and evaluation.

- **2026-12-11 · Evaluation designs:** Expanded 25 core comparisons across subjective scales, person/behavior transfer, exposure sequences and feedback-guided control; added six core input/output protocols and a versioned thermal-index calculation protocol.

- **2026-12-11 · People, time and feedback:** Refined 25 study comparisons around person-held-out tests, chronological evaluation, calibration effort and sensing coverage. Vote records, participants, configurations and simulations receive separate units.

- **2026-12-10:** Added four frontier studies on held-action world models, hydraulic comfort control, urban day/night Pareto design and distributionally robust temperature constraints. Five insights connect thermal memory, shared capacity, risk curves and event-level evaluation.

- **2026-12-10:** Added six experimental studies and four frontier preprints on thermal histories, local heating/airflow, visual context, relief, interventional world models and constrained control. Six insights connect human experience with measurable prediction and execution interfaces.

- **2026-12-10:** Added eleven studies connecting scale information,session hierarchy,group satisfaction,dynamic exposure,interaction modeling and coordinated actuation.Six new insights link feedback budgets to spatial design and control.

- **2026-12-10:** Added ten studies on long-term feedback, source adaptation, physiological sensing, dynamic exposure and control interfaces. New comparisons retain people, votes and frames as distinct units and distinguish subjective labels, standard-derived labels and proxy objectives.

- **2026-12-10 · People, time, and feedback:** connect [facial landmark GAT](https://doi.org/10.1016/j.buildenv.2026.115349) person holdouts, [ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507) feedback budgets, and [split heat-pump control](https://doi.org/10.1016/j.enbuild.2026.118039) chronological evaluation. The reading path links sensing coverage, adaptation, and executed actions.

## Research Insights

### 1. Personal adaptation: jointly account for identity, labels and sensing resources

- **Feedback budgets and physiological baselines.** [ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507) performs adaptation within the same participants using 9.8% of the feedback budget, approximately two training responses per person, with 10 responses randomly held out per person. Thermal-preference accuracy of 0.668, alongside a full-data personal baseline of 0.675, provides a concrete comparison of data efficiency.

  At the same total feedback count, compare random queries, active queries, and transfer across participants. Evaluate subsequent periods for known participants, new users, and new seasons separately. Per-person adaptation curves can show how feedback value changes across deployment settings and guide query frequency.

  A [24-participant multimodal physiology experiment](https://doi.org/10.1016/j.buildenv.2026.114914) constructs Δ features from a neutral resting state to model thermal sensation, comfort, and preference separately. Personal baselines encode individual variation while requiring calibration time, labels, and sensing channels.

  Compare raw measurements, population baselines, and personal baselines with acquisition time included in the resource budget. Align physiological changes with subjective votes and retain their response lags. This can quantify the value of personal information and support dynamic queries and continuous comfort prediction.


[![Including input combinations and feature transformations in resource comparisons](assets/figures/physiology-hvac-control-review-2023-fig-06.png)](assets/figures/physiology-hvac-control-review-2023-fig-06.png)

**Including input combinations and feature transformations in resource comparisons.** Environmental E, physiological P, anthropometric/behavioural AB and transformed FT inputs define model-sample groups. Read retrospective accuracy distributions together with sensing, wearing, calibration and computation budgets, then test combinations on shared participant splits.

Figure 6 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Cross-person vision and modality resources.** The [facial-landmark GAT](https://doi.org/10.1016/j.buildenv.2026.115349) achieves four-class accuracy of 0.97 under a mixed-sample split and 0.69 under leave-one-subject-out (LOSO) evaluation; XGBoost reaches 0.61 under LOSO in the same study. The splits reveal how the same representation behaves with familiar and held-out participants.

  Associate image frames with voting events, and report vote-level performance, person-detection coverage, and external-camera results together. With inputs fixed, vary participant calibration and visual features separately to identify the components that support transfer across people.

  The [EEG/HRV/EDA comparison](https://doi.org/10.1016/j.bspc.2025.108972) reports prediction and memory costs. The [robot study](https://doi.org/10.1016/j.buildenv.2026.115022) exposes tracking, coverage and feedback, while [physiological baseline correction](https://doi.org/10.1016/j.buildenv.2026.114914) adds a measurable personal-adaptation resource.

  Match people, date splits and tuning trials. Report accuracy, latency, burden, missing-data coverage, baseline time and feedback together. Add modalities individually to estimate gains per acquisition and maintenance budget, selecting sustainable configurations by setting.


[![Reading physiological channels alongside model-sample distributions](assets/figures/physiology-hvac-control-review-2023-fig-05.png)](assets/figures/physiology-hvac-control-review-2023-fig-05.png)

**Reading physiological channels alongside model-sample distributions.** Accuracy distributions for HRV and skin-temperature locations retain means, outliers and group n. Here n counts model samples; hold channels, participant splits and data size fixed in subsequent comparisons under a shared protocol.

Figure 5 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Session coverage and subjective state.** The [Gemma conversational-preference study](https://doi.org/10.1016/j.enbuild.2026.117181) retains 411 of 450 original trajectories for modeling, using criteria involving comfort after four rounds and log completeness. Temperature error on retained trajectories and completion across all sessions describe complementary aspects of the interaction workflow.

  When comparing dialogue, fixed questionnaires, and active sampling, jointly track overall session success, usable-data coverage, participant time, and performance for future users. Complete interaction logs can reveal how communication cost buys personal information and explain early exits or repeated queries.

  [DC3](https://doi.org/10.1016/j.buildenv.2026.114324) combines sensation, preference and acceptability into 21 states. [Personal Oracles](https://arxiv.org/abs/2608.20423) produce probabilities for cooler, unchanged and warmer preferences. Rich states and probabilities supply complementary interfaces for active questioning.

  Compare physical sensing, limited queries and full subjective feedback as separate information budgets. Evaluate predictions and suggested actions under each. Record uncertainty reduction, burden and satisfaction after each question, then hold out people and buildings to measure the value of added feedback.

- **Online updates and compositional holdouts.** The [participatory robot](https://doi.org/10.1016/j.buildenv.2026.115022) connects identity tracking and votes to long-term updates. [Multi-source MLPMixer](https://doi.org/10.1016/j.applthermaleng.2026.133350) adapts through source selection and behavior-derived pseudo-labels. Together they expose the resources needed for continuous personal services.

  Fix weekly vote budgets and add identity repair, source selection and online updating separately. Track coverage, mismatches, Macro-F1, calibration and corrections by complete date blocks. Keep independent evaluation votes to compare update needs from pseudo-label accumulation, population changes and time drift.

  The [five-building survey](https://doi.org/10.1016/j.buildenv.2026.114958) reports session ICC 0.163 and building ICC 0.020. The [Shavadan comparison](https://doi.org/10.1016/j.enbuild.2026.117242) adds season/space-dependent performance. A staged evaluation can hold out complete sessions, then buildings, seasons and locations across fixed effects, hierarchical models and limited personal calibration. Recording source sizes, class distributions and calibration votes at every level links generalization to adaptation resources.

  [Bedroom RuleFit](https://doi.org/10.1016/j.enbuild.2025.116780) uses H-statistics/ALE for interactions among temperature, humidity, air movement, clothing and metabolism. [Cluster-specific greening](https://doi.org/10.1016/j.buildenv.2026.114664) groups designs by tree-position, crown and coverage sensitivity. Both tasks support tests retaining frequent combinations while holding out new combinations. Match inputs, sample size and search budgets across additive and interaction models, then verify response directions through physical simulation or controlled exposure. The interpretation can thereby guide the next sampling/design experiment.

[![Sensing devices and deployment conditions](assets/figures/wearable-sensing-actuation-review-2026-fig-10.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-10.png)

**Sensing devices and deployment conditions.** Device-family counts describe the research distribution of experimental sensors, commercial wrist devices and other wearable configurations.

Figure 10 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Dynamic exposure: compare state changes over complete thermal histories

- **Exposure events and scale identities.** The [sun–shade transition study](https://doi.org/10.1016/j.buildenv.2026.115169) observes response patterns in 30 participants across 200 participant-events, then predicts response magnitude and stabilization time; 0.79 and 0.69 describe pattern-classification results. Dynamic SET and infrared fusion connect physiological states with multimodal representations.

  Hold out entire participants and exposure events, and compare sun-to-shade and shade-to-sun trajectories separately. This reveals the effect of transition direction on adaptation. Stabilization times for skin temperature, thermal sensation, and comfort can guide dynamic sampling and control cycles.

  The [cooling-transition model](https://doi.org/10.1016/j.buildenv.2026.114545) combines skin-temperature derivatives with sun and wind while retaining sensation, comfort, acceptability, pleasure and stay willingness. The [stress–perception study](https://arxiv.org/abs/2607.25850) compares meteorological drivers of physiological indices and reported votes.

  Align complete warming and cooling events in time. Analyze peaks, lag, recovery and cumulative exposure separately. With shared participants, compare steady levels, derivatives and event histories, then connect shading and airflow changes to each response scale.


[![Organizing dynamic prediction along the experimental chain](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-01.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-01.png)

**Organizing dynamic prediction along the experimental chain.** AIML connects experimental collection, dynamic features, model comparison, SHAP interpretation and personal calibration. Microclimate measurements, physiological states and subjective comfort retain their own timestamps and outcome scales.

Figure 1 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Continuous time and trajectory modeling.** The [16-participant heat-pump study](https://doi.org/10.1016/j.enbuild.2026.118039) reports accuracy of 96.36% under a random split and 65.6% under a chronological split. This difference makes changes between personal histories and future states a concrete target for model selection and adaptation.

  Fix the training cutoff and test subsequent periods, new participants, and new seasons separately. Record human feedback and net energy use to trace adaptation benefits over time. Drift-dependent querying and retraining can help turn an offline model into a continuing service.

  The [winter cycling study](https://doi.org/10.1016/j.buildenv.2025.113778) separates 25 people into 18 for development and 7 for validation along a 1000 m route crossing building shade, tree shade and sun. Skin-temperature rates and environmental compensation connect immediate states with trajectories. Cross speed, shade order and initial thermal state, holding out people and entire rides; score peaks, transition lag, recovery and cumulative error. Route redesign and wearable configurations can then share a resource budget.


[![Retaining complete exposure timelines by batch](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-03.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-03.png)

**Retaining complete exposure timelines by batch.** The first batch includes preparation, cooling and rewarming; the second includes preparation and cooling. Each retains its vote times. Group by participant, batch and complete exposure episode when comparing current-state, fixed-window and thermal-history representations.

Figure 3 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Thermal history and replayable memory.** [RWI-TEH](https://doi.org/10.1016/j.buildenv.2026.114494) retains preceding temperature changes and transition counts; [walking alliesthesia](https://doi.org/10.1016/j.buildenv.2026.114434) connects exposure through heat storage. Store location, duration, conditions, activity and votes for every route. Hold endpoint conditions fixed while varying order and dwell time. Participant/route holdouts can compare current-state, fixed-window and accumulated-state models through sensation error, delay, recovery and route acceptance.

  [Held-action world models](https://arxiv.org/abs/2611.33764) represent delayed responses,[hydraulic control](https://arxiv.org/abs/2609.08708) retains shared equipment relations, and [urban optimization](https://arxiv.org/abs/2609.25953) preserves day/night events. Store external conditions, previous actions, physical state, human activity and responses as event memory, grouped by building and complete event. Compare fixed windows, physical latent states and retrieved events under shared observation/compute budgets. Score prediction, control and building transfer, and connect separate sensation, preference and acceptance feedback to the representation.

### 3. Perception and physics: specify measurement targets and scenario conditions

- **Data selection and scale calibration.** The [sensor-configuration study](https://doi.org/10.1016/j.buildenv.2026.114510) selects approximately 1900 complete air-conditioned office records from more than a hundred thousand DBII rows and reports 84.51% on that subset. Complete-record filtering also determines the populations, climates, and sensor availability represented during modeling.

  Describe the retained sample composition and evaluate configurations with building and source holdouts. This turns feature contributions into deployment recommendations with explicit conditions. Field comparisons can jointly track equipment cost, acquisition coverage, and predictive performance to assess practical value.

  The [older-adult thermal-sensation scale study](https://doi.org/10.1016/j.buildenv.2026.115325) compares seven-point, visual-analogue, and color-temperature scales before optimizing CatBoost. The scale sets label resolution and expression, influencing both error statistics and model fitting.

  Counterbalance scale order within participants, and evaluate repeatability, anchor interpretation, and measurement consistency across age groups. Then fix labels and tuning budgets when comparing models. This separates measurement quality from algorithmic gains and supports synthesis across studies.


[![Bringing study settings and participant composition into generalization comparisons](assets/figures/physiology-hvac-control-review-2023-fig-02.png)](assets/figures/physiology-hvac-control-review-2023-fig-02.png)

**Bringing study settings and participant composition into generalization comparisons.** Six complete panels summarize setting, clothing, subject count, age, height, weight and BMI. Study-level distributions and units help define shared conditions for cross-setting evaluation.

Figure 2 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Physiological intermediates and radiant exposure.** The [physiological-proxy PINN](https://doi.org/10.1016/j.buildenv.2025.113588) incorporates computed physiological variables into constraints. Co-simulation studies evaluate predictors and PMV control with fixed action spaces. Intermediate variables connect model representations, thermal-sensation outputs, and control responses.

  Align computed physiological variables with measured signals, and evaluate TSV error, response direction, and operation under a fixed controller. Vary constraint weights and sensing channels separately to trace how physical information enters the model and assess the trade-offs between interpretability and adaptation cost.

  The [streetscape perception study](https://doi.org/10.1016/j.buildenv.2026.114322) assesses thermal impressions while viewing images; [VisionMRT](https://doi.org/10.1016/j.scs.2026.108016) estimates mean radiant temperature (MRT) through image geometry and radiation modeling. These routes connect visual cues and actual radiant environments.

  Collect photographs, radiation measurements, and independent human votes at the same location and time. This can test how greenery, color, and geometric shading jointly affect experience. Stratification by weather and activity can help connect image-perception models with comfort design in physical spaces.


[![Linking microclimate measurements to occupied seats](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-02.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-02.png)

**Linking microclimate measurements to occupied seats.** The laboratory plan and photograph locate the air conditioner, seats and instruments. Relate near-participant temperature, humidity, air speed, globe temperature and skin temperature to the physiological features derived from exposure.

Figure 2 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Visual context and day/night street canyons.** The [VR office study](https://doi.org/10.1016/j.buildenv.2026.115372) compares three visual variants at 17°C/50% RH; [repeated relief](https://doi.org/10.1016/j.buildenv.2026.114794) records pleasure, relief and control. Cross visual quality, action choice and feedback explanations under matched physical exposures, retaining complete participant sessions. Predict sensation, preference, pleasure and relief separately, then measure subsequent choices to connect experience with control preferences.

  [Urban multi-objective BO](https://arxiv.org/abs/2609.25953) searches peak air temperature, post-hot-day nighttime minimum and peak UTCI. Wall heat capacity, tree crowns and shading form distinct trade-offs. Fix orientation, forcing and water availability; evaluate complete heat events before adding exposure degree-hours and recovery times. Count the 50 initial physical evaluations, adaptive calls and surrogate uncertainty. Compare LHS and BO under equal physical-call budgets, then add construction, irrigation and maintenance costs to select planning alternatives along the Pareto surface.


[![Checking radiant-environment proxies by season and operating mode](assets/figures/sensor-light-pmv-parameters-2026-fig-03.png)](assets/figures/sensor-light-pmv-parameters-2026-fig-03.png)

**Checking radiant-environment proxies by season and operating mode.** Six complete panels compare OLS relations between air and globe temperatures across seasons and air-conditioned, mixed-mode and naturally ventilated settings. Both axes use degrees Celsius, connecting proxy errors to downstream PMV estimation.

Figure 3 · Christos Mountzouris et al. · [Paper](https://www.mdpi.com/2071-1050/18/14/7202) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Prediction to control: trace feedback into actual actions

- **Closed-loop services and layered verification.** The [wearable-sensing review](https://doi.org/10.3390/s26175640) covers 117 studies, including 52 on modeling and 5 reaching building actuation. A separate deployment review covers 35 applications. Their scopes describe different parts of the path from sensing to models and field operation.

  For a concrete deployment, record feedback channels, action cycles, actuators, and independent human outcomes to connect sensing accuracy with operational effects. Compare energy, comfort, human intervention, and service coverage jointly to locate the interfaces with the greatest scope for improvement.

  [Local/background coordination](https://doi.org/10.1016/j.buildenv.2026.114669) connects field personal models, radiant terminals and simulated cooling loads. [Inverse air-supply design](https://doi.org/10.1016/j.buildenv.2026.114626) exposes CFD surrogates, policy trajectories and decision-tree rules, and the [probabilistic PET framework](https://doi.org/10.1016/j.buildenv.2025.114102) describes intensity and variability. Retain intermediates at every interface and evaluate occupant votes, surrogate error, rule execution, physical fields and energy separately. With a fixed downstream controller, replace predictors or rules one at a time to locate their contribution to spatial service.


[![Connecting indicators, prediction evaluation and automatic control](assets/figures/physiology-hvac-control-review-2023-fig-01.png)](assets/figures/physiology-hvac-control-review-2023-fig-01.png)

**Connecting indicators, prediction evaluation and automatic control.** The review organizes personal-model indicators, machine-learning performance and automatic control in three columns. Trace environmental, physiological, behavioural and subjective inputs through predictors and control interfaces.

Figure 1 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Questionnaire information and control interfaces.** [POUCT control](https://doi.org/10.1016/j.enbuild.2026.118273) tests lookahead under shared actions and rewards. [Regional residual control](https://doi.org/10.1016/j.enbuild.2026.117961) reuses physiological-model policies, and [TCI](https://doi.org/10.1155/ina/3317919) supplies an interpretable standard-anchored score. Planning, targets and evaluation functions become explicit experimental factors.

  Keep the predictor fixed while progressing through proxy environments, calibrated dynamics and equipment. Record calibration, temperature, votes, switching and electricity. Adjust regional targets and personal feedback separately under shared budgets to attribute gains to sensing, objectives or planning.

  The [scale-information study](https://doi.org/10.1016/j.buildenv.2025.114170) compares sensation/preference distributions through Jensen–Shannon distance and evaluates scales with logic-aware information gain. Three-point sensation aligns more closely with expected actions in the reported setting, while three- and seven-point scales carry comparable information. An active-query experiment can fix response budgets across direct preference and both sensation scales, and measure conditional information gain, direction errors, response time and within-person repeatability. Retaining the decision change after every answer turns the value of one additional query into an adaptation curve.

- **World models and execution trajectories.** [ThermoForce](https://arxiv.org/abs/2607.03942) freezes a passive backbone and learns a 195-parameter monotone forced-response operator, connecting paired EnergyPlus interventions with BOPTEST control. Match weather and initial states while changing setpoints; score factual forecasts, effect signs and magnitudes independently before comparing models under fixed MPC budgets. Excitation days, parameter counts, closed-loop violations and energy connect active probing to later decisions.

  [ThermoLLM](https://arxiv.org/abs/2606.22911) uses a spatial graph and ten history steps for 75-minute plans, executing every 15 minutes. [Online optimization](https://arxiv.org/abs/2611.07777) connects per-step computation to temperature constraints. Fix buildings and disturbances while sweeping history, graph scope and solver iterations under common time budgets. Log proposals, validation, fallback and applied actions, linking comfort, energy and latency to decision quality, execution coverage and budget allocation.

- **Action-holding baselines and delayed rewards.** [IEWM–CAL](https://arxiv.org/abs/2611.33764) predicts thermal state and occupancy under the current held action, uses that baseline for branch advantages, and includes the trajectory in TD-λ. Connect one world model to current-state, forecast-conditioned and held-action-reference policies. Match interactions and weather while ablating baseline inputs, learning targets and smoothness. Score occupancy forecasts, anticipatory cooling, PPD, energy and switching. Complete occupancy-event holdouts can reveal how benefits vary with arrival-time errors, thermal inertia and action duration.

### 5. Sharing and risk: retain attainable limits, joint actions and tails

- **Shared satisfaction and water-loop coupling.** The [group-preference framework](https://doi.org/10.1016/j.buildenv.2025.113906) describes optimal temperature, sensitivity and maximum satisfaction, with SAR tracking attainment. [Comfort-Credit](https://doi.org/10.1016/j.buildenv.2026.114922) turns desk deviations into priorities for shared actuation. Fix actuators and energy budgets while increasing preference heterogeneity, and report mean satisfaction, worst desk, Gini and SAR together. Vary seating groups, local devices or zone count to compare the service ceilings of spatial organizations.

  [Hydraulic MPC](https://arxiv.org/abs/2609.08708) links each valve to other radiator flows through a shared circuit. Retain room-adjacency and hydraulic graphs, and match sensors, valve authority and supply limits. Add thermal coupling, hydraulic coupling and state estimation progressively. Aggregate prediction errors by room and phase; score worst-room outcomes, maximum deviations and sampled violation sums. Room priorities and switching budgets can then expose how shared capacity serves heterogeneous comfort needs.

- **Local interventions and candidate optimization.** [PCS/ramp experiments](https://doi.org/10.1016/j.buildenv.2026.114991) cross heating intensity with temperature direction; [neck-side ventilation](https://doi.org/10.1016/j.buildenv.2026.115109) scores airflow, local discomfort and acceptance at 26/30°C. Build individual response surfaces over whole-body state and local action, retaining comfort, eye dryness and regional temperatures. Under equal energy budgets, compare constant, staged and adaptive actions through accepted operating ranges and switching frequency.

  [Hierarchical masks](https://arxiv.org/abs/2603.26050) bound candidates, [online optimization](https://arxiv.org/abs/2611.07777) uses projections during solving, and [ThermoLLM](https://arxiv.org/abs/2606.22911) validates actions with fallback. Combine these interfaces progressively in a shared environment, retaining candidate coverage, solver feasibility, applied actions and discomfort. Plot comfort, cost and inference budgets across buildings and climates. Human acceptance ranges can independently calibrate objectives, giving computational proxies and personal feedback explicit measurement interfaces.

- **Violation duration, magnitude and probability.** [DRCC-SAC](https://arxiv.org/abs/2610.25151) combines trajectory risk budgets with per-step projection. TableIV reports 103 h/yr,0.137°C·h/day and budget-exceedance probability as separate outcomes. Under matched travel/weather, sweep budgets, power limits and guard-training configurations. Plot hours, degree-hours and exceedance probability against cost. Retain proposed/applied actions, feasible intervals and actuator-saturation times to connect policy choices, execution corrections and physical capacity within one trajectory.


[![Pairing tolerated deviation with prediction coverage](assets/figures/sensor-light-pmv-parameters-2026-fig-09.png)](assets/figures/sensor-light-pmv-parameters-2026-fig-09.png)

**Pairing tolerated deviation with prediction coverage.** The horizontal axis is tolerated absolute PMV error and the vertical axis is the proportion within that tolerance. Sweep tolerance to obtain an error-coverage curve, and report it alongside class accuracy and closed-loop violation duration.

Figure 9 · Christos Mountzouris et al. · [Paper](https://www.mdpi.com/2071-1050/18/14/7202) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 6. Decision interpretation: evaluate probability quality and intervention estimates separately

- **Ordinal distances and probability quality.** [Ordinal risk learning](https://doi.org/10.1016/j.buildenv.2026.114426) retains distances between thermal-sensation levels, while probabilistic prediction provides confidence for each level. Control-isolation studies examine the effect of connecting predictions to an action policy. These address direction, magnitude, and decision risk.

  Fix inputs, calibration data, and alarm coverage, then compare ordinal distance, cold-versus-warm directional errors, and tail risk. Evaluate operational outcomes through the same controller to trace how prediction quality becomes action. Separate extreme-cold, extreme-hot, and near-neutral events when selecting training costs and control thresholds.


[![Reading prediction contributions globally and locally](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-10.png)](assets/figures/alliesthesia-aiml-intermittent-cooling-2026-fig-10.png)

**Reading prediction contributions globally and locally.** Decision paths, a heatmap, waterfall plots and force plots retain contribution directions and accumulated predictions. Model attribution, subjective scales and controlled intervention effects each have their corresponding evaluation protocol.

Figure 10 · Tongwen Wang et al. · [Paper](https://www.mdpi.com/2076-3298/13/3/147) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Predictive explanations and intervention effects.** The [multi-season classroom model](https://doi.org/10.1016/j.enbuild.2026.118138) uses SHAP to describe contributions of outdoor conditions to predictions. An indoor-adaptation causal graph estimates exposure effects under specified identification assumptions. These outputs describe information used by the predictor and the effects of candidate interventions.

  Fix time scale, exposure definition, and target population; evaluate prediction error and intervention estimates separately, then test candidate mechanisms through controlled environmental changes. Report SET intervals using their integrated thermal-environment definition, alongside air temperature, radiation, and air speed to describe implementation conditions.

[![Read model performance through validation design](assets/figures/wearable-sensing-actuation-review-2026-fig-12.png)](assets/figures/wearable-sensing-actuation-review-2026-fig-12.png)

**Read model performance through validation design.** Study design, analytical choices and reporting shape performance interpretation, motivating checks of population composition, cross-person validation and uncertainty.

Figure 12 · Yorgos Spanodimitriou et al. · [Paper](https://doi.org/10.3390/s26175640) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Papers

### Reviews

- **[2026-12-01] [Causal inference in indoor thermal comfort research: a scoping review of methods, causal evidence, and reporting](https://doi.org/10.1016/j.buildenv.2026.115323)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115323)

  Uses PRISMA-ScR to map interventions, outcomes, causal designs, bias control, and reporting.

- **[2026-09-04] [Wearable Sensing for Personal Thermal Comfort in the Built Environment: A Systematic Review of the Gap from Sensing to Actuation](https://doi.org/10.3390/s26175640)** · *Sensors*

  [Paper](https://doi.org/10.3390/s26175640)

  Organizes sensing, integration, prediction, and execution; fifty-two studies build predictors, five reach building actuation, and three close a wearable-feedback loop.

- **[2026-08-04] [Personalized or pragmatic? A critical review of machine learning and metric-based models for indoor thermal comfort estimation](https://doi.org/10.1016/j.buildenv.2026.115080)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115080)

  Compares personal machine learning and PMV-type approaches through data requirements, sensing, interpretability, scale, and centralized HVAC capabilities.

- **[2026-07-01] [Applications and challenges of machine learning in urban thermal environment: A systematic review](https://doi.org/10.1016/j.scs.2026.107400)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107400)

  Screens 3,299 retrieved publications into 493 studies using PRISMA, organizing prediction, simulation, morphology, vulnerability, and comfort tasks.

- **[2026-04-01] [Hybrid Reinforcement Learning for occupant-centric building control: A review and deployment framework for co-optimizing energy, comfort, and indoor air quality](https://doi.org/10.1016/j.apenergy.2026.127392)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127392)

  Organizes states, actions, rewards, and data collection for system- and occupant-centered control, proposing a co-adaptation deployment framework.

- **[2026-02-15] [Real-world implementation of personal thermal comfort models in building thermal systems control: A systematic review](https://doi.org/10.1016/j.buildenv.2025.114187)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114187)

  Compares inputs, control logic, comfort and energy outcomes, including time-sharing between HVAC and personal systems.

- **[2026-01-15] [Physiological-based personal thermal comfort models: A review of sensing systems, data preprocessing, and modeling approaches](https://doi.org/10.1016/j.enbuild.2025.116690)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116690)

  Organizes sensor systems, preprocessing, and model construction, distinguishing measurement error from physiological–subjective time lag.

- **[2026-01-01] [Thermal comfort assessment based on occupants’ action recognition using computer vision - A review](https://doi.org/10.1016/j.buildenv.2025.113809)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113809)

  Organizes acquisition, adaptive behavior recognition, behavior-to-comfort mapping, and HVAC interfaces, including multimodal and lightweight approaches.

- **[2025-12] [Developing a taxonomy for vision-based personal thermal comfort: A guiding systematic review for detection, prediction, and control](https://doi.org/10.1016/j.enbuild.2025.116408)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116408)

  Connects visual acquisition and detection with subjective prediction and building actions.

- **[2025-11-19] [Localized thermal control for global impact: A meta-analytical review of thermal comfort and energy performance of personal comfort systems](https://doi.org/10.1016/j.apenergy.2025.127051)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127051)

  Synthesizes sensation, overall comfort, and temperature-threshold effects and introduces a comfort-temperature-shift coefficient.

- **[2025-09-01] [Evaluating Personal Comfort Systems Performance – A Design of Experiments based Review](https://doi.org/10.1016/j.buildenv.2025.113415)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113415)

  Organizes PCS evaluation through planning, execution, and analysis, covering local effects, subjective/physiological responses, and thermal pleasure.

- **[2025-06-01] [Progress in data-driven thermal comfort analysis and modeling](https://doi.org/10.1016/j.enbuild.2025.115599)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.115599)

  Organizes environmental and human inputs, subjective outputs, algorithms, data origins, and evaluation measures.

- **[2023-07-01] [Off-the-shelf wearable sensing devices for personalized thermal comfort models: A systematic review on their use in scientific research](https://doi.org/10.1016/j.jobe.2023.106379)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2023.106379)

  Separates physiological association, predictive validation, data collection, and HVAC control uses of commercial wearables.

- **[2023-07] [Human physiology for personal thermal comfort-based HVAC control – A review](https://doi.org/10.1016/j.buildenv.2023.110418)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2023.110418)

  Examines physiological sensing, person-specific comfort, and automatic HVAC applications with attention to body site and context.


[![Reporting subjective tasks alongside label granularity](assets/figures/physiology-hvac-control-review-2023-fig-08.png)](assets/figures/physiology-hvac-control-review-2023-fig-08.png)

**Reporting subjective tasks alongside label granularity.** Thermal satisfaction, sensation, comfort and preference are grouped by scale granularity, with n counting model samples. Retain task names, category definitions and group sizes to organize explicit cross-study comparisons.

Figure 8 · Dragos-Ioan Bogatu et al. · [Paper](https://doi.org/10.1016/j.buildenv.2023.110418) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2023-01-15] [Personal thermal comfort models based on physiological measurements – A design of experiments based review](https://doi.org/10.1016/j.buildenv.2022.109919)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2022.109919)

  Uses an experimental-design framework to organize planning, order, stimuli, and measurement variables.

- **[2022-06] [Data-driven personal thermal comfort prediction: A literature review](https://doi.org/10.1016/j.rser.2022.112357)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2022.112357)

  Organizes experimental design, collection, modeling, within-person differences, between-person differences, and online adaptation.

- **[2022-01] [A systematic review of personal thermal comfort models](https://doi.org/10.1016/j.buildenv.2021.108502)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108502)

  Compares collection procedures, people, climates, inputs, outputs, algorithms, metrics, and applications.

- **[2019-04-01] [Human-in-the-loop HVAC operations: A quantitative review on occupancy, comfort, and energy-efficiency dimensions](https://doi.org/10.1016/j.apenergy.2019.01.070)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2019.01.070)

  Organizes occupancy/comfort modalities, building types, measurement technology, sensing performance, and HVAC operation in a five-layer taxonomy.

- **[2018-03] [Personal comfort models – A new paradigm in thermal comfort for occupant-centric environmental control](https://doi.org/10.1016/j.buildenv.2018.01.023)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2018.01.023)

  Organizes individual feedback, IoT sensing, machine learning, continued adaptation, and control integration around the person as the modeling unit.

- **[2012-04] [Outdoor thermal comfort and outdoor activities: A review of research in the past decade](https://doi.org/10.1016/j.cities.2011.08.006)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2011.08.006)

  Connects outdoor perception, activity, spatial use, climate, and planning-oriented assessment methods.

- **[1973-10] [Assessment of man's thermal comfort in practice](https://doi.org/10.1136/oem.30.4.313)** · *British Journal of Industrial Medicine*

  [Paper](https://doi.org/10.1136/oem.30.4.313)

  Summarizes physiological and environmental comfort conditions through practical diagrams and applications.

### Theory and field observations

- **[2026-12-01] [Elderly thermal sensation: Determination of the optimal measurement method and establishment of a CatBoost-HHO prediction model](https://doi.org/10.1016/j.buildenv.2026.115325)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115325)

  Compares scales with partial-least-squares associations and HHO-tuned CatBoost prediction.

  Record ranges and conversion rules for the seven-point, VAS and color-temperature scales alongside errors. Fix person splits and HHO search budgets; compare scale repeatability, objective-variable associations and CatBoost prediction, with calibration by age and individual response.

- **[2026-11-01] [Development of an indoor adaptive thermal comfort model using the causal diagram method](https://doi.org/10.1016/j.enbuild.2026.118097)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118097)

  Uses a causal graph and simplified identification problem to examine indoor exposure in adaptation and construct an adaptive model.

  Specify indoor exposure, confounders and time scale before comparing graph simplification and model fit. Retain 19–28°C in SET units; split by building and climate and report effect sensitivity, prediction error and translation from SET into operational conditions.

- **[2026-11-01] [Climatic, environmental and personal determinants of thermal sensation in naturally-ventilated classrooms: Evidence from a multi-season field study using explainable machine learning](https://doi.org/10.1016/j.enbuild.2026.118138)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118138)

  Compares neutral/comfort ranges and uses XGBoost–SHAP for climatic, environmental, and personal predictors.

  Separate 1,605 field records from participant counts. Hold out seasons, people and classrooms; report TSV error, neutral/acceptable ranges and SHAP predictive attribution, with confounders and input ranges recorded for climate-exposure analyses.

- **[2026-09-22] [Analysis of trade-offs in urban heat mitigation using a Bayesian Optimization framework for an urban canopy layer model](https://arxiv.org/abs/2609.25953)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.25953) · [PDF](https://arxiv.org/pdf/2609.25953) · [Code](https://github.com/Rebwalter/ReSpaceInteraction)

  UT&C connects with Gaussian processes, expected improvement and augmented Tchebycheff scalarization to optimize peak air temperature, post-hot-day nighttime minimum and peak UTCI. Pareto surfaces link heat storage, shading and evapotranspiration.

- **[2026-09-01] [Mixed-effects and clustering approaches to thermal comfort in Indian university buildings](https://doi.org/10.1016/j.buildenv.2026.114958)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114958)

  Linear mixed-effects models separate building/session variation. PCA organizes thermal load, air movement and humidity perceptions, and K-means identifies three session-level profiles.

- **[2026-08-15] [A dynamic thermal comfort model for energy flexibility in buildings with open-source implementation](https://doi.org/10.1016/j.buildenv.2026.114840)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114840)

  Extends SET dynamically through thermoregulation and examines ramp, step, and periodic temperature exposures.

- **[2026-07-28] [From Heat Stress to Perception: Interpretable Data-Driven Models of Human Thermal Sensation](https://arxiv.org/abs/2607.25850)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.25850) · [PDF](https://arxiv.org/pdf/2607.25850)

  PCE surrogates enable Sobol decomposition, while an MLP classifies five sensation levels. Shared meteorological inputs compare drivers and interactions of PET, SET, UTCI and reported votes.

- **[2026-06] [A dual-path model for predicting local thermal sensation of the elderly in cold environments: integrating thermal history and cold load](https://doi.org/10.1016/j.enbuild.2026.117428)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117428)

  Builds nonlinear cooling and rewarming pathways using thermal history and cooling load.

- **[2026-05-25] [Is there short-term adaptation to repeated thermal stress relief and pleasure? First insights from an experimental study](https://doi.org/10.1016/j.buildenv.2026.114794)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114794)

  Bayesian analysis relates thermal-stress reduction, repetition and personal control to sensation, pleasure, relief, hand temperature and heart-rate variability.

  Sixty participants undergo eight 15-minute stress/relief sequences, four with lower and four with higher control. Sequences are repeated measurements within the experiment. Retain person/sequence hierarchy and cross relief magnitude, rhythm and control. Model sensation, pleasure and relief separately, recording subsequent choices and adaptive-control preferences.

- **[2026-05-15] [A thermal history-incorporated RWI model for dynamic thermal comfort in transportation-commercial integrated continuous underground spaces](https://doi.org/10.1016/j.buildenv.2026.114494)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114494)

  Tracked environments, metabolism and sensation inform a history index based on adjacent-location temperature changes and cumulative same-direction transitions, producing a corrected RWI-TEH model.

  Field trajectories combine temperature, relative-air-speed and humidity changes. Theoretical, empirical and history corrections form successive models. Split participants and complete routes; hold current conditions fixed while adding prior changes, durations and transition counts. Evaluate TSV error, turning-point delay and route transfer.

- **[2026-05-01] [Thermal comfort on the move: Understanding thermal alliesthesia on urban walking routes](https://doi.org/10.1016/j.buildenv.2026.114434)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114434)

  Body heat storage represents accumulated thermal state across transitions; regime-dependent relationships with comfort votes connect temporal order and spatial microclimates.

  The study involves 51 participants across three seasons. Heat storage is expressed inW/m², with comfort votes linked to current weather and prior exposure. Fix waypoint conditions and vary order and dwell time. Hold out people and seasons, recording heat-storage trajectories, pleasure/comfort peaks, recovery and route acceptance.

- **[2026-03-27] [A Thermal Comfort Index for Healthy Indoor Environments: An Interpretable, Simulation-Based Mixture-of-Experts Model](https://doi.org/10.1155/ina/3317919)** · *Indoor Air*

  [Paper](https://doi.org/10.1155/ina/3317919)

  A neutrality-offset gate blends shape-constrained additive experts. Whole-body drivers, local nonuniformity and exposure dynamics produce a bounded score and three classes.

- **[2026-03-01] [Quantifying the consistency and informativity of thermal sensation votes for comfort-driven building control](https://doi.org/10.1016/j.buildenv.2025.114170)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114170)

  Preference votes represent desired adjustment direction. Jensen–Shannon distance compares sensation/preference temperature distributions, and logic-aware information gain compares three- and seven-point scales.

- **[2026-02-15] [Spatiotemporal prediction of thermal comfort in open-plan offices: A data-efficient framework integrating machine learning and modified PMVst model](https://doi.org/10.1016/j.buildenv.2025.114167)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114167)

  Combines environmental time-series forecasts, sparse spatial interpolation, and a modified PMVst index.

  Year-round data from one Wuhan open-plan office support time forecasting and spatial interpolation. Environmental R2, sensation classification and PMVst error are reported separately. Position-, time- and person-held-out tests provide complementary comparisons.

- **[2025-11-01] [Physics-Informed Neural Networks for robust thermal comfort prediction: Overcoming data quality limitations through physiological constraints](https://doi.org/10.1016/j.buildenv.2025.113588)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113588)

  Uses Gagge/JOS-3 outputs such as core/skin temperatures and wettedness with TSV, adding energy-balance and range constraints.

- **[2021-01] [Thermoregulation model JOS-3 with new open source code](https://doi.org/10.1016/j.enbuild.2020.110575)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2020.110575) · [Code](https://github.com/TanabeLab/JOS-3)

  Simulates skin/core temperature and sweating across seventeen body segments with nonuniform and transient boundary conditions.

- **[2020-07] [pythermalcomfort: A Python package for thermal comfort research](https://doi.org/10.1016/j.softx.2020.100578)** · *SoftwareX*

  [Paper](https://doi.org/10.1016/j.softx.2020.100578) · [Project](https://pythermalcomfort.readthedocs.io/) · [Code](https://github.com/pythermalcomfort/pythermalcomfort)

  Implements thermal comfort indices and related physical quantities to support reproducible baseline calculations.

  Use the 2020 software paper as a version anchor and record library version, function, standard options and input units. Cross-check PMV/PPD, adaptive indices and reference cases under shared environmental/person parameters, testing boundary inputs, numerical agreement and batch cost.

- **[2020-05] [Dimension analysis of subjective thermal comfort metrics based on ASHRAE Global Thermal Comfort Database using machine learning](https://doi.org/10.1016/j.jobe.2019.101120)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2019.101120) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  Uses PCA and logistic/SVM models to study multiple dimensions of thermal experience and predict acceptability or preference from existing subjective votes.

- **[2019-04-15] [Analysis of the accuracy on PMV – PPD model using the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.buildenv.2019.01.055)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.01.055)

  Evaluates traditional thermal sensation and dissatisfaction predictions against field data.

- **[2018-09] [Development of the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.buildenv.2018.06.022)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2018.06.022) · [Code](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  Combines measured indoor environmental conditions with contemporaneous subjective thermal votes and contextual fields.

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments: Part I: Local sensation of individual body parts](https://doi.org/10.1016/j.buildenv.2009.06.018)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.018)

  Models local sensation from local and mean skin temperatures and dynamic physiological changes.

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments, part II: Local comfort of individual body parts](https://doi.org/10.1016/j.buildenv.2009.06.015)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.015)

  Maps local sensation and whole-body thermal state into local comfort, representing body-site asymmetry in warm/cold response.

- **[2010-02] [Thermal sensation and comfort models for non-uniform and transient environments, part III: Whole-body sensation and comfort](https://doi.org/10.1016/j.buildenv.2009.06.020)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2009.06.020)

  Aggregates local responses using patterns of consistent/opposing sensations and different steady/transient or controllable conditions.

- **[1998] [Developing an adaptive model of thermal comfort and preference](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/)** · *ASHRAE Transactions*

  [Paper](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) · [Project](https://cbe.berkeley.edu/research/adaptive-comfort-model/)

  Develops an adaptive framework connecting thermal history, contextual expectations, preference, and opportunities for environmental adjustment.

### Personal models and adaptation

- **[2026-12] [Explainable machine learning for thermal comfort modelling in warm-humid mixed-mode buildings](https://doi.org/10.1016/j.enbuild.2026.118298)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118298)

  Uses compact explainable models for TSV and TPV under intermittent split AC, fans, and natural ventilation.

  Treat TSV and TPV as separate targets across intermittent air conditioning, fans and natural ventilation. Share features and tuning budgets across compact/full inputs, then use person, date and building holdouts to evaluate transfer and attribution stability.

- **[2026-11-15] [Scenario-aware thermal discomfort assessment across heterogeneous building operation modes: Evidence from the ASHRAE Global Thermal Comfort Database II](https://doi.org/10.1016/j.scs.2026.108061)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108061) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  Combines LightGBM, an MLP, and logistic regression with operation mode, climate, season, and building type; preprocessing and calibration stay inside training folds.

  The 20,078 records use five-fold building-grouped evaluation. Balanced accuracy is 0.695 with building holdout and 0.540 with strict geographical holdout. Calibration, thresholds and model selection use training folds; operation mode and geography provide separate transfer axes.

- **[2026-11-01] [Transient thermal sensation of pedestrians at sun-shade boundaries: response patterns, predictive factors, and process modeling](https://doi.org/10.1016/j.buildenv.2026.115169)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115169)

  Identifies three response patterns for bidirectional sun/shade transitions and reconstructs trajectories from amplitude, settling time, and steady response.

  Thirty people and 200 person-trials support three response patterns; 0.79/0.69 refer to participant-grouped pattern classification. Separate sun-to-shade and reverse transitions, evaluating patterns, sensation amplitude, settling time and full TSV trajectories with person and season holdouts.

- **[2026-10-01] [Addressing data sparsity in thermal comfort evaluation: A dynamic constraint relaxation framework using large language models](https://doi.org/10.1016/j.buildenv.2026.115106)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115106) · [Dataset](https://github.com/CenterForTheBuiltEnvironment/ashrae-db-II)

  Agentic retrieval converts language or software requests into queries, relaxes constraints dynamically, and computes cohort TSV probability distributions.

- **[2026-10] [A dynamic adaptive multi-source aggregated transfer learning framework for individual thermal comfort prediction](https://doi.org/10.1016/j.applthermaleng.2026.133350)** · *Applied Thermal Engineering*

  [Paper](https://doi.org/10.1016/j.applthermaleng.2026.133350)

  TCMLPMixer models factor interactions, selects similar transfer sources and adapts fine-tuning to target data availability. Behavior-derived pseudo-labels support online updates.

  With matched modalities and comparable model size, accuracy improves by 7.40 percentage points over DNN and by 4.82 points over DNN transfer with limited target data. Target-domain online accuracy progresses from 79.63% to 92.57% under the reported evaluation. Split by person and date. Match feedback budgets while ablating source selection, interaction modeling and pseudo-labels; use independently collected votes to assess calibration and cumulative errors.

- **[2026-08-19] [From Thermal Preference Prediction to Adaptive Thermal Intervention: A Reinforcement Learning Approach Using Physiological and Environmental Sensing](https://arxiv.org/abs/2608.20423)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.20423) · [PDF](https://arxiv.org/pdf/2608.20423)

  Participant-specific Comfort Oracles predict cooler, unchanged and warmer preferences, then contextual bandits, Q-learning and DQN compare intervention magnitude and stability.

- **[2026-07] [Thermal comfort prediction with limited local data utilizing heterogeneous external sources via federated learning](https://doi.org/10.1016/j.jobe.2026.117022)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117022)

  FedEL evaluates client updates with target-host data and aggregates updates according to their host-specific predictive utility.

  The host evaluates external updates using its own data. Comparisons can fix host labels, client composition and communication rounds, then report local models, collaborative models and new-person or new-building tests separately.

- **[2026-07] [Prediction of the elderly's occupancy pattern and dynamic thermal sensation in nursing home – A case in Chongqing](https://doi.org/10.1016/j.jobe.2026.117019)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117019) · [Project](https://discovery.ucl.ac.uk/id/eprint/10229685/)

  Uses a Markov occupancy model and environmental, physiological, behavioral, and spatiotemporal features for thermal sensation.

  Winter and summer surveys each include 16 people, with participant overlap recorded separately. Occupancy Markov chains and sensation prediction receive distinct evaluations. Training-fold resampling precedes season and room transfer tests.

- **[2026-06-25] [A machine learning approach for predicting thermal and visual comfort in naturally ventilated hospital buildings in rural regions](https://doi.org/10.1016/j.buildenv.2026.114663)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114663)

  Compares six learning families for separate thermal and visual outputs in a naturally ventilated hospital.

  A naturally ventilated rural hospital in Bangladesh provides 529 field responses. Thermal and visual comfort receive separate models and metrics. Person/date grouping and training-only feature selection and tuning support comparisons.

- **[2026-06-15] [Deciphering thermal sensation under winter demand response: Physiological-psychological drivers and prediction models](https://doi.org/10.1016/j.enbuild.2026.117461)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117461)

  Examines steady, preheating, holding, and cooling phases, using LASSO-selected history and random forests for TSV.

  The 42-person experiment separates steady, preheating, holding and cooling phases, with holding temperatures of 25–29°C. Matched temperature trajectories support 1/3/5-minute history comparisons through phase-specific error, recovery and person-level differences.

- **[2026-06-01] [Personalized thermal comfort elicitation for human-centric building environments with low-cognitive-load conversational AI](https://doi.org/10.1016/j.buildenv.2026.114586)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114586)

  LTPref-BOUNCE combines language agents, active questions, and Bayesian uncertainty reduction to infer neutral temperature and sensitivity.

  The 1,680 simulations and controlled experiment with 15 people are reported separately. Approximately four-round convergence concerns simulated elicitation. Fixed interaction and feedback budgets support joint evaluation of neutral temperature, sensitivity, uncertainty and user effort.

- **[2026-06] [Thermal comfort model for exercisers that uses Machine learning with integrated Bayesian optimization and SHAP: A case study of badminton players](https://doi.org/10.1016/j.enbuild.2026.117373)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117373)

  Compares Bayesian-tuned classifiers for sensation and comfort and uses SHAP to examine activity-context inputs.

  Record the availability of pre/post-activity feedback at prediction time and fix Bayesian tuning budgets. Evaluate sensation and comfort separately under ten-fold, person and venue splits, comparing feedback-assisted and environmental/activity inputs by accuracy and user effort.

- **[2026-05-01] [A data-driven comparison of thermal comfort in underground and aboveground residential spaces in a hot and semi-humid climate](https://doi.org/10.1016/j.enbuild.2026.117242)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117242)

  Four field datasets cross summer/winter and underground/aboveground spaces. Optuna tunes six model families, with five-fold stratified cross-validation for sensation classification and class imbalance.

  Reported summer accuracy is approximately 0.89 aboveground and 0.69 in Shavadan; winter aboveground results are around 0.75–0.77. Response distributions and minority-class outcomes remain scenario-specific. Match class counts and search budgets across within-context CV,cross-space and cross-season transfer;report Macro-F1,calibration,class recall and physical temperature stability.

- **[2026-04-01] [Thermal comfort prediction under summer overheating conditions in naturally ventilated residential buildings in cold regions: A long-term tracking study](https://doi.org/10.1016/j.jobe.2026.115981)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115981)

  Compares aPMV and eight learning approaches with long-term environmental/questionnaire data, including outdoor-temperature inputs.

  Twenty-four residences provide 7,926 summer tracking records. Residents, dwellings and votes can be counted separately. Objective overheating exposure and subjective responses support complementary evaluation with dwelling holdout and forward-time tests.

- **[2026-04] [Integrating LDA clustering and autoencoder-based transfer learning for thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114325)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114325)

  Uses LDA-based latent grouping and an autoencoder trained on public data to supply transferable features for individual sensation classifiers.

  LDA grouping, autoencoder representations and personal adaptation each specify fitting data and target feedback. A fixed target-label budget supports comparisons of public representations, related-source selection and personal updates, followed by person- and time-held-out tests.

- **[2026-04] [Conversational preference learning for personalized thermal comfort control with a lightweight large language model](https://doi.org/10.1016/j.enbuild.2026.117181)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117181)

  Fine-tunes Gemma-2-2B with LoRA to map feedback histories and language to preferred target temperature.

  Use separate denominators for 450 original and 411 retained trajectories, reporting target-temperature error alongside completion over four interaction turns. Hold out people and dates and track persistent discomfort, log completeness, feedback turns and target-temperature calibration.

- **[2026-03-15] [Understanding how data preprocessing pipelines affect machine learning models on feature-rich thermal comfort prediction](https://doi.org/10.1016/j.jobe.2026.115771)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115771)

  Compares 672 preprocessing configurations across RF, XGBoost, SVM, and ANN, varying balancing, scaling, dimensionality reduction, and order.

  One summer kitchen dataset includes 12 adults; the 672 configurations constitute a preprocessing search. Balancing, scaling, reduction and their order can be selected within training folds, retaining an independent test and model-specific sensitivity analysis.

- **[2026-03-01] [Enhancing cross-individual generalizability of thermal sensation prediction in dynamic environments: integrating physiological, emotional, and environmental features](https://doi.org/10.1016/j.buildenv.2026.114210)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114210)

  Combines physiology, emotion, and environment with temperature-change direction for personal and unfamiliar-person models, examining smaller feature sets.

  Personal and unfamiliar-person models are evaluated separately. Emotion, physiology and temperature-change direction form distinct input groups. Recording the timing and cost of emotional feedback supports person-held-out tests and modality ablations.

- **[2026-02-15] [Limitations of widely used machine learning algorithms for modeling personal thermal preferences](https://doi.org/10.1016/j.enbuild.2025.116889)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116889)

  Compares ten common algorithms and ComfortGPT for unseen environmental ranges, preference drift, and limited-data setpoint prediction.

- **[2026-02-15] [On-site measurement and machine learning prediction of age-specific outdoor thermal and humidity comfort in urban microclimates in summer](https://doi.org/10.1016/j.buildenv.2026.114199)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114199)

  Combines environment, physiology, and votes with Bayesian tuning and class resampling for age-group thermal comfort and humidity sensation.

  A 12-person, 12-day experiment includes six younger and six older participants. Thermal-comfort and humidity-sensation records are counted separately. Matched weather/activity conditions support person/date holdout with age-group errors and uncertainty.

- **[2026-02-01] [Modeling and prediction of thermal comfort in outpatient hospital settings based on multimodal field-measured data](https://doi.org/10.1016/j.enbuild.2025.116794)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116794)

  Uses CNN–LSTM–MAML with 11,088 valid records for short-horizon prediction and reduced-input comparisons.

  Three months of waiting-area data contain 11,088 valid records, with a 30-minute prediction horizon. Person/date grouping and explicit input availability support separate evaluation of meta-learning adaptation and reduced sensor inputs.

- **[2026-02-01] [Exploring the main and interaction effects of key factors on bedroom thermal perception using an interpretable machine learning approach](https://doi.org/10.1016/j.enbuild.2025.116780)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116780)

  RuleFit learns bedroom thermal perception. H-statistics and ALE describe main/interaction effects of temperature, humidity, air movement, clothing and metabolism across feature combinations.

  The source database contains 41977 records from 49 cities and five climate zones; modeling uses a cleaned bedroom subset. Two- and three-factor interactions are compared; archive size and usable-bedroom sample count remain distinct. Hold out residents,cities and seasons with fixed features/search budgets across additive,RuleFit and explicit-interaction models.Report errors and interaction stability for frequent and rare combinations.

- **[2026-01-15] [Advancing thermal and humidity comfort assessment in hot-humid climates in summer through machine learning](https://doi.org/10.1016/j.buildenv.2025.113947)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113947)

  Models TSV and HSV separately under natural ventilation and air conditioning, using feature ablations and MLP transfer.

  Report sensation and humidity-sensation scales, error rates and class distributions separately. Share summer field samples across natural-ventilation and air-conditioned input combinations, then hold out people, buildings and regions to assess target-label budgets for MLP transfer.

- **[2026-01-15] [Dynamic thermal sensation model during speaking behaviours of occupants using machine learning](https://doi.org/10.1016/j.enbuild.2025.116702)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116702)

  Compares models for silence, presenting, and conversation, testing explicit activity input and cross-behavior transfer.

  Separate DRF accuracy of 79% in silence, 43% in presentation and 45.3% in conversation. Cross person holdout with behavior transfer, fix physiological/environmental inputs and evaluate activity recognition and the contribution of explicit activity labels separately.

- **[2026-01] [Multi-source domain adaptation for personalized thermal comfort prediction using wearable sensors](https://doi.org/10.1016/j.enbuild.2025.116718)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116718)

  SMAT extracts CNN–LSTM features and uses LMMD to select and align similar source participants using unlabeled target-person observations.

  Adaptation uses unlabeled target-person data. Unlabeled duration, source-person selection and update cost can be recorded separately. Matched target trajectories support comparisons of source models, selective alignment and adaptation, with field and chamber evaluations kept distinct.

- **[2025-11-15] [Federated machine learning for indoor thermal comfort: Real-time zone-based personalization and HVAC control](https://doi.org/10.1016/j.jobe.2025.114476)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114476)

  Uses gradient-boosting-based incremental personalization with TSV, clothing, metabolism, and environmental inputs; compares prediction, calibration, and hysteresis/rule actions.

- **[2025-10-27] [Enhancing thermal comfort in shared building spaces: A group thermal preference framework and optimization strategies](https://doi.org/10.1016/j.buildenv.2025.113906)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113906)

  Optimal temperature, sensitivity and maximum satisfaction characterize groups. Stochastic compositions vary group size and preference diversity; SAR evaluates outcomes relative to group-achievable satisfaction.

- **[2024-07-03] [Data-efficient comfort modeling: Active transfer learning for predicting personal thermal comfort using limited data](https://doi.org/10.1016/j.enbuild.2024.114507)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2024.114507) · [Code](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL) · [Dataset](https://github.com/ideas-lab-nus/ComfortPredict-ActiveTL/tree/main/data)

  Combines CNN–LSTM transfer with committee disagreement to request informative target feedback for preference, acceptability, and air movement.

- **[2022-11-25] [Personal comfort models based on a 6‐month experiment using environmental parameters and data from wearables](https://doi.org/10.1111/ina.13160)** · *Indoor Air*

  [Paper](https://doi.org/10.1111/ina.13160) · [Code](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study) · [Dataset](https://github.com/FedericoTartarini/dorn-longitudinal-tc-study)

  Collects environmental signals, wearables, and momentary questionnaires, comparing seven model families and feedback learning curves.

- **[2022-01] [Prediction of individual thermal comfort based on ensemble transfer learning method using wearable and environmental sensors](https://doi.org/10.1016/j.buildenv.2021.108492)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108492)

  Transfers an ensemble of pretrained CNN–SVM models using wearable and environmental inputs.

- **[2020-08] [A machine learning approach to predict outdoor thermal comfort using local skin temperatures](https://doi.org/10.1016/j.scs.2020.102216)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2020.102216)

  HMOTSP uses SVMs with local skin temperature and heat-load inputs, comparing individual and paired body-site measurements.

- **[2019-07-18] [Personal thermal comfort models with wearable sensors](https://doi.org/10.1016/j.buildenv.2019.106281)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.106281)

  Collects skin temperature, heart rate, environmental signals, and feedback; compares personal models and sensor/feedback choices.

- **[2018-02] [Personal comfort models: Predicting individuals' thermal preference using occupant heating and cooling behavior and machine learning](https://doi.org/10.1016/j.buildenv.2017.12.011)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2017.12.011)

  Uses personal comfort-system heating/cooling behavior and field data to compare six algorithm families for person-specific thermal preference.

### Visual and physiological sensing

- **[2026-12-01] [A graph attention-based framework for explainable thermal comfort prediction using infrared facial landmarks](https://doi.org/10.1016/j.buildenv.2026.115349)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115349)

  Extracts landmarks from grayscale thermograms, forms an anatomical graph, and combines regional temperature differences, pose, and global features with a multi-head GAT.

  Mixed-sample accuracy of 0.97 and person-held-out accuracy of 0.69 correspond to different splits. Matched people and frames allow separate detection, landmark and classification evaluations, alongside end-to-end pipeline performance.

- **[2026-11-01] [A physics-guided hybrid model for core body temperature estimation: Thermoregulation model with residual learning](https://doi.org/10.1016/j.eswa.2026.133001)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.133001)

  Uses heart rate and head skin temperature with an explicit two-node thermoregulation model and a lightweight neural residual; tests heart-rate noise.

- **[2026-10-07] [A virtual reality study on the influence of indoor visual quality on thermal comfort perception](https://doi.org/10.1016/j.buildenv.2026.115372)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115372)

  Base, Cozy and Industrial versions of one office are compared through sensation, global comfort and preferences, alongside skin temperature and heart rate.

  Thirty participants experience three 15-minute scenarios at 17°C and 50% RH, with subjective responses every five minutes and separately specified visual/physical conditions. Balance scenario order and hold out participants; model visual quality, exposure time and preceding scenario jointly. Evaluate subjective effects, physiological responses and cross-scenario calibration separately.

- **[2026-10-01] [Multimodal fusion-based dynamic thermal comfort prediction for cross-subject generalization](https://doi.org/10.1016/j.buildenv.2026.115092)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115092)

  Combines whole-body infrared images with ambient temperature and compares feature/fusion mechanisms including CBAM and FiLM.

  The 2,005 paired samples come from winter dynamic chamber experiments. Person-held-out comparisons can fix step and ramp trajectories, separate image representations, environmental inputs and fusion modules, and test season, camera and setting transfer independently.

- **[2026-10-01] [Real-time thermal comfort monitoring guided by public participation: An adaptive robot system](https://doi.org/10.1016/j.buildenv.2026.115022)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115022)

  Anti-interference perception, identity tracking, multimodal features, LLM semantic checks and online feedback form a robotic monitoring chain. Personal bias, temporal weighting and sliding windows support adaptation.

  The deployment collects 1557 valid sensation votes, 39181 environmental samples and over 10.5 million processed frames. Decorative/composite-interference mAP is 0.87/0.82; identity switches fall from 112 to 32. Weekday/weekend accuracy within ±0.5 TSV is 88.4%/89.8%. Hold out dates and identities. Match feedback budgets across perception, identity repair and online updates; report frame coverage, mismatches, vote prediction and correction costs.

- **[2026-09] [Subject-specific baseline correction for multimodal physiological sensing: Revealing distinct physiological associations of thermal sensation, comfort, and preference](https://doi.org/10.1016/j.buildenv.2026.114914)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114914)

  Uses EEG, ECG, and EDA changes relative to a person's neutral resting baseline to study TSV, TCV, and TPV associations.

  Twenty-four participants are measured at five temperatures spanning 15–27°C. Personal neutral-rest baselines define delta features. TSV, TCV and TPV receive separate analyses, with baseline acquisition time and new-person calibration included in comparison budgets.

- **[2026-06-01] [Personalized thermal comfort prediction using occupant features from video recordings](https://doi.org/10.1016/j.buildenv.2026.114321)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114321)

  An LSTM combines RGB pose and clothing features with temperature and humidity for three-class TPV, reporting weighted F1 87.8% and AUC 0.92.

  A 90-minute winter experiment in one office includes 38 people and evaluates three-class thermal preference with LOSO. Reported weighted F1 is 87.8% and AUC is 0.92. Vote events, people, clothing recognition and pose extraction are tracked separately, alongside seasonal and building transfer.

- **[2026-06-01] [From facial expressions to thermal sensation: POMS-validated AI-based mood estimation driving psychology-adaptive HVAC control](https://doi.org/10.1016/j.enbuild.2026.117402)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117402)

  Estimates facial mood with deep learning, compares it with POMS questionnaires, and connects the estimate to psychological setpoint adjustment.

  Evaluate facial mood estimates, POMS agreement, sensation mapping and setpoint actions as successive stages. Fix weather, equipment and feedback budgets; report mood recognition, comfort votes, action frequency and measured electricity, with person/date adaptation tests.

- **[2026-06] [Non-invasive thermal sensation prediction using infrared thermography under fan-assisted air conditioning and natural ventilation](https://doi.org/10.1016/j.buildenv.2026.114599)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114599)

  Uses OpenPose landmarks and infrared skin temperatures to compare TSV prediction across operating modes and identify mode-dependent temperature regions.

  TSV is evaluated separately under air conditioning and natural ventilation, with salient skin-temperature regions varying by mode. Person- and time-grouped comparisons can jointly report keypoint extraction success, classification performance and measurement time. SHAP describes model attribution.

- **[2026-05-15] [Feature selection-based adaptive sensor deployment for indoor thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114510)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114510)

  Uses XGBoost, SHAP, and sensor-combination analysis to organize context-dependent fixed-sensor priorities and activation strategies.

  Complete-case filtering yields approximately 1,900 air-conditioned office samples; the reported 84.51% concerns this subset. With sensor positions fixed, activation combinations can be compared through sample coverage, acquisition cost and prediction performance.

- **[2026-04-01] [Visual determinants of outdoor thermal comfort: integrating explainable AI and perceptual assessments](https://doi.org/10.1016/j.buildenv.2026.114322)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114322)

  Uses visual models, maximum-clique selection, perceptual ratings, and random forests to analyze visual features and perceived warmth.

- **[2026-04] [Benchmarking zero-shot vision-language models against supervised learning for concurrent metabolic rate and clothing insulation estimation](https://doi.org/10.1016/j.buildenv.2026.114408)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114408)

  Compares supervised multitask models and zero-shot vision-language models on 2,250 synthetic videos with expert MET/CLO parameter labels, including inference latency.

- **[2026-03-23] [Developing a physiological-parameter-based thermal sensation model for warm-biased outdoor settings: Step-down phase of the dynamic part](https://doi.org/10.1016/j.buildenv.2026.114545)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114545) · [PDF](https://ira.lib.polyu.edu.hk/bitstream/10397/118861/1/1-s2.0-S0360132326003513-main.pdf)

  Local skin-temperature derivatives define strongly and weakly dynamic modes, with a joint sun–wind correction. The model connects local temperatures, overall sensation and multiple subjective scales during cooling.

  There are 142 participants (59 male, 83 female) and 700 survey conditions. Skin sensing covers 12 sites, while local TSV questions cover 11. Sensation, comfort, acceptability, pleasure and stay willingness remain separate. First online is March 23; the issue date is June 1. Hold out people and complete cooling events. Compare temperature level, derivatives and sun–wind corrections; report peaks, recovery and scale-specific changes over time, alongside warming events.

- **[2026-03] [Deep learning-based comparative evaluation of EEG, HRV, and EDA biomarkers for personal thermal comfort prediction](https://doi.org/10.1016/j.bspc.2025.108972)** · *Biomedical Signal Processing and Control*

  [Paper](https://doi.org/10.1016/j.bspc.2025.108972)

  Separate pipelines extract EEG spectra, HRV frequency features and EDA characteristics. Three modality-specific networks undergo Bayesian optimization before prediction and resource comparison.

  The HRV model reports F-measure 0.95, a 0.78 MB memory footprint and relative computational cost 0.89 against EEG. Modality, preprocessing, architecture and optimization budgets jointly define the comparison. Match participant splits and search budgets across modalities. Report acquisition time, burden, latency, calibration and Macro-F1, then quantify gains from combinations.

- **[2026-01] [A method of predicting dynamic thermal sensation for e-bike riders under fluctuating solar radiation in winter](https://doi.org/10.1016/j.buildenv.2025.113778)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113778)

  UTCI, environmental variables and skin-temperature rates support a dynamic sensation model across building shade, tree shade and sun, with PMV, DTS and Lai-model comparisons.

  Of 25 participants,18 support development and 7 validation. The roughly 1000 m route contains 250 m building shade,250 m tree shade and 500 m sun. Winter morning exposure, speed and relative wind define the conditions. Match routes and relative wind while crossing shade order and cycling speed.Hold out people and rides;ablate skin level,derivatives and environmental compensation,and score direction,peaks,recovery and TSV trajectories.

- **[2025-12-19] [Using facial expression to predict indoor thermal-acoustic comfort](https://doi.org/10.1016/j.buildenv.2025.114154)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114154) · [Project](https://discovery.ucl.ac.uk/id/eprint/10220248/)

  Uses facial action units and random forests to study seven-level comfort in combined acoustic and thermal conditions.

  The chamber uses six temperature settings and nine sound-pressure settings, with facial action units predicting seven-level thermal–acoustic comfort. Overall comfort, thermal sensation and acoustic comfort can be reported separately under person- and condition-held-out tests.

- **[2025-11] [Novel dynamic thermal comfort prediction in buildings with single-shot vision-based deep learning method and low-cost thermographic imaging](https://doi.org/10.1016/j.buildenv.2025.113549)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113549)

  DLPC learns predictive features directly from thermal images and reports within-person and cross-person evaluation against TSV, including a PMV comparison.

- **[2025-03-04] [Vision-based personal thermal comfort modeling under facial occlusion scenarios](https://doi.org/10.1016/j.enbuild.2025.115566)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.115566)

  YOLOv8 and FaceMesh identify occlusion and visible regions; aligned infrared temperatures feed random-forest subjective-response models.

- **[2024-12] [A generalized thermal comfort model using thermographic images and compact convolutional transformers: Towards scalable and adaptive occupant comfort optimization](https://doi.org/10.1016/j.buildenv.2024.112118)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2024.112118) · [Code](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model) · [Dataset](https://github.com/Gbouna/Generalized-Thermal-Comfort-Model)

  Uses CCT image features with leave-one-subject-out and leave-one-group-out tests for thermal sensation.

- **[2024-12] [Non-invasive vision-based personal comfort model using thermographic images and deep learning](https://doi.org/10.1016/j.autcon.2024.105811)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2024.105811) · [Code](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model) · [Dataset](https://github.com/Gbouna/Non-invasive-vision-based-personal-comfort-model)

  Learns features directly from upper-body thermograms and evaluates three-class and seven-class TSV targets.

- **[2020-09] [Thermal comfort measurement using thermal-depth images for robotic monitoring](https://doi.org/10.1016/j.patrec.2019.02.014)** · *Pattern Recognition Letters*

  [Paper](https://doi.org/10.1016/j.patrec.2019.02.014)

  Estimates clothing insulation and PMV from thermal-depth body observations, extending the earlier workshop route.

- **[2019-10] [Robust non-intrusive interpretation of occupant thermal comfort in built environments with low-cost networked thermal cameras](https://doi.org/10.1016/j.apenergy.2019.113336)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2019.113336) · [Project](https://pfbe.engin.umich.edu/socio-technical-systems/agentic-spaces)

  Combines low-cost thermal cameras and RGB-D sensing to estimate facial skin temperatures across varying distances and angles.

- **[2018-06-15] [Personalized thermal comfort inference using RGB video images for distributed HVAC control](https://doi.org/10.1016/j.apenergy.2018.02.049)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2018.02.049)

  Combines skin/face extraction and Eulerian video magnification to infer thermoregulatory changes from RGB facial signals.

- **[2018-02] [Towards unsupervised learning of thermal comfort using infrared thermography](https://doi.org/10.1016/j.apenergy.2017.11.021)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2017.11.021) · [Dataset](https://escholarship.org/uc/item/5xd3h77n)

  Uses a three-state HMM and discretized facial temperature sequences to infer cold discomfort, comfort, and warm discomfort from 457 votes.

  Ten people, four office days and 457 votes accompany four infrared point sensors mounted on eyeglass frames. Evaluate discomfort detection and three-state classification separately; fix emission/transition parameters before future-date or new-person tests and record calibration observations and prediction coverage.

- **[2017-10] [Use of Thermal Point Cloud for Thermal Comfort Measurement and Human Pose Estimation in Robotic Monitoring](https://doi.org/10.1109/iccvw.2017.168)** · *ICCV Workshops 2017 (ACVR)*

  [Paper](https://doi.org/10.1109/iccvw.2017.168)

  Fuses calibrated thermal and depth observations to localize the body, estimate clothing insulation, calculate PMV, and study pose recognition.

### Probabilistic and ordinal learning

- **[2026-05] [From seven points to probabilities: Ordinal learning for risk-aware thermal comfort prediction](https://doi.org/10.1016/j.buildenv.2026.114426)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114426)

  Uses cumulative-link ordinal learning to produce class probabilities, evaluating error distance, calibration, and cross-corpus behavior.

  Class probabilities, ordinal error distance and calibration are evaluated separately for seven-level TSV. Cross-corpus comparisons can fix training labels and class costs, select thresholds on an independent calibration set, and examine adjacent and distant errors.

- **[2026-04-01] [Development of a D-centred thermal comfort classification model based on the ASHRAE global thermal comfort database II: an Indian case study](https://doi.org/10.1016/j.buildenv.2026.114324)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114324)

  DC3 encodes sensation, preference and acceptability into 21 states centered on neutrality. Random forests combine environmental inputs and subjective feedback, retaining diagnostic and adjustment directions.

- **[2026-03-01] [Leveraging ordinal information to improve thermal comfort prediction with deep learning models](https://doi.org/10.1016/j.jobe.2026.115654)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115654) · [Code](https://github.com/kailaisun/Thermal-comfort-predict)

  Combines cumulative binary decomposition and cost-sensitive decisions across conventional ML, DNN, MLP, and Transformer models.

  The experimental set contains 1,954 records and 12 variables; the office subset contains 4,314 records and 13 variables. With fixed label encoding, comparisons can separate cumulative classification, class costs and probability calibration, reporting person-level errors and distant mistakes.

- **[2025-09-11] [A probabilistic framework for predicting spatiotemporal intensity and variability of outdoor thermal comfort](https://doi.org/10.1016/j.buildenv.2025.114102)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114102) · [PDF](https://arxiv.org/pdf/2509.09468v2)

  Ground weather and remote-sensing descriptors feed K-means, XGBoost and Monte Carlo procedures to predict PET intensity and standard deviation, with distributions supporting acceptable-period assessment.

### Environmental intervention and control

- **[2026-12-01] [Probabilistic lookahead HVAC control for thermal comfort](https://doi.org/10.1016/j.enbuild.2026.118273)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118273)

  A POMDP tracks latent thermal and occupant states through particle beliefs and POUCT planning. Greedy shares the action catalogue and reward; PID-PMV supplies a feedback baseline.

- **[2026-12] [Lower peaks, similar growth: Isolating the value and limits of artificial-intelligence-driven thermal sensation modeling for building-grid resilience under future climates](https://doi.org/10.1016/j.engappai.2026.116326)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.116326)

  Fixes supervisory logic across analytical PMV, LightGBM, and PINN–VAE branches, with a fixed-setpoint reference.

- **[2026-12] [Regulating thermal comfort via 2D and 3D urban morphology heterogeneity: Evidence from Beijing's local climate zones](https://doi.org/10.1016/j.cities.2026.107727)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2026.107727)

  Combines fourteen 2D/3D morphology descriptors with random forests and SHAP to model MTHI and zone-specific response patterns.

- **[2026-11-25] [Improving Building Energy Efficiency with an Indoor Environmental World Model and Counterfactual Adaptive Learning](https://arxiv.org/abs/2611.33764)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.33764) · [PDF](https://arxiv.org/pdf/2611.33764)

  An indoor world model predicts held-action thermal baselines and occupancy. BDQ scores branch-wise advantages against this baseline; Held-Action TD-λ connects delayed responses to learning, alongside action-smoothness regularization.

- **[2026-11-05] [Online Optimization for Controlling HVAC Systems](https://arxiv.org/abs/2611.07777)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.07777) · [PDF](https://arxiv.org/pdf/2611.07777)

  Economic MPC compares gradient descent with a custom projection and projected primal–dual updates, connecting per-step compute budgets with tracking and temperature constraints.

- **[2026-11-01] [VisionMRT: Physics-based outdoor thermal exposure and comfort modeling using photographs and 3D reconstruction](https://doi.org/10.1016/j.scs.2026.108016)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108016) · [Project](https://shadelab.asu.edu/VisionMRT/)

  VisionMRT combines six-direction photographs, semantic segmentation, monocular geometry, surface-energy balance, and radiation calculations for MRT/PET/UTCI.

- **[2026-10-18] [Distributionally Robust Chance-Constrained Reinforcement Learning for Home Energy Management under Electric Vehicle Uncertainty](https://arxiv.org/abs/2610.25151)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.25151) · [PDF](https://arxiv.org/pdf/2610.25151)

  A2-Wasserstein ambiguity set structures trajectory chance constraints. Tightened expectation budgets, distributional cost critics and Lagrangian SAC train the policy; one-step temperature/reachability projections precede execution within actuator limits.

- **[2026-10-15] [Personal multi-zone body thermal management via residual adaptation of physiological-based reinforcement learning](https://doi.org/10.1016/j.enbuild.2026.117961)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117961)

  A SAC baseline controls six coupled regions, and DAgger trains a bounded residual layer for regional targets. Baseline reuse and target-profile adaptation are evaluated separately.

- **[2026-10-01] [Coupled effects of temperature ramps and localized heating on thermal comfort responses and empirical modelling](https://doi.org/10.1016/j.buildenv.2026.114991)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114991)

  Four local-radiation levels are crossed with constant, warming and cooling conditions. Skin temperatures, overall sensation and comfort votes inform empirical response relationships and staged heating.

  Twenty participants experience four radiation levels of 66.0–256.2W/m², a 14°C baseline,14→20°C warming and 20→14°C cooling; direction and intensity remain separate factors. Match total heat while comparing continuous, staged and adaptive local heating. Retain person-level trajectories and measure comfort delay, local overheating, overall votes and switching.

- **[2026-10-01] [Airflow acceptability and thermal comfort of neck-side ventilation as a wearable personalized ventilation strategy](https://doi.org/10.1016/j.buildenv.2026.115109)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115109)

  Airflow sensation, thermal sensation, acceptance, face/neck temperatures and local discomfort connect supply intensity with local experience.

  Seventeen participants experience 26/30°C and 0/2/4 m/s. Forehead, cheek, neck and chest temperatures accompany separate airflow and thermal-environment acceptance ratings. Cross temperature and velocity within people, retaining body-region responses and dryness ratings. Report thermal/airflow acceptance, local discomfort and device power to define individual operating ranges.

- **[2026-10] [Cross-load thermal comfort prediction in stratified Micro-environments: model enhancement and real-time control](https://doi.org/10.1016/j.enbuild.2026.117931)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117931)

  Jointly selects sensors and tunes PMV models across six loads and twenty-one supply conditions, with Python–Fluent rule control.

- **[2026-09-15] [Urban spatial sequencing shapes dynamic thermal perception: Causal evidence for psychophysiological responses](https://doi.org/10.1016/j.scs.2026.107611)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107611)

  Combines structural causal, Granger, and mediation analyses to study spatial order, cooling exposure, and expectation.

  Separate temporal prediction, structural paths and mediation with explicit exposure definitions and adjustment variables. Fix route locations while varying order and dwell time; compare physiological response, expectation and full sensation trajectories across heatwave/shading settings.

- **[2026-09-08] [Model Predictive Control for Dynamic Hydraulic Balancing in Building Radiator Heating Systems: Modeling, Design, and Experimental Validation](https://arxiv.org/abs/2609.08708)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.08708) · [PDF](https://arxiv.org/pdf/2609.08708)

  A grey-box model couples rooms, envelope, radiators, valves and a shared hydraulic network. MPC jointly adjusts supply temperature and zone setpoints while an EKF tracks hidden states.

- **[2026-09-01] [Resource-aware Comfort-Credit control for workstation-differentiated thermal comfort in HVAC–PV–battery office systems](https://doi.org/10.1016/j.buildenv.2026.114922)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114922)

  Workstation PMV-proxy deviations form directional priorities for centralized supply-air and energy coordination. Measured FLEXLAB Cells A/B provide references for calibrated virtual-Cell-C replay.

- **[2026-09] [Towards reliable building interventions: A causal and immersive virtual environment-based framework](https://doi.org/10.1016/j.aei.2026.104614)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104614)

  OCBIF combines domain knowledge, causal effect estimation, refutation tests, and immersive-environment experiments to connect exposure, sensation, and behavior.

- **[2026-08-03] [Data-driven control of split heat-pump system based on thermal preference prediction](https://doi.org/10.1016/j.enbuild.2026.118039)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118039)

  Combines wearable/environmental features for thermal preference and integrates predictions into a real split heat-pump workflow.

  The 16-person office experiment reports 96.36% accuracy for random splits and 65.6% for chronological splits. Fixing users, input windows and heat-pump permissions supports separate prediction, action and operating evaluations, including long-term comfort, electricity and feedback.

- **[2026-08-01] [Occupant-centric air conditioning control: Fusing multi-modal sensing and probabilistic model prediction](https://doi.org/10.1016/j.buildenv.2026.114786)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114786)

  Uses XGBoost sensation estimates and Copula-based coupling to predict switch-on intention and early/late decision risks.

  Sensation prediction, switch-on intention and timing risk form three evaluation layers. Fixed observable inputs and lead times support probability calibration and false/missed activation analyses, followed by joint comfort and electricity measurements in control tests.

- **[2026-07-04] [ThermoForce: A Physics-Structured Interventional World Model for Building HVAC Control](https://arxiv.org/abs/2607.03942)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.03942) · [PDF](https://arxiv.org/pdf/2607.03942)

  A frozen time-series backbone supplies free response; a 195-parameter monotone forced-response operator learns actuation effects and connects to MPC. Intervention and factual forecasting are evaluated separately.

- **[2026-07-01] [Cooperative control strategy for local and overall thermal environment: Optimizing thermal comfort and energy efficiency in offices](https://doi.org/10.1016/j.buildenv.2026.114669)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114669)

  Field-trained personal comfort models coordinate individual radiant panels and background HVAC.Occupant feedback and EnergyPlus cooling loads form separate evaluation stages.

  The paper reports a 29.2% increase in neutral-zone vote share against PMV control. Simulated cooling-load reductions are 24.9–28.4%, and 38.4–40.0% in the 25%-occupancy scenario. Vote and simulated-load outcomes retain their own scopes. Fix the personal model,actuator limits and weather across centralized,local and coordinated control;report person-level satisfaction,vote coverage,actions and measured electricity alongside simulated loads.

- **[2026-06-22] [ThermoLLM: LLM-Based Multi-Zone HVAC Control with a Spatiotemporal Context](https://arxiv.org/abs/2606.22911)** · *arXiv*

  [Paper](https://arxiv.org/abs/2606.22911) · [PDF](https://arxiv.org/pdf/2606.22911) · [Code](https://github.com/inkwik/ThermoLLM)

  A Brick-style spatial graph and recent history ground prompts for five-zone heating/cooling plans. Parsing, bounds and rule fallback precede execution of the current step.

- **[2026-06-15] [Preliminary exploration of heating room temperature regulation method based on perceived-control predictive thermal sensation model](https://doi.org/10.1016/j.jobe.2026.116485)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.116485)

  Introduces an expectation factor and PC-PTSM, testing psychological control and temperature adjustments over time.

- **[2026-06] [Explainable inverse design of indoor air supply for thermal comfort using reinforcement learning and decision trees](https://doi.org/10.1016/j.buildenv.2026.114626)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114626)

  A CFD-trained MLP surrogate supports GA and three DDPG strategies for supply speed/temperature. Decision trees distill optimization trajectories, and local Jacobians analyze coupling in rule-based closed loops.

- **[2026-06] [A data-driven approach to cluster-specific greening strategies: Optimizing outdoor thermal comfort in traditional village lanes with field measurement, parametric simulation, and interpretable machine learning](https://doi.org/10.1016/j.buildenv.2026.114664)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114664)

  Four hundred LHS designs are simulated with Ladybug. Random forests and SHAP describe lane/greenery interactions; tree position, crown size and coverage sensitivities organize design clusters.

- **[2026-04-15] [AI-driven thermal comfort management in public waiting halls: Passive sensing and adaptive HVAC control](https://doi.org/10.1016/j.buildenv.2026.114317)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114317)

  Extracts activity, speed, clothing, and skin-related inputs and uses lightweight sequence models for PMV/PPD, mapping outputs to temperature and airflow.

- **[2026-03-27] [Hierarchical Control Framework Integrating LLMs with RL for Decarbonized HVAC Operation](https://arxiv.org/abs/2603.26050)** · *arXiv*

  [Paper](https://arxiv.org/abs/2603.26050) · [PDF](https://arxiv.org/pdf/2603.26050)

  A fine-tuned language model generates state-dependent action masks; value-based RL learns within the reduced joint action space, connecting semantic priors, exploration and comfort–energy objectives.

- **[2026-02] [A co-simulation methodology for integrating data-driven thermal sensation models with building energy control](https://doi.org/10.1016/j.enbuild.2025.116745)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116745)

  Connects PMV, LightGBM, and PINN–VAE to bounded discrete setpoint search to compare comfort-energy trade-offs.

- **[2025-03-03] [Improving outdoor thermal environmental quality through kinetic canopy empowered by machine learning and control algorithms](https://doi.org/10.1007/s12273-025-1246-6)** · *Building Simulation*

  [Paper](https://doi.org/10.1007/s12273-025-1246-6)

  Combines a movable canopy, environmental sensing, machine learning, and control to compare UTCI and annual thermally neutral hours.

- **[2025-02] [A simplified machine learning model to forecast individual thermal comfort in older adults’ residential spaces without relying on wearable devices](https://doi.org/10.1016/j.scs.2024.106085)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2024.106085)

  Uses personal, environmental, and time-proxy variables to estimate individual thermal conditions without real-time wearable heart-rate input.

