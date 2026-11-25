# Computational neuroscience: Core concepts

Computational neuroscience studies how nervous systems generate activity, process information, learn, and guide behavior—from the ionic basis of a single spike to the circuit computations underlying perception and cognition. Mathematical theory, simulation, statistical analysis, and behavioral modeling complement one another: mechanistic models show how interactions generate a phenomenon, while statistical methods establish what structure noisy, incomplete observations actually support. Neural data analysis sits at the center of this work. A complete picture of the field therefore spans biophysics, network theory, coding, learning, and cognition rather than any single model class.[^statistics]

## 1. Neurons, experiments, and data

### Neurons and circuits

Neurons integrate synaptic input and fire action potentials, or **spikes**. Membrane capacitance, ion channels, dendritic morphology, and synaptic conductances govern excitability and response dynamics. Excitatory and inhibitory inputs promote or suppress spiking according to synaptic reversal potentials, conductances, and postsynaptic state; dendrites themselves can perform nonlinear integration rather than passively relaying signals to the soma.

A coarser description uses **firing rate**, expressed in spikes/s (often written Hz). Depending on context, firing rate may mean a spike count divided by a window length, a time-varying rate averaged across repeated trials, or activity averaged across a population. Each averaging operation discards different structure: spike timing, refractoriness, and spike-frequency adaptation carry temporal information absent from a single mean rate.[^spikes]

Circuit architecture matters at every scale. Feedforward pathways pass signals up a hierarchy; feedback pathways send signals to earlier stages; recurrent connections form internal loops. Most circuits combine all three. Likewise, a model unit may represent a single neuron, a neuronal population, or an abstract computational variable, depending on the level of abstraction.

### What the measurements capture

| Measurement | Common quantities | Interpretation |
|---|---|---|
| Intracellular electrophysiology | Membrane potential, ionic and synaptic currents | Current clamp injects current to record voltage; voltage clamp holds membrane voltage to measure ionic or synaptic currents. |
| Extracellular electrophysiology | Spike trains, spike counts, single- and multi-unit activity | Spike sorting assigns extracellular waveforms to putative units. Recordings sample only a small fraction of the underlying circuit. |
| Calcium imaging | Fluorescence, calcium transients, $\Delta F/F$ | Signals reflect calcium and indicator kinetics. Deconvolution estimates underlying activity rather than directly measuring spike times. |
| Local field potentials (LFP), electroencephalography (EEG), and magnetoencephalography (MEG) | Electrical or magnetic time series; spectral power, phase, coherence | Reflect spatially summed population currents shaped by source geometry, volume conduction, and electrode placement—not mean firing rate. |
| Functional MRI (fMRI) | Blood-oxygen-level-dependent (BOLD) responses, voxel patterns, functional connectivity | Indirect hemodynamic measure with spatial and temporal scales distinct from electrophysiology. |
| Behavior and psychophysics | Choices, reaction times, movement kinematics, psychometric functions | Direct constraints on computational accounts of strategy and performance, not merely labels attached to neural data. |

Raw measurements, estimated neural activity, and inferred latent variables are distinct quantities: a fluorescence trace, a deconvolved activity estimate, and a fitted latent trajectory do not share the same meaning or uncertainty. Binning and smoothing fix temporal resolution, while normalization and baseline correction shape every downstream comparison.

### Trials, variability, and behavior

A **trial** is a single task attempt or experimental repetition; a **condition** specifies stimulus or task settings; a **session** is one recording period. Trial-averaged responses, often summarized as a peristimulus time histogram (**PSTH**), isolate event-locked structure, whereas single-trial analyses resolve fluctuations in amplitude, timing, and internal state. A **pseudo-population** assembled from nonsimultaneous sessions captures condition-averaged responses but cannot recover true trial-by-trial covariation across neurons.

Neural activity reflects stimuli, actions, task rules, learning history, and internal state. **Evoked** and **spontaneous** activity distinguish recording conditions rather than meaningful signals from irrelevant fluctuations. Trial-to-trial variability can arise from stochastic spiking, unobserved inputs, movement, arousal, or strategy shifts. Statistically, **noise** is defined relative to a conditioning set or mean model: variation treated as noise in one analysis may become predictable once additional variables are measured.[^coding]

Controlled tasks isolate specific variables; natural behavior exposes tighter coupling among sensory input, action, and internal state. Interpreting any tuning curve or population trajectory therefore depends on the task, time window, recorded signal, and conditioning variables.

## 2. Neural computation

### Coding, representation, and readout

**Neural coding** relates neural responses to variables such as stimuli, position, choice, or movement. A **receptive field** specifies the stimulus locations, features, and temporal structure that drive a response; a **tuning curve** describes mean response as a function of a variable; **selectivity** denotes differential responses across stimuli or conditions.

Population codes distribute information across neurons. **Mixed selectivity** combines sensitivity to multiple variables, often nonlinearly. **Sparse coding** characterizes response distributions: population sparseness measures how few neurons respond to a given stimulus, whereas lifetime sparseness measures how selectively one neuron responds across stimuli. A code can be simultaneously sparse and distributed.

An **encoding model** predicts neural responses from stimuli or covariates, often via a conditional distribution $p(\mathbf r\mid\mathbf s)$. **Decoding** estimates a stimulus, choice, or behavioral variable from neural activity. **Readout** focuses on how a downstream circuit uses that activity, as in a weighted linear sum of population responses. An analyst's decoder measures information accessible to that decoder; whether the biological circuit reads out the same projection is a separate question.

**Representational geometry** captures distances, similarities, and linear separability among population responses across conditions. Heterogeneous single-neuron tuning can jointly support a simple population readout, allowing complex single-cell responses to coexist with a compact circuit computation—as shown in population analyses of context-dependent decision-making.[^mante]

### Circuit computation and population dynamics

Circuit models link connectivity, cellular properties, and external inputs to collective activity. Recurring motifs include integration, gain modulation (scaling response amplitude or sensitivity), divisive normalization (scaling responses by a pooled activity signal), competition, and recurrent amplification. These motifs define effective computations without fixing a unique cellular mechanism.

Dynamical systems express state evolution through equations such as $\dot{\mathbf x}=F(\mathbf x,\mathbf u)$, with state $\mathbf x$ and input $\mathbf u$. Each population pattern is a point in **neural state space**, and its evolution traces a **trajectory**. A trajectory is one realization; the dynamics define the rule governing evolution across inputs. Both recurrent coupling and external drive shape trajectories.

With inputs held fixed, a **fixed point** is a state where the vector field vanishes ($F(\mathbf x,\mathbf u)=\mathbf 0$). An **attractor** is a set toward which nearby trajectories converge, such as a stable fixed point or limit cycle. Attractor models explain persistent activity and continuous-variable memory, while oscillatory and transient dynamics account for rhythms and time-varying or sequential computations—useful links, not rigid one-to-one assignments. **Balanced networks** operate in regimes where strong excitation and inhibition largely cancel, producing asynchronous, irregular spiking. Balance refers to input currents and network dynamics, not equal numbers of excitatory and inhibitory neurons.

Dimensionality reduction summarizes population activity in fewer coordinates. **Principal component analysis (PCA)** finds directions of maximum variance; **factor analysis (FA)** separates shared variability from neuron-specific noise; latent dynamical models explicitly govern hidden-state evolution. Empirically, a **neural manifold** refers to a low-dimensional set near which activity concentrates; unlike a linear subspace, a manifold may be curved. Inferred coordinates need not map one-to-one onto cognitive variables. Representational analyses characterize geometric relationships among patterns, whereas dynamical analyses ask how those patterns evolve; the two perspectives work best together.[^statistics]

### Goals, constraints, and inference

**Normative models** ask what computation or strategy best fits a specified objective, environmental statistics, and constraints—so optimality is always conditional on those assumptions. Coding capacity, noise, metabolic cost, response latency, and action cost can all shape the solution.

**Efficient coding** asks how limited resources should represent inputs, explaining receptive-field structure, redundancy reduction, and adaptation. **Bayesian inference** combines a prior with a likelihood to compute or approximate a posterior. **Predictive coding** typically denotes inference schemes in which predictions and prediction errors update internal representations, though it also refers to redundancy reduction in sensory coding. Explicit models can link these ideas, yet a coding objective, an inference principle, and a specific inference algorithm remain distinct levels of explanation.[^prediction]

At the behavioral level, **signal detection theory** separates sensitivity from decision criterion, while **evidence-accumulation models** track noisy integration over time. **Reinforcement learning** models adaptation through environmental interaction: a value function estimates expected return, a policy maps states to actions, and reward prediction errors measure the discrepancy between received outcomes—plus updated future-value estimates in temporal-difference learning—and prior expectations. **Optimal control**, including optimal feedback control, ties state estimation and action selection to a cost function and underpins much of sensorimotor modeling.[^cognition]

### Learning and plasticity

Learning refers to experience-driven changes in behavior or computation; **plasticity** refers to changes in the neural substrate—synaptic plasticity alters synaptic efficacy, whereas intrinsic plasticity alters cellular excitability. Short-term facilitation and depression reflect activity-dependent changes in transmission; long-term potentiation (**LTP**) and long-term depression (**LTD**) represent persistent strengthening or weakening. Homeostatic plasticity regulates activity to maintain stable operation.

**Hebbian learning** ties synaptic weight changes to pre- and postsynaptic activity. **Spike-timing-dependent plasticity (STDP)** makes relative spike timing explicit, with learning windows varying by synapse, cell type, and recording conditions. **Three-factor learning rules** combine local pre- and postsynaptic activity with a neuromodulatory signal, while an **eligibility trace** preserves a temporary, synapse-specific record of recent activity so delayed feedback can update the relevant synapses.[^learning]

**Credit assignment** asks which synapses, units, or past actions should change to improve an outcome; biological credit assignment adds the constraints of signal origin, routing, and local availability. Backpropagation computes gradients and gradient descent updates parameters—powerful tools for training models, though explaining the computation implemented by a trained network and explaining how a biological circuit learns it are separate modeling goals.[^cognition]

## 3. Models and explanation

### Levels of analysis and explanatory roles

Marr's levels distinguish the computational problem and its rationale, the representations and algorithms that solve it, and the physical implementation. They are neither anatomical scales nor sequential phases of a project.[^statistics]

A complementary distinction classifies what explanatory work a model does:

| Explanatory role | Central question | Examples |
|---|---|---|
| Descriptive / phenomenological | What regularities and statistical structure characterize the data? | Tuning curves, statistical encoding models, population summaries. |
| Mechanistic | What components and interactions generate the phenomenon? | Ionic-current models, feedback circuits, dynamical networks implementing a computation. |
| Normative | What solution best satisfies a stated objective under given constraints? | Efficient coding, Bayesian observers, optimal control. |

These roles overlap and carry no intrinsic hierarchy of value. A descriptive model can uncover a crucial regularity, and a mechanistic model can operate at an effective circuit level without reconstructing every synapse. Labeling a model "mechanistic" identifies the process it proposes—not proof that the biological system uses that exact mechanism.[^models]

### Common model classes

| Model class | Core abstraction | Typical applications |
|---|---|---|
| Conductance-based and compartmental models (e.g., Hodgkin–Huxley) | Membrane voltage and ionic conductances; multicompartment versions add morphology and spatial coupling. | Excitability, firing patterns, dendritic integration, pharmacological effects. |
| Integrate-and-fire models (LIF, AdEx) | Input integration, threshold crossing, reset, and optional adaptation. | Spike generation and large spiking networks at lower computational cost. |
| Rate models (Wilson–Cowan, rate RNNs) and attractor networks (e.g., Hopfield) | Interacting activity variables retaining chosen collective dynamics. | Population feedback, associative memory, decisions, temporal computation. |
| Linear–nonlinear (LN), linear–nonlinear–Poisson (LNP), and generalized linear models (GLMs) | Stimulus filters, response nonlinearities, observation model, optional history/coupling terms. | Receptive-field estimation, spike prediction, covariate separation. |
| Latent-variable and state-space models (FA, GPFA, LDS, HMM, SLDS) | Hidden states plus an observation model, differing in smoothness, dynamics, and discrete regimes. | Denoising, single-trial inference, shared variability, population dynamics, behavioral states. |
| Behavioral process models (drift-diffusion, Bayesian observer, RL, optimal control) | Evidence, beliefs, values, policies, state estimates, or action costs. | Choices, reaction times, learning curves, motor control. |
| Task-trained artificial neural networks (CNNs, RNNs, Transformers) | Representations and dynamics shaped jointly by architecture, objective, data, and optimization. | Studying task constraints and comparing candidate computations with neural and behavioral data. |

Model class does not dictate explanatory role: a GLM coupling filter captures conditional statistical dependence rather than necessarily an anatomical synapse, and an RNN can serve as a black-box predictor, a candidate circuit mechanism, or a normative task solver. **Data-driven** models learn structure from observations but still embody modeling assumptions and can incorporate biological or task constraints.[^coding]

Model reduction and coarse-graining build effective descriptions that preserve the responses or dynamical regimes relevant to a question. Because effective parameters often aggregate multiple microscopic processes, they need not correspond one-to-one to individual channels or synapses.

### Task-driven modeling and NeuroAI

Task-driven modeling starts from a computational demand, optimizes a system to meet it, and analyzes the resulting solution. Mante and colleagues paired prefrontal recordings with a task-trained RNN to explain selective integration during context-dependent decisions; Yamins and colleagues trained hierarchical visual networks for object recognition and tested their prediction of held-out higher visual cortical responses. Together, these studies show how task optimization can yield both interpretable circuit mechanisms and quantitatively predictive representations.[^mante][^yamins]

**NeuroAI** spans neuroscience-inspired AI, AI tools for neural analysis, and artificial networks used as brain models. In model–brain comparisons, task performance, neural predictivity, representational similarity, and behavioral alignment measure distinct facets of correspondence. Strong neural predictivity is a substantive result; claiming shared algorithms, learning rules, or biological implementation requires additional targeted tests.[^cognition]

## 4. Modeling choices and scientific progress

A good abstraction preserves what matters for the question. Ionic currents are essential for spike initiation, whereas effective feedback and readout geometry may matter far more for a population-level decision computation. Simplicity is always relative to the explanatory task: stripping irrelevant detail can expose a principle, while complex perceptual or cognitive tasks may genuinely demand large models. Parameter count alone is a poor metric of explanatory economy.[^models][^cognition]

Scientific progress takes many forms: a reproducible tuning relation, a characteristic timescale, a circuit interaction explaining a phenomenon, or an estimator revealing previously hidden structure. Theory identifies consequential assumptions, methods expand what can be measured, and descriptive work establishes phenomena that theories must explain. Each contribution stands on its own while supporting the others.

Biological variability and parameter nonuniqueness are often phenomena to study rather than mere fitting obstacles. Distinct combinations of conductances or synaptic weights can generate nearly identical activity, exposing compensation and robustness across implementations. Marder and Taylor advocate analyzing ensembles of plausible models rather than one representative parameter set—motivating model comparison and sensitivity analysis without making complete identifiability a prerequisite for progress.[^biophysics]

Evidential standards scale with the claim and research stage. An exploratory observation, a candidate mechanism, a validated estimator, and an established theory carry different commitments. Failure in one regime constrains an account primarily in that regime, just as success does not automatically generalize across tasks, brain areas, or species. Stating explicitly what a result explains—and under which conditions—is far more useful than repeatedly adding disclaimers that a mechanism remains unproved.

## 5. Terminology in context

| Term | Common usage and distinctions |
|---|---|
| Activity / response | Activity is general; a response is defined relative to an input, event, or condition. An "enhanced" response requires a stated baseline or comparison. |
| Encoding / representation | Claims that neurons encode or represent a variable rest on tuning, information, or decoding analyses and do not imply a symbolic code or specific biological decoder. |
| Signal / noise | Defined relative to the covariates and mean model. Noise correlation measures correlated trial-to-trial deviations at fixed conditions, not overall correlation. |
| State / latent state | A state characterizes the system at a given time; a latent state is unobserved. "Brain state" can also denote physiological regimes such as wakefulness or sleep. |
| Neural dynamics / learning dynamics | Neural dynamics describe activity evolving over time; learning dynamics describe changes in weights, representations, or behavior across training or experience. |
| Adaptation / plasticity | Adaptation usually refers to adjustment to recent inputs or stimulus statistics; plasticity denotes broader capacity for neural change. Their timescales overlap. |
| Anatomical / functional / effective connectivity | Anatomical = physical pathways; functional = statistical dependence; effective = model-dependent directed influence. Interpretation hinges on estimator and assumptions. |
| Inference | Analysts infer parameters or latent states from data; organisms infer world states from sensory input. Shared mathematics does not imply a shared biological algorithm. |
| Prediction error / residual | A prediction error can be an explicit signal in a learning or inference model; a residual is an observed-minus-predicted fit discrepancy. |
| Dimensionality / subspace / manifold | Describe degrees of freedom and geometry. High-dimensional recordings often contain low-dimensional shared activity; a 2D plot is not an estimate of intrinsic dimension. |
| Low-rank / low-dimensional | Rank is a matrix property (e.g., connectivity); low dimensionality usually characterizes activity. Low-rank weights and low-dimensional activity are related, not synonymous. |
| Stability / robustness / reliability | Stability = response to dynamical perturbations; robustness = preservation under specified shifts; reliability = consistency across repetitions. "Stable representation" can also mean persistence across days. |
| Identifiability / degeneracy | Identifiability asks whether data uniquely determine parameters within a model class; degeneracy describes distinct biological configurations yielding similar function. |
| Ablation / perturbation | Model ablation disables model components; biological ablation removes cells or tissue. Perturbation broadly alters inputs, activity, parameters, or circuitry. |
| Generalization / transfer | Generalization tests unseen data or conditions; transfer tests reuse of learned parameters or representations across tasks or domains. Holding out random trials vs. whole conditions probes different capacities. |

Clear scientific prose names both the quantity and the comparison: "Adding spike-history terms improved held-out log-likelihood"; "The leading principal components captured most of the variance in condition-averaged responses"; "Task training produced a representational geometry matching the neural population." Established terms plus explicit scope convey new results without inventing unnecessary jargon.

## 6. Common analyses and evaluation measures

Summary statistics describe data and evaluation metrics quantify agreement with a target; many quantities serve both roles. No single score captures every relevant aspect of a model or dataset.

### Spiking, variability, and temporal structure

| Property | Common measures | Interpretation |
|---|---|---|
| Response magnitude and structure | Firing rate, PSTH, tuning curve, latency, gain | Summarize activity across time and conditions; window length, event alignment, and averaging are part of the definition. |
| Spiking variability | Fano factor $\mathrm{Var}(N)/\mathbb E[N]$; ISI $\mathrm{CV}=\mathrm{SD}(\mathrm{ISI})/\mathbb E[\mathrm{ISI}]$ | Fano factor summarizes count variability across trials at fixed condition and window; CV summarizes interval irregularity. Poisson statistics are a reference, not a universal law. |
| Covariation across neurons | Signal correlation, noise correlation, covariance | Signal correlation compares condition-averaged tuning; noise correlation compares within-condition trial deviations. |
| Temporal structure and rhythms | Autocorrelation, cross-correlation, power spectral density, coherence, phase locking | Capture temporal, spectral, and phase relations; coherence alone does not establish directed causal influence. |
| Information in neural responses | Mutual information, information rate, Fisher information | Mutual information measures statistical dependence; Fisher information quantifies local sensitivity of a response distribution to a parameter. Estimates depend on sampling and model assumptions. |

### Prediction, decoding, and behavior

| Target | Common measures | Interpretation |
|---|---|---|
| Continuous responses | MSE, RMSE, MAE, $R^2$, Pearson $r$ | Error metrics penalize numerical discrepancies; correlation measures linear covariation and can stay high despite scale or offset errors. |
| Probabilistic and spike models | Held-out log-likelihood, predictive log density, deviance explained, bits/spike | Evaluate full predictive distributions against data or a baseline, conditional on the observation model and available information. |
| Classification and detection | Accuracy, balanced accuracy, ROC-AUC, $d'$ | Accuracy scores discrete decisions; AUC integrates across thresholds; $d'$ isolates sensitivity from response criterion in signal detection theory. |
| Behavioral models | Choice likelihood, psychometric threshold and slope, RT distributions, trajectory error | Evaluate choices, sensitivity, timing, and movement; matching aggregate accuracy does not guarantee matching error patterns or RT distributions. |

For prediction, the coefficient of determination $R^2=1-\mathrm{SSE}/\mathrm{SST}$ can be negative on held-out data and does not generally equal $r^2$. Explained variance, fraction of explainable variance explained, and noise-corrected predictivity vary in normalization, so the reported formula defines the quantity.

A standard likelihood score for spike prediction is

$$
\mathrm{bits/spike}
=\frac{\ell_{\mathrm{model}}-\ell_{\mathrm{baseline}}}
{N_{\mathrm{spikes}}\ln 2},
$$

with natural log-likelihoods and a baseline typically assigning each neuron its constant mean rate. The score quantifies predictive gain over that baseline, not automatically stimulus–response mutual information. The Neural Latents Benchmark scores **co-smoothing**—predicting held-out neurons from simultaneously recorded neurons on test trials—under a Poisson observation model, whereas **forward prediction** holds out future time steps. The same scoring rule can evaluate distinct prediction problems.[^nlb]

### Population structure and model–brain comparisons

| Property | Common methods and measures | Interpretation |
|---|---|---|
| Linear dimensionality and variance | Explained variance ratio, eigenspectrum, participation ratio | Participation ratio $D_{\mathrm{PR}}=(\sum_i\lambda_i)^2/\sum_i\lambda_i^2$ (for covariance eigenvalues $\lambda_i$) summarizes linear spectral dimensionality, not general nonlinear manifold dimension. |
| Representational geometry | Representational similarity analysis (RSA), RDM comparisons | Compare pairwise distance structure across matched stimuli or conditions; distance metric, comparison statistic, and noise treatment all matter. |
| Subspace and representation alignment | Canonical correlation analysis (CCA), principal angles, centered kernel alignment (CKA) | CCA finds correlated linear projections, principal angles compare subspaces, and CKA compares centered sample-similarity matrices. Different invariances make them non-interchangeable.[^cka] |
| Reliability and explainable variance | Split-half reliability, noise ceilings, fraction of explainable variance explained | Benchmark model fit against reproducible data variance. A noise ceiling bounds a specific metric and measurement, not mechanistic understanding.[^yamins] |

Evaluation depends critically on the data split and conditioning information. Holding out trials, stimuli, neurons, or sessions tests different forms of generalization; for temporally correlated data, random time-point splits leak context that independent trial or block splits prevent. When a readout is fitted, scores reflect both the representation and the readout's capacity. Every metric belongs to a specific target, conditioning set, and test split—never simply to a model's name.[^coding][^nlb]

Standard measures make results directly comparable. When a new metric is warranted, its value lies in its explicit definition and relation to existing quantities; renaming a familiar statistic adds nothing.

## 7. References

[^statistics]: Kass et al. (2018). [Computational neuroscience: Mathematical and statistical perspectives](https://pmc.ncbi.nlm.nih.gov/articles/PMC6454918/). *Annual Review of Statistics and Its Application*. Connects neuronal and network models with statistical analysis and neuroscience questions.

[^spikes]: Gerstner, Kistler, Naud & Paninski (2014). [Neuronal dynamics: From single neurons to networks and models of cognition](https://neuronaldynamics.epfl.ch/online/). Cambridge University Press. Textbook treatment of neuronal models, spike statistics, and learning; Chapter 7 clarifies firing rate, variability, and neural codes.

[^coding]: Aljadeff, Lansdell, Fairhall & Kleinfeld (2016). [Analysis of neuronal spike trains, deconstructed](https://pmc.ncbi.nlm.nih.gov/articles/PMC4970242/). *Neuron*. Connects experimental variables, spike statistics, encoding models, and model evaluation.

[^models]: Levenstein et al. (2023). [On the role of theory and modeling in neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC9962842/). *Journal of Neuroscience*. Explanatory roles, levels of abstraction, and the complementary contributions of models.

[^biophysics]: Marder & Taylor (2011). [Multiple models to capture the variability in biological neurons and networks](https://pmc.ncbi.nlm.nih.gov/articles/PMC3686573/). *Nature Neuroscience*. Parameter variability, compensation, and populations of plausible models.

[^prediction]: Aitchison & Lengyel (2017). [With or without you: Predictive coding and Bayesian inference in the brain](https://pmc.ncbi.nlm.nih.gov/articles/PMC5836998/). *Current Opinion in Neurobiology*. Relationships among efficient coding, predictive coding, and probabilistic inference.

[^learning]: Frémaux & Gerstner (2016). [Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules](https://pmc.ncbi.nlm.nih.gov/articles/PMC4717313/). *Frontiers in Neural Circuits*. Local synaptic activity, modulatory signals, and eligibility traces in theory and experiment.

[^cognition]: Kriegeskorte & Douglas (2018). [Cognitive computational neuroscience](https://pmc.ncbi.nlm.nih.gov/articles/PMC6706072/). *Nature Neuroscience*. Relates neural data analysis, task-performing networks, and cognitive models through the computations they explain.

[^mante]: Mante, Sussillo, Shenoy & Newsome (2013). [Context-dependent computation by recurrent dynamics in prefrontal cortex](https://pmc.ncbi.nlm.nih.gov/articles/PMC4121670/). *Nature*. Population analysis and a task-trained RNN used to study selective integration.

[^yamins]: Yamins et al. (2014). [Performance-optimized hierarchical models predict neural responses in higher visual cortex](https://pmc.ncbi.nlm.nih.gov/articles/PMC4060707/). *PNAS*. Task optimization linked to neural response prediction and representational geometry.

[^cka]: Kornblith, Norouzi, Lee & Hinton (2019). [Similarity of neural network representations revisited](https://proceedings.mlr.press/v97/kornblith19a.html). *ICML*. Representation-comparison methods and their invariance properties, including CCA and CKA.

[^nlb]: Pei et al. (2021). [Neural Latents Benchmark ’21: Evaluating latent variable models of neural population activity](https://arxiv.org/abs/2109.04463). *NeurIPS Datasets and Benchmarks*. Explicit evaluation protocols for co-smoothing, forward prediction, behavioral decoding, and PSTH matching.
