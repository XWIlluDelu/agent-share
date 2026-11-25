# Systems and cognitive neuroscience: Core concepts

Systems neuroscience investigates how interacting neurons and circuits support behavior, while cognitive neuroscience connects circuit activity to perception, memory, knowledge, and thought—with particular attention here to mathematics, physics, reasoning, and language. Behavioral experiments, neural recordings, computational models, and targeted interventions provide complementary evidence. Across subfields, the organizing questions are what information a system represents, how that structure is formatted, how experience reshapes it, and how downstream circuits put it to use.

## 1. Neural systems, experiments, and data

### Organization across scales

Neurons integrate synaptic inputs and fire action potentials, or **spikes**, shaped by membrane properties, dendrites, and synaptic interactions. Feedforward pathways transform inputs, feedback pathways send signals to earlier stages, and recurrent connections allow past activity to shape ongoing processing. A recorded **population** is a sample of jointly analyzed neurons; a **circuit** additionally specifies their connectivity and interactions.

Functional specialization coexists with distributed computation. Sensory and association areas transform and combine inputs; hippocampal systems support episodic and relational memory; temporal systems contribute to conceptual knowledge and language. The **multiple-demand (MD) network**, spanning frontal and parietal cortex, engages across diverse tasks, dynamically encoding task-relevant information, rules, and subgoals as behavioral demands shift.

Language-selective and MD populations often lie side by side yet exhibit distinct response profiles. **Functional localizers** identify such populations via independent task contrasts, complementing anatomical landmarks. This distinction matters whenever language, mathematics, and reasoning intersect: parsing a verbal instruction, representing a mathematical relation, holding an intermediate value, and selecting a response place separate demands within a single trial.

Imaging studies and patients with severe language impairment show that nonlinguistic calculation and reasoning can persist even when language processing is disrupted. Such dissociations motivate separating mature language systems from nonlinguistic reasoning, while leaving room for language in concept acquisition, communication, and verbal strategy—making adult functional organization and developmental roles complementary questions.[^functional-organization]

### What the measurements capture

| Measurement | Common data | Scientific interpretation |
|---|---|---|
| Behavior, eye tracking, and movement | Choices, reaction times, continuous reports, gaze, pupil size, trajectories | Index performance, sampling, strategy, and timing. Movement and arousal often carry explanatory signal rather than mere nuisance variance. |
| Intracellular electrophysiology | Membrane voltage and currents | Current clamp injects current to record voltage; voltage clamp holds membrane voltage to measure ionic or synaptic currents. |
| Extracellular electrophysiology | Waveforms, sorted spike times, single- and multi-unit activity | Event-based samples of neuronal output; spike sorting assigns waveforms to putative units. |
| Local field potentials (LFP), electrocorticography (ECoG), stereo-EEG (sEEG), electroencephalography (EEG), and magnetoencephalography (MEG) | Electrical or magnetic time series | Spatially summed population currents shaped by source geometry, volume conduction, and electrode placement. |
| Calcium imaging | Fluorescence movies, cellular traces, inferred events | Indicator-dependent signals requiring successive estimation steps (motion correction, cell extraction, activity deconvolution). |
| Functional MRI (fMRI) | Blood-oxygen-level-dependent (BOLD) time series and voxel patterns | Indirect hemodynamic signals from which task effects or multivoxel patterns are estimated. |

Field potentials do not directly measure mean firing rate: referencing, volume conduction, spatial summation, and recording geometry all mediate their relationship to spiking.[^fields]

Similarly, calcium indicator kinetics smear brief spiking over time, and deconvolution estimates underlying activity under an assumed response model. Fluorescence traces, inferred spike rates, and fitted latent trajectories therefore carry distinct interpretations and uncertainties.[^neural-data]

Optogenetics, electrical stimulation, pharmacology, transcranial magnetic stimulation (TMS), and lesions act as **interventions** that perturb neural systems, evaluated jointly through neural and behavioral effects.

### Tasks and sampling

A **trial** is a single experimental repetition, a **condition** specifies task-variable settings, and a **session** is one recording period. Delayed comparisons separate encoding, maintenance, comparison, and response; contextual decisions vary which stimulus dimension governs choice; feedback tasks probe learning from outcomes. Such compact human and nonhuman-primate tasks bridge physiology to higher cognition.

Event alignment shapes what an analysis reveals. A brief pre-movement burst can appear sustained when averaged to stimulus onset across variable reaction times. Trial averages highlight reproducible event-locked structure, whereas single trials preserve timing jitter, errors, movement, and internal state.

Trials, neurons, sessions, stimuli, and individuals define distinct sampling units. A **pseudo-population** pooled across nonsimultaneous sessions preserves condition-averaged responses but cannot recover true shared single-trial fluctuations. Human intracranial recordings also reflect clinically determined coverage. Cross-species comparisons work best when they specify the task, learned competence, and computation being compared.

## 2. Cognition: Knowledge, structure, and use

### Memory, attention, and control

**Episodic memory** encodes specific experiences; **semantic memory** stores conceptual knowledge reusable across contexts. Semantic cognition spans both conceptual organization and controlled retrieval: recognizing a hammer as a tool and judging whether it is metallic draw on different features of the same concept. The hub-and-spoke framework links modality-specific features to cross-modal conceptual integration.

**Attention** prioritizes information, **working memory** maintains it for ongoing computation, and **cognitive control** aligns processing and action with current goals. Remembering an item, prioritizing it, selecting it for an operation, and executing a response are separable stages revealed differently by persistent firing, dynamic population trajectories, and altered responses to new inputs.

Panichello and Buschman trained monkeys to remember colors at two locations and later select one for report. Color representations initially occupied location-specific population subspaces; after selection, the chosen item rotated into a shared subspace aligned for readout. Varying the report color wheel's orientation dissociated remembered color from fixed saccade direction. Selection thus combined prioritization with representational reformatting across weighted neural combinations, where individual neurons participate in multiple subspaces.[^memory-selection]

### Number, mathematical structure, and space

Approximate quantity discrimination, exact counting, symbolic notation, and mathematical inference are related yet distinct capacities. Reciting number words does not by itself establish cardinality; exact counting coordinates one-to-one correspondence, stable order, and the cardinal principle linking the final count word to set size.

Mathematical learning repeatedly reorganizes units and operations. Place value allows 402 to be regrouped as three hundreds, nine tens, and twelve ones; fractions require coordinating magnitude with unit size and revising whole-number intuitions (multiplying by one-half shrinks a positive quantity). Conceptual understanding and procedural fluency develop reciprocally as each illuminates the other.

Geometry likewise separates appearance, transformation, category membership, and proof. Rotation preserves shape while changing orientation; inclusive definitions make every square a rectangle. Testing examples supports a conjecture, whereas proof explains why a conclusion holds for all instances satisfying the premises. Symbols, diagrams, and spatial layouts scaffold these operations by keeping quantities, groupings, and intermediate results ready for manipulation.

### Learning, development, and expertise

Learning can expand knowledge, speed up an operation, or shift strategy selection—faster arithmetic often reflects switching from calculation to direct fact retrieval. Retention tests measure persistence, while transfer tests probe recognition and reuse in new contexts. Error patterns help separate mechanisms: retrieving a neighboring fact differs from executing a valid procedure on the wrong intermediate quantity.

Qin and colleagues linked longitudinal shifts in children's arithmetic strategies to fMRI activity during addition. Increased retrieval correlated with rising hippocampal activation and declining frontoparietal activation, whereas adolescents and adults showed lower hippocampal responses and more stable multivoxel patterns across problems. Combining within-child longitudinal change with cross-sectional age comparisons showed that building retrievable knowledge and deploying consolidated knowledge engage distinct neural dynamics.[^learning]

**Plasticity** denotes neural change (synaptic efficacy or intrinsic excitability), **learning** denotes behavioral or computational change, and **consolidation** denotes the stabilization and reorganization of memories over time. Practice sharpens routine operations, whereas flexible expertise also knows when a procedure applies and when a problem needs restructuring.

### Physical understanding and causal reasoning

Physical prediction tracks objects, relations such as support or collision, uncertain initial states, and plausible outcomes. Mental simulation propagates state estimates forward, complemented by rules and learned regularities. Output format matters: sketching a released pendulum's path can diverge sharply from timing when to release or where to catch it, showing how accurate action prediction coexists with flawed explicit reasoning.[^physics]

Causal knowledge distinguishes **structure** (which variables influence which) from **strength** (influence magnitude under an assumed mechanism). Observing a correlation differs from intervening on the generating process, and counterfactual reasoning uses evidence from what actually occurred to evaluate how the event would have unfolded under an alternative cause.

Scientific learning introduces new variables, restructures explanations, and reshapes retrieval cues, yet access to formal concepts remains sensitive to time pressure, phrasing, and familiarity. Expertise shifts which similarities guide transfer—grouping problems by underlying principle rather than surface objects.

### Relations, logic, and language

A relation separates **roles** from their **fillers**: a teacher lending a book to a student and a librarian lending a camera to a photographer share relational structure across disjoint participants. Analogical transfer requires retrieving a relevant source, mapping its relations, and adapting its solution—and spontaneously discovering an analogy is far harder than understanding one supplied outright.

**Compositionality** specifies how meaning arises from parts and their combination. "The dog chased the person" and its role-reversed counterpart share identical words yet denote different events. Quantifier scope similarly alters truth conditions: "Every student read a book" allows different books per student, whereas "There is a book every student read" requires one shared book. Reusable components must therefore pair with explicit bindings specifying the current instance.[^composition]

Deductive validity defines what follows from premises; cognitive accounts further explain how people interpret premises, represent possibilities, and make systematic errors. Sentence comprehension likewise builds hierarchical structure incrementally, combining words into phrases that act as units in larger expressions. Across number, language, and action planning, a central question is how parts chunk into reusable units for downstream operations.

## 3. Models and scientific explanation

### Explanatory roles and model families

Marr's levels separate the computational problem, the representations and algorithms that solve it, and the physical implementation. Independently, models differ in explanatory role: descriptive models characterize regularities, process or mechanistic models specify how they arise, and normative models derive solutions for stated objectives and constraints. A single model can contribute across multiple roles.

| Model family | Core variables and operations | Typical explanatory work |
|---|---|---|
| Signal detection and evidence accumulation | Noisy evidence, criterion, starting point, decision boundary | Sensitivity, bias, choices, and reaction-time distributions. |
| Learning and probabilistic models | Values, beliefs, prediction errors, state estimates, update rules | Feedback learning, adaptation, uncertainty, and causal inference. |
| Relational and compositional models | Objects, roles, bindings, rules, structured operations | Analogy, systematic generalization, reasoning, and language interpretation. |
| Neural response models | Stimulus features, task covariates, spike history, observation models | Response prediction and separation of conditional effects. |
| Population and task-trained networks | Shared states, inputs, connectivity, dynamics, readouts | Candidate circuit computations compared against behavior and neural data. |

Diffusion decision models link drift rate (evidence quality), boundary separation (caution), and nondecision time to joint predictions of choices and reaction times; examining accuracy alongside correct and error RT shapes separates these parameters.

Bayesian inference combines priors with likelihoods to form posteriors. A basic reinforcement-learning rule, $Q_{t+1}=Q_t+\alpha(r_t-Q_t)$, shifts the chosen option's value $Q$ toward outcome $r$ at learning rate $\alpha$. Learning rate, choice policy, forgetting, and perseveration are independent modeling choices; when model-derived values or prediction errors enter neural regressions, they carry those behavioral assumptions with them.[^behavior-models]

### Population dynamics and readout

A population activity pattern defines a point in state space whose evolution traces a trajectory. State-space models specify both latent dynamics and an observation mapping; low-dimensional trajectories gain cognitive meaning through their ties to task variables, behavior, and model operations.[^neural-data]

In continuous time, $\dot{\mathbf x}=F(\mathbf x,\mathbf u)$ relates state $\mathbf x$ and input $\mathbf u$. With input fixed, a **fixed point** satisfies $F(\mathbf x,\mathbf u)=\mathbf 0$, and an **attractor** draws nearby trajectories toward itself. Attractors model memory maintenance and error recovery, whereas transient dynamics organize sequential computation. External inputs steer trajectories and contextual cues can reconfigure effective dynamics, so recurrent and input-driven mechanisms are routinely analyzed together.

Stable memory does not require static neural firing. Activity can drift along null directions of a content-sensitive readout while preserving a stable readout, or rotate upon selection into a format usable by downstream operations—patterns diagnosed via cross-time and cross-condition decoding. A **subspace** is linear, whereas a **manifold** may be curved.

In Mante and colleagues' contextual decision task, monkeys judged either motion or color in the same stimulus. Prefrontal recordings and a trained RNN showed how context can gate incoming sensory evidence into selective integration, allowing irrelevant features to enter population activity without driving choice.[^context]

### Perturbations and causal contribution

In a mouse delayed-action task, Li and colleagues showed that a choice-related population mode recovered after transient unilateral inhibition even while other population modes remained displaced.[^perturbation]

Targeted optogenetics and precise timing help isolate contributions of cell types, pathways, and task epochs. Because perturbation effects spread through recurrent circuits and outlast stimulation, behavioral bias, sensitivity, latency, and neural recovery jointly constrain causal interpretation.

### Choosing abstractions and evaluating explanations

Useful abstractions keep the distinctions the question demands—units and operations for arithmetic, relational mappings for analogy, evidence and readout for decisions. Explanatory economy turns on insight, not model size alone.

Progress often sharpens a broad question into a concrete contrast: separating stored knowledge from retrieval, predicting a cognitive step over time, or identifying which neural mode recovers alongside behavior. Reproducible phenomena, better estimators, and candidate mechanisms are all substantive contributions.

Evidence matches the claim and research stage: exploratory patterns merit study before mechanisms are settled, and models can isolate informative latent variables before their biological implementation is known. Competing accounts become decisive when they diverge on errors, timing, learning, transfer, or perturbation responses.

## 4. Analyzing behavior and neural data

### Behavioral and neural response measures

| Question | Common analyses | What the result captures |
|---|---|---|
| How does evidence shape behavior? | Psychometric curves, thresholds, signal detection measures | Sensitivity, response bias, and lapse rate (threshold definitions are task-specific). |
| What process generates responses? | RT distributions, continuous-error models, trial-history models | Timing, precision, swap errors, strategy mixtures, and sequential learning. |
| How does a neuron respond? | Raster plots, PSTHs, tuning curves, regression, point-process models | Event timing, condition selectivity, and dependence on inputs and spike history. |
| How variable is activity within and across cells? | Fano factor (count variance/mean), signal and noise correlations, covariance | Trial-to-trial count variability, shared mean tuning, and shared within-condition fluctuations. |
| How is activity structured in time? | Event-related potentials/fields, time–frequency power, phase consistency, burst analysis | Event locking, spectral structure, and transient rhythmic bursts. |
| How do regions interact? | Cross-correlation, coherence, conditional-history and effective-connectivity models | Statistical dependence or model-based directed influence under stated assumptions. |

Signal detection theory separates **sensitivity** from **criterion**: under an equal-variance Gaussian model, $d'=\Phi^{-1}(H)-\Phi^{-1}(F)$, where $H$ and $F$ are hit and false-alarm rates and $\Phi^{-1}$ is the standard-normal quantile function. Shifting willingness to respond "present" moves criterion without changing sensitivity. Psychometric slope, threshold, and lapse rate capture distinct features of stimulus–response mapping.

Firing-rate estimates (in spikes/s) depend on the counting window: for illustration, 8 spikes across 40 trials in a 20 ms window equal 0.2 spikes/trial, or 10 spikes/s, while the raster still preserves which trials spiked and when. The Fano factor likewise depends on both condition and window length.

### Signal processing and response models

Filtering and normalization alter the measured quantity. Temporal filters blur event onsets, and zero-phase filters can leak post-event changes into pre-event samples. Baseline subtraction preserves original units, whereas ratios, percent changes, and z-scores express relative shifts. Standardizing neurons before principal component analysis (**PCA**) changes how strongly each cell shapes the variance spectrum.

Generalized linear models for spikes pair an observation distribution with a link function: in a log-link model, each coefficient represents a change in log firing rate (a multiplicative rate ratio after exponentiation). In fMRI's general linear model, event regressors are convolved with a hemodynamic response function to predict BOLD; raw beta weights depend on design scaling, whereas $t$-statistics incorporate estimation uncertainty. Despite sharing the acronym **GLM**, these frameworks follow distinct conventions and answer different questions.

Spectral power, oscillation frequency, burst rate, and firing rate are distinct quantities. Averaging single-trial power differs from taking the power of the trial-averaged signal: strong activity with jittered phase produces high total power but a weak event-related average. **Inter-trial phase coherence (ITPC)** measures phase alignment across trials without amplitude, while time–frequency transforms trade temporal against frequency resolution. Spectral shifts can arise from narrowband oscillations, broadband aperiodic slope changes, or brief bursts. Coherence captures frequency-specific coupling, but its interpretation depends on the estimator, volume conduction, and unobserved common input.[^connectivity]

### Population structure and information

PCA finds orthogonal directions of maximum variance; factor analysis separates shared from private variance; latent dynamical models explicitly govern state evolution. PCA **loadings** define the axes, while **scores** project observations onto them. Centering, scaling, and analyzing single trials versus condition averages all alter the extracted structure.[^neural-data]

**Encoding** predicts neural activity from stimulus or task features; **decoding** predicts external variables from activity. **Representational similarity analysis (RSA)** summarizes condition geometry in a **representational dissimilarity matrix (RDM)**, enabling comparisons across brains, modalities, or models whose channels do not correspond.[^representations]

Discriminability depends on the separation of condition means relative to within-condition noise covariance: large mean differences can overlap heavily, while small shifts become reliable along low-noise directions. High variance therefore does not guarantee high task information, and information can also reside in temporal patterns or distribution shape.

Choice of distance metric determines what geometry is preserved. Correlation distance emphasizes relative pattern shape; Mahalanobis distance scales differences by noise covariance (**whitening** transforms coordinates so estimated noise covariance equals the identity). Cross-validated estimators such as **crossnobis** reduce noise-induced positive bias—allowing sampling noise to yield slightly negative estimates even though true squared distances are nonnegative. Because RDM entries share conditions, their pairs are not statistically independent.

Cross-decoding tests whether a readout transfers across stimuli, contexts, or response mappings; temporal generalization trains at one time point and tests across all others on held-out trials to track persistence and recurrence. Pairing neural generalization with behavioral transfer links representational format directly to performance.

### Prediction and statistical inference

| Target | Common measures | Interpretation |
|---|---|---|
| Classification | Accuracy, balanced accuracy, ROC-AUC | Correct decisions, class-balanced performance, or threshold-free ranking. |
| Continuous responses | MSE, RMSE, MAE, correlation, test-set $R^2$ | Numerical discrepancy versus linear covariation (high $r$ can mask scale/offset errors). |
| Probabilistic models | Held-out log-likelihood, predictive density, deviance | Probability assigned to observed data, accounting for predicted uncertainty. |
| Representational models | RDM correspondence, held-out response prediction, reliability, noise ceilings | Agreement relative to measurement reliability and the chosen generalization split. |

MSE averages squared errors, RMSE returns error to response units, and MAE averages absolute errors. Test-set $R^2=1-\mathrm{SSE}/\mathrm{SST}$ compares residual sum of squares to total variation about a reference mean; it can be negative and generally differs from $r^2$. Likelihood gains in bits/spike depend on the chosen baseline rather than automatically measuring stimulus–response mutual information. A noise ceiling estimates the maximum agreement achievable given data reliability for that specific metric.

Training, model selection, and testing must remain separate, and holding out trials, stimuli, time blocks, sessions, or participants tests distinct forms of generalization. Any data-dependent preprocessing, feature selection, or alignment belongs inside cross-validation folds. Parameter recovery and posterior predictive checks verify what a model can identify and which behavioral signatures it actually reproduces.[^behavior-models]

Statistical inference must respect the sampling hierarchy: recording more neurons does not increase the number of independent animals. Hierarchical models, block resampling, and design-respecting permutations preserve dependency structure; within-subject contrasts leverage paired measurements, while **partial pooling** estimates individual differences while sharing strength across subjects. Multiple-comparison methods control different error rates—a significant cluster does not constitute a corrected test at each individual time point or a precise onset estimate. Report effect sizes and uncertainty alongside significance.

## 5. Terminology and reporting

| Terms | Key distinction |
|---|---|
| Representation / readout | How information is structured vs. how a downstream circuit extracts it. |
| Selectivity / mixed selectivity | Differential condition responses vs. joint sensitivity to multiple variables and their interactions. |
| Abstraction / invariance / generalization | Reusable structure vs. preservation under a transformation vs. performance on unseen conditions. |
| Recurrent / recursive | Closed loops of neural interaction vs. rules applied inside structures they generate. |
| Inhibition / suppression | Applies to synapses, firing rates, actions, or competing memories; specify the level. |
| Signal / noise | Relative to the covariates and mean model; unexplained variance may still be structured. |
| Reliability / robustness / recovery | Repeatability vs. stability under perturbation vs. return of a specific property. |

Effective reporting names the measured quantity, comparison, and scope directly—for example: "Rule decoding generalized to a new response mapping"; "Adding spike-history terms improved held-out log-likelihood"; "Choice-related activity recovered after perturbation while other population modes remained displaced."

## 6. Selected references

[^functional-organization]: Fedorenko, Piantadosi & Gibson (2024). [Language is primarily a tool for communication rather than thought](https://doi.org/10.1038/s41586-024-07522-w). *Nature*. Language-selective systems and nonlinguistic cognition; the paper also advances a broader functional thesis.

[^fields]: Buzsáki, Anastassiou & Koch (2012). [The origin of extracellular fields and currents—EEG, ECoG, LFP and spikes](https://doi.org/10.1038/nrn3241). *Nature Reviews Neuroscience*. Signal generation and recording scales.

[^memory-selection]: Panichello & Buschman (2021). [Shared mechanisms underlie the control of working memory and attention](https://doi.org/10.1038/s41586-021-03390-w). *Nature*. Selection and the population format of remembered information.

[^learning]: Qin et al. (2014). [Hippocampal-neocortical functional reorganization underlies children's cognitive development](https://doi.org/10.1038/nn.3788). *Nature Neuroscience*. Arithmetic strategies and developmental neural change.

[^physics]: Smith, Battaglia & Vul (2018). [Different Physical Intuitions Exist Between Tasks, Not Domains](https://doi.org/10.1007/s42113-018-0007-3). *Computational Brain & Behavior*. Task-dependent physical judgments.

[^composition]: Frankland & Greene (2020). [Concepts and Compositionality: In Search of the Brain's Language of Thought](https://doi.org/10.1146/annurev-psych-122216-011829). *Annual Review of Psychology*. Roles, binding, and structured thought.

[^behavior-models]: Wilson & Collins (2019). [Ten simple rules for the computational modeling of behavioral data](https://doi.org/10.7554/eLife.49547). *eLife*. Behavioral models and their evaluation.

[^neural-data]: Paninski & Cunningham (2018). [Neural data science: accelerating the experiment-analysis-theory cycle in large-scale neuroscience](https://doi.org/10.1016/j.conb.2018.04.007). *Current Opinion in Neurobiology*. Observation models and population analysis.

[^context]: Mante, Sussillo, Shenoy & Newsome (2013). [Context-dependent computation by recurrent dynamics in prefrontal cortex](https://doi.org/10.1038/nature12742). *Nature*. Context, population activity, and selective integration.

[^perturbation]: Li, Daie, Svoboda & Druckmann (2016). [Robust neuronal dynamics in premotor cortex during motor planning](https://doi.org/10.1038/nature17643). *Nature*. Population recovery and behavior after perturbation.

[^connectivity]: Bastos & Schoffelen (2016). [A tutorial review of functional connectivity analysis methods and their interpretational pitfalls](https://doi.org/10.3389/fnsys.2015.00175). *Frontiers in Systems Neuroscience*. Cross-signal relationships and recording effects.

[^representations]: Diedrichsen & Kriegeskorte (2017). [Representational models: A common framework for understanding encoding, pattern-component, and representational-similarity analysis](https://doi.org/10.1371/journal.pcbi.1005508). *PLOS Computational Biology*. A unified treatment of representational hypotheses.
