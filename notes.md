# Project notes: RL coursework (BIOE70077)

Running log of what I checked, decided, ran and changed. Add a dated entry each time I work on the project.

---

## 13 Dec 2026: Stage 1 (Understand)

### Sources

| Role | Reference | Access |
|---|---|---|
| Source paper (benchmark + reproduction target) | Z. Luo, M. Zhu, F. Liu, J. Li, Y. Pan, J. Zhou, T. Zhu, "DTR-Bench: An in silico Environment and Benchmark Platform for Reinforcement Learning Based Dynamic Treatment Regime", arXiv:2405.18610v1, 2024 (under review, not yet peer reviewed) | PDF saved |
| Method paper (DQN) | V. Mnih et al., "Human-level control through deep reinforcement learning", Nature 518(7540):529–533, 2015. doi:10.1038/nature14236 | PDF saved |
| Implementation paper (SB3) | A. Raffin et al., "Stable-Baselines3: Reliable Reinforcement Learning Implementations", JMLR 22(268):1–8, 2021. jmlr.org/papers/v22/20-1364.html | PDF saved |
| Original chemo model (environment source) | I. Ahn and J. Park, "Drug scheduling of cancer chemotherapy based on natural actor-critic approach", BioSystems 106(2–3):121–129, 2011. doi:10.1016/j.biosystems.2011.07.005 | PDF saved 13 Dec. Equations checked against code (see below) |
| Related work (closest prior RL for chemo) | R. Padmanabhan, N. Meskin and W. M. Haddad, "Reinforcement learning-based control of drug dosing for cancer chemotherapy treatment", Mathematical Biosciences 293:11–20, 2017. doi:10.1016/j.mbs.2017.08.004 | PDF saved 13 Dec. Summarised below |
| Model parameters (optional) | L. G. de Pillis and A. Radunskaya, "The dynamics of an optimally controlled tumor model: A case study", Mathematical and Computer Modelling 37(11):1221–1244, 2003 | Not saved yet. Abstract only, when writing Related Work |

### Repositories and versions

| Repo | Version I start from | Licence |
|---|---|---|
| github.com/GilesLuo/DTRGym (environments) | release **v0.1.0** = commit `1f4fed4` (19 Mar 2024; also the latest commit) | MIT |
| github.com/DLR-RM/stable-baselines3 (DQN implementation) | release v2.2.1 | MIT |
| github.com/DLR-RM/rl-baselines3-zoo (benchmark results, hyperparameters) | commit `d802099` (14 Nov 2026) | MIT |

Licences checked 13 Dec 2026: all MIT.

**DTRGym repo health (checked 13 Dec 2026):** one release, v0.1.0 (tag points to commit `1f4fed4`, the latest commit, so the release and the latest code are identical). 48 commits in total; the last was on 19 Mar 2024, so the repo hasn't been updated for about 21 months. 0 open and 0 closed issues. Nobody has reported problems, including the README/install and reward/equation discrepancies I found. This suggests a small user base and little outside scrutiny of the code, so I'm verifying the environment myself rather than assuming it's correct.

### Paper screener (Section 6 checks), Candidate 1

1. Is it RL? **Yes.** DTR-Bench frames the problem as a POMDP (Sec. III-A), and DQN is deep Q-learning.
2. Paper accessible? **Yes.** All three PDFs opened. DTR-Bench is an arXiv preprint.
3. Licence OK? **Yes.** All MIT.
4. Documented? **Yes, with a caveat.** The README code example works, but the install instructions are out of date: they mention the old repo name "SimMedEnv", a `requirements.txt` that doesn't exist and a `test_installation.py` that doesn't exist. I have to pin versions myself.
5. Can I install and run it on my laptop? **Not yet checked.** To do on the Zenbook.
6. Reproducible result? **Yes.** DTR-Bench Table VII(a), AhnChemoEnv, original setting: DQN = 214.18 ± 141.64 vs best simple policy (random / zero-drug / max-drug) = 62.29 ± 12.62.

Other candidates considered:
- Weaver et al., antibiotic resistance (bioRxiv 10.1101/2023.01.12.523765), DavisWeaver/evo_dm @ `d975114`. Rejected: GPL-3 licence, untested install (TensorFlow 2.11).
- Oberst & Sontag, ICML 2019, clinicalml/gumbel-max-scm. Rejected: off-policy evaluation rather than deep RL.

### Data and ethics

Environment: AhnChemoEnv (DTRGym), an open-source ODE simulator. Its parameters come from published modelling work (de Pillis & Radunskaya 2003, DTR-Bench Table IX). No human data, no credentialed datasets (e.g. MIMIC), no new data collection.

### Decisions

- **Source paper:** DTR-Bench. **Environment:** AhnChemoEnv, discrete actions (11 dose levels). **Method:** DQN.
- **Implementation:** the DTR-Bench training code (github.com/GilesLuo/DTR-Bench, cited in the paper) was **not publicly accessible** on 13 Dec 2026. Only the environment package (DTRGym) is public. So I use the DQN implementation from Stable-Baselines3 on the DTRGym environment. This difference goes in Methodology / Experimental Design.
- **Reproduction target:** the qualitative result that DQN clearly beats fixed-dose policies (Table VII(a), original setting), at reduced scale. Not an exact numerical match.
- **Optional sanity check:** DQN on CartPole-v1 vs the RL Zoo benchmark (500.00 ± 0.00 at 50k steps; hyperparameters in `hyperparams/dqn.yml`).

### Discrepancies found (report these)

1. **Reward function:** the paper (Eq. 9) gives r = N/N0 − T/T0 + I − u. The code (`DTRGym/ahn_chemo_env.py`, line 41) uses r = N/N0 − T/T0 − u, with **no immune-cell term**, plus **−100 if the patient dies** (N < 0.7·N0, line 216).
2. **Setting 5 missing-data rate:** the README says 50%. The code uses 50% for the continuous version but **75%** for the discrete version (line 286).
3. **Paper vs code setup:** the paper uses Tianshou, TPE hyperparameter tuning, γ = 0.95 (Table VIII), 5 seeds and 25,000 test episodes. My setup will differ, so list the differences in a table.
4. **Observation:** returns are not comparable across settings, because the noise settings change the dynamics as well as the observations.

Found by checking Ahn & Park (2011) against the DTRGym code and the DTR-Bench paper:

5. **Typos in DTR-Bench Eq. 8 (paper only).** The immune equation is printed as "… − c3TN − a1(1 − e^−B)T", but Ahn & Park (Eq. 2) and the code both use "… − d1·I − a1(1 − e^−B)·I". The normal-cell equation prints "a3(q − e^−B)" for "a3(1 − e^−B)". **The code matches Ahn & Park**, so it's the paper that has the errors. Use Ahn & Park's form in my Methodology.
6. **Initial state differs from the source.** The code comment says it uses "case 2" from Ahn & Park (N=1, T=0.25, I=0.10), but the code actually starts at **N=0.9, T=0.2, I=0.005, B=0** (`ahn_chemo_env.py`, lines 81–84). That's a much weaker immune system than either of Ahn & Park's cases.
7. **Shorter horizon.** Ahn & Park simulate 365 days. DTRGym uses max_t=600 steps × 6 h = **150 days**. The 6-hour step (Δt = 1/4 day) matches.
8. **Death rule and −100 penalty are new.** Ahn & Park have no termination. The −100 penalty when N < 0.7·N0 was added by DTRGym.
9. **Reward vs the original.** Ahn & Park's objective (Eq. 23) is N − T + I − u. DTR-Bench Eq. 9 follows it (normalising N and T). The code **drops I**, so the code differs from both papers.

Parameter values in the code (`activate()`, setting 1) **match Ahn & Park Table 2 exactly**: r1=1.5, r2=1, b1=b2=1, c1=1, c2=0.5, c3=1, c4=1, a1=0.2, a2=0.3, a3=0.1, s=0.33, ρ=0.01, α=0.3, d1=0.2, d2=1.

### Literature notes (for Related Work)

**Ahn & Park (2011), BioSystems: the source of the chemo model.**
- Model: the de Pillis & Radunskaya (2003) four-state ODE (normal N, tumour T, immune I, drug B), parameters from that paper (their Table 2).
- Method: natural actor-critic (NAC) with a linear Gibbs (logistic) policy. Features [N, T, I, B, 1], so it **sees all four states, including normal cells**. Binary action (drug on/off), Δt = 6 h, 365 days, no discounting (γ = 1).
- Reward: N − T + I − u.
- Results: converged in under 20 policy updates (10 runs). The learned policy is "give drug continuously from day 0 to about day 13.5, then stop". Total drug 13.5 vs 30 for conventional pulsed chemotherapy, and faster tumour clearance. In the harder case (T0=0.25, I0=0.10), pulsed therapy relapses but the NAC policy (20 units of drug) clears the tumour.
- **Key line for my project:** Eq. 24 generalises the reward to weighted terms ωN·N − ωT·T + ωI·I − ωu·u, and the authors write that "by choosing different weight values … other possibilities could be explored". **They never explore this.** This directly motivates my toxicity-weight study.
- Limitations: one fixed patient, no noise, full state observed, linear policy, no code released.

**Padmanabhan, Meskin & Haddad (2017), Mathematical Biosciences: closest prior RL for chemo dosing.**
- Model: the same de Pillis & Radunskaya four-state model, **but the drug kills cells linearly** (a·x·C) instead of the saturating (1 − e^−B) used by Ahn & Park and DTRGym. Same parameter values (their Table 1).
- Method: **tabular Q-learning** (the algorithm DQN extends). The state is the tumour error discretised into 20 bins; 20 discrete dose levels from 0 to 1. Reward = relative reduction in error (Eq. 10). Discount 0.7, learning rate 0.2 halved every 500 scenarios, ε-greedy, 50,000 training scenarios. MATLAB, no code released.
- Three patient cases, each with its own agent: (1) young adult, aim to eradicate the tumour; (2) **pregnant woman**, dose capped at 0.5 for 90 days until delivery then raised to 10; (3) elderly patient, error = β·T + (1 − β)(1 − N) with **β = 0.9** to protect normal cells.
- Robustness: −10% / +15% parameter changes and 15 simulated patients with random parameters. Tumour is about 0% of its initial size by week 7.
- **Relevant to me:** case 3 trades tumour kill against normal-cell damage through a single weight (β = 0.9) but **never varies it**. Together with Ahn & Park Eq. 24, that makes two papers that introduce a weighting and neither studies its effect.
- Limitations: tabular, so the state must be hand-discretised; only the tumour is observed; one agent per patient group; a single run reported, no seeds or uncertainty; compared only against an SDRE controller from another paper.

**Comparison table (draft for the paper)**

| Work | Method | Environment | Observes | Contribution | Baseline | Metrics | Strengths | Limitations | Relevance to me |
|---|---|---|---|---|---|---|---|---|---|
| Ahn & Park 2011 | Natural actor-critic, linear policy | de Pillis ODE, fixed patient, 365 days | N, T, I, B (full) | First RL (policy gradient) for this model | Pulsed chemotherapy | Total drug, time to clear tumour | Clear clinical comparison; source of the env | No noise or variability; binary dose; weights proposed but unexplored | Source of env; motivates weight study |
| Padmanabhan et al. 2017 | Tabular Q-learning | de Pillis ODE (linear drug effect), ±parameter variation | Tumour error (discretised) | Patient-group-specific dosing via reward design | SDRE controller (other paper) | % tumour, % normal-cell deviation, days to target | Patient-specific constraints; robustness test | Hand-discretised state; one run; β fixed at 0.9 | Closest prior value-based RL; single fixed trade-off weight |
| Luo et al. 2024 (DTR-Bench) | DQN, DDQN, C51, SAC, etc. + RNN variants | AhnChemoEnv + 3 others; PK/PD variation, noise, missing data | T, I, B (N hidden) | Standardised benchmark, realism settings | Random / zero / max-drug policies | Episode return (mean ± std, 5 seeds) | Many algorithms, tuned, multiple seeds | Return only (no clinical metrics); reward fixed; training code not public | Source of baseline result and env |
| **This work** | DQN (SB3) | AhnChemoEnv (DTRGym) | T, I, B | Effect of toxicity weight on dosing | DQN with default weight | Survival, total drug, final tumour, min normal cells | — | — | — |

### Research question (draft, to finalise)

**Literature motivation:** Ahn & Park (2011, Eq. 24) propose weighting the reward terms but don't explore it. Padmanabhan et al. (2017) use a single fixed trade-off weight (β = 0.9). DTR-Bench (2024) keeps the reward fixed and reports only return. No one has systematically varied the toxicity weight and measured the clinical outcomes.

How does the weight on drug toxicity in the reward change DQN's dosing, in total drug given vs tumour control and survival?

- Draft hypothesis: doubling the toxicity weight cuts total drug given by ≥20% with no drop in survival rate, under matched training budgets.
- Independent variable: toxicity weight (0.5, 1 = baseline, 2, 4).
- Metrics: survival rate, final tumour burden, total drug given, lowest normal-cell level, plus episode return for the reproduction.
- **Confound to control:** changing the weight also changes the reward scale (the brief's glucose example warns about this). Judge by clinical metrics, not reward.
- Check: DTR-Bench already tests observation history (rDQN etc.) and finds it "not always helpful", so history/memory is not a new contribution.

### Software environment (pins that worked, to confirm on my laptop)

Python 3.10 with:
- tianshou==0.5.0 (DTRGym imports it)
- gymnasium==0.28.1
- numpy<2 (1.26.4 worked)
- setuptools<70 (needed for `pkg_resources`)
- stable-baselines3==2.2.1
- simglucose (0.2.2 installed; DTRGym imports it even when unused)
- scipy

Failed: Python 3.13 (simglucose won't build), gymnasium 1.x (conflicts).

### Preliminary checks (run by Claude in its workspace: setup checks only, NOT results for the paper)

- Environment runs at about 3,500–4,000 steps/s. A 600-step episode = 150 simulated days, one step per 6 hours.
- Fixed policies, setting 1, seed 0: no drug → patient dies (step 73). Max dose → survives, return −135. Dose 0.3 → survives, return −76.
- DQN (SB3 defaults, 40k steps, setting 1): about 45 s on 2 CPU cores; not learned yet (10/10 deaths). A larger budget is needed.
- Estimate: a 300k-step run takes about 5–6 minutes on CPU.

All results reported in the paper must come from my own logged runs.

### AI use log (for the Acknowledgements and README)

- Claude (Anthropic, Claude Opus 5.5, claude.ai), 13 Dec 2026: interpreting the brief, finding and screening candidate papers and repositories, checking licences, testing the environment install, drafting this notes file and a draft plan; summarising Ahn & Park (2011) and Padmanabhan et al. (2017) and checking the model equations against the code.

### Stage 1 "Done when" checklist

- [x] Correctly cited source paper and repository, with version recorded
- [x] Data, simulators and benchmarks that are open access
- [ ] Candidate passes the six Section 6 checks (check 5 pending)
- [ ] Smallest example running in a separate software environment
- [x] Online repository created for the project: `chemo_dosing` (public, MIT licence, Python .gitignore), created 13 Dec 2026 via GitHub Desktop
- [ ] Plan written down

### Next steps

1. Create the GitHub repo and add this file.
2. Install the environment on the Zenbook and run the README example.
3. Read Mnih et al. (Methods + Algorithm 1) and DTR-Bench Sections III–IV, then fill in the method card.
4. Skim Ahn & Park and Padmanabhan et al. myself to check the summaries above (Claude summarised them on 13 Dec).
5. Later (weeks 2–3): find 3–5 more papers for Related Work (e.g. RL for drug dosing in other diseases; reward design / multi-objective RL).
