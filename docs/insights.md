# Research Insights

## 1. Personal adaptation: jointly account for identity, labels and sensing resources

- **Feedback budgets and physiological baselines.** [ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507) performs adaptation within the same participants using 9.8% of the feedback budget, approximately two training responses per person, with 10 responses randomly held out per person. Thermal-preference accuracy of 0.668, alongside a full-data personal baseline of 0.675, provides a concrete comparison of data efficiency.

  At the same total feedback count, compare random queries, active queries, and transfer across participants. Evaluate subsequent periods for known participants, new users, and new seasons separately. Per-person adaptation curves can show how feedback value changes across deployment settings and guide query frequency.

  A [24-participant multimodal physiology experiment](https://doi.org/10.1016/j.buildenv.2026.114914) constructs Δ features from a neutral resting state to model thermal sensation, comfort, and preference separately. Personal baselines encode individual variation while requiring calibration time, labels, and sensing channels.

  Compare raw measurements, population baselines, and personal baselines with acquisition time included in the resource budget. Align physiological changes with subjective votes and retain their response lags. This can quantify the value of personal information and support dynamic queries and continuous comfort prediction.

- **Cross-person vision and modality resources.** The [facial-landmark GAT](https://doi.org/10.1016/j.buildenv.2026.115349) achieves four-class accuracy of 0.97 under a mixed-sample split and 0.69 under leave-one-subject-out (LOSO) evaluation; XGBoost reaches 0.61 under LOSO in the same study. The splits reveal how the same representation behaves with familiar and held-out participants.

  Associate image frames with voting events, and report vote-level performance, person-detection coverage, and external-camera results together. With inputs fixed, vary participant calibration and visual features separately to identify the components that support transfer across people.

  The [EEG/HRV/EDA comparison](https://doi.org/10.1016/j.bspc.2025.108972) reports prediction and memory costs. The [robot study](https://doi.org/10.1016/j.buildenv.2026.115022) exposes tracking, coverage and feedback, while [physiological baseline correction](https://doi.org/10.1016/j.buildenv.2026.114914) adds a measurable personal-adaptation resource.

  Match people, date splits and tuning trials. Report accuracy, latency, burden, missing-data coverage, baseline time and feedback together. Add modalities individually to estimate gains per acquisition and maintenance budget, selecting sustainable configurations by setting.

- **Session coverage and subjective state.** The [Gemma conversational-preference study](https://doi.org/10.1016/j.enbuild.2026.117181) retains 411 of 450 original trajectories for modeling, using criteria involving comfort after four rounds and log completeness. Temperature error on retained trajectories and completion across all sessions describe complementary aspects of the interaction workflow.

  When comparing dialogue, fixed questionnaires, and active sampling, jointly track overall session success, usable-data coverage, participant time, and performance for future users. Complete interaction logs can reveal how communication cost buys personal information and explain early exits or repeated queries.

  [DC3](https://doi.org/10.1016/j.buildenv.2026.114324) combines sensation, preference and acceptability into 21 states. [Personal Oracles](https://arxiv.org/abs/2608.20423) produce probabilities for cooler, unchanged and warmer preferences. Rich states and probabilities supply complementary interfaces for active questioning.

  Compare physical sensing, limited queries and full subjective feedback as separate information budgets. Evaluate predictions and suggested actions under each. Record uncertainty reduction, burden and satisfaction after each question, then hold out people and buildings to measure the value of added feedback.

- **Online updates and compositional holdouts.** The [participatory robot](https://doi.org/10.1016/j.buildenv.2026.115022) connects identity tracking and votes to long-term updates. [Multi-source MLPMixer](https://doi.org/10.1016/j.applthermaleng.2026.133350) adapts through source selection and behavior-derived pseudo-labels. Together they expose the resources needed for continuous personal services.

  Fix weekly vote budgets and add identity repair, source selection and online updating separately. Track coverage, mismatches, Macro-F1, calibration and corrections by complete date blocks. Keep independent evaluation votes to compare update needs from pseudo-label accumulation, population changes and time drift.

  The [five-building survey](https://doi.org/10.1016/j.buildenv.2026.114958) reports session ICC 0.163 and building ICC 0.020. The [Shavadan comparison](https://doi.org/10.1016/j.enbuild.2026.117242) adds season/space-dependent performance. A staged evaluation can hold out complete sessions, then buildings, seasons and locations across fixed effects, hierarchical models and limited personal calibration. Recording source sizes, class distributions and calibration votes at every level links generalization to adaptation resources.

  [Bedroom RuleFit](https://doi.org/10.1016/j.enbuild.2025.116780) uses H-statistics/ALE for interactions among temperature, humidity, air movement, clothing and metabolism. [Cluster-specific greening](https://doi.org/10.1016/j.buildenv.2026.114664) groups designs by tree-position, crown and coverage sensitivity. Both tasks support tests retaining frequent combinations while holding out new combinations. Match inputs, sample size and search budgets across additive and interaction models, then verify response directions through physical simulation or controlled exposure. The interpretation can thereby guide the next sampling/design experiment.

## 2. Dynamic exposure: compare state changes over complete thermal histories

- **Exposure events and scale identities.** The [sun–shade transition study](https://doi.org/10.1016/j.buildenv.2026.115169) observes response patterns in 30 participants across 200 participant-events, then predicts response magnitude and stabilization time; 0.79 and 0.69 describe pattern-classification results. Dynamic SET and infrared fusion connect physiological states with multimodal representations.

  Hold out entire participants and exposure events, and compare sun-to-shade and shade-to-sun trajectories separately. This reveals the effect of transition direction on adaptation. Stabilization times for skin temperature, thermal sensation, and comfort can guide dynamic sampling and control cycles.

  The [cooling-transition model](https://doi.org/10.1016/j.buildenv.2026.114545) combines skin-temperature derivatives with sun and wind while retaining sensation, comfort, acceptability, pleasure and stay willingness. The [stress–perception study](https://arxiv.org/abs/2607.25850) compares meteorological drivers of physiological indices and reported votes.

  Align complete warming and cooling events in time. Analyze peaks, lag, recovery and cumulative exposure separately. With shared participants, compare steady levels, derivatives and event histories, then connect shading and airflow changes to each response scale.

- **Continuous time and trajectory modeling.** The [16-participant heat-pump study](https://doi.org/10.1016/j.enbuild.2026.118039) reports accuracy of 96.36% under a random split and 65.6% under a chronological split. This difference makes changes between personal histories and future states a concrete target for model selection and adaptation.

  Fix the training cutoff and test subsequent periods, new participants, and new seasons separately. Record human feedback and net energy use to trace adaptation benefits over time. Drift-dependent querying and retraining can help turn an offline model into a continuing service.

  The [winter cycling study](https://doi.org/10.1016/j.buildenv.2025.113778) separates 25 people into 18 for development and 7 for validation along a 1000 m route crossing building shade, tree shade and sun. Skin-temperature rates and environmental compensation connect immediate states with trajectories. Cross speed, shade order and initial thermal state, holding out people and entire rides; score peaks, transition lag, recovery and cumulative error. Route redesign and wearable configurations can then share a resource budget.

- **Thermal history and replayable memory.** [RWI-TEH](https://doi.org/10.1016/j.buildenv.2026.114494) retains preceding temperature changes and transition counts; [walking alliesthesia](https://doi.org/10.1016/j.buildenv.2026.114434) connects exposure through heat storage. Store location, duration, conditions, activity and votes for every route. Hold endpoint conditions fixed while varying order and dwell time. Participant/route holdouts can compare current-state, fixed-window and accumulated-state models through sensation error, delay, recovery and route acceptance.

  [Held-action world models](https://arxiv.org/abs/2611.33764) represent delayed responses,[hydraulic control](https://arxiv.org/abs/2609.08708) retains shared equipment relations, and [urban optimization](https://arxiv.org/abs/2609.25953) preserves day/night events. Store external conditions, previous actions, physical state, human activity and responses as event memory, grouped by building and complete event. Compare fixed windows, physical latent states and retrieved events under shared observation/compute budgets. Score prediction, control and building transfer, and connect separate sensation, preference and acceptance feedback to the representation.

## 3. Perception and physics: specify measurement targets and scenario conditions

- **Data selection and scale calibration.** The [sensor-configuration study](https://doi.org/10.1016/j.buildenv.2026.114510) selects approximately 1900 complete air-conditioned office records from more than a hundred thousand DBII rows and reports 84.51% on that subset. Complete-record filtering also determines the populations, climates, and sensor availability represented during modeling.

  Describe the retained sample composition and evaluate configurations with building and source holdouts. This turns feature contributions into deployment recommendations with explicit conditions. Field comparisons can jointly track equipment cost, acquisition coverage, and predictive performance to assess practical value.

  The [older-adult thermal-sensation scale study](https://doi.org/10.1016/j.buildenv.2026.115325) compares seven-point, visual-analogue, and color-temperature scales before optimizing CatBoost. The scale sets label resolution and expression, influencing both error statistics and model fitting.

  Counterbalance scale order within participants, and evaluate repeatability, anchor interpretation, and measurement consistency across age groups. Then fix labels and tuning budgets when comparing models. This separates measurement quality from algorithmic gains and supports synthesis across studies.

- **Physiological intermediates and radiant exposure.** The [physiological-proxy PINN](https://doi.org/10.1016/j.buildenv.2025.113588) incorporates computed physiological variables into constraints. Co-simulation studies evaluate predictors and PMV control with fixed action spaces. Intermediate variables connect model representations, thermal-sensation outputs, and control responses.

  Align computed physiological variables with measured signals, and evaluate TSV error, response direction, and operation under a fixed controller. Vary constraint weights and sensing channels separately to trace how physical information enters the model and assess the trade-offs between interpretability and adaptation cost.

  The [streetscape perception study](https://doi.org/10.1016/j.buildenv.2026.114322) assesses thermal impressions while viewing images; [VisionMRT](https://doi.org/10.1016/j.scs.2026.108016) estimates mean radiant temperature (MRT) through image geometry and radiation modeling. These routes connect visual cues and actual radiant environments.

  Collect photographs, radiation measurements, and independent human votes at the same location and time. This can test how greenery, color, and geometric shading jointly affect experience. Stratification by weather and activity can help connect image-perception models with comfort design in physical spaces.

- **Visual context and day/night street canyons.** The [VR office study](https://doi.org/10.1016/j.buildenv.2026.115372) compares three visual variants at 17°C/50% RH; [repeated relief](https://doi.org/10.1016/j.buildenv.2026.114794) records pleasure, relief and control. Cross visual quality, action choice and feedback explanations under matched physical exposures, retaining complete participant sessions. Predict sensation, preference, pleasure and relief separately, then measure subsequent choices to connect experience with control preferences.

  [Urban multi-objective BO](https://arxiv.org/abs/2609.25953) searches peak air temperature, post-hot-day nighttime minimum and peak UTCI. Wall heat capacity, tree crowns and shading form distinct trade-offs. Fix orientation, forcing and water availability; evaluate complete heat events before adding exposure degree-hours and recovery times. Count the 50 initial physical evaluations, adaptive calls and surrogate uncertainty. Compare LHS and BO under equal physical-call budgets, then add construction, irrigation and maintenance costs to select planning alternatives along the Pareto surface.

## 4. Prediction to control: trace feedback into actual actions

- **Closed-loop services and layered verification.** The [wearable-sensing review](https://doi.org/10.3390/s26175640) covers 117 studies, including 52 on modeling and 5 reaching building actuation. A separate deployment review covers 35 applications. Their scopes describe different parts of the path from sensing to models and field operation.

  For a concrete deployment, record feedback channels, action cycles, actuators, and independent human outcomes to connect sensing accuracy with operational effects. Compare energy, comfort, human intervention, and service coverage jointly to locate the interfaces with the greatest scope for improvement.

  [Local/background coordination](https://doi.org/10.1016/j.buildenv.2026.114669) connects field personal models, radiant terminals and simulated cooling loads. [Inverse air-supply design](https://doi.org/10.1016/j.buildenv.2026.114626) exposes CFD surrogates, policy trajectories and decision-tree rules, and the [probabilistic PET framework](https://doi.org/10.1016/j.buildenv.2025.114102) describes intensity and variability. Retain intermediates at every interface and evaluate occupant votes, surrogate error, rule execution, physical fields and energy separately. With a fixed downstream controller, replace predictors or rules one at a time to locate their contribution to spatial service.

- **Questionnaire information and control interfaces.** [POUCT control](https://doi.org/10.1016/j.enbuild.2026.118273) tests lookahead under shared actions and rewards. [Regional residual control](https://doi.org/10.1016/j.enbuild.2026.117961) reuses physiological-model policies, and [TCI](https://doi.org/10.1155/ina/3317919) supplies an interpretable standard-anchored score. Planning, targets and evaluation functions become explicit experimental factors.

  Keep the predictor fixed while progressing through proxy environments, calibrated dynamics and equipment. Record calibration, temperature, votes, switching and electricity. Adjust regional targets and personal feedback separately under shared budgets to attribute gains to sensing, objectives or planning.

  The [scale-information study](https://doi.org/10.1016/j.buildenv.2025.114170) compares sensation/preference distributions through Jensen–Shannon distance and evaluates scales with logic-aware information gain. Three-point sensation aligns more closely with expected actions in the reported setting, while three- and seven-point scales carry comparable information. An active-query experiment can fix response budgets across direct preference and both sensation scales, and measure conditional information gain, direction errors, response time and within-person repeatability. Retaining the decision change after every answer turns the value of one additional query into an adaptation curve.

- **World models and execution trajectories.** [ThermoForce](https://arxiv.org/abs/2607.03942) freezes a passive backbone and learns a 195-parameter monotone forced-response operator, connecting paired EnergyPlus interventions with BOPTEST control. Match weather and initial states while changing setpoints; score factual forecasts, effect signs and magnitudes independently before comparing models under fixed MPC budgets. Excitation days, parameter counts, closed-loop violations and energy connect active probing to later decisions.

  [ThermoLLM](https://arxiv.org/abs/2606.22911) uses a spatial graph and ten history steps for 75-minute plans, executing every 15 minutes. [Online optimization](https://arxiv.org/abs/2611.07777) connects per-step computation to temperature constraints. Fix buildings and disturbances while sweeping history, graph scope and solver iterations under common time budgets. Log proposals, validation, fallback and applied actions, linking comfort, energy and latency to decision quality, execution coverage and budget allocation.

- **Action-holding baselines and delayed rewards.** [IEWM–CAL](https://arxiv.org/abs/2611.33764) predicts thermal state and occupancy under the current held action, uses that baseline for branch advantages, and includes the trajectory in TD-λ. Connect one world model to current-state, forecast-conditioned and held-action-reference policies. Match interactions and weather while ablating baseline inputs, learning targets and smoothness. Score occupancy forecasts, anticipatory cooling, PPD, energy and switching. Complete occupancy-event holdouts can reveal how benefits vary with arrival-time errors, thermal inertia and action duration.

## 5. Sharing and risk: retain attainable limits, joint actions and tails

- **Shared satisfaction and water-loop coupling.** The [group-preference framework](https://doi.org/10.1016/j.buildenv.2025.113906) describes optimal temperature, sensitivity and maximum satisfaction, with SAR tracking attainment. [Comfort-Credit](https://doi.org/10.1016/j.buildenv.2026.114922) turns desk deviations into priorities for shared actuation. Fix actuators and energy budgets while increasing preference heterogeneity, and report mean satisfaction, worst desk, Gini and SAR together. Vary seating groups, local devices or zone count to compare the service ceilings of spatial organizations.

  [Hydraulic MPC](https://arxiv.org/abs/2609.08708) links each valve to other radiator flows through a shared circuit. Retain room-adjacency and hydraulic graphs, and match sensors, valve authority and supply limits. Add thermal coupling, hydraulic coupling and state estimation progressively. Aggregate prediction errors by room and phase; score worst-room outcomes, maximum deviations and sampled violation sums. Room priorities and switching budgets can then expose how shared capacity serves heterogeneous comfort needs.

- **Local interventions and candidate optimization.** [PCS/ramp experiments](https://doi.org/10.1016/j.buildenv.2026.114991) cross heating intensity with temperature direction; [neck-side ventilation](https://doi.org/10.1016/j.buildenv.2026.115109) scores airflow, local discomfort and acceptance at 26/30°C. Build individual response surfaces over whole-body state and local action, retaining comfort, eye dryness and regional temperatures. Under equal energy budgets, compare constant, staged and adaptive actions through accepted operating ranges and switching frequency.

  [Hierarchical masks](https://arxiv.org/abs/2603.26050) bound candidates, [online optimization](https://arxiv.org/abs/2611.07777) uses projections during solving, and [ThermoLLM](https://arxiv.org/abs/2606.22911) validates actions with fallback. Combine these interfaces progressively in a shared environment, retaining candidate coverage, solver feasibility, applied actions and discomfort. Plot comfort, cost and inference budgets across buildings and climates. Human acceptance ranges can independently calibrate objectives, giving computational proxies and personal feedback explicit measurement interfaces.

- **Violation duration, magnitude and probability.** [DRCC-SAC](https://arxiv.org/abs/2610.25151) combines trajectory risk budgets with per-step projection. TableIV reports 103 h/yr,0.137°C·h/day and budget-exceedance probability as separate outcomes. Under matched travel/weather, sweep budgets, power limits and guard-training configurations. Plot hours, degree-hours and exceedance probability against cost. Retain proposed/applied actions, feasible intervals and actuator-saturation times to connect policy choices, execution corrections and physical capacity within one trajectory.

## 6. Decision interpretation: evaluate probability quality and intervention estimates separately

- **Ordinal distances and probability quality.** [Ordinal risk learning](https://doi.org/10.1016/j.buildenv.2026.114426) retains distances between thermal-sensation levels, while probabilistic prediction provides confidence for each level. Control-isolation studies examine the effect of connecting predictions to an action policy. These address direction, magnitude, and decision risk.

  Fix inputs, calibration data, and alarm coverage, then compare ordinal distance, cold-versus-warm directional errors, and tail risk. Evaluate operational outcomes through the same controller to trace how prediction quality becomes action. Separate extreme-cold, extreme-hot, and near-neutral events when selecting training costs and control thresholds.

- **Predictive explanations and intervention effects.** The [multi-season classroom model](https://doi.org/10.1016/j.enbuild.2026.118138) uses SHAP to describe contributions of outdoor conditions to predictions. An indoor-adaptation causal graph estimates exposure effects under specified identification assumptions. These outputs describe information used by the predictor and the effects of candidate interventions.

  Fix time scale, exposure definition, and target population; evaluate prediction error and intervention estimates separately, then test candidate mechanisms through controlled environmental changes. Report SET intervals using their integrated thermal-environment definition, alongside air temperature, radiation, and air speed to describe implementation conditions.

