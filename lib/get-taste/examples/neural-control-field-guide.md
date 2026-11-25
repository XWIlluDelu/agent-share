# Neural control: Dynamics, computation, and experiments

Neural control sits at the intersection of dynamical systems, estimation, and intervention—spanning the control of biological and artificial neural systems, neural computation for motor and cognitive control, and neural networks deployed as dynamics models or controllers.

## 1. Control problems and neural models

### Identify the system and its role

Control theory studies how inputs steer a dynamical system toward an objective. The **plant** is the controlled system; the **controller** chooses its inputs. In **closed-loop control**, ongoing measurements inform subsequent actions, whereas an **open-loop** input is scheduled without feedback from evolving outputs.

Four distinct traditions share this vocabulary:

| Research problem | Role of the neural system | Central question |
|---|---|---|
| Controlling neural activity | Plant | Can stimulation regulate firing, shift an oscillation, or steer a population trajectory? |
| Neural control of behavior | Controller in a body–environment loop | How do circuits combine sensory feedback, task goals, and motor commands? |
| Neural-network-based control | Model, estimator, or controller | Can a learned component improve state prediction or action selection? |
| Control-theoretic analysis of neural computation | Dynamical computational system | How do inputs and learned weights organize memory, stability, and computation? |

An anatomical feedback projection does not automatically implement error-correcting control. Similarly, **cognitive control** names behavioral capacities such as task switching and flexible selection; claiming a control-theoretic mechanism requires specifying the states, inputs, available information, and objective. **Network control theory** typically examines how connectivity and dynamics distribute external inputs. Each term takes its precise meaning from the model and task.

### State, observation, and target

A standard starting point is a continuous-time state-space model:

$$
\dot{x}=f_\theta(x,u),\qquad y=h_\theta(x)+v,\qquad z=g(x).
$$

Here $x$ is the state, $u$ the input, $\theta$ the parameters, $y$ the observation corrupted by measurement noise $v$, and $z$ the controlled task variable. Process disturbances, discrete-time updates, and event-triggered resets extend this template as needed. A state summarizes everything required to predict future evolution given future inputs; observations sample or transform that state, and the target may depend on only part of it.

In a conductance-based neuron, state variables include membrane voltage and channel-gating variables, so two neurons at the same voltage can respond differently if their gating states differ. Physical current injection carries physical units, whereas a normalized network input need not. **Integrate-and-fire models** retain subthreshold integration, threshold crossing, and reset while omitting the spike waveform, making them hybrid systems combining continuous flow with discrete jumps.[^neuronal-dynamics]

At the population level, rate and neural-mass models summarize collective activity. A common recurrent form is $\tau\dot{x}=-x+W\phi(x)+Bu$, where leak competes with recurrent drive and external input, $\tau$ sets the timescale, and $\phi$ maps activation to output. Similar equations model both biological circuit approximations and artificial recurrent neural networks (RNNs), though their biological constraints differ. A feedforward network implements a static map, yet placing it in feedback with a physical plant still produces a closed-loop dynamical system.

Inferred **latent states** make high-dimensional recordings tractable, provided they retain the memory and input responses relevant to control. Principal components capture high-variance directions, whereas a dynamical model specifies how activity evolves. An anatomical connectome, a fitted effective interaction matrix, and the recurrent weights of a trained RNN represent fundamentally different objects.

Driving activity through $u$, modifying the plant's connections, estimating parameters, and training a controller are distinct operations: estimation updates our model, whereas plasticity alters the physical system itself.

## 2. Dynamics, stability, and what inputs can reach

### Attractors, transients, and input-driven computation

A **fixed point** is a state where the vector field vanishes ($f_\theta(x,u)=0$); a **limit cycle** is an isolated periodic orbit. When attracting, their basins collect initial conditions that converge to them—accounting for persistent activity, oscillations, and regime switching. Other computations rely on transient trajectories or sustained external drive rather than convergence to an attractor.

Stability characterizes how trajectories respond to perturbations. Local asymptotic stability means sufficiently close trajectories stay nearby and converge to the target; global stability extends that guarantee across the state space. A stable periodic orbit recovers its amplitude while retaining a phase shift, so regulating phase differs from sustaining the oscillation itself.

Linearization captures small deviations near an operating point. For continuous-time linear systems, eigenvalues with negative real parts guarantee asymptotic stability, yet non-normal coupling can still drive large transient amplification—critical when interpreting brief neural responses. A **Lyapunov function** offers a nonlinear alternative: a scalar function that vanishes at the target, is strictly positive nearby, and decreases along nonstationary trajectories certifies local asymptotic stability and bounds the region of attraction without integrating every trajectory.[^control-foundations]

Stability belongs to the closed loop, not the plant alone. For illustration, the scalar plant $\dot{x}=-x+u$ is open-loop stable, but proportional feedback $u=kx$ yields $\dot{x}=(k-1)x$, which destabilizes for $k>1$. Even a memoryless controller can reverse stability through feedback sign and gain.

For input-driven networks, **contraction** requires trajectories receiving the same input to converge toward one another, formalizing initial-condition forgetting for reproducible estimation and prediction. Revay and Manchester parameterize contracting recurrent models via learned metrics rather than restrictive Euclidean weight bounds.[^contracting-rnn] The chosen metric sets how deviations are measured. Because global contraction rules out coexisting persistent states under a constant input, imposing it is a substantive modeling choice whenever memory matters: stability constraints should preserve task-relevant dynamics.

### Phase as a useful reduced state

Near a stable oscillation, weak perturbations often reduce to a one-dimensional phase equation:

$$
\dot{\varphi}=\omega+Z(\varphi)u.
$$

Here $\varphi$ locates the oscillator within its cycle, $\omega$ is its unforced angular frequency, and the **phase response curve (PRC)** $Z$ maps applied input to an angular rate shift at each phase. Depending on the PRC, an identical pulse can advance or delay the next spike according to timing. Stronger pulses require a finite-amplitude phase response function or a model retaining amplitude displacement off the cycle.

Stigen and colleagues used PRC-based feedback to regulate spike timing and synchrony in both neuronal models and brain-slice recordings.[^spike-timing] The reduction succeeds without reconstructing every ionic variable because it retains the exact input–timing relationship needed for control.

### Reachability depends on inputs and time

For an $n$-state linear system $\dot{x}=Ax+Bu$, **controllability** asks whether inputs can steer the state between arbitrary points. The columns of $B$ define direct input directions, while $AB,A^2B,\ldots,A^{n-1}B$ describe how dynamics propagate them; full rank of their concatenation is the algebraic controllability test. **Stabilizability** is weaker, allowing uncontrollable modes that already decay.

The finite-horizon **controllability Gramian** quantifies control effort. For unconstrained inputs, quadratic cost $\int_0^T u^\top u\,dt$, and an invertible Gramian $W_c(T)$, the minimum effort to achieve a displacement $\delta$ from the unforced endpoint is $\delta^\top W_c(T)^{-1}\delta$. Small Gramian eigenvalues expose expensive directions, so a formally controllable system can still be practically unreachable or highly error-sensitive.

Reachability depends on dynamics, input channels, time horizon, and coordinate scaling. Actuator bounds, nonnegative optical intensities, and limited stimulation sites shrink the reachable set, and quadratic input cost is neither physical energy in joules nor a tissue-damage metric. **Structural controllability** describes generic weights compatible with a wiring graph, not a specific weighted network or feasible protocol. In nonlinear systems, reachability also depends on operating region and input ordering.

Control-oriented model reduction therefore differs from keeping top principal components: a low-variance direction may respond strongly to stimulation or drive a critical readout. Discarding it can preserve natural activity while distorting predicted control effects. Channel placement likewise depends on accessing task-relevant directions, not merely maximizing site count.

## 3. Observing and identifying a feedback system

### Estimation from incomplete measurements

**Observability** asks whether internal states can be inferred from outputs under known inputs; for $y=Cx$, the pair $(A,C)$ determines which state distinctions become visible. **Detectability** permits unobservable modes that decay. **Identifiability** asks a different question: whether candidate parameters or models can be uniquely distinguished from the available experiments.

A recursive state estimator alternates model prediction (using prior state and known input) with observational correction. In a Kalman filter, the **innovation** is the observed-minus-predicted output, weighted by a gain reflecting prediction versus measurement uncertainty. Nonlinear filters approximate this recursion or propagate particle ensembles. Smoothers incorporate future observations offline, whereas real-time controllers can rely only on past and current data.

Spikes are discrete events while firing rate is an inferred intensity. In a basic count model, $n_k\sim\mathrm{Poisson}(\lambda_k\Delta t)$ (rate $\lambda_k$ in spikes/s, bin width $\Delta t$ in seconds): an empty short bin remains consistent with a nonzero rate, while longer bins lower estimation variance at the expense of temporal resolution. Observation model and estimator thus directly constrain closed-loop bandwidth.

Bolus and colleagues combined linear state-space models, an adaptive Kalman estimator, and linear–quadratic feedback with integral action to regulate single thalamic neurons' firing rates in awake mice.[^optogenetic-state-space] Integral action accumulates persistent tracking error to cancel steady offsets, linking target rates, noisy spike counts, and constrained optical inputs. Simultaneously recorded neighbors responded heterogeneously, and multi-output extensions were explored in simulation—separating the controlled target from the broader population recruited by stimulation.

### Learn responses to inputs, not only familiar trajectories

**System identification** estimates dynamics from input–output data, spanning mechanistic, grey-box, and black-box formulations chosen to retain responses across the target operating regime.[^identification]

Recording inputs is essential. If a linear plant operates under state feedback $u=-Kx$, observed trajectories follow $A-BK$; fitting an autonomous model recovers the closed-loop system rather than the open-loop plant. Feedback also correlates inputs with disturbances, violating standard open-loop assumptions. Logged commands and deliberately varied reference probes help separate plant dynamics from controller action.

**Persistent excitation** requires inputs rich enough to expose all modeled directions. Repeating one stimulus accurately characterizes that response while leaving unexcited modes unresolved; bandwidth, amplitude, initial state, and operating point determine what gets identified, and matching power spectra does not guarantee comparable state-space coverage in nonlinear systems.

One-step prediction benefits from continual observational reset; multi-step prediction and free rollouts test autonomous evolution, while controlled prediction tests responses to novel input sequences. Structured residuals or correlations with past inputs point to unmodeled dynamics. Because actions that best regulate a system and actions that best identify it can conflict, **dual control** explicitly balances regulation against information gathering.

## 4. Computing actions and learning controllers

### Objectives determine what counts as an error

A canonical finite-horizon planning problem is

$$
\min_{u_{0:T-1}}\sum_{k=0}^{T-1}\ell(x_k,u_k)+\ell_T(x_T),
\qquad x_{k+1}=f_\theta(x_k,u_k),
$$

where running cost $\ell$ and terminal cost $\ell_T$ encode task error and control effort subject to state and input constraints. Under uncertainty, controllers may optimize expected cost, risk-sensitive criteria, or worst-case bounds. **Regulation** holds a target, **tracking** follows a time-varying reference, and **state transfer** steers to a desired endpoint.

Objectives also organize biological accounts. Todorov and Jordan's optimal feedback control theory of motor coordination predicts task-dependent correction: variability persists along redundant dimensions while task-relevant errors are suppressed.[^motor-control] Because many joint configurations place the hand on target, correcting every deviation from a fixed nominal trajectory wastes effort. Their minimal-intervention principle ties task geometry to variability and corrective reflexes across modeling and behavioral data—a computational account that leaves open how neural circuits learn and implement those policies.

### From tractable solutions to numerical optimization

For linear dynamics and quadratic costs, the **linear–quadratic regulator (LQR)** yields an exact linear feedback law via a Riccati equation that computes the optimal cost-to-go and feedback gain—making LQR both a benchmark and a local building block for nonlinear control. Under standard linear–Gaussian assumptions with independent noise and quadratic cost, estimation and regulation separate cleanly into **linear–quadratic–Gaussian (LQG)** control; signal-dependent noise, input limits, or nonlinear observations generally break this separation.

More generally, **dynamic programming** relates a state's value to immediate cost plus optimal future cost (yielding the Hamilton–Jacobi–Bellman equation in continuous time), whereas Pontryagin's maximum principle supplies necessary optimality conditions along trajectories via costates propagating future-cost sensitivity. Both link value functions, policies, and trajectories, though their computational scaling with state dimension differs sharply.

| Computational route | Core operation | Typical output |
|---|---|---|
| Shooting | Simulate candidate inputs and optimize the resulting objective | Control sequence and simulated trajectory |
| Collocation | Optimize states and inputs jointly under discretized dynamics constraints | Dynamically consistent trajectory approximation |
| Iterative LQR (iLQR) / DDP | Form local dynamics and cost approximations; alternate backward passes and forward rollouts | Improved trajectory with local feedback gains |
| Policy optimization | Update parameters of a reusable state-to-action map | Feedback policy |

Nonlinear optimization solutions depend on initialization, regularization, and constraint handling. Differentiating through a model provides outcome sensitivities to actions; in spiking systems, thresholds and resets complicate gradients. Event-aware differentiation tracks spike-timing shifts, while surrogate gradients replace discontinuous thresholds with smooth proxies—making it essential to verify which dynamics and objective the updates actually optimize.

### Replanning and learning

**Model predictive control (MPC)** repeatedly estimates the state, optimizes a finite future horizon, executes only the first action (or short segment), and replans. MPC is a feedback architecture compatible with linear models, neural models, gradient optimizers, or sampling; receding-horizon replanning mitigates model mismatch within the limits of horizon, constraints, and online compute.

In PETS, Chua and colleagues train an ensemble of probabilistic neural dynamics models, propagate sampled trajectories, and use the cross-entropy method inside MPC to select each next action.[^pets] Ensemble disagreement approximates **epistemic uncertainty** (limited knowledge of dynamics), whereas each member's predictive distribution captures **aleatoric uncertainty** (irreducible stochasticity given state and action). This distinction guides exploration—more data shrinks epistemic uncertainty but not aleatoric noise—though shared model bias can escape ensemble disagreement and still requires held-out validation.

Policy learning shifts computation from online planning to offline training. With differentiable models, gradients backpropagate through rollouts; in **actor–critic** architectures, the actor selects actions while the critic estimates return. Model-free reinforcement learning omits an explicit transition model in its updates yet still frequently trains in simulation, so model-based control, MPC, and reinforcement learning form a continuum rather than disjoint categories.

Sample efficiency, training compute, and online latency are separate budgets: one method needs few environment interactions but heavy online optimization, while another trains extensively to execute a fast policy in real time. Meaningful comparisons state each method's inputs, online compute, and latency constraints.

**Robust control** designs for bounded uncertainty; **adaptive control** updates model or controller parameters online—neither is synonymous with deep learning. Safety constraints can also filter proposed actions via control barrier functions solved online, subject to model assumptions, actuator feasibility, and runtime limits. A well-tuned linear controller often provides a sharper baseline than an elaborate learned alternative.

## 5. Shaping neural dynamics through training and feedback

### Learning a computation changes more than a readout

A recurrent network can transform inputs through rich internal dynamics while a simple readout extracts task variables. **Reservoir computing** exploits this by fixing recurrent weights and training only the readout, relying on fading memory of past inputs.

Training recurrent weights reshapes the vector field itself. In **full-FORCE**, an auxiliary target-generating network receives task inputs, desired outputs, and optional hints; recursive least squares trains the task network's recurrent weights to reproduce those internal drives so it can later generate the dynamics autonomously without target outputs.[^full-force] This links supervised learning directly to stabilizing dynamical computations—and underscores why teacher-forced accuracy differs from autonomous closed-loop performance.

Fitting model weights by backpropagation or least squares explains how a researcher constructed the network; proposing a biological learning mechanism additionally requires specifying local synaptic information, temporal credit assignment, and teaching-signal sources.

### State availability does not imply arbitrary temporal ordering

Brain–computer interfaces (BCIs) directly couple neural population activity to behavioral outcomes by mapping recorded activity onto cursor motion or another effector, letting researchers test which activity adaptations animals readily learn within a closed loop.

Oby and colleagues challenged monkeys to traverse familiar motor-cortical activity patterns in reversed temporal order.[^bci-dynamics] Even when individual states lay within the existing repertoire, animals tended to follow natural flow trajectories before approaching targets, and tighter path constraints raised failure rates rather than producing arbitrary reversals—revealing within-session dynamical constraints beyond static state availability.

This directly links population geometry to control: visited states define a repertoire, while the vector field and accessible inputs govern movement through it. Learning can expand that repertoire, reshape dynamics, alter input strategies, or adapt readouts—hypotheses distinguishable through trajectory structure, transfer, and feedback interventions.

## 6. Measurements, interventions, and closed-loop evidence

### The physical loop is part of the system

Every deployed loop combines acquisition, signal processing, estimation, control computation, actuation, and plant response. Electrical stimulation, optogenetics, and intracellular current injection differ sharply in spatial recruitment, kinetics, and dynamic range. **Dynamic clamp** closes this loop at the cellular level, measuring membrane voltage, computing a modeled current or conductance, and injecting it in real time.

Timing reshapes feedback. Filtering and binning introduce latency, and a fixed delay creates larger phase lag at higher frequencies, so a high sampling rate alone does not guarantee fast closed-loop control. Offline zero-phase filtering aids post-hoc analysis, but deployed estimators must be evaluated with causal processing and real latency.

For stable linear approximations, **frequency response** describes how sinusoidal inputs are scaled and phase-shifted across frequencies, visualized in Bode plots. Closed-loop **bandwidth** marks the frequency range over which tracking or disturbance rejection remains effective. Raising feedback gain can sharpen tracking while amplifying measurement noise, saturating actuators, or eroding delay tolerance. In single-input, single-output loops, **gain and phase margins** quantify how much loop gain or phase lag can increase before reaching instability—linking recording and actuation hardware directly to achievable control timescales.

Zaaimi and colleagues used phase-shifted field-potential feedback to trigger excitatory optogenetic stimulation in mouse slices and anesthetized nonhuman primates.[^phase-feedback] Depending on feedback phase, the same excitatory drive either enhanced or suppressed oscillations—demonstrating that activating neurons does not fix the sign of the population-rhythm response. Wavelength and opsin-negative controls separated genuine neural modulation from optical recording artifacts.

Physical engineering offers a parallel lesson. Degrave and colleagues trained magnetic plasma controllers in simulation with a large recurrent critic, then deployed a compact feedforward policy on the TCV tokamak.[^plasma-control] Sensor/actuator modeling, parameter randomization, and bounded inference latency bridged simulation and hardware by deliberately separating training-time compute from real-time execution.

### Compare effects at the level of the scientific claim

Tracking error, recovery time, input expenditure, actuator saturation, and constraint violations measure distinct facets of control; MSE heavily weights large excursions, while mean scores can mask intermittent failures or adaptation. Firing rate, oscillatory power, and phase locking likewise capture different properties—amplitude versus timing consistency—and independent neural or behavioral readouts verify whether a controlled proxy reflects the intended state.

Open-loop, replay, and yoked controls isolate different mechanisms. Replaying a successful closed-loop stimulus tests contingency on ongoing activity, though new initial states or noise realizations alter trajectories; matching total input effort controls one resource while leaving temporal structure and recruitment distinct.

Validation should match the intended generalization—new trials, input regimes, sessions, animals, network seeds, or environments. Randomly splitting adjacent time bins leaks dynamical context, and cells or bins within one session are not independent subject-level replicates. Preserving sampling hierarchy keeps uncertainty estimates honest.

Strong studies sharpen a specific link: a reduced model predicts stimulation responses, feedback uncovers hidden dynamics, a learning rule constructs a reproducible computation, or a controller transfers across meaningful shifts. Proofs, simulations, and experiments supply complementary evidence judged by how cleanly they answer the stated question.

## Selected references

[^neuronal-dynamics]: Gerstner, Kistler, Naud & Paninski (2014). [Neuronal Dynamics: From Single Neurons to Networks and Models of Cognition](https://neuronaldynamics.epfl.ch/). *Cambridge University Press*. Foundations for spiking neurons, population models, and neural computation.

[^control-foundations]: Tedrake (n.d.). [Underactuated Robotics](https://underactuated.mit.edu/). *Online textbook, MIT*. Accessible development of dynamics, optimal control, Lyapunov analysis, and trajectory optimization.

[^contracting-rnn]: Revay & Manchester (2020). [Contracting Implicit Recurrent Neural Networks: Stable Models with Improved Trainability](https://proceedings.mlr.press/v120/revay20a.html). *Proceedings of Machine Learning Research*, 120, 393–403. A concrete connection between contraction metrics, recurrent model structure, and learning.

[^spike-timing]: Stigen, Danzl, Moehlis & Netoff (2011). [Controlling spike timing and synchrony in oscillatory neurons](https://doi.org/10.1152/jn.00898.2011). *Journal of Neurophysiology*, 105, 2074–2082. Phase-response-based control in models and biological neurons.

[^optogenetic-state-space]: Bolus, Willats, Rozell & Stanley (2021). [State-space optimal feedback control of optogenetically driven neural activity](https://doi.org/10.1088/1741-2552/abb89c). *Journal of Neural Engineering*, 18, 036006. Identification, estimation, and feedback linked to optogenetic regulation of firing.

[^identification]: Schoukens & Ljung (2019). [Nonlinear System Identification: A User-Oriented Road Map](https://doi.org/10.1109/MCS.2019.2938121). *IEEE Control Systems*, 39(6), 28–99. Experiment design, model choice, and validation for nonlinear input–output systems.

[^motor-control]: Todorov & Jordan (2002). [Optimal feedback control as a theory of motor coordination](https://doi.org/10.1038/nn963). *Nature Neuroscience*, 5, 1226–1235. Task-dependent variability and correction as consequences of an optimal-feedback account.

[^pets]: Chua, Calandra, McAllister & Levine (2018). [Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models](https://arxiv.org/abs/1805.12114). *Advances in Neural Information Processing Systems*, 31. Probabilistic neural models combined with trajectory sampling and MPC.

[^full-force]: DePasquale et al. (2018). [full-FORCE: A target-based method for training recurrent networks](https://doi.org/10.1371/journal.pone.0191527). *PLOS ONE*, 13(2), e0191527. Training recurrent dynamics through target internal drives.

[^bci-dynamics]: Oby et al. (2025). [Dynamical constraints on neural population activity](https://doi.org/10.1038/s41593-024-01845-7). *Nature Neuroscience*, 28, 383–393. BCI manipulations distinguish accessible activity patterns from flexible temporal trajectories.

[^phase-feedback]: Zaaimi et al. (2023). [Closed-loop optogenetic control of the dynamics of neural activity in non-human primates](https://doi.org/10.1038/s41551-022-00945-8). *Nature Biomedical Engineering*, 7, 559–575. Phase-dependent effects of excitatory feedback on population dynamics.

[^plasma-control]: Degrave et al. (2022). [Magnetic control of tokamak plasmas through deep reinforcement learning](https://doi.org/10.1038/s41586-021-04301-9). *Nature*, 602, 414–419. Neural policy learning connected to real-time physical control.
