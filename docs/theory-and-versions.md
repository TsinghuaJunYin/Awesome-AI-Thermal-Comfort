# Thermal comfort theory, comparison targets, and versions

## Heat balance and historical sources

Fanger's *Thermal comfort: analysis and applications in environmental engineering* was published by Danish Technical Press in 1970. The [bibliographic record](https://openlibrary.org/works/OL6088777W/Thermal_comfort?edition=thermalcomfortan0000fang) and [DTU laboratory history](https://orbit.dtu.dk/files/5639613/Lab-historie-uk-2.pdf) provide historical context. The monograph is background reading outside the paper count.

[The 1973 practical assessment](https://doi.org/10.1136/oem.30.4.313) discusses physiological and environmental conditions through applications. Its historical journal title is *British Journal of Industrial Medicine*. The 1970 theoretical source, subsequent practical review, later standards, and current software implementations retain separate identities.

## Three comparison objects

| Approach | Output and reference | Conditions to align |
| --- | --- | --- |
| Heat balance and physical indices | Calculated response from environment, clothing, and metabolism | Input measurements/assumptions, units, model settings, and implementation version |
| Adaptive field models | Population response associated with climate, thermal history, and adjustment opportunities | Building operation, outdoor conditions, personal control, and sampled field population |
| Personal learning models | A person's sensation, preference, comfort, or acceptability | Target scale, available feedback, calibration, person grouping, and time cutoff |

An index-to-label mapping has explicit thresholds and a fitting scope. A comparison can fit the mapping on training data, freeze it, and then score all models against the same measured subjective target. This preserves both the original physical quantity and the target being predicted.

## Adaptation supplies context

[De Dear and Brager's 1998 paper](https://researchers.mq.edu.au/en/publications/developing-an-adaptive-model-of-thermal-comfort-and-preference/) and [the CBE project description](https://cbe.berkeley.edu/research/adaptive-comfort-model/) connect responses with operating mode and behavioral/psychological adjustment. A matched design can compare contextual population models and person-specific models with equal input and feedback budgets, then hold a season or building out. Clothing, activity, outdoor conditions, and control opportunity are recorded when they are available at prediction time.

The formal paper has two authors, de Dear and Brager. The 1997 project report and discussion-bearing references have their own bibliographic forms. Author manuscripts and formal volume/page records are tracked separately.

## Local responses and whole-body aggregation

The 2010 series contains [local sensation](https://doi.org/10.1016/j.buildenv.2009.06.018), [local comfort](https://doi.org/10.1016/j.buildenv.2009.06.015), and [whole-body sensation/comfort](https://doi.org/10.1016/j.buildenv.2009.06.020). Its extended local scale and nonuniform/transient exposures define a specific modeling task. Local coefficients, thermal state, activity, and aggregation rules belong beside the implementation.

A paired experiment can measure physiological state, local sensation, local comfort, and whole-body response under the same exposure. It can then locate errors in physiology, subjective mapping, and aggregation. This structure is useful for personal devices, asymmetric radiation, and changing exposures.

## Physiological simulation and measured labels

[JOS-3](https://doi.org/10.1016/j.enbuild.2020.110575) represents seventeen body segments and predicts physiological states under transient/nonuniform boundaries. [The author implementation](https://github.com/TanabeLab/JOS-3) supplies executable model logic. Person parameters, activity, clothing, boundary conditions, and software version accompany each run. Measured temperatures and subjective votes provide distinct reference channels for evaluating physiology and experience.

Neural residual correction acts on an explicit simulator's output. Equation-loss constraints act on an optimization objective. Calculated physiological proxies add an intermediate training quantity. These choices can be compared independently under a common measured reference and tuning budget.

## Paper and software versions

[The 2020 pythermalcomfort paper](https://doi.org/10.1016/j.softx.2020.100578) describes a research software contribution; current releases have their own API and model options. A computational comparison records the installed version, function/model selection, inputs, units, and output mapping. The publication year, DOI year, and software release date remain separate metadata.

[The 2025 physiological-constraint paper](https://doi.org/10.1016/j.buildenv.2025.113588) has a [formal correction](https://doi.org/10.1016/j.buildenv.2025.113938). The related version link accompanies its bibliographic history. Quantitative comparisons should bind the exact paper version, correction content, implementation, and study protocol before presenting a common numerical ranking.
