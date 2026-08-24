# The Jury That May Not Vote for Its Own Family

**Authors:** Prof. Dr. Mustafa Melikoğlu · Yağız Deniz Altınbaş · Tayfun Tanrıöver

## Thesis

A model reviewing work produced by its own family sits in a structural conflict of interest — it may be inclined to find that work plausible — so our verification juries are cross-family by construction: the producer's family is disqualified from the bench on the conflict alone, verdicts are cast blind, and the verdict channel is designed so that injection attempts against it are detectable by construction rather than caught by vigilance. We treat the family fingerprint as a measurable risk to be controlled, not a settled result to advertise; cross-family diversity is the control we impose by construction, and measuring how large that risk is — and in which direction any effect runs — is the task we hand to a planned follow-up rather than assert here.

## 1 · The conflict before the method

OpenTelemetry's development-status semantic conventions define common spans and attributes for agent creation and invocation, workflows, planning, and tool execution. They are not a stable standard and do not guarantee that every decision can be reconstructed; they show only that a shared vocabulary for instrumented agent operations is being specified (OpenTelemetry Authors, 2026). Verification adds a different question: who is qualified to judge the result?

A model jury starts with family eligibility. When a candidate judge belongs to the producer's model family, the candidate is excluded. A request for impartiality does not remove that structural conflict. The rule acts before rubric quality, model capability, or voting procedure enters the discussion.

One high-level internal adjudication record documents a live example-plan refusal at this family-eligibility check. That record supports only a narrow claim: the exclusion rule was enforced in that case. It says nothing about the correctness of later verdicts, the size or composition of a bench, or the prevalence of same-family preference. Bench identities and engine wiring remain outside this public account.

The risk being controlled is narrow. Same-family reviewers can be severe, and cross-family reviewers can be mistaken. Controlled research does not support a universal claim that models always prefer their own family. In one recent study, displayed self/other labels shifted scores even when the underlying target was held fixed, while positive self-preference in the blind condition largely disappeared after controls in that study's task setting (Chae et al., 2026). Other experiments have found that some evaluators can recognize and favor their own generations in the models and tasks examined (Panickssery et al., 2024). These results justify treating provenance and family resemblance as risks to measure; they do not fix the direction or magnitude of an effect in a new domain.

A companion empirical article makes the same distinction operationally. It discloses a residual, asymmetric same-family exposure in part of its jury rather than presenting blindness as complete (Melikoğlu, Altınbaş, & Tanrıöver, 2026; concept DOI: https://doi.org/10.5281/zenodo.22086013). That limitation is motivation for the eligibility rule, not evidence that the rule guarantees accuracy.

## 2 · Blinding beyond explicit labels

Removing a producer label addresses explicit provenance. It may leave family-linked patterns in syntax, organization, hedging, or other surface features. A controlled feed therefore has to consider the full material visible to a judge rather than equating blindness with deletion of a name.

The available case record does not establish a family fingerprint result. A dedicated re-derivation audit found no blinded family-attribution corpus, no defined normalization intervention, and no paired normalized-versus-unnormalized outcome. This article therefore reports no sample count, attribution rate, comparative value, or effect direction for normalization. Visible differences in a labeled set are not a blind test.

The literature supports keeping the question open. Label manipulations can change evaluation even when content is held fixed, while self-recognition experiments indicate that explicit labels are not the only possible identity channel (Chae et al., 2026; Panickssery et al., 2024). Neither finding licenses a claim that a particular normalization procedure removes family information.

Normalization also has a strict operational boundary. It may mask provenance and surface-identity markers. It must not rewrite the substantive argument under review. If a disputed inference, item of evidence, omission, or reasoning step changes, the jury is evaluating a different submission.

That boundary leaves a residual tension. Surface identity can be entangled with voice, structure, and even the presentation of reasoning; some of those features may themselves be relevant to an assigned lens. A defensible case record should name the feature under review, specify which classes of cue were masked, acknowledge what remained recognizable, and test whether masking altered the evaluand. The normalization procedure may stay sealed, but its scope and limitations belong in the public methods account.

## 3 · A bench built around disqualification and diverse lenses

Bench construction proceeds in two stages. The producer family is identified and excluded first. Eligible judges are then selected across model families and evaluative lenses. Judges receive the same controlled case material and cast verdicts separately, without being told which system produced the article. Assigned lenses direct attention to different dimensions of the work. Identities, proprietary lens assignments, rubric wording, prompts, configuration, and orchestration remain withheld.

This is an architectural prescription, not a report of a measured panel composition. The publication-grade ledger supports one eligibility refusal but no public family-count summary or case-specific blind-feed record. Accordingly, this article does not disclose a bench size, family count, or live-run accuracy claim.

Here, diversity is a control imposed by construction. Producer-family disqualification addresses the declared conflict; lens diversity broadens the kinds of defect the bench is tasked to notice. Neither rule guarantees statistically independent judges. A large study of more than 350 language models found substantial correlated errors, including correlations across different architectures and providers (Kim et al., 2025). A panel-specific study likewise found that a nominal nine-judge panel could carry only about 2.0–2.5 effective votes in its evaluated classification and preference settings; selecting one judge per family did not restore independence there (Kohli, 2026). Those magnitudes do not transfer to document review, but the warning does: a family label is not a covariance estimate, and a nominal vote count is not an effective vote count.

Bench size and lens coverage are therefore design variables to measure. Published panel work found benefits for one three-model, three-family panel across its evaluated settings, but explicitly did not establish a generally sufficient panel size (Verga et al., 2024). A follow-up should compare panel compositions rather than presume that either more seats or more assignments improves judgment. Individual decisions must be captured before aggregation so dependence has an auditable unit of observation.

Role and capability assignment are established orchestration design choices in prior multi-agent work (Wu et al., 2023). That precedent supports treating lens assignment as explicit architecture; it does not validate this jury's sealed wiring or identify an optimal allocation.

## 4 · Feed hygiene is part of blinding

Judges can evaluate only what reaches them. Process material can quietly change the task. A change-log, for example, may reveal a producer's concerns and show where earlier reviewers pressed. That information can lead a judge toward a defect theory it would not have formed from the submitted work alone.

This article makes no empirical claim about a past change-log incident. A publication-grade record for the proposed false-positive, causal trace, disposition, and aggregate effect was not available, so that case is excluded rather than converted into evidence.

The general feed rule is narrower than concealment. Include the evidence required for the assigned judgment. Exclude process residue that supplies unintended provenance cues or a prior theory of the case. Substantive evidence, including awkward passages, stays in the submission. Every eligible judge should receive the same judged version under the same declared exclusions. The label-manipulation evidence above supports the narrower proposition that judge-visible attribution can alter evaluation; it does not directly test change-logs or every form of provenance residue (Chae et al., 2026).

The case record should identify the judged version and the categories of excluded material. A public account may withhold normalization mechanics, internal tooling, and logs while still reporting what classes of material were present or absent. Feed hygiene protects the question the jury was asked; it is not evidence that the answer was correct.

## 5 · Protecting the verdict channel

Blind inputs do not exhaust the integrity problem. Material under review is untrusted input and may attempt to influence the verdict channel. NIST's adversarial-machine-learning taxonomy frames prompt injection as exploitation of the boundary between higher-trust instructions and untrusted input, while indirect-prompt-injection research demonstrates how instructions embedded in retrieved material can compromise an integrated application (Vassilev et al., 2025; Greshake et al., 2023).

The architecture gives its security control one public name: **verdict-channel integrity tokens**. Its objective is to make a forged or displaced verdict detectable by protocol rather than by a reviewer noticing suspicious prose. No token format, lifecycle, placement, challenge value, or engine mechanism is disclosed here. Judges remain responsible for applying their evaluative lenses; the channel control does not decide whether their reasoning is sound.

The phrase “detectable by construction” names a design property. This short methods article reports no security benchmark, threat-coverage rate, or empirical validation of that property. NIST and the prompt-injection literature establish the threat frame, not the effectiveness of this mechanism. A follow-up must declare an adversary model, attack surface, failure criteria, and counterfactual test before any performance statement can be made.

## 6 · The asymptote brake without a case-result claim

Revision loops need a stopping rule. A jury can continue producing suggestions after the decision-relevant dimension has ceased to improve, and extra cycles can consume time while merely moving style or rediscovering the same objection. The **asymptote brake** is a governance rule: a human owner may stop work on a dimension when prospective measurements no longer justify another cycle. It is not an automated architectural control, and it does not absolve the owner of the risk of stopping too early.

Prior work in active learning treats stopping as a prospective sequential decision based on stabilization across successive predictions (Bloodgood & Vijay-Shanker, 2009). That analogy motivates defining observable stopping evidence in advance; it does not validate a human ruling in this architecture. Separate work has studied persona-conditioned, multi-perspective assessment and iterative feedback/refinement (Jin et al., 2025; Madaan et al., 2023). These precedents motivate distinct lenses and revision cycles only. They do not imply debate, shared verdicts, judge independence, or reliability-weighted voting here.

No ledger-verified live-run count, rewrite trajectory, plateau measurement, convergence statistic, or reviewing-authority disposition is reported in this article. Earlier draft placeholders proposed such a case account, but the required evidence could not be re-derived at publication grade. The methods claim survives without those results: stopping should be explicit, prospective, human-accountable, and separated from claims that a jury is correct.

## 7 · What the architecture establishes—and what the follow-up must test

This short methods article offers a verification architecture, not a validated effect estimate or a ledger-verified case result. It establishes the rules the architecture is intended to enforce: producer-family disqualification, controlled blind feeds, separate lens judgments, explicit uncertainty about dependence, a protected verdict channel, and a human-owned stopping decision. It does not establish that cross-family judges are accurate, independent, calibrated, or better than a particular alternative.

A rigorous follow-up must define its sampling frame and preserve individual verdicts. It should estimate dependence among judges, compare nominal and effective vote counts, and test calibration across tasks and lenses. It should also test whether judge-specific reliability differs enough to require reliability-aware aggregation rather than uniform pooling. Classical observer-error models provide one way to estimate evaluator-specific error rates without directly observed ground truth, and recent LLM-jury work proposes judge-specific reliability models for comparative assessment (Dawid & Skene, 1979; Qian et al., 2026). Neither method was applied here.

Calibration is a separate measurement problem. Recent work evaluates whether uncertainty estimates from language-model judges track observed error using proper scoring rules (Radharapu et al., 2026). Correlated-error studies further show why panel family counts cannot substitute for item-level dependence estimates (Kim et al., 2025; Kohli, 2026). The follow-up should report effect sizes, uncertainty, sensitivity to panel composition, and leave-one-family-out analyses rather than a single majority verdict.

The same study should measure family-fingerprint and normalization effects without presuming their direction; compare panel size and lens allocation under bounded tasks; and test the verdict-channel property under a declared threat model. Stopping criteria should be written prospectively and subjected to sensitivity analysis. A result can then be described at the strength its evidence permits.

The immediate publication standard is simpler: describe untested design properties as design properties, omit case results that cannot be re-derived, and keep sealed implementation details sealed. Structural independence is a brake, not a certificate of truth.

## AI-involvement statement

AI systems assisted drafting, translation, source triage, and consistency checks. Human authors retained responsibility for the thesis, evidence boundaries, citation decisions, and final publication approval.

## References

- Bloodgood, M., & Vijay-Shanker, K. (2009). A Method for Stopping Active Learning Based on Stabilizing Predictions and the Need for User-Adjustable Stopping. *Proceedings of CoNLL-2009*, 39–47. https://doi.org/10.13016/M25P4M
- Chae, S., Kim, M., Jung, D., Choi, S., & Jung, S. (2026). Self- and Other-Labels Induce Bidirectional Bias in LLM Judges. *arXiv preprint*. https://doi.org/10.48550/arXiv.2608.18091
- Dawid, A.P., & Skene, A.M. (1979). Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm. *Applied Statistics*, 28(1), 20–28. https://doi.org/10.2307/2346806
- Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection. *Proceedings of AISec 2023*. https://doi.org/10.1145/3605764.3623985
- Jin, B., Bao, J., Hou, Y., Sun, Y., Zhang, Y., Wang, H., Liang, B., & Xu, R. (2025). A Multi-persona Framework for Argument Quality Assessment. *Proceedings of ACL 2025*. https://doi.org/10.18653/v1/2025.acl-long.593
- Kim, E.M., Garg, A., Peng, K., & Garg, N. (2025). Correlated Errors in Large Language Models. *Proceedings of the 42nd International Conference on Machine Learning*, 30038–30066. arXiv:2506.07962. https://arxiv.org/abs/2506.07962
- Kohli, G. (2026). Nine Judges, Two Effective Votes: Correlated Errors Undermine LLM Evaluation Panels. *arXiv preprint*. https://doi.org/10.48550/arXiv.2605.29800
- Madaan, A., Tandon, N., Gupta, P., et al. (2023). Self-Refine: Iterative Refinement with Self-Feedback. *Advances in Neural Information Processing Systems 36*. https://doi.org/10.52202/075280-2019
- Melikoğlu, M., Altınbaş, Y.D., & Tanrıöver, T. (2026). Portability of a Disk-Anchored Agent Identity Across Foundation Models: A Blind, Internally Pre-Sealed A/B Comparison [Preprint]. *Zenodo*. https://doi.org/10.5281/zenodo.22086013
- OpenTelemetry Authors. (2026). Semantic Conventions for GenAI agent and framework spans (Development status; revision 56d6b11a02129319bf371083fa134b7ce989c976). <https://github.com/open-telemetry/semantic-conventions-genai/tree/56d6b11a02129319bf371083fa134b7ce989c976/docs/gen-ai>
- Panickssery, A., Bowman, S.R., & Feng, S. (2024). LLM Evaluators Recognize and Favor Their Own Generations. *Advances in Neural Information Processing Systems 37*, 68772–68802. https://doi.org/10.52202/079017-2197
- Qian, M., Sun, G., Gales, M.J.F., & Knill, K.M. (2026). Who can we trust? LLM-as-a-jury for Comparative Assessment. *arXiv preprint*. https://doi.org/10.48550/arXiv.2602.16610
- Radharapu, B., Saxena, E., Li, K., Whitehouse, C., Williams, A., & Cancedda, N. (2026). Calibrating LLM Judges: Linear Probes for Fast and Reliable Uncertainty Estimation. *Proceedings of ACL 2026, Industry Track*, 193–216. https://doi.org/10.18653/v1/2026.acl-industry.14
- Vassilev, A., Oprea, A., Fordyce, A., Anderson, H., Davies, X., & Hamin, M. (2025). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (NIST AI 100-2e2025). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.100-2e2025
- Verga, P., Hofstatter, S., Althammer, S., Su, Y., Piktus, A., Arkhangorodsky, A., Xu, M., White, N., & Lewis, P. (2024). Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models. *arXiv preprint*. https://doi.org/10.48550/arXiv.2404.18796
- Wu, Q., Bansal, G., Zhang, J., et al. (2023). AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation. *arXiv preprint*. https://doi.org/10.48550/arXiv.2308.08155
