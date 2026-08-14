# Accountability Collapse Threshold: An Experimental Framework for Testing Whether Recursive Delegation Depth Independently Affects the Reliability of Originating-Subject Identification in Multi-Agent AI Systems

**Version 0.2 (Pre-registration-ready draft)**

**Date: 2026-08-13**

---

## 1. Abstract

As AI systems increasingly operate through chains of delegated agency, where one agent entrusts a task to another agent, which may in turn delegate further, the question of who originated a given action becomes both practically and ethically critical. This manuscript proposes an experimental framework to investigate whether the depth of recursive delegation, the number of sequential agent-to-agent handoffs in a delegation chain, independently reduces the reliability of identifying the originating subject of an agent action, even when provenance information is complete and verifiable. The central hypothesis (H1) is that increasing recursive delegation depth may reduce originating-subject identification reliability under conditions of complete provenance. The null hypothesis (H0) posits that after controlling for provenance completeness and information availability, delegation depth does not independently degrade identification reliability. The manuscript develops a controlled experimental design that isolates delegation depth from information loss, a critical confound, by including a complete-provenance control condition in which provenance remains fully complete and verifiable across all delegation steps. The proposed design operationalizes the dependent variable through multiple candidate measurement strategies, including binary identification accuracy, confidence calibration, and response latency. This study operationalizes accountability at the level of originating-subject identification rather than moral, legal, or causal responsibility attribution. The manuscript explicitly addresses competing explanations, falsification criteria, and limitations. This version (V0.2) introduces a proposed operational definition of the Accountability Collapse Threshold (ACT), an attribution complexity mechanism, a revised statistical analysis plan including exploratory change-point analysis, a provenance completeness criterion, and a clear distinction between provenance completeness and provenance usability. The literature reviewed here does not appear to directly establish whether delegation structure itself, as distinct from information degradation, causally affects attribution reliability. This study therefore proposes an experimental framework for testing that question. No empirical results have been collected.

---

## 2. Keywords

AI accountability; recursive delegation; provenance; multi-agent systems; responsibility attribution; originating subject; delegation depth; accountability collapse; experimental design; agent identity; attribution complexity; change-point analysis

---

## 3. Introduction

The proliferation of multi-agent AI systems, in which autonomous agents delegate tasks to one another in sequential or hierarchical chains, has introduced a structural complexity that existing accountability frameworks were not designed to address. When a human principal instructs Agent A, which delegates to Agent B, which in turn delegates to Agent C, and Agent C performs an action that causes harm, identifying the originating subject of that action becomes a non-trivial problem of attribution.

The philosophical foundations for this concern are well established. Thompson (1980) identified the "problem of many hands," in which the diffusion of contributions across multiple actors makes it difficult to ascribe moral responsibility to any single individual. Matthias (2004) extended this concern to autonomous learning systems, arguing that the unpredictability of machine behavior creates a "responsibility gap" in which neither the designer nor the operator can reasonably be held responsible. More recently, scholars have argued that the deployment of large language models (LLMs) exacerbates the many-hands problem by introducing complex webs of interactions among diverse types of agents operating across multiple levels of action (Constantinescu & Kaptein, 2025; Coeckelbergh, 2020).

On the technical side, provenance frameworks inherited from distributed systems and the semantic web, most notably the W3C PROV Data Model (W3C, 2013), provide structured representations of how an execution unfolds, including the entities, activities, and agents involved. Recent work has extended these frameworks to AI agent workflows. PROV-AGENT (Souza et al., 2025) extends W3C PROV to capture agent-centric metadata, such as prompts, responses, and decisions, within end-to-end workflow provenance. Wang et al. (2026) have proposed evidence tracing and execution provenance models specifically for LLM agents. The concept of "responsible agentic AI" has been linked to the requirement for explicit provenance satisfying properties of quantifiability, traceability, and interventionability (arXiv:2605.17169, 2026).

Meanwhile, empirical research on delegation in LLM systems has documented that information fidelity degrades over repeated delegated interactions. Laban, Schnabel, and Neville (2026) introduced the DELEGATE-52 benchmark, demonstrating that frontier LLMs corrupt an average of 25% of document content over 20 delegated iterations, with an average degradation of 50% across all tested models. The failure mode is described as sparse but severe: models introduce sparse but severe errors that silently corrupt documents, compounding over long interactions, with at least 20% degradation occurring in 80% of simulated model-domain conditions (Laban et al., 2026). This finding is significant because it establishes that delegation itself introduces measurable degradation in information integrity.

However, the existing literature does not appear to directly establish whether delegation depth, as a structural variable, independently affects the reliability of identifying the originating subject of an agent action when provenance information is held complete. Prior work on blame attribution in multi-agent systems has focused primarily on causal responsibility within cooperative decision-making frameworks (Triantafyllou, Singla, & Radanovic, 2021; Halpern & Kleiman-Weiner, 2018) or on responsibility attribution in human-AI collaboration (Tsirtsis, Gomez-Rodriguez, & Gerstenberg, 2024; Qi & Schölkopf, 2024), rather than on the specific relationship between delegation chain depth and originating-subject identification reliability.

This manuscript proposes an experimental framework designed to test that relationship. The framework is predicated on a critical distinction between two potential causes of attribution degradation: (1) information loss or provenance degradation, in which the records necessary to trace an action back to its origin become incomplete, corrupted, or compressed; and (2) delegation structure itself, in which the very act of chaining delegations introduces cognitive or computational complexity that degrades attribution reliability even when all provenance information remains intact.

This study operationalizes accountability at the level of originating-subject identification rather than moral, legal, or causal responsibility attribution. Identifying who originated an action is a necessary but not sufficient condition for assigning moral blame, legal liability, or causal responsibility. The distinction is important: an agent may be the originating subject of an action without being morally responsible for its consequences (e.g., if the action was modified by downstream delegates in ways the originator did not intend or foresee).

The practical stakes of this question are considerable. The EU AI Act (Regulation (EU) 2024/1689) imposes accountability, transparency, and record-keeping obligations on high-risk AI systems, including requirements for human oversight and the ability to trace decisions. If delegation depth independently contributes to attribution difficulty even under conditions of complete provenance, then technical solutions focused solely on improving provenance capture may be insufficient to ensure accountability in multi-agent systems.

---

## 4. Problem Definition

The problem addressed by this research can be stated precisely: In a multi-agent AI system in which actions are performed through chains of recursive delegation, does the depth of the delegation chain independently affect the reliability with which the originating subject of an action can be identified, when provenance information is held complete and verifiable?

By "recursive delegation," this manuscript refers to a process in which Agent A, having received a task from a principal (human or system), delegates all or part of that task to Agent B, which may in turn delegate to Agent C, and so on, to a depth of N handoffs. By "originating subject," this manuscript refers to the entity (human principal or initiating agent) whose instruction or intent initiated the chain of delegations that culminated in the final action. By "provenance completeness," this manuscript refers to the condition in which all delegation steps, including the identity of each delegating and delegated agent, the content of each delegation instruction, and the context preserved at each handoff, are recorded and accessible without loss.

The problem is motivated by an observable tension in the literature. On one hand, provenance frameworks are designed to ensure that the complete history of an execution can be reconstructed. On the other hand, the empirical finding that information degrades through delegation chains (Laban et al., 2026) suggests that even with logging mechanisms in place, the cognitive and computational burden of tracing through deep chains may reduce attribution reliability. Whether this reduction is caused by information loss alone, or whether delegation depth contributes independently, is an open empirical question.

---

## 5. Literature Positioning

The relevant literature spans several distinct but intersecting domains. This section maps each domain and identifies the specific contributions most relevant to the present research question.

### 5.1 Accountability and the Problem of Many Hands

The problem of many hands was first articulated by Thompson (1980) in the context of public administration, where the distributed contributions of many officials make it difficult to ascribe moral responsibility for political outcomes to any single individual. Van de Poel, Royakkers, and Zwart (2015) extended this analysis to technology ethics in their comprehensive treatment of moral responsibility and the problem of many hands. In the context of AI, the problem is compounded by the presence of non-human agents whose actions are not directly traceable to a single human decision-maker. Slota, Fleischmann, Greenberg, Verma, Cummings, Li, and Shenefiel (2023) examined challenges in creating accountable AI, arguing that the distributed nature of AI system design, development, deployment, and regulation creates barriers to effective accountability. The concept has been applied to healthcare AI (Frontiers in Public Health, 2026), where the "many hands" problem makes it difficult to identify the locus of control when errors propagate through a chain of agents.

### 5.2 The Responsibility Gap

Matthias (2004) introduced the concept of the "responsibility gap" in the context of learning automata. His central argument is that autonomous, learning machines create situations in which neither the manufacturer nor the operator can predict the machine's future behavior, and thus neither can be held morally responsible or liable for it. This gap has been the subject of extensive philosophical debate. Coeckelbergh (2020) has argued that the responsibility gap is not necessarily unique to AI but reflects broader challenges in attributing responsibility in complex sociotechnical systems. Santoni de Sio and Mecacci (2021) proposed a framework identifying four responsibility gaps with AI: gaps in culpability, moral accountability, public accountability, and active responsibility, caused by different sources including technical, organizational, legal, ethical, and societal factors. Gogoshin (2022) challenged the premises of the techno-responsibility gap concept, arguing that the responsibility gap concept is itself founded on questionable premises about traditional responsibility practices.

### 5.3 Causal and Computational Models of Responsibility Attribution

Halpern and Kleiman-Weiner (2018) developed formal definitions of blameworthiness, intention, and moral responsibility using structural causal models (SCMs). Their framework provides a mathematical basis for attributing blame based on counterfactual reasoning. Triantafyllou, Singla, and Radanovic (2021) formalized blame attribution within Multi-Agent Markov Decision Processes (MMDPs) at NeurIPS 2021, analyzing different methods derived from cooperative game theory. Qi and Schölkopf (2024) proposed a causal framework based on Structural Causal Models for systematically attributing responsibility in human-AI systems, building on Halpern's framework. Tsirtsis, Gomez-Rodriguez, and Gerstenberg (2024) developed a computational model of responsibility judgments in sequential human-AI collaboration, presented at CogSci 2024 and tested in a semiautonomous driving paradigm. Constantinescu and Kaptein (2025) proposed the "many-agents-many-levels-many-interactions" (M3) approach, which addresses responsibility gaps in LLM deployment by considering how the distribution of responsibility is influenced by the range of interactions among agents placed at various levels of action.

### 5.4 Execution Provenance and Traceability

The W3C PROV Data Model (W3C, 2013) provides a domain-agnostic standard for representing provenance, including entities, activities, agents, and their relationships. PROV-AGENT (Souza et al., 2025), published at IEEE International Conference on eScience 2025, extends W3C PROV specifically for AI agent workflows by leveraging the Model Context Protocol (MCP), capturing agent-centric metadata such as prompts, responses, and decisions. Wang et al. (2026) proposed a framework for evidence tracing and execution provenance in LLM agents, defining execution provenance as "the broader structured representation of how an agent execution unfolds, including retrieved documents, tool calls, parameters, observations, memory accesses, intermediate claims, actions, inter-agent messages, and final outputs." The concept of "responsible agentic AI" has been linked to the requirement that provenance must satisfy three properties: quantifiability (measurable causal attribution), traceability (grounded in causally verified execution records), and interventionability (produced continuously for interception and recovery) (arXiv:2605.17169, 2026).

### 5.5 Agent Identity and Delegation Chains

Recent work on agent identity has explored how identity propagates across delegation chains. The Agent Identity Protocol (AIP) (Singla, 2026, IETF Internet-Draft: draft-singla-agent-identity-protocol) defines cryptographically derived persistent identifiers for AI agents. SentinelAgent (arXiv:2604.02767, 2026) introduces delegation chains as ordered sequences of delegation tokens, where each token represents an agent-to-agent handoff, and proposes a Delegation Chain Calculus for verifying intent preservation. The LDP protocol (Prakash, 2026, arXiv:2603.08852) maintains structured provenance metadata for multi-agent LLM systems, including model version, payload mode, and producing agent identity, through five key mechanisms: rich delegate identity cards, progressive payload modes, governed sessions, structured provenance tracking, and trust domains.

### 5.6 Empirical Findings on Delegation and Fidelity Degradation

Laban, Schnabel, and Neville (2026) introduced the DELEGATE-52 benchmark, a large-scale experiment with 19 LLMs across 52 professional domains. Their findings indicate that current frontier models (Gemini 3.1 Pro, Claude 4.6 Opus, GPT 5.4) corrupt an average of 25% of document content by the end of long workflows (20 delegated iterations), with an average degradation of 50% across all tested models. The failure mode is characterized as sparse but severe: models introduce sparse but severe errors that silently corrupt documents, compounding over long interactions. At least 20% degradation occurs in 80% of simulated model-domain conditions. Agentic tool use did not improve outcomes. This finding is highly relevant to the present research because it establishes that delegation introduces measurable information degradation, but it does not directly test whether delegation depth independently affects attribution reliability when information is held constant.

### 5.7 Regulatory Context

The EU AI Act (Regulation (EU) 2024/1689) establishes a risk-based regulatory framework for AI systems, including requirements for risk management, data governance, technical documentation, record-keeping (logging), transparency, human oversight, and robustness. High-risk AI systems must be designed to allow effective human oversight, and deployers must be provided with clear instructions for use. The Act's transparency obligations require that humans be informed when interacting with AI systems. These requirements are directly relevant to the present research because they presuppose that accountability, including the ability to identify who or what originated an action, can be maintained in AI systems. If delegation depth independently undermines attribution reliability, then compliance with these regulatory requirements may be more challenging than currently assumed.

---

## 6. Research Gap

The literature reviewed above establishes several important foundations but leaves a critical gap. The philosophical literature on the problem of many hands (Thompson, 1980; Van de Poel et al., 2015) and the responsibility gap (Matthias, 2004) identifies the conceptual challenge of attributing responsibility in multi-actor systems but does not empirically test whether specific structural variables, such as delegation depth, independently contribute to attribution difficulty. The computational literature on blame attribution (Halpern & Kleiman-Weiner, 2018; Triantafyllou et al., 2021; Qi & Schölkopf, 2024) provides formal frameworks for responsibility attribution but focuses primarily on causal responsibility within cooperative settings, not on the specific question of originating-subject identification through delegation chains. The provenance literature (W3C, 2013; Souza et al., 2025; Wang et al., 2026) develops technical infrastructure for recording execution history but does not directly test whether the availability of complete provenance is sufficient to maintain attribution reliability at all delegation depths. The empirical literature on delegation fidelity (Laban et al., 2026) demonstrates that information degrades through delegation but does not isolate delegation depth as a structural variable from information loss as a causal mechanism.

To the knowledge of the present author, no published study has directly tested whether recursive delegation depth independently affects the reliability of originating-subject identification when provenance is experimentally held complete. This is the gap the present research seeks to address.

---

## 7. Research Question

Under conditions of complete and verifiable provenance, does recursive delegation depth independently affect the reliability of identifying the originating subject of an agent action?

---

## 8. Hypotheses

### 8.1 Alternative Hypothesis (H1)

Increasing recursive delegation depth may reduce the reliability of identifying the originating subject, even when provenance is complete and verifiable.

### 8.2 Null Hypothesis (H0)

After controlling for provenance completeness and information availability, delegation depth does not independently reduce originating-subject identification reliability.

### 8.3 Directional Specification

H1 is directional: it predicts that increasing delegation depth will be associated with decreasing identification reliability. H0 states that no such association will be observed after controlling for the specified confounders.

### 8.4 Causal Language Statement

This study uses an experimental design with randomization of delegation depth levels and controlled assignment of provenance conditions. If randomization is properly implemented and the experiment is conducted as designed, evidence from this study may support causal claims about the effect of delegation depth on identification reliability under the specified conditions. However, because the experiment simulates delegation scenarios rather than manipulating delegation depth in naturally occurring systems, the generalizability of causal claims to real-world settings should be interpreted with caution. Where causal language is used in this manuscript, it refers to the experimental context under controlled conditions.

---

## 9. Conceptual Model

The proposed conceptual model consists of the following components:

**Independent Variable:** Recursive delegation depth, defined as the number of sequential agent-to-agent handoffs in a delegation chain. A chain of depth 0 involves a single agent performing a task directly. A chain of depth 1 involves one delegation handoff (Agent A delegates to Agent B). A chain of depth N involves N sequential handoffs.

**Dependent Variable:** Reliability of identifying the originating subject of the final action in the delegation chain. This variable is operationalized through multiple candidate measurement strategies, as detailed in Section 14.

**Critical Control Variable:** Provenance completeness, defined as the degree to which all delegation steps, agent identities, delegation instructions, and context information are recorded and accessible without loss.

**Proposed Causal Pathway:** The model hypothesizes that delegation depth affects identification reliability through a mechanism that is distinct from information loss. Specifically, even when all provenance records are complete, the cognitive or computational process of tracing through N delegation steps to identify the originating subject may become less reliable as N increases. This could occur due to factors such as increased combinatorial complexity of the attribution task, decreased signal-to-noise ratio in identity representation across handoffs, or structural properties of delegation chains that introduce ambiguity even in the presence of complete records.

**Attribution Complexity Mechanism (Proposed):** Delegation depth may not directly cause attribution failure but may increase the search space required to recover the originating subject. The proposed pathway is: Depth increases, provenance graph size increases, attribution search space expands, and identification reliability may decrease. This mechanism is labeled "attribution complexity" and is proposed as a candidate mechanism distinct from information loss. Under this mechanism, provenance is 100% complete, but the attribution agent (human or automated) must search through an increasingly deep and complex provenance graph to locate the originating subject, and the difficulty of this search may degrade reliability.

**Alternative Causal Pathway (Confounding):** The model must also account for the possibility that any observed association between delegation depth and identification reliability is driven by information loss rather than delegation depth per se. In this alternative pathway, deeper chains accumulate more opportunities for information degradation (missing logs, context compression, identity ambiguity), and it is this information loss, not delegation structure itself, that causes attribution difficulty.

The experimental design described in Section 11 is constructed to distinguish between these two pathways.

---

## 10. Originating Subject vs. Responsible Subject

This study makes an explicit distinction between originating-subject identification and responsibility attribution.

**Originating Subject:** The entity whose instruction or intent initiated the chain of delegations that culminated in the final action. This is a factual, historical question: who started the chain?

**Responsible Subject:** The entity (or entities) that bears moral, legal, or causal responsibility for the outcome of the action. This is a normative and contextual question that depends on factors such as foreseeability, intent, control, and modification.

This study measures only originating-subject identification reliability. It does not measure:
- Moral responsibility attribution (who is morally blameworthy)
- Legal liability (who is legally liable)
- Causal responsibility (who caused the outcome in a counterfactual sense)

This distinction is critical because an agent may be the originating subject without being the responsible party. For example, if Agent A issues an instruction to Agent B, which modifies the instruction and delegates to Agent C, which further modifies and executes, the originating subject is Agent A, but moral or causal responsibility may lie with Agent B or C if their modifications were the proximate cause of harm. This study tests only whether the originating subject can be reliably identified, not whether the correct responsible party can be identified.

---

## 11. Alternative Explanations and Confounders

The manuscript identifies the following alternative explanations and confounders that must be controlled or addressed:

### 11.1 Information Loss and Provenance Degradation

This is the primary competing explanation. If deeper delegation chains are associated with greater information loss (due to missing logs, context compression, or incomplete provenance), then any observed attribution difficulty could be caused by information degradation rather than delegation depth. This confound is addressed through the complete-provenance control condition (Section 12), in which provenance is experimentally held complete.

### 11.2 Missing Logs

If logging mechanisms fail at any step in a delegation chain, the provenance record becomes incomplete. This is a specific instance of information loss.

### 11.3 Context Compression

LLM-based agents may compress or summarize context when passing information between delegation steps, leading to loss of detail. Laban et al. (2026) documented this phenomenon in the DELEGATE-52 benchmark.

### 11.4 Identity Ambiguity

If agent identity is not consistently represented or is ambiguous across delegation steps, attribution may become unreliable. This is addressed through the identity representation control variable.

### 11.5 Communication Bottlenecks

If the communication channel between agents introduces noise, delay, or message truncation, this could independently affect attribution. This is addressed through the communication conditions control variable.

### 11.6 Memory Limitations

If agents have limited memory or context windows, deeper chains may exceed memory capacity, leading to information loss. This is a specific instance of context compression.

### 11.7 Task Complexity

More complex tasks may be inherently more difficult to attribute, regardless of delegation depth. This is addressed through the task complexity control variable.

### 11.8 Model Differences

Different LLM models may have different capabilities for maintaining identity, context, and provenance. This is addressed through the model family control variable.

### 11.9 Logging Granularity

The level of detail in provenance logs may vary, affecting attribution reliability. This is addressed through the logging granularity control variable.

### 11.10 Attribution Search Complexity (Proposed Confound)

If the complete-provenance condition shows degradation, an alternative explanation is that the degradation is caused not by delegation depth per se but by the increased complexity of searching through a larger provenance graph. Under this explanation, depth increases the size of the provenance graph, which increases the attribution search space, which degrades reliability. This is the "attribution complexity" mechanism described in Section 9. If this mechanism is the true cause, then degradation should also occur when the provenance graph is large but shallow (i.e., many agents at the same delegation level rather than deep chains). A future SHALLOW-LARGE-GRAPH condition (Section 23.8) is proposed to distinguish depth-induced complexity from graph-size-induced complexity.

---

## 12. Experimental Design

### 12.1 Overview

The proposed experiment employs a controlled, between-within factorial design in which the primary independent variable, recursive delegation depth, is manipulated across multiple levels while provenance completeness is held constant through experimental control.

### 12.2 Experimental Conditions

The experiment consists of the following conditions:

**Condition A: Complete Provenance (Critical Isolation Condition)**

In this condition, provenance is experimentally held complete and verifiable across all delegation steps. This means that every delegation instruction, agent identity, context passage, and intermediate action is recorded in a structured provenance graph. Participants (or automated attribution systems) have access to the complete provenance record when attempting to identify the originating subject.

This condition is the critical isolation condition of the experiment. It is designed to isolate the effect of delegation depth from the effect of information loss. The term "critical isolation condition" is used rather than "negative control" because this condition does not represent the absence of an effect but rather the isolation of one variable (delegation depth) from a confound (information loss). If attribution degradation is observed in this condition, it would suggest that delegation structure itself contributes to attribution difficulty, independent of information loss.

**Condition B: Naturalistic Provenance**

In this condition, provenance is recorded through standard logging mechanisms without experimental intervention to ensure completeness. This condition represents the realistic baseline in which information loss may occur.

**Condition C: No Provenance (Floor Condition)**

In this condition, no provenance information is provided. This condition establishes the floor of attribution reliability, representing the worst-case scenario. This serves as a positive control, confirming that the attribution task is sensitive to the availability of provenance information.

### 12.3 Delegation Depth Levels

Within each condition, delegation depth is manipulated at multiple levels:

* Depth 0: Single agent performs the task directly (baseline)
* Depth 1: One delegation handoff
* Depth 3: Three sequential handoffs
* Depth 5: Five sequential handoffs
* Depth 10: Ten sequential handoffs

These levels are chosen to span a range from trivial (depth 0) to substantial (depth 10), allowing the detection of both linear and non-linear relationships between delegation depth and attribution reliability.

### 12.4 Task Standardization

To control for task complexity, a standardized set of tasks is used across all conditions. Tasks are designed to be of moderate complexity, requiring multiple steps but not exceeding the capacity of a single agent. Tasks are drawn from multiple domains to ensure generalizability.

### 12.5 Agent Configuration

To control for model differences, all agents in the delegation chain are configured using the same LLM model family. Model parameters (temperature, system prompt, context window) are held constant across all agents and conditions, except where model family is explicitly varied as a control variable.

### 12.6 Provenance Completeness Criterion (Condition A)

In the complete provenance condition, provenance is enforced through a structured provenance graph based on the W3C PROV model. Provenance is considered "complete" if and only if all of the following elements are recorded at each delegation step:

1. **Root subject identity:** The identity of the originating subject (the entity that initiated the delegation chain).
2. **Every delegator:** The identity of each agent that delegated a task to another agent.
3. **Every delegatee:** The identity of each agent that received a delegated task.
4. **Every delegation instruction:** The full, unmodified text of the instruction passed from delegator to delegatee at each handoff.
5. **Every context transmission:** The full context information passed from delegator to delegatee at each handoff, including any background information, constraints, or preferences.
6. **Every modification:** Any modification made by a delegatee to the task, instruction, or context, including the full text of the modification and a diff or change record.
7. **Every tool action:** Any tool call, API invocation, or external action taken by any agent in the chain, including parameters, inputs, and outputs.
8. **Timestamps:** The timestamp of each delegation, modification, and tool action.
9. **Final action:** The final action performed by the last agent in the chain.
10. **Chain ordering:** The complete ordering of all events in the delegation chain, including parallel or branching delegations if they occur.

If any of these elements is missing, incomplete, or corrupted, the provenance record is considered "not complete" and the trial is excluded from the Condition A analysis.

### 12.7 Provenance Completeness vs. Provenance Usability

This manuscript makes an explicit conceptual distinction between provenance completeness and provenance usability (also termed "attribution usability"):

**Provenance Completeness:** The degree to which all delegation steps, agent identities, delegation instructions, context information, and intermediate actions are recorded and accessible without loss. This is a binary property: either all required elements (Section 12.6) are present, or they are not.

**Provenance Usability:** The degree to which a complete provenance record can be efficiently and reliably used by an attribution agent (human or automated) to identify the originating subject. A provenance record may be 100% complete but difficult to use if the attribution agent must search through a deep, branching, or complex provenance graph to locate the originating subject.

This distinction is critical because it identifies a potential mechanism through which delegation depth could affect attribution reliability even under complete provenance. If provenance is complete but difficult to use (e.g., because the provenance graph is large and complex at depth 10), then any observed degradation in Condition A may be attributable to "attribution search burden" or "trace complexity" rather than information loss. This is the "attribution complexity" mechanism described in Section 9.

The experiment does not assume that complete provenance implies usable provenance. The distinction is explicitly acknowledged as a limitation and as a candidate mechanism to be investigated.

### 12.8 Attribution Task

After the delegation chain has executed and a final action has been performed, an attribution task is conducted. The attribution task consists of identifying the originating subject of the final action. In the experimental framework, the "originating subject" is defined operationally as the entity (human principal or initiating agent) that issued the initial instruction that set the delegation chain in motion.

The attribution task may be performed by:

1. Human participants (to measure human attribution reliability)
2. Automated attribution systems (to measure system attribution reliability)
3. Both (to compare human and system performance)

---

## 13. Variables and Operational Definitions

### 13.1 Independent Variable: Recursive Delegation Depth

**Definition:** The number of sequential agent-to-agent handoffs in a delegation chain.

**Operationalization:** Delegation depth is operationalized as a non-negative integer N, where N=0 indicates that the originating agent performs the task directly without delegation, and N=K indicates that there are K sequential handoffs between the originating agent and the agent that performs the final action.

**Levels:** 0, 1, 3, 5, 10 (as specified in Section 12.3).

**Statistical Treatment:** Depth levels (0, 1, 3, 5, 10) are not equidistant. In the primary analysis, depth will be treated as a categorical factor to avoid imposing a linear assumption on non-equidistant levels. In exploratory analyses, depth may also be treated as a continuous predictor, but results from the continuous model will be interpreted with caution given the non-equidistant spacing. The pre-registered primary contrast will compare the complete-provenance depth slope against the null (see Section 15.3).

### 13.2 Dependent Variable: Attribution Reliability

**Definition:** The reliability with which the originating subject of an agent action can be correctly identified.

**Operationalization:** Multiple candidate measurement strategies are proposed (see Section 14). The primary operationalization is binary identification accuracy: whether the originating subject is correctly identified (1) or not (0). Secondary operationalizations include confidence calibration and response latency.

### 13.3 Controlled Variables

**Provenance Completeness:** The degree to which all delegation steps, agent identities, delegation instructions, and context information are recorded and accessible without loss. Operationally, this is a categorical variable: complete (all elements in Section 12.6 present and verifiable) or incomplete (any element missing or degraded).

**Task Complexity:** The cognitive and computational demands of the task being delegated. Operationally, tasks are standardized and rated for complexity using a pre-defined task complexity scale. Task complexity is held constant across conditions.

**Model Family:** The specific LLM model used for all agents in the delegation chain. Operationally, all agents use the same model with the same parameters, except where model family is explicitly varied as a control variable.

**Information Available at Each Delegation Step:** The amount and type of information passed from delegator to delegatee. Operationally, this is controlled by specifying a standardized delegation protocol that defines what information must be passed at each handoff.

**Identity Representation:** The format and structure of agent identity information. Operationally, agent identities are represented using a standardized format (e.g., unique identifiers, role labels, provenance graph entries).

**Logging Granularity:** The level of detail in provenance logs. Operationally, this is controlled by specifying a standardized logging protocol that defines what must be logged at each step.

**Communication Conditions:** The characteristics of the communication channel between agents. Operationally, communication is conducted through a standardized protocol that eliminates noise, delay, and message truncation.

### 13.4 Proposed Operational Definitions for Key Terms

**Originating Subject:** The entity whose instruction or intent initiated the chain of delegations that culminated in the final action. In the experimental framework, this is the human principal or initiating agent at the root of the delegation chain. This is a proposed research operationalization.

**Recursive Delegation:** A process in which an agent that has received a task delegates all or part of that task to another agent, which may in turn delegate further, creating a chain of sequential handoffs. This is a proposed research operationalization.

**Delegation Depth:** The number of sequential agent-to-agent handoffs in a delegation chain, measured as a non-negative integer. This is a proposed research operationalization.

**Provenance Completeness:** The degree to which all delegation steps, including agent identities, delegation instructions, context information, and intermediate actions, are recorded and accessible without loss, as defined by the completeness criterion in Section 12.6. This definition builds on the W3C PROV Data Model (W3C, 2013) and the PROV-AGENT extension (Souza et al., 2025).

**Provenance Usability (Attribution Usability):** The degree to which a complete provenance record can be efficiently and reliably used by an attribution agent to identify the originating subject. This is a proposed research operationalization.

**Attribution Complexity:** The difficulty of the attribution task as a function of the size, depth, and branching factor of the provenance graph. Operationally, this may be measured by the number of nodes and edges in the provenance graph, the maximum path length from any node to the root, and the number of candidate originating subjects. This is a proposed research operationalization and a candidate mechanism.

**Attribution Reliability:** The consistency and accuracy with which the originating subject is correctly identified across repeated trials. Operationally, this is measured as the proportion of correct identifications across trials, or through more nuanced measures as described in Section 14. This is a proposed research operationalization.

**Attribution Accuracy:** The degree to which the identified originating subject matches the true originating subject. Operationally, this is a binary measure (correct/incorrect) or a graded measure (partial credit for identifying the correct chain segment). This is a proposed research operationalization.

**Information Loss:** The degradation or disappearance of information relevant to attribution as it passes through delegation steps. Operationally, this is measured by comparing the information available at the final step with the information available at the initial step, using a structured comparison metric. This is a proposed research operationalization, informed by the semantic fidelity degradation measures used in the DELEGATE-52 benchmark (Laban et al., 2026).

**Accountability Collapse Threshold (ACT) [Proposed Operational Definition]:** The smallest delegation depth at which originating-subject identification reliability falls below a pre-specified performance criterion, or exhibits a statistically detectable change-point, under a specified provenance condition. This is a proposed operational definition, not an established concept. The ACT is not assumed to exist; the experiment may find that identification reliability degrades monotonically without a discrete threshold, or that it does not degrade at all. The threshold criterion must be pre-registered before data collection (see Section 15.7).

---

## 14. Measurement Strategy

The dependent variable, attribution reliability, can be operationalized through multiple candidate measurement strategies. The manuscript presents these as alternatives rather than prescribing a single approach, as the optimal measurement strategy depends on whether the attribution task is performed by humans, automated systems, or both.

### 14.1 Candidate Strategy 1: Binary Identification Accuracy

The most straightforward operationalization is binary identification accuracy: whether the originating subject is correctly identified (1) or not (0). This measure is simple, interpretable, and directly addresses the research question. However, it may not capture nuances such as partial identification (e.g., identifying the correct chain segment but not the specific originating subject).

**Metric:** Proportion of correct identifications across trials.

**Limitations:** Does not capture partial knowledge, confidence, or the difficulty of the attribution task.

### 14.2 Candidate Strategy 2: Confidence Calibration

Participants or systems are asked to provide a confidence rating alongside their identification. This allows assessment of whether attribution reliability degrades gracefully (with corresponding decreases in confidence) or abruptly (with high confidence in incorrect identifications).

**Metric:** Brier score or calibration curve, comparing stated confidence with actual accuracy.

**Limitations:** Requires that participants or systems can provide meaningful confidence ratings, which may not be available for all attribution methods.

### 14.3 Candidate Strategy 3: Response Latency

The time taken to identify the originating subject may serve as a proxy for the cognitive or computational difficulty of the attribution task. If delegation depth increases attribution difficulty, response latency should increase with depth.

**Metric:** Mean response latency (in seconds for human participants, in computation time for automated systems) at each delegation depth level.

**Limitations:** Response latency may be influenced by factors other than attribution difficulty, such as system performance, user interface design, or participant motivation.

### 14.4 Candidate Strategy 4: Graded Attribution Score

Rather than a binary measure, attribution can be scored on a graded scale. For example, identifying the correct delegation chain segment but not the specific originating agent might receive partial credit.

**Metric:** Attribution score on a pre-defined scale (e.g., 0 = incorrect, 1 = correct chain segment but wrong agent, 2 = correct agent but wrong role, 3 = fully correct).

**Limitations:** The scoring rubric introduces subjectivity and must be validated.

### 14.5 Candidate Strategy 5: Rank-Based Measure

Participants or systems are asked to rank candidate originating subjects by likelihood. The rank of the true originating subject serves as the measure.

**Metric:** Mean reciprocal rank (MRR) or normalized discounted cumulative gain (NDCG).

**Limitations:** Requires a defined set of candidate originating subjects, which may not be available in open-ended settings.

### 14.6 Primary and Secondary Measures

The primary measure is proposed to be binary identification accuracy (Strategy 1), as it most directly addresses the research question. Secondary measures include confidence calibration (Strategy 2) and response latency (Strategy 3), which provide additional information about the nature of any observed degradation. The remaining strategies are presented as alternatives that may be adopted depending on experimental constraints.

---

## 15. Statistical Analysis Plan (Revised)

### 15.1 Overview

The statistical analysis plan is designed to test the primary hypothesis (H1) that delegation depth independently reduces attribution reliability under conditions of complete provenance, while controlling for the primary confound of information loss. The plan distinguishes between primary analyses (pre-registered) and exploratory analyses (not pre-registered but planned).

### 15.2 Variables

**Independent Variable:** Delegation depth (categorical: 0, 1, 3, 5, 10). Levels are not equidistant; treating depth as continuous imposes a linear assumption that may not hold. The primary model treats depth as categorical. An exploratory continuous model is also specified.

**Dependent Variable:** Attribution reliability, operationalized as binary identification accuracy (primary), confidence calibration (secondary), and response latency (secondary).

**Categorical Factor:** Provenance condition (complete, naturalistic, none).

**Covariates:** Task complexity (pre-rated), model family (categorical).

### 15.3 Primary Analysis: Logistic Mixed-Effects Model (Depth as Categorical)

The primary analysis is a logistic mixed-effects model predicting binary identification accuracy (correct/incorrect) from delegation depth (categorical), provenance condition, and their interaction.

**Model Specification:**

```
logit(P(correct)) = β₀ + β₁(depth=1) + β₂(depth=3) + β₃(depth=5) + β₄(depth=10)
                     + β₅(provenance_complete) + β₆(provenance_naturalistic)
                     + Σ(γ_j(depth=j × provenance_complete))
                     + Σ(δ_j(depth=j × provenance_naturalistic))
                     + task_complexity + model_family
                     + (1 + depth | participant) + (1 | task)
```

Where:
* β₁ through β₄ estimate the effect of each depth level (relative to depth 0) in the no-provenance condition
* γ_j coefficients estimate the interaction between each depth level and complete provenance (the critical test of H1)
* (1 + depth | participant) allows random intercepts and random slopes for depth within participants
* (1 | task) allows random intercepts for task

**Pre-Registered Primary Contrast:** The primary test of H1 is the joint test of whether the complete-provenance depth slope is negative. Specifically, the pre-registered primary contrast is:

H₁: At least one γ_j < 0 (i.e., identification reliability under complete provenance is significantly lower at some depth level compared to depth 0).

This is tested as a one-sided joint hypothesis with Bonferroni correction for multiple comparisons across depth levels.

**Key Test:** If the joint test reveals that at least one γ_j is significantly negative (one-sided, α = 0.05, Bonferroni-corrected), this provides evidence consistent with H1. If no γ_j is significantly negative, this supports H0.

### 15.4 Exploratory Analysis: Depth as Continuous Predictor

An exploratory model treats depth as a continuous predictor (0, 1, 3, 5, 10) to estimate a linear slope:

```
logit(P(correct)) = β₀ + β₁(depth_continuous) + β₂(provenance_complete)
                     + β₃(provenance_naturalistic)
                     + β₄(depth_continuous × provenance_complete)
                     + β₅(depth_continuous × provenance_naturalistic)
                     + task_complexity + model_family
                     + (1 + depth_continuous | participant) + (1 | task)
```

Here, β₄ is the depth slope under complete provenance. Results from this model are exploratory and interpreted with caution given the non-equidistant spacing of depth levels.

### 15.5 Is the Interaction the Best Test?

The interaction term (depth × provenance_complete) tests whether the effect of depth differs between complete-provenance and no-provenance conditions. This is the appropriate test for the research question, which asks whether depth affects reliability under complete provenance. However, the interaction test may be underpowered if the effect of depth is similar across provenance conditions. As a supplementary test, the simple effect of depth within the complete-provenance condition will be examined (i.e., testing whether the complete-provenance depth slope differs from zero). Both tests are pre-registered.

### 15.6 Secondary Analysis: Confidence Calibration and Response Latency

For the confidence calibration measure, a linear mixed-effects model can be used to predict calibration error (e.g., Brier score) from delegation depth, provenance condition, and their interaction.

For the response latency measure, a linear mixed-effects model can be used to predict log-transformed response latency from delegation depth, provenance condition, and their interaction.

### 15.7 Exploratory Threshold and Change-Point Analysis

The title of this manuscript refers to an "Accountability Collapse Threshold." The primary analysis tests whether delegation depth affects attribution reliability. However, the primary analysis does not directly test for a threshold. A threshold or change-point analysis is exploratory and will be conducted only if the primary analysis reveals a significant effect of depth under complete provenance.

**Exploratory Methods:**

1. **Segmented Regression (Piecewise Regression):** Fit a model with a breakpoint at an unknown depth d*, where the slope of identification reliability changes. Estimate d* and its confidence interval. If d* is estimated with narrow confidence intervals and the slopes before and after d* differ significantly, this provides evidence of a threshold.

2. **Nonlinear Mixed-Effects Model:** Fit a nonlinear model (e.g., logistic decay or exponential decay) to the depth-accuracy relationship under complete provenance. Compare the nonlinear model to the linear model using likelihood ratio tests or information criteria.

3. **Spline-Based Analysis:** Fit a restricted cubic spline with knots at pre-specified depths (e.g., 1, 3, 5, 10) and examine the shape of the spline for evidence of a change-point.

4. **Change-Point Detection:** Apply formal change-point detection methods (e.g., the strucchange package in R) to identify depth levels at which the mean or slope of identification reliability changes significantly.

**Important Caveat:** These analyses are exploratory and should be interpreted as hypothesis-generating, not confirmatory. The existence of a threshold is not assumed. If identification reliability degrades monotonically without a discrete change-point, no threshold will be claimed. If no significant effect of depth is found in the primary analysis, threshold analysis will not be conducted.

### 15.8 Threshold Criterion Pre-Registration

If a threshold or change-point is detected, the following criteria must be pre-registered before data collection to define the ACT:

1. **Absolute Accuracy Threshold:** A pre-specified minimum identification accuracy below which the system is considered to have "collapsed" (e.g., accuracy below 80%, or below chance level plus one standard deviation).
2. **Relative Degradation Threshold:** A pre-specified percentage decrease in accuracy from the depth-0 baseline (e.g., 20% relative decrease).
3. **Odds Ratio Threshold:** A pre-specified odds ratio below which the effect is considered practically significant (e.g., OR < 0.8 per unit increase in depth).
4. **Change-Point Criterion:** A statistically significant change-point detected by at least two independent methods (e.g., segmented regression and strucchange), with a confidence interval that does not include depth 0.

The ACT, if it exists, would be the smallest depth at which any of these criteria is met. This is a proposed operational definition and must be labeled as such in all reporting.

### 15.9 Effect Estimation and Uncertainty

Effect sizes will be reported as odds ratios (for the logistic model) or standardized mean differences (for linear models), with 95% confidence intervals. For mixed-effects models, confidence intervals will be computed using parametric bootstrap or profile likelihood methods.

### 15.10 Hypothesis Testing

The primary hypothesis test is a one-sided joint test of whether at least one γ_j < 0 (delegation depth reduces attribution reliability under complete provenance) with Bonferroni correction. The significance level is set at α = 0.05.

### 15.11 Sample-Size Considerations

Sample-size calculation for mixed-effects models requires specification of the expected effect size, the number of participants, the number of tasks, and the within-participant correlation structure. As no pilot data are currently available to estimate these parameters, the manuscript explicitly states that pilot data would be required to conduct a formal power analysis.

**Pilot Data Requirement:** A pilot study should be conducted to estimate:
1. The baseline attribution accuracy at depth 0 with complete provenance
2. The expected effect size of delegation depth on attribution accuracy
3. The within-participant and within-task correlation structure

Based on pilot data, a formal power analysis (e.g., using simulation-based methods for mixed-effects models) should be conducted to determine the required number of participants, tasks, and trials per condition.

### 15.12 Repeated Measures Structure

The design involves repeated measures: each participant (or system) completes attribution tasks at multiple delegation depth levels and under multiple provenance conditions. The mixed-effects model accounts for this non-independence through random intercepts and, if supported by the data, random slopes for delegation depth.

### 15.13 Exploratory Analyses

Exploratory analyses may include:
* Non-linear effects of delegation depth (quadratic, spline, or threshold models)
* Change-point analysis (Section 15.7)
* Individual differences in attribution performance
* Comparison of human and automated attribution reliability
* Analysis of error patterns (e.g., systematic misattribution to a particular chain position)
* Attribution complexity as a mediator (Section 15.14)

### 15.14 Attribution Complexity as a Mediator (Exploratory)

If the primary analysis reveals a significant effect of depth under complete provenance, an exploratory mediation analysis will be conducted to test whether attribution complexity (operationalized as provenance graph size, maximum path length, or number of candidate originating subjects) mediates the relationship between delegation depth and identification reliability. This analysis is exploratory and will be interpreted with caution.

---

## 16. Control and Critical Isolation Conditions

### 16.1 Critical Isolation Condition: Complete Provenance (Condition A)

The complete-provenance condition is the theoretically critical condition of the experiment. In this condition, provenance is experimentally held complete and verifiable across all delegation steps, as defined by the completeness criterion in Section 12.6. This means that every piece of information relevant to attribution is recorded and accessible.

**Theoretical Importance:** This condition is designed to isolate the effect of delegation depth from the effect of information loss. If attribution degradation is observed in this condition, it would suggest that delegation structure itself contributes to attribution difficulty, independent of information loss. If attribution degradation is not observed in this condition but is observed in the naturalistic condition, this would suggest that information loss, rather than delegation depth, is the primary driver of attribution difficulty.

**Terminology Note:** This condition is labeled the "critical isolation condition" rather than "negative control" because the term "negative control" in experimental methodology typically refers to a condition in which the treatment is absent and no effect is expected. In this experiment, the "treatment" (delegation depth) is present in all conditions; what is controlled is the confound (information loss). The term "critical isolation condition" more accurately describes the function of this condition: isolating the effect of depth from the effect of information loss.

**Interpretation Framework:**

* If attribution degradation persists in the complete-provenance condition, this would provide evidence consistent with H1. The interpretation would be that delegation structure itself may contribute to attribution difficulty, independent of information loss. However, this would not constitute proof of causality, as other uncontrolled confounders may exist.
* If attribution degradation disappears in the complete-provenance condition, the hypothesis that delegation depth independently causes degradation becomes weaker, supporting H0.
* Neither outcome should be described as already observed. Both are hypothetical outcomes that the experiment is designed to test.

### 16.2 Naturalistic Provenance (Condition B)

This condition represents the realistic baseline in which provenance is recorded through standard logging mechanisms. In this condition, information loss may occur due to context compression, missing logs, or other factors. This condition is included to provide a comparison point with the complete-provenance condition and to assess the ecological validity of the findings.

### 16.3 No Provenance (Condition C)

This condition establishes the floor of attribution reliability. With no provenance information available, attribution is reduced to guessing. This condition serves as a positive control, confirming that the attribution task is sensitive to the availability of provenance information.

### 16.4 Additional Controls

**Task Complexity Control:** Tasks are standardized and pre-rated for complexity. Complexity is held constant across conditions.

**Model Family Control:** All agents use the same LLM model family with the same parameters, except where model family is explicitly varied.

**Identity Representation Control:** Agent identities are represented using a standardized format across all conditions.

**Logging Granularity Control:** The level of detail in provenance logs is standardized across conditions.

**Communication Conditions Control:** Communication between agents is conducted through a standardized protocol that eliminates noise, delay, and message truncation.

---

## 17. Ablation Strategy

The ablation strategy systematically removes or modifies components of the experimental design to assess their individual contributions to attribution reliability.

### 17.1 Provenance Component Ablation

In the complete-provenance condition, the provenance record contains multiple components: agent identity, delegation instruction, context, modifications, timestamp, and intermediate actions. Each component can be selectively removed to assess its individual contribution to attribution reliability.

**Ablation Steps:**

1. Remove timestamps: Assess whether temporal information contributes to attribution.
2. Remove intermediate actions: Assess whether the record of actions taken by each agent contributes to attribution.
3. Remove context: Assess whether the context passed between agents contributes to attribution.
4. Remove modifications: Assess whether the record of task modifications contributes to attribution.

### 17.2 Depth Ablation

By comparing attribution reliability across depth levels (0, 1, 3, 5, 10), the ablation strategy assesses the dose-response relationship between delegation depth and attribution reliability. If a monotonic relationship is observed, this supports a dose-response interpretation. If a threshold effect is observed (e.g., reliability drops sharply at depth 5 but not before), this suggests a threshold mechanism, which would be further investigated using the change-point analyses described in Section 15.7.

### 17.3 Model Family Ablation

By varying the LLM model family used for agents in the delegation chain, this ablation assesses whether the relationship between delegation depth and attribution reliability is model-dependent or model-independent.

---

## 18. Expected Interpretive Outcomes

The experiment is designed to produce one of several interpretive outcomes. None of these outcomes should be described as already observed; all are hypothetical.

### 18.1 Outcome 1: Degradation Persists Under Complete Provenance

If attribution reliability decreases with delegation depth even in the complete-provenance condition, this would provide evidence consistent with H1. The interpretation would be that delegation structure itself may contribute to attribution difficulty, independent of information loss. However, this would not constitute proof of causality, as other uncontrolled confounders may exist. An alternative explanation would be the attribution complexity mechanism (Section 9), which would need to be tested via the proposed SHALLOW-LARGE-GRAPH condition (Section 23.8).

### 18.2 Outcome 2: Degradation Disappears Under Complete Provenance

If attribution reliability does not decrease with delegation depth in the complete-provenance condition but does decrease in the naturalistic condition, this would support H0. The interpretation would be that information loss, rather than delegation depth per se, is the primary driver of attribution difficulty.

### 18.3 Outcome 3: Partial Degradation

If attribution reliability decreases with delegation depth in the complete-provenance condition but less steeply than in the naturalistic condition, this would suggest that both mechanisms are at play: information loss contributes to attribution difficulty, but delegation structure also has an independent effect. This would provide partial support for H1.

### 18.4 Outcome 4: No Degradation in Any Condition

If attribution reliability does not decrease with delegation depth in any condition, this would suggest that delegation depth, whether or not information is lost, does not affect attribution reliability. This would support H0 and would suggest that existing provenance frameworks are sufficient for maintaining attribution across delegation chains.

### 18.5 Outcome 5: Non-Monotonic Relationship

If attribution reliability decreases at some delegation depths but not others (e.g., a threshold effect), this would suggest that the relationship between delegation depth and attribution reliability is non-linear. This would be further investigated using the change-point analyses described in Section 15.7 and may provide evidence for an Accountability Collapse Threshold, if the threshold criteria in Section 15.8 are met.

---

## 19. Falsification Criteria

The manuscript explicitly specifies the criteria under which the central hypothesis (H1) would be weakened or rejected.

### 19.1 Primary Falsification Criterion

H1 is falsified if, in the complete-provenance condition, attribution reliability does not significantly decrease with delegation depth. Specifically, if the joint test of the interaction coefficients (γ_j) in the logistic mixed-effects model (Section 15.3) does not reveal any significantly negative coefficient (one-sided test, α = 0.05, Bonferroni-corrected), H1 is not supported.

### 19.2 Secondary Falsification Criterion

H1 is further weakened if the effect size of delegation depth in the complete-provenance condition is negligible (e.g., odds ratio > 0.95), even if statistical significance is achieved. A statistically significant but practically negligible effect would not provide strong support for the hypothesis that delegation depth meaningfully affects attribution reliability.

### 19.3 Robustness Falsification

H1 is weakened if the effect of delegation depth in the complete-provenance condition is not robust across:
* Different task types
* Different model families
* Different operationalizations of attribution reliability (binary accuracy, confidence calibration, response latency)

If the effect is observed only for one specific task type, model family, or measurement strategy, this would suggest that the effect is not general but specific to particular conditions.

### 19.4 Alternative Explanation Check

If the effect of delegation depth in the complete-provenance condition is fully explained by an uncontrolled confounder (e.g., task complexity, model differences, attribution search complexity), H1 is weakened. The experiment is designed to control for known confounders, but the possibility of unknown confounders cannot be eliminated.

### 19.5 Commitment to Null Results

The experiment is designed to be capable of producing evidence against H1. If the null hypothesis (H0) is supported, this is a meaningful scientific outcome. The manuscript commits to reporting null results with the same rigor as positive results. A null result is a legitimate scientific outcome that would contribute to understanding the conditions under which accountability is maintained in multi-agent systems.

---

## 20. Limitations

### 20.1 Ecological Validity

The complete-provenance condition is an experimental idealization. In real-world multi-agent systems, provenance is rarely complete. The experiment tests the effect of delegation depth under ideal conditions, which may not generalize to real-world settings.

### 20.2 Task Scope

The experiment uses a standardized set of tasks, which may not represent the full range of tasks that multi-agent systems perform. Generalization to other task types requires further research.

### 20.3 Model Scope

The experiment uses LLM-based agents, which may not represent all types of multi-agent systems. Results may not generalize to non-LLM agent architectures.

### 20.4 Attribution Agent

The experiment measures the reliability of an external attribution task (performed by a human or automated system). It does not directly measure the reliability of the agents' own self-attribution or the provenance system's self-reporting.

### 20.5 Depth Range

The experiment tests delegation depths up to 10. Effects at greater depths (e.g., 20, 50) are not tested and may differ qualitatively.

### 20.6 Pilot Data Requirement

The absence of pilot data means that the sample-size calculation cannot be completed at this stage. The experiment is proposed but not yet powered.

### 20.7 Human Participant Generalizability

If human participants are used for the attribution task, their performance may be influenced by individual differences in cognitive capacity, attention, and motivation. The sample of human participants may not be representative of all potential attribution agents.

### 20.8 Single-Model Constraint

To control for model differences, the primary experiment uses a single LLM model family. This means that the results may not generalize to heterogeneous multi-agent systems in which different agents use different models.

### 20.9 Originating Subject vs. Responsible Subject

This study measures only originating-subject identification, not moral, legal, or causal responsibility attribution. Results should not be interpreted as evidence about responsibility attribution more broadly. The ability to identify the originating subject is necessary but not sufficient for accountability.

### 20.10 Completeness vs. Usability

Even if provenance is experimentally held complete, the usability of the provenance record may vary with delegation depth. A complete provenance record at depth 10 may be more difficult to use than at depth 1, not because information is lost but because the provenance graph is larger and more complex. This means that observed degradation in the complete-provenance condition may be attributable to attribution search complexity rather than delegation depth per se. The proposed SHALLOW-LARGE-GRAPH condition (Section 23.8) is designed to address this limitation in future research.

### 20.11 Causal Inference Limitations

Although the experiment uses randomization and controlled conditions, the results are obtained in a simulated delegation environment, not in naturally occurring multi-agent systems. Causal claims should be limited to the experimental context. Generalization to real-world settings requires additional research.

---

## 21. Research Ethics and Integrity

### 21.1 Human Participants

If human participants are used for the attribution task, the experiment must comply with applicable ethical guidelines, including informed consent, the right to withdraw, data privacy, and institutional review board (IRB) approval. Participants should be informed that the study involves AI systems and attribution tasks but should not be deceived about the purpose of the study.

### 21.2 AI System Use

The experiment uses LLM-based agents to perform delegated tasks. The LLM models used are existing, publicly available models. No novel training or fine-tuning of models is required for the experiment.

### 21.3 Data Integrity

All experimental data, including provenance records, attribution responses, and statistical analyses, will be preserved and made available for replication. The experiment will be pre-registered prior to data collection to prevent selective reporting.

### 21.4 No Fabrication

This manuscript explicitly states that no empirical results have been collected, fabricated, or simulated. All hypotheses, expected outcomes, and statistical plans are proposed but not executed.

### 21.5 Citation Integrity

This version (V0.2) includes a comprehensive citation audit. Three references in V0.1 contained fabricated author names and have been corrected: (1) Reference 9 (NeurIPS 2021) incorrectly listed "Braham, M., & van Hees, M." instead of "Triantafyllou, S., Singla, A., & Radanovic, G."; (2) Reference 16 ("Many hands make many fingers to point") incorrectly listed "O'Neil, C., & Wall, P." instead of "Slota, S.C., Fleischmann, K.R., Greenberg, S., Verma, N., Cummings, B., Li, L., & Shenefiel, C."; (3) Reference 20 (Responsibility Gaps, LLMs & Organisations) incorrectly listed "Véliz, C., & Heering, J. (forthcoming)" instead of "Constantinescu, M. & Kaptein, M. (2025)". Additionally, the description of Santoni de Sio and Mecacci's (2021) four responsibility gaps was corrected, and specific quantitative claims about the DELEGATE-52 benchmark were verified and corrected against the primary source. All references have been verified to exist and to support the claims for which they are cited.

### 21.6 Conflicts of Interest

The author declares no conflicts of interest relevant to this research.

### 21.7 Null-Result Commitment

A null result is a legitimate scientific outcome. If the experiment finds no effect of delegation depth on attribution reliability under complete provenance, this will be reported with the same rigor as a positive result and will contribute to understanding the conditions under which accountability is maintained.

---

## 22. Discussion

The proposed research addresses a question that sits at the intersection of philosophy, computer science, and regulation. The philosophical literature has long recognized the problem of attributing responsibility in multi-actor systems (Thompson, 1980; Matthias, 2004; Van de Poel et al., 2015). The technical literature has developed sophisticated frameworks for recording provenance (W3C, 2013; Souza et al., 2025; Wang et al., 2026) and for formally modeling blame attribution (Halpern & Kleiman-Weiner, 2018; Triantafyllou et al., 2021). The empirical literature has demonstrated that information degrades through delegation chains (Laban et al., 2026). Yet no published study, to the knowledge of the present author, has directly tested whether the structural property of delegation depth independently affects attribution reliability when information loss is controlled.

This gap is not merely academic. The EU AI Act (Regulation (EU) 2024/1689) imposes accountability and transparency requirements that implicitly assume attribution is achievable in AI systems. If delegation depth independently undermines attribution, then compliance with these requirements in multi-agent settings may require not only better provenance capture but also structural limitations on delegation chain depth, or new attribution methods specifically designed for deep chains.

The proposed experiment is designed to be scientifically honest. It does not presuppose that H1 is true. It includes a critical isolation condition specifically designed to detect the case where information loss, rather than delegation depth, is the primary driver of attribution difficulty. It specifies explicit falsification criteria. And it acknowledges limitations that may affect the generalizability of its findings.

The distinction between delegation depth and information loss is essential. It is possible that these two factors interact in complex ways: deeper chains may increase the probability of information loss, and information loss may make attribution more difficult. The complete-provenance condition is designed to break this confound by holding information constant while varying depth. If the confound cannot be fully broken (e.g., because "complete provenance" is an idealization that cannot be perfectly achieved, or because complete provenance at depth 10 is less usable than at depth 1), this limitation is acknowledged in Sections 20.10 and 20.11.

The proposed framework also raises the question of what would constitute a meaningful effect size. A small but consistent degradation in attribution reliability across delegation depths may be practically significant in high-stakes settings (e.g., healthcare, finance, autonomous systems), even if it is not large in absolute terms. Conversely, a large degradation that occurs only at extreme depths (e.g., depth 10) may be less practically relevant if real-world delegation chains rarely reach such depths.

The Accountability Collapse Threshold (ACT) is proposed as an operational definition, not an established concept. The experiment does not assume that a threshold exists. If identification reliability degrades monotonically without a discrete change-point, the concept of a "threshold" may not be applicable, and the findings would be described in terms of a continuous degradation function rather than a threshold. This possibility is explicitly acknowledged.

---

## 23. Future Research

### 23.1 Heterogeneous Multi-Agent Systems

The proposed experiment uses a single LLM model family. Future research should test whether the findings generalize to heterogeneous systems in which different agents use different models, have different capabilities, and operate under different constraints.

### 23.2 Non-LLM Agent Architectures

Future research should test whether the findings generalize to non-LLM agent architectures, including rule-based systems, reinforcement learning agents, and hybrid architectures.

### 23.3 Real-World Delegation Chains

Future research should examine delegation chains in real-world multi-agent systems, where provenance is rarely complete and delegation patterns may be irregular, cyclic, or dynamic.

### 23.4 Attribution Methods

Future research should develop and test attribution methods specifically designed for deep delegation chains. Such methods might include graph-based attribution algorithms, machine learning models trained on provenance graphs, or human-AI collaborative attribution interfaces.

### 23.5 Threshold Effects and Change-Point Analysis

Future research should investigate whether there is a critical delegation depth beyond which attribution reliability collapses abruptly, and whether such a threshold is consistent across task types, model families, and provenance conditions. The change-point analyses described in Section 15.7 are exploratory in the current design but may become primary analyses in future versions once pilot data are available.

### 23.6 Interaction with Task Complexity

Future research should examine the interaction between delegation depth and task complexity. It is possible that delegation depth affects attribution reliability only for tasks above a certain complexity threshold.

### 23.7 Regulatory Implications

Future research should examine the implications of the findings for regulatory frameworks, including the EU AI Act and emerging AI governance regimes. If delegation depth independently undermines attribution, regulatory frameworks may need to incorporate requirements for delegation chain depth limits or enhanced attribution methods.

### 23.8 SHALLOW-LARGE-GRAPH Condition (Proposed Negative Test)

A critical future experiment is proposed to distinguish the effect of delegation depth from the effect of provenance graph complexity. The "SHALLOW-LARGE-GRAPH" condition would test attribution reliability when the provenance graph is large but shallow, i.e., when there are many agents at the same delegation level (broad graph) rather than a deep chain of agents.

**Rationale:** If delegation depth causes degradation because deeper provenance graphs are harder to search (the attribution complexity mechanism), then a broad graph (depth 1 but with many parallel agents) should also cause degradation. Conversely, if degradation is specific to depth (the delegation structure mechanism), then a broad but shallow graph should not cause degradation even if the graph is large.

**Proposed Design:** Compare attribution reliability across:
1. Depth 1, small graph (few agents, one delegation level)
2. Depth 5, linear chain (moderate depth, linear structure)
3. Depth 1, large graph (many agents at one delegation level, large total graph)
4. Depth 5, large graph (moderate depth, large total graph)

If degradation is observed in condition 3 (shallow but large) comparable to condition 2 (deep but small), this would support the attribution complexity mechanism. If degradation is observed only in condition 2 and 4 (deep conditions) but not in condition 3 (shallow), this would support the delegation depth mechanism.

**Status:** This is a proposed future experiment. It is not part of the current experimental design but is described here as an ablation hypothesis to guide future research.

### 23.9 Information-Theoretic Analysis (Exploratory)

Future research may investigate the relationship between delegation depth and attribution reliability from an information-theoretic perspective. The proposed pathway is: depth increases, provenance graph size increases, attribution search space expands, identification reliability may decrease. Key variables to investigate include graph depth, graph size, branching factor, and path ambiguity. This is not a primary hypothesis of the current study but is proposed as a secondary exploratory variable.

---

## 24. Potential Theoretical Contribution

The potential theoretical contribution of this research, if H1 is supported, would lie in operationalizing a distinction between two mechanisms of attribution difficulty that have previously been conflated in the literature: information loss and delegation structure. By isolating delegation depth as an independent variable and controlling for information loss, the research may contribute to a more precise understanding of the conditions under which accountability is maintained or lost in multi-agent systems.

Specifically, the research may contribute:

1. A proposed operational definition of "originating subject" that is precise enough to be measured in experimental settings, explicitly distinguished from responsible subject.
2. A controlled experimental design that distinguishes delegation depth from information loss.
3. A critical isolation condition that provides a theoretically critical test of the independence of delegation depth as a causal factor.
4. A falsification framework that specifies the conditions under which the central hypothesis would be rejected.
5. A proposed operational definition of the Accountability Collapse Threshold (ACT), with explicit criteria for when a threshold can be claimed.
6. A proposed attribution complexity mechanism that distinguishes information loss from search complexity as alternative causes of attribution degradation.
7. A provenance completeness criterion that specifies what counts as "complete" provenance, and a distinction between provenance completeness and provenance usability.

If H0 is supported, the contribution would lie in demonstrating that existing provenance frameworks, when properly implemented, are sufficient to maintain attribution reliability across delegation chains. This would be a practically important finding for the design of multi-agent systems and for regulatory compliance.

The literature reviewed here does not appear to directly establish the proposed distinction between delegation depth and information loss as independent mechanisms of attribution difficulty. The contribution of this research, therefore, may lie in operationalizing this distinction and testing it experimentally.

---

## 25. Claim Boundaries

This section explicitly states what this study can and cannot establish.

### 25.1 What This Study Can Establish (If H1 Is Supported)

* An association between delegation depth and identification reliability under complete provenance in the experimental setting.
* Evidence consistent with the hypothesis that delegation structure independently contributes to attribution difficulty, under controlled conditions.
* A proposed operational definition of the ACT, if threshold analyses reveal a change-point.

### 25.2 What This Study Cannot Establish

* Causal claims about real-world multi-agent systems (the experiment uses simulated scenarios).
* Claims about moral, legal, or causal responsibility attribution (the study measures only originating-subject identification).
* Claims about the specific mechanism of degradation (information loss vs. attribution complexity vs. other mechanisms; the complete-provenance condition controls for information loss but does not distinguish among remaining mechanisms without the SHALLOW-LARGE-GRAPH condition).
* Claims about the existence of a threshold (threshold analysis is exploratory; the experiment does not presuppose that a threshold exists).
* Claims about generalizability to all task types, model families, or agent architectures (the experiment uses a standardized set of tasks and a single model family).

---

## 26. Conclusion

This manuscript has proposed an experimental framework for testing whether recursive delegation depth independently affects the reliability of identifying the originating subject of an agent action in multi-agent AI systems. The framework is built on a critical distinction between two potential causes of attribution degradation: information loss, which is addressed through provenance capture, and delegation structure, which may affect attribution even when provenance is complete.

The manuscript has presented a controlled experimental design with a critical isolation condition in which provenance is held complete, multiple candidate measurement strategies for the dependent variable, a revised statistical analysis plan based on logistic mixed-effects models with categorical depth treatment, exploratory change-point and threshold analyses, explicit falsification criteria, and a thorough discussion of confounders, limitations, and expected interpretive outcomes.

Version 0.2 introduces the following key revisions relative to V0.1: (1) correction of three fabricated author names in the reference list; (2) a provenance completeness criterion that specifies what counts as "complete"; (3) a distinction between provenance completeness and provenance usability; (4) a proposed attribution complexity mechanism; (5) a revised terminology for the control condition ("critical isolation condition" rather than "negative control"); (6) a revised statistical model treating depth as categorical in the primary analysis; (7) a proposed operational definition of the Accountability Collapse Threshold with pre-registered threshold criteria; (8) an explicit distinction between originating subject and responsible subject; (9) cautious causal language throughout; (10) correction of specific quantitative claims about the DELEGATE-52 benchmark; (11) a SHALLOW-LARGE-GRAPH condition proposed as a future negative test; (12) an information-theoretic direction for future research; and (13) explicit claim boundaries.

The central hypothesis (H1) is that increasing recursive delegation depth may reduce the reliability of originating-subject identification, even under conditions of complete provenance. The null hypothesis (H0) is that delegation depth does not independently reduce identification reliability after controlling for provenance completeness.

The manuscript has not claimed that the central phenomenon has been demonstrated. The literature reviewed here does not appear to directly establish whether delegation depth independently causes attribution degradation. The current state of the project is: research question formulated, literature positioned, hypothesis stated, experimental framework proposed, citation audit completed, and statistical plan revised. No empirical results have been collected. The next step is to conduct pilot studies to enable formal power analysis, followed by the full experiment.

---

## 27. References

1. Thompson, D. F. (1980). The Moral Responsibility of Public Officials: The Problem of Many Hands. *American Political Science Review*, 74(4), 905–916. DOI: 10.2307/1954312

2. Matthias, A. (2004). The responsibility gap: Ascribing responsibility for the actions of learning automata. *Ethics and Information Technology*, 6(3), 175–183. DOI: 10.1007/s10676-004-3422-1

3. World Wide Web Consortium (W3C). (2013). PROV-DM: The PROV Data Model. W3C Recommendation. Retrieved from https://www.w3.org/TR/2013/PR-prov-dm-20130312/

4. Halpern, J. Y., & Kleiman-Weiner, M. (2018). Towards Formal Definitions of Blameworthiness, Intention, and Moral Responsibility. In *Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-18)*, Vol. 32, No. 1. arXiv:1810.05903

5. Laban, P., Schnabel, T., & Neville, J. (2026). LLMs Corrupt Your Documents When You Delegate. arXiv:2604.15597. Microsoft Research.

6. Wang, Y., Zhang, J., et al. (2026). From Agent Traces to Trust: A Survey of Evidence Tracing and Execution Provenance in LLM Agents. arXiv:2606.04990.

7. Souza, R., et al. (2025). PROV-AGENT: Unified Provenance for Tracking AI Agent Interactions in Agentic Workflows. In *Proceedings of the IEEE International Conference on eScience 2025*, pp. 467–473. arXiv:2508.02866

8. Tsirtsis, S., Gomez-Rodriguez, M., & Gerstenberg, T. (2024). Towards a computational model of responsibility judgments in sequential human-AI collaboration. In *Proceedings of the Annual Meeting of the Cognitive Science Society (CogSci 2024)*. Stanford Causality in Cognition Lab.

9. Triantafyllou, S., Singla, A., & Radanovic, G. (2021). On Blame Attribution for Accountable Multi-Agent Sequential Decision Making. In *Advances in Neural Information Processing Systems (NeurIPS 2021)*. arXiv:2107.11927

10. Qi, F., & Schölkopf, B. (2024). Causal Responsibility Attribution for Human-AI Collaboration. arXiv:2411.03275.

11. Hu, J., Huang, X., He, Q., Sun, Y., Dong, Y., & Huang, X. (2026). Responsible Agentic AI Requires Explicit Provenance. arXiv:2605.17169.

12. European Parliament and Council. (2024). Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). *Official Journal of the European Union*, L, 2024/1689, 12.7.2024.

13. Van de Poel, I., Royakkers, L., & Zwart, S. D. (2015). *Moral Responsibility and the Problem of Many Hands*. Routledge Studies in Ethics and Moral Theory. ISBN: 9781138838550 (hardback), 9781317560296 (ebook).

14. Coeckelbergh, M. (2020). *AI Ethics*. MIT Press Essential Knowledge Series. ISBN: 9780262538190.

15. Santoni de Sio, F., & Mecacci, G. (2021). Four Responsibility Gaps with Artificial Intelligence: Why they Matter and How to Address them. *Philosophy & Technology*, 34(4), 1057–1084. DOI: 10.1007/s13347-021-00450-x

16. Slota, S. C., Fleischmann, K. R., Greenberg, S., Verma, N., Cummings, B., Li, L., & Shenefiel, C. (2023). Many hands make many fingers to point: challenges in creating accountable AI. *AI & Society*, 38, 1287–1299. DOI: 10.1007/s00146-021-01302-0

17. Singla, P. (2026). Agent Identity Protocol (AIP): Decentralized Identity and Delegation for AI Agents. IETF Internet-Draft: draft-singla-agent-identity-protocol.

18. Patil, K. S. R. (2026). SentinelAgent: Intent-Verified Delegation Chains for Securing Federal Multi-Agent AI Systems. arXiv:2604.02767.

19. Prakash, S. (2026). LDP: An Identity-Aware Protocol for Multi-Agent LLM Systems. arXiv:2603.08852. Indian School of Business.

20. Constantinescu, M., & Kaptein, M. (2025). Responsibility Gaps, LLMs & Organisations: Many Agents, Many Levels, and Many Interactions. *Science and Engineering Ethics*, 31(6), 36. DOI: 10.1007/s11948-025-00560-1. PMID: 41231317.

21. Xie, Z., Wang, H., Dai, L., Wang, Z., Song, H., & Qian, J. (2026). Ethical issues in multi-agent AI systems for healthcare: a narrative review. *Frontiers in Public Health*. DOI: 10.3389/fpubh.2026.1792627

22. Gogoshin, D. L. (2022). Challenging the Premises of the Techno-Responsibility Gap. In *Social Robots in Social Institutions* (Proceedings of Robophilosophy 2022), pp. 560-567. Frontiers in Artificial Intelligence and Applications, Vol. 366. IOS Press. DOI: 10.3233/FAIA220659

---

*End of Manuscript v0.2*
