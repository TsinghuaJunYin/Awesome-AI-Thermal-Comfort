# Thermal comfort prediction: human response, adaptation, and executed control

Thermal comfort research connects environmental exposure, human physiology, subjective experience, and equipment actions. A useful research map keeps the output of each connection visible. Air and radiant temperature describe exposure; skin and core temperature describe physiological state; sensation, comfort, preference, and acceptability describe different aspects of experience; equipment commands describe actions. Recent methods combine these layers through personal adaptation, visual sensing, ordinal probabilities, transient response, and dialogue. [Paper notes](papers.md) · [Study comparisons](evidence.md) · [Data and metrics](benchmarks.md).

## Development of the research questions

Heat-balance and adaptive approaches establish environmental and contextual baselines. [The adaptive model](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) connects field responses with thermal history and opportunities for adjustment. [ASHRAE Database II](https://doi.org/10.1016/j.buildenv.2018.06.022) supplies measured environments and contemporaneous votes, while [field PMV–PPD validation](https://doi.org/10.1016/j.buildenv.2019.01.055) examines traditional indices against those observations. Label, population, missingness, and building operation define a common baseline comparison.

The [2010 local-response series](https://doi.org/10.1016/j.buildenv.2009.06.018) separates local sensation, local comfort, and whole-body aggregation under nonuniform and transient conditions. [JOS-3](https://doi.org/10.1016/j.enbuild.2020.110575) adds an executable physiological model. These methods make body-region responses and temporal dynamics available as intermediate outputs. They support experiments that distinguish a physiological error from an error in mapping physiology to experience.

[Personal preference modeling](https://doi.org/10.1016/j.buildenv.2017.12.011) moves the analysis unit toward an individual and that person's heating/cooling behavior. The [wearable field study](https://doi.org/10.1016/j.buildenv.2019.106281) and [six-month longitudinal study](https://doi.org/10.1111/ina.13160) then expose feedback and sensing budgets. Transfer, active queries, and dialogue extend this question: how much observation and human effort does a useful personal service require?

## Define the target before comparing algorithms

TSV expresses thermal sensation, TCV expresses comfort, TPV expresses a preferred direction of change, and acceptability asks another question. [The subjective-dimension study](https://doi.org/10.1016/j.jobe.2019.101120) shows why these labels deserve separate treatment. A model using an existing vote to infer another label has an explicit feedback input. A sensing-only model has a different information budget.

Scale design also changes the learning target. [The older-adult scale study](https://doi.org/10.1016/j.buildenv.2026.115325) compares seven-level, visual-analogue, and color-temperature scales before prediction. A paired experiment can cross scale order within participants, assess anchor comprehension and repeatability, and then hold scale and tuning budget fixed for model comparisons. Continuous errors retain their original range and normalization.

Thermostat setpoints provide an operational proxy in [ComfortGPT](https://doi.org/10.1016/j.enbuild.2025.116889). They can reflect schedules, shared rooms, or device constraints as well as preference. Setpoint prediction, a person's immediate vote, and the consequences of an executed command therefore receive their own targets and reference measurements.

## Feedback efficiency as a complete adaptation budget

[ActiveTL](https://doi.org/10.1016/j.enbuild.2024.114507) uses a 9.8% target-feedback budget, approximately two training observations per person with AC/NV coverage. Ten observations per person are randomly reserved for testing. Preference accuracy of 0.668 beside a full-data reference of 0.675 gives a concrete within-person adaptation comparison.

A matched experiment can compare random queries, committee-based active queries, and transfer with the same total feedback. The learning curve should include source participants, target observations, calibration time, and the burden of asking questions. Separate tests for later periods, new people, and new seasons show where that effort is useful. The [180-day study](https://doi.org/10.1111/ina.13160) provides a complementary setting for feedback curves and temporal evaluation.

## Unlabeled target data and host labels are usable resources

[SMAT](https://doi.org/10.1016/j.enbuild.2025.116718) uses unlabeled target-person observations to select and align sources. A deployment experiment can specify three settings: no target observations, only the deployment prefix, or the full unlabeled sequence. Freezing the adaptation cutoff makes the difference between prospective service and retrospective adaptation measurable.

[FedEL](https://doi.org/10.1016/j.jobe.2026.117022) uses host data to evaluate external client updates. Labels spent on fitting, update selection, and final evaluation belong in separate accounts. Institution-based federation, an unseen person, and an unseen building define different tests. Matching local-label budgets helps attribute improvements to useful external information and the aggregation mechanism.

## Visual sensing from attempted capture to a human prediction

[CCT](https://doi.org/10.1016/j.buildenv.2024.112118) evaluates participant-independent thermal-image models through LOSO/LOGO. [DLPC](https://doi.org/10.1016/j.buildenv.2025.113549) separates within-person and cross-person performance. [The anatomical facial GAT](https://doi.org/10.1016/j.buildenv.2026.115349) reports four-class accuracy of 0.97 for mixed samples and 0.69 for LOSO, with a LOSO XGBoost reference of 0.61. These paired conditions make the test population part of the result.

Images usually outnumber votes. Grouping all frames attached to one vote preserves their dependence, and participant-level resampling gives uncertainty at the person unit. Detection, landmark extraction, valid-feature coverage, and classification can be reported as successive stages. [The occlusion study](https://doi.org/10.1016/j.enbuild.2025.115566) provides a participant split of 21/5/2 among twenty-eight people and 3,029 cleaned samples; its component and combined scores retain their original formulas.

RGB pose, clothing, infrared temperature, and perfusion proxies expose different signals. The [RGB preference study](https://doi.org/10.1016/j.buildenv.2026.114321) uses thirty-eight winter-office participants and reports weighted F1 87.8% and AUC 0.92. Pairing a new-person test with new activities and a later season can reveal whether the representation follows thermal need, personal appearance, or behavior.

## Physiology and personal calibration

[Personal baseline correction](https://doi.org/10.1016/j.buildenv.2026.114914) uses EEG, ECG, and EDA relative to neutral resting measurements in twenty-four people across five temperatures. Calibration supplies information with its own time and equipment cost. At a fixed calibration budget, raw signals, population baselines, and personal differences can be compared for TSV, TCV, and TPV separately.

[Physiology-constrained learning](https://doi.org/10.1016/j.buildenv.2025.113588) introduces calculated physiological proxies and balance/range constraints. Its [formal correction](https://doi.org/10.1016/j.buildenv.2025.113938) belongs in the publication history. A useful paired experiment compares unconstrained learning, calculated-physiology constraints, and independent measured physiology under the same tuning budget. Intermediate states, subjective errors, and action outcomes each receive their own evaluation.

The [core-temperature residual model](https://doi.org/10.1016/j.eswa.2026.133001) combines an explicit two-node model with a neural correction and participant-grouped testing. This creates a concrete physiological reference task. Residual correction, differential-equation losses, and subjective mapping can be varied as distinct modeling choices.

## Transient experience as a complete event

[Dynamic multimodal fusion](https://doi.org/10.1016/j.buildenv.2026.115092) combines infrared images and environmental temperature for step/ramp exposures, with 2,005 paired samples. [Dynamic four-node SET](https://doi.org/10.1016/j.buildenv.2026.114840) offers a physiological comparison for changing conditions. Complete exposure events, rather than isolated frames, preserve temperature history, direction, and response lag.

[Sun/shade transitions](https://doi.org/10.1016/j.buildenv.2026.115169) include thirty people and 200 person-trials. The method predicts a response pattern and then trajectory amplitude, settling time, and steady response; 0.79/0.69 are pattern-classification scores under participant grouping. A common event set can compare snapshots, past-only sequences, and fitted full trajectories while retaining their different information access.

The [older-adult dual-path model](https://doi.org/10.1016/j.enbuild.2026.117428) distinguishes cooling and rewarming. Local responses, whole-body aggregation, and path dependence can be measured together with the 2010 baseline series. This gives design questions about localized conditioning a human-response structure beyond a single steady label.

## Ordinal probabilities and decisions

[Ordinal probability modeling](https://doi.org/10.1016/j.buildenv.2026.114426) preserves the order of seven sensation classes. [Ordinal deep learning](https://doi.org/10.1016/j.jobe.2026.115654) adds cumulative binary decomposition and cost-sensitive choices. Classification accuracy, error distance, probability calibration, and action cost describe complementary outputs. Calibration and thresholds are fitted with training/validation data before final risk evaluation.

[Scenario-aware discomfort](https://doi.org/10.1016/j.scs.2026.108061) uses 20,078 records from 411 buildings. Balanced accuracy changes from 0.695 under building grouping to 0.540 under strict geographic holdout. Operation mode, climate, season, and building type can therefore be crossed in the test matrix. The resulting distributions support explicitly defined decisions with known validation populations.

## Dialogue and cohort retrieval

[LTPref-BOUNCE](https://doi.org/10.1016/j.buildenv.2026.114586) combines language interaction, active questions, and Bayesian uncertainty reduction. Its roughly four-turn convergence comes from 1,680 simulations; fifteen people provide controlled human evidence. Matching question count and recording human time allows comparison with fixed questionnaires and non-language active selection.

[Gemma preference trajectories](https://doi.org/10.1016/j.enbuild.2026.117181) retain 411 of 450 original sessions for four-turn training. Reporting all initiated sessions, persistent discomfort, missing logs, and retained-trajectory error makes the interaction denominator explicit. A later-week preference test can add temporal stability to immediate target-temperature estimation.

[Dynamic constraint relaxation](https://doi.org/10.1016/j.buildenv.2026.115106) retrieves proxy cohorts and their TSV distributions. Strict versus relaxed queries can be compared at a fixed cohort-size threshold, tracking retrieval coverage and cohort shift. Individual adaptation and cohort retrieval remain complementary tasks with different reference units.

## Future service, behavior, and population transfer

[Real split-heat-pump integration](https://doi.org/10.1016/j.enbuild.2026.118039) reports 96.36% random-split accuracy and 65.6% chronological accuracy in a sixteen-person office experiment. Training cutoffs, rolling adaptation, and feedback timing make the temporal service task precise. Equipment integration, predictive reliability, and long-term net energy can then be assessed independently.

[Speaking behavior](https://doi.org/10.1016/j.enbuild.2025.116702) crosses silence, presenting, and conversation in thirty people at 20/24/28 °C. A silent-trained DRF changes from 79% within-silence accuracy to 43% for presenting and 45.3% for conversation. Crossing behavior shift with person holdouts gives a richer account of generalization.

Hospitals, homes, and older-adult facilities add population and acquisition conditions. The [outpatient study](https://doi.org/10.1016/j.enbuild.2025.116794) has 11,088 records over three months; [residential overheating](https://doi.org/10.1016/j.jobe.2026.115981) has 7,926 records across twenty-four homes. Patient, person, household, building, and date identifiers preserve repeated observations and make external-facility tests interpretable.

## Fixed execution capability makes controller contributions visible

[Co-simulation](https://doi.org/10.1016/j.enbuild.2025.116745) places alternative predictors inside a bounded setpoint controller. The [grid-resilience comparison](https://doi.org/10.1016/j.engappai.2026.116326) similarly isolates predictor substitution. A factorial design can first hold control logic fixed and then hold the predictor fixed, recording actions, comfort constraints, peaks, energy, and equipment failures. Computed PMV and actual votes retain their own outcomes.

The [real-world control review](https://doi.org/10.1016/j.buildenv.2025.114187) covers thirty-five applications, with 80% using rule-based control. The [wearable review](https://doi.org/10.3390/s26175640) traces 117 studies through sensing, fifty-two predictors, five actuation studies, and three wearable-feedback loops. These denominators organize the steps needed to move a predictor into a complete service.

## Architectural exposure and intervention design

[VisionMRT](https://doi.org/10.1016/j.scs.2026.108016) validates physical exposure using photographs, geometry, and radiation calculations at 132 Phoenix locations and 1,174 records. [Streetscape perception](https://doi.org/10.1016/j.buildenv.2026.114322) collects image-based impressions from 317 students. Synchronized photographs, radiation measurements, and independent votes connect visual expectation and actual thermal exposure.

SHAP, causal graphs, and intervention experiments supply different forms of analysis. [Multi-season classrooms](https://doi.org/10.1016/j.enbuild.2026.118138) study predictive contributions; [indoor adaptation](https://doi.org/10.1016/j.enbuild.2026.118097) specifies a causal graph and SET-based interpretation; [urban exposure sequences](https://doi.org/10.1016/j.scs.2026.107611) examine ordering and expectations. Fixing exposure definition, time scale, adjustment variables, and population helps turn these findings into concrete experiments on shade, airflow, localized conditioning, and control opportunity.


## Thermal-comfort research through continuous adaptation and layered feedback

Long-term robotic monitoring and multi-source transfer move personal models toward continuous updating. Identity, valid observations, feedback, label origin and update timing each shape the served population. Video frames, environmental records and votes have different units. Behavioral pseudo-labels and independent evaluation votes play different roles. Grouping people and dates while fixing feedback budgets helps attribute sensing and adaptation gains.

Subjective states and physical models provide complementary interfaces. DC3 combines sensation, preference and acceptability; TCI defines interpretable scores from standard-anchored synthetic scenes; the cooling model connects skin-temperature derivatives with multiple responses. Retaining scale identity, derived labels and independent votes supports comparisons of different objectives under the same design change. Local temperature, overall sensation, willingness and risk measures serve distinct uses.

Physiological modality comparisons benefit from complete resource budgets. Preprocessing, architectures and tuning jointly affect EEG, HRV and EDA performance. Matched participant splits plus memory, latency, burden, calibration and missing-data coverage connect sensing choices with deployment. Outdoor PCE/MLP work also makes weather distributions and interactions explicit: cities can be compared under common input ranges before sensitivity and holdout analysis.

Prediction-to-control interfaces can be connected in stages. Personal Oracles compare proxy interventions, POUCT compares paired co-simulation planning, and regional residual control adjusts JOS-3 temperature targets. Fix predictors, actions and time budgets, then add calibrated dynamics, equipment and independent votes. This attributes benefits to inference, targets or planning while retaining separate units for proxy intervention, tracking and electricity.


## Connecting feedback, heterogeneity and spatial actions

### Organize collection around questions and response budgets

Sensation, preference, satisfaction and actuator actions carry different information. The scale study makes distributional consistency and logic-aware information gain computable objectives for active queries. A personal-model experiment can fix response counts while varying question format, timing and repeated measurements. Retain original ratings, continuous temperature, preference direction and event identity to study ordinal prediction and the action change after each answer.

### Connect people and spaces through hierarchical and combination splits

Sessions, residents, buildings, seasons and locations define progressively broader deployment conditions. The university survey makes session variation explicit, and the four Shavadan contexts expose class distributions and spatial modes. Fixed-budget hierarchical holdouts can be combined with bedroom RuleFit main/interaction effects to identify relationships that transfer and those requiring calibration. Retain complete source archives and selected subsets with their respective sample units.

### Select sensors and interventions from complete dynamic events

Winter cycling combines high relative wind with solar transitions. Skin levels, rates and environmental compensation offer separable information. Hold out complete people/exposures and retain entry, peak, recovery and end to extend static classification toward trajectory quality. Shade type, speed and initial thermal state become design variables alongside wearable cost, query counts and acceptable exposure duration.

### Match group objectives to spatial actuation

The group-preference framework relates composition to potential maximum satisfaction. Comfort-Credit maps desk demands into shared HVAC and energy constraints. Under a common budget, vary seating, local radiant devices, zone count and centralized control. Mean satisfaction, worst desk, Gini, SAR and service coverage provide complementary outcomes. Occupant feedback, replay proxies, physical simulation and metered electricity remain separate interfaces for evaluating added spatial resources.

### Compare prediction, rules and design through common intermediates

Coordinated control exposes personal-sensation/local-background interfaces; inverse air-supply design exposes CFD, surrogates and rule trajectories; probabilistic outdoor models expose PET intensity/variability; lane greening exposes parametric designs and sensitivity clusters. A common experiment can retain inputs, predictions, actions, physical response and evaluation. With shared weather, actuators and initial states, cross-replace models, and verify final candidates through independent physical recalculation and occupant evaluation to connect data models with spatial measures.


## From dynamic experience to measurable control interfaces

### Exposure sequences connect subjective responses and individual state

Routes, ramps and repeated relief make thermal history a sequence problem. Prior changes, transition counts, heat storage and repeated experience offer complementary state representations. Fix endpoint exposures and vary order, rhythm and controllability, retaining complete participant sessions. Score sensation, comfort, preference, pleasure and relief separately to connect state updates, present conditions and subsequent choices in replayable trajectories.

### Local actions and context share an experimental design

Radiant heating and neck-side airflow expose interactions between intensity and whole-body conditions; VR changes visual context under matched physical exposure. Personal models can combine environment, body region, vision and control opportunity through component ablations and separate experiential outcomes. Under shared energy/interaction budgets, compare constant, staged and adaptive policies through accepted ranges, local discomfort and switching, linking prediction with executable actions.

### Control models retain intervention, execution and cost chains

Free/forced decomposition exposes actuation effects for independent validation; spatial graphs and rolling histories supply controller context; finite-compute optimization and constraint handling supply budget/feasibility interfaces. Fix buildings, disturbances and interactions, then evaluate effect signs, magnitudes, proposals, validation, fallback and applied actions separately. Temperature bands and PMV/PPD retain their computational protocols alongside human votes. Calibration experiments connect these measurements while joint curves report comfort, cost, carbon, latency and personal acceptance.


## From held-action baselines to thermal events across scales

### Control memory follows delayed actuation responses

IEWM–CAL inserts held-action forecasts into action scoring and TD targets. Thermal inertia, occupancy changes and action duration become joint comparison factors. Match world models and sampling budgets while varying history representations, candidate evaluation and credit assignment. Retain forecasts and realized trajectories over complete occupancy events. Inputs, learning signals and closed-loop outcomes provide separate interfaces connecting personal-state adaptation with building operation.

### Spatial coupling extends from rooms to equipment networks

Rooms exchange heat through envelopes; devices share flow through hydraulic circuits. Hydraulic MPC includes both relations and allocates capacity through zone setpoints and supply temperatures. Retain sensor layout, valve authority, estimation and warm-up costs. Pair simulations under common disturbances and keep field weather by date. Summarize sampled violation sums, maximum deviations and supply-temperature trajectories separately, then measure delivered heat and pump electricity to connect comfort allocation with equipment budgets.

### Risk constraints and execution corrections form layered service

DRCC-SAC connects distribution shift and tail risk to trajectory budgets, while action projection uses one-step predictions at execution. Retain hourly bands, occupancy, proposals, projections and actuator limits. Aggregate hours, degree-hours and budget-exceedance probability over events. Matched weather/travel comparisons of training-time guards, deployment-only guards and risk budgets expose how learning and execution jointly shape long-term risk and cost.

### Urban design extends exposure events through day and night

UT&C and multi-objective BO search geometry, vegetation and materials through daytime peaks, nighttime minima and peak UTCI. Temperature/humidity observations evaluate physical models, UTCI evaluates computed exposure, and field surveys can add sensation and acceptance. Match physical-call budgets when comparing space-filling and adaptive sampling. Then test transfer across heat events, water availability and orientations to connect surrogate efficiency with implementable planning choices.
