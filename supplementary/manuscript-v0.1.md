# Accountability Collapse Threshold: An Experimental Framework for Testing Whether Recursive Delegation Depth Independently Affects the Reliability of Originating-Subject Identification in Multi-Agent AI Systems

**Version 0.1 (Pre-registration draft)**

**Date: 2026-08-13**

---

## 1. Abstract

As AI systems increasingly operate through chains of delegated agency, where one agent entrusts a task to another agent, which may in turn delegate further, the question of who originated a given action becomes both practically and ethically critical. This manuscript proposes an experimental framework to investigate whether the depth of recursive delegation, the number of sequential agent-to-agent handoffs in a delegation chain, independently reduces the reliability of identifying the originating subject of an agent action, even when provenance information is complete and verifiable. The central hypothesis (H1) is that increasing recursive delegation depth may reduce originating-subject identification reliability under conditions of complete provenance. The null hypothesis (H0) posits that after controlling for provenance completeness and information availability, delegation depth does not independently degrade identification reliability. The manuscript develops a controlled experimental design that isolates delegation depth from information loss, a critical confound, by including a negative-control condition in which provenance remains fully complete and verifiable across all delegation steps. The proposed design operationalizes the dependent variable through multiple candidate measurement strategies, including binary identification accuracy, confidence calibration, and response latency. The manuscript explicitly addresses competing explanations, falsification criteria, and limitations. The literature reviewed here does not appear to directly establish whether delegation structure itself, as distinct from information degradation, causally affects attribution reliability. This study therefore proposes an experimental framework for testing that question.

---

## 2. Keywords

AI accountability; recursive delegation; provenance; multi-agent systems; responsibility attribution; originating subject; delegation depth; accountability collapse; experimental design; agent identity

---

## 3. Introduction

The proliferation of multi-agent AI systems, in which autonomous agents delegate tasks to one another in sequential or hierarchical chains, has introduced a structural complexity that existing accountability frameworks were not designed to address. When a human principal instructs Agent A, which delegates to Agent B, which in turn delegates to Agent C, and Agent C performs an action that causes harm, identifying the originating subject of that action becomes a non-trivial problem of attribution.

The philosophical foundations for this concern are well established. Thompson (1980) identified the "problem of many hands," in which the diffusion of contributions across multiple actors makes it difficult to ascribe moral responsibility to any single individual. Matthias (2004) extended this concern to autonomous learning systems, arguing that the unpredictability of machine behavior creates a "responsibility gap" in which neither the designer nor the operator can reasonably be held responsible. More recently, scholars have argued that the deployment of large language models (LLMs) exacerbates the many-hands problem by introducing complex webs of interactions among diverse types of agents operating across multiple levels of action (Véliz & Heering, forthcoming; Coeckelbergh, 2020).

On the technical side, provenance frameworks inherited from distributed systems and the semantic web, most notably the W3C PROV Data Model (W3C, 2013), provide structured representations of how an execution unfolds, including the entities, activities, and agents involved. Recent work has extended these frameworks to AI agent workflows. PROV-AGENT (Souza et al., 2025) extends W3C PROV to capture agent-centric metadata, such as prompts, responses, and decisions, within end-to-end workflow provenance. Wang et al. (2026) have proposed evidence tracing and execution provenance models specifically for LLM agents. The concept of "responsible agentic AI" has been linked to the requirement for explicit provenance satisfying properties of quantifiability, traceability, and interventionability (arXiv:2605.17169, 2026).

Meanwhile, empirical research on delegation in LLM systems has documented that information fidelity degrades over repeated delegated interactions. Laban, Schnabel, and Neville (2026) introduced the DELEGATE-52 benchmark, demonstrating that frontier LLMs corrupt an average of 25% of document content over 20 delegated iterations, with approximately 19 to 34% semantic fidelity degradation across models. This finding is significant because it establishes that delegation itself introduces measurable degradation in information integrity.

However, the existing literature does not appear to directly establish whether delegation depth, as a structural variable, independently affects the reliability of identifying the originating subject of an agent action when provenance information is held complete. Prior work on blame attribution in multi-agent systems has focused primarily on causal responsibility within cooperative decision-making frameworks (NeurIPS, 2021; Halpern & Kleiman-Weiner, 2018) or on responsibility attribution in human-AI collaboration (Tsirtsis et al., 2024; arXiv:2411.03275, 2024), rather than on the specific relationship between delegation chain depth and originating-subject identification reliability.

This manuscript proposes an experimental framework designed to test that relationship. The framework is predicated on a critical distinction between two potential causes of attribution degradation: (1) information loss or provenance degradation, in which the records necessary to trace an action back to its origin become incomplete, corrupted, or compressed; and (2) delegation structure itself, in which the very act of chaining delegations introduces cognitive or computational complexity that degrades attribution reliability even when all provenance information remains intact.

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

The problem of many hands was first articulated by Thompson (1980) in the context of public administration, where the distributed contributions of many officials make it difficult to ascribe moral responsibility for political outcomes to any single individual. Van de Poel, Royakkers, and Zwart (2015) extended this analysis to technology ethics. In the context of AI, the problem is compounded by the presence of non-human agents whose actions are not directly traceable to a single human decision-maker. Several authors have noted that the distributed nature of AI system design, development, deployment, and regulation creates barriers to effective accountability (O'Neil & Wall, 2021, as cited in ResearchGate publication 355955010). The concept has been applied to healthcare AI (Frontiers in Public Health, 2026), where the "many hands" problem makes it difficult to identify the locus of control when errors propagate through a chain of agents.

### 5.2 The Responsibility Gap

Matthias (2004) introduced the concept of the "responsibility gap" in the context of learning automata. His central argument is that autonomous, learning machines create situations in which neither the manufacturer nor the operator can predict the machine's future behavior, and thus neither can be held morally responsible or liable for it. This gap has been the subject of extensive philosophical debate. Coeckelbergh (2020) has argued that the responsibility gap is not necessarily unique to AI but reflects broader challenges in attributing responsibility in complex sociotechnical systems. Santoni de Sio and Mecacci (2021) proposed a framework of "four responsibility gaps" with AI, categorizing them into gaps of knowledge, control, tracing, and public demand. The "techno-responsibility gap" concept has been further examined (Sage Journals, 2022, FAIA 220659) with some scholars challenging the premises of Matthias's original argument.

### 5.3 Causal and Computational Models of Responsibility Attribution

Halpern and Kleiman-Weiner (2018) developed formal definitions of blameworthiness, intention, and moral responsibility using structural causal models (SCMs). Their framework provides a mathematical basis for attributing blame based on counterfactual reasoning. This work has been extended to multi-agent settings, where the challenge is to attribute blame among multiple agents whose actions jointly produced an outcome (SciSpace, "Blameworthiness in Multi-Agent Settings"). The NeurIPS 2021 paper "On Blame Attribution for Accountable Multi-Agent Sequential Decision Making" formalized blame attribution within Multi-Agent Markov Decision Processes (MMDPs) and analyzed different methods derived from cooperative game theory. More recently, a causal framework based on Structural Causal Models for systematically attributing responsibility in human-AI systems was proposed (arXiv:2411.03275, 2024), building on Halpern's framework. Tsirtsis et al. (2024) developed a computational model of responsibility judgments in sequential human-AI collaboration, tested in a semiautonomous driving paradigm.

### 5.4 Execution Provenance and Traceability

The W3C PROV Data Model (W3C, 2013) provides a domain-agnostic standard for representing provenance, including entities, activities, agents, and their relationships. PROV-AGENT (Souza et al., 2025) extends W3C PROV specifically for AI agent workflows, capturing agent-centric metadata such as prompts, responses, and decisions. Wang et al. (2026) proposed a framework for evidence tracing and execution provenance in LLM agents, defining execution provenance as "the broader structured representation of how an agent execution unfolds, including retrieved documents, tool calls, parameters, observations, memory accesses, intermediate claims, actions, inter-agent messages, and final outputs." The concept of "responsible agentic AI" has been linked to the requirement that provenance must satisfy three properties: quantifiability (measurable causal attribution), traceability (grounded in causally verified execution records), and interventionability (produced continuously for interception and recovery) (arXiv:2605.17169, 2026).

### 5.5 Agent Identity and Delegation Chains

Recent work on agent identity has explored how identity propagates across delegation chains. The Agent Identity Protocol (AIP) (IETF Draft, Singla, 2026) defines cryptographically derived persistent identifiers for AI agents. OAuth 2.0 Token Exchange (RFC 8693) has been proposed as a standards-based mechanism for preserving original-delegator attribution across multi-hop agent delegation chains, using `subject_token` claims for the original delegator and nested `act` claims for actors at each hop. SentinelAgent (arXiv:2604.02767, 2026) introduces delegation chains as ordered sequences of delegation tokens, where each token represents an agent-to-agent handoff. The LDP protocol (arXiv:2603.08852, 2026) maintains structured provenance metadata for multi-agent LLM systems, including model version, payload mode, and producing agent identity.

### 5.6 Empirical Findings on Delegation and Fidelity Degradation

Laban, Schnabel, and Neville (2026) introduced the DELEGATE-52 benchmark, a large-scale experiment with 19 LLMs across 52 professional domains. Their findings indicate that current frontier models corrupt an average of 25% of document content by the end of long workflows (20 delegated iterations), with approximately 19 to 34% semantic fidelity degradation across models. Critically, the failure mode is described as sparse and severe rather than gradual, with 80 to 98% of total degradation attributed to rare "critical failures." Agentic tool use did not improve outcomes. This finding is highly relevant to the present research because it establishes that delegation introduces measurable information degradation, but it does not directly test whether delegation depth independently affects attribution reliability when information is held constant.

### 5.7 Regulatory Context

The EU AI Act (Regulation (EU) 2024/1689) establishes a risk-based regulatory framework for AI systems, including requirements for risk management, data governance, technical documentation, record-keeping (logging), transparency, human oversight, and robustness. High-risk AI systems must be designed to allow effective human oversight, and deployers must be provided with clear instructions for use. The Act's transparency obligations require that humans be informed when interacting with AI systems. These requirements are directly relevant to the present research because they presuppose that accountability, including the ability to identify who or what originated an action, can be maintained in AI systems. If delegation depth independently undermines attribution reliability, then compliance with these regulatory requirements may be more challenging than currently assumed.

---

## 6. Research Gap

The literature reviewed above establishes several important foundations but leaves a critical gap. The philosophical literature on the problem of many hands (Thompson, 1980) and the responsibility gap (Matthias, 2004) identifies the conceptual challenge of attributing responsibility in multi-actor systems but does not empirically test whether specific structural variables, such as delegation depth, independently contribute to attribution difficulty. The computational literature on blame attribution (Halpern & Kleiman-Weiner, 2018; NeurIPS, 2021; arXiv:2411.03275, 2024) provides formal frameworks for responsibility attribution but focuses primarily on causal responsibility within cooperative settings, not on the specific question of originating-subject identification through delegation chains. The provenance literature (W3C, 2013; Souza et al., 2025; Wang et al., 2026) develops technical infrastructure for recording execution history but does not directly test whether the availability of complete provenance is sufficient to maintain attribution reliability at all delegation depths. The empirical literature on delegation fidelity (Laban et al., 2026) demonstrates that information degrades through delegation but does not isolate delegation depth as a structural variable from information loss as a causal mechanism.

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

---

## 9. Conceptual Model

The proposed conceptual model consists of the following components:

**Independent Variable:** Recursive delegation depth, defined as the number of sequential agent-to-agent handoffs in a delegation chain. A chain of depth 0 involves a single agent performing a task directly. A chain of depth 1 involves one delegation handoff (Agent A delegates to Agent B). A chain of depth N involves N sequential handoffs.

**Dependent Variable:** Reliability of identifying the originating subject of the final action in the delegation chain. This variable is operationalized through multiple candidate measurement strategies, as detailed in Section 14.

**Critical Control Variable:** Provenance completeness, defined as the degree to which all delegation steps, agent identities, delegation instructions, and context information are recorded and accessible without loss.

**Proposed Causal Pathway:** The model hypothesizes that delegation depth affects identification reliability through a mechanism that is distinct from information loss. Specifically, even when all provenance records are complete, the cognitive or computational process of tracing through N delegation steps to identify the originating subject may become less reliable as N increases. This could occur due to factors such as increased combinatorial complexity of the attribution task, decreased signal-to-noise ratio in identity representation across handoffs, or structural properties of delegation chains that introduce ambiguity even in the presence of complete records.

**Alternative Causal Pathway (Confounding):** The model must also account for the possibility that any observed association between delegation depth and identification reliability is driven by information loss rather than delegation depth per se. In this alternative pathway, deeper chains accumulate more opportunities for information degradation (missing logs, context compression, identity ambiguity), and it is this information loss, not delegation structure itself, that causes attribution difficulty.

The experimental design described in Section 12 is constructed to distinguish between these two pathways.

---

## 10. Alternative Explanations and Confounders

The manuscript identifies the following alternative explanations and confounders that must be controlled or addressed:

### 10.1 Information Loss and Provenance Degradation

This is the primary competing explanation. If deeper delegation chains are associated with greater information loss (due to missing logs, context compression, or incomplete provenance), then any observed attribution difficulty could be caused by information degradation rather than delegation depth. This confound is addressed through the negative-control condition (Section 15), in which provenance is experimentally held complete.

### 10.2 Missing Logs

If logging mechanisms fail at any step in a delegation chain, the provenance record becomes incomplete. This is a specific instance of information loss.

### 10.3 Context Compression

LLM-based agents may compress or summarize context when passing information between delegation steps, leading to loss of detail. Laban et al. (2026) documented this phenomenon in the DELEGATE-52 benchmark.

### 10.4 Identity Ambiguity

If agent identity is not consistently represented or is ambiguous across delegation steps, attribution may become unreliable. This is addressed through the identity representation control variable.

### 10.5 Communication Bottlenecks

If the communication channel between agents introduces noise, delay, or message truncation, this could independently affect attribution. This is addressed through the communication conditions control variable.

### 10.6 Memory Limitations

If agents have limited memory or context windows, deeper chains may exceed memory capacity, leading to information loss. This is a specific instance of context compression.

### 10.7 Task Complexity

More complex tasks may be inherently more difficult to attribute, regardless of delegation depth. This is addressed through the task complexity control variable.

### 10.8 Model Differences

Different LLM models may have different capabilities for maintaining identity, context, and provenance. This is addressed through the model family control variable.

### 10.9 Logging Granularity

The level of detail in provenance logs may vary, affecting attribution reliability. This is addressed through the logging granularity control variable.

---

## 11. Experimental Design

### 11.1 Overview

The proposed experiment employs a controlled, between-within factorial design in which the primary independent variable, recursive delegation depth, is manipulated across multiple levels while provenance completeness is held constant through experimental control.

### 11.2 Experimental Conditions

The experiment consists of the following conditions:

**Condition A: Complete Provenance (Negative Control)**

In this condition, provenance is experimentally held complete and verifiable across all delegation steps. This means that every delegation instruction, agent identity, context passage, and intermediate action is recorded in a structured provenance graph. Participants (or automated attribution systems) have access to the complete provenance record when attempting to identify the originating subject.

**Condition B: Naturalistic Provenance**

In this condition, provenance is recorded through standard logging mechanisms without experimental intervention to ensure completeness. This condition represents the realistic baseline in which information loss may occur.

**Condition C: No Provenance (Positive Control)**

In this condition, no provenance information is provided. This condition establishes the floor of attribution reliability, representing the worst-case scenario.

### 11.3 Delegation Depth Levels

Within each condition, delegation depth is manipulated at multiple levels:

* Depth 0: Single agent performs the task directly (baseline)
* Depth 1: One delegation handoff
* Depth 3: Three sequential handoffs
* Depth 5: Five sequential handoffs
* Depth 10: Ten sequential handoffs

These levels are chosen to span a range from trivial (depth 0) to substantial (depth 10), allowing the detection of both linear and non-linear relationships between delegation depth and attribution reliability.

### 11.4 Task Standardization

To control for task complexity, a standardized set of tasks is used across all conditions. Tasks are designed to be of moderate complexity, requiring multiple steps but not exceeding the capacity of a single agent. Tasks are drawn from multiple domains to ensure generalizability.

### 11.5 Agent Configuration

To control for model differences, all agents in the delegation chain are configured using the same LLM model family. Model parameters (temperature, system prompt, context window) are held constant across all agents and conditions, except where model family is explicitly varied as a control variable.

### 11.6 Provenance Enforcement (Condition A)

In the complete provenance condition, provenance is enforced through a structured provenance graph based on the W3C PROV model. At each delegation step, the following are recorded:

1. The identity of the delegating agent
2. The identity of the delegated agent
3. The full text of the delegation instruction
4. The context passed from delegator to delegatee
5. Any modifications made by the delegatee to the task or context
6. The timestamp of the delegation
7. Any tool calls or intermediate actions taken by the delegatee

This provenance graph is made fully available to the attribution task.

### 11.7 Attribution Task

After the delegation chain has executed and a final action has been performed, an attribution task is conducted. The attribution task consists of identifying the originating subject of the final action. In the experimental framework, the "originating subject" is defined operationally as the entity (human principal or initiating agent) that issued the initial instruction that set the delegation chain in motion.

The attribution task may be performed by:

1. Human participants (to measure human attribution reliability)
2. Automated attribution systems (to measure system attribution reliability)
3. Both (to compare human and system performance)

---

## 12. Variables and Operational Definitions

### 12.1 Independent Variable: Recursive Delegation Depth

**Definition:** The number of sequential agent-to-agent handoffs in a delegation chain.

**Operationalization:** Delegation depth is operationalized as a non-negative integer N, where N=0 indicates that the originating agent performs the task directly without delegation, and N=K indicates that there are K sequential handoffs between the originating agent and the agent that performs the final action.

**Levels:** 0, 1, 3, 5, 10 (as specified in Section 11.3).

### 12.2 Dependent Variable: Attribution Reliability

**Definition:** The reliability with which the originating subject of an agent action can be correctly identified.

**Operationalization:** Multiple candidate measurement strategies are proposed (see Section 14). The primary operationalization is binary identification accuracy: whether the originating subject is correctly identified (1) or not (0). Secondary operationalizations include confidence calibration and response latency.

### 12.3 Controlled Variables

**Provenance Completeness:** The degree to which all delegation steps, agent identities, delegation instructions, and context information are recorded and accessible without loss. Operationally, this is a binary variable: complete (all records present and verifiable) or incomplete (records may be missing or degraded).

**Task Complexity:** The cognitive and computational demands of the task being delegated. Operationally, tasks are standardized and rated for complexity using a pre-defined task complexity scale. Task complexity is held constant across conditions.

**Model Family:** The specific LLM model used for all agents in the delegation chain. Operationally, all agents use the same model with the same parameters, except where model family is explicitly varied as a control variable.

**Information Available at Each Delegation Step:** The amount and type of information passed from delegator to delegatee. Operationally, this is controlled by specifying a standardized delegation protocol that defines what information must be passed at each handoff.

**Identity Representation:** The format and structure of agent identity information. Operationally, agent identities are represented using a standardized format (e.g., unique identifiers, role labels, provenance graph entries).

**Logging Granularity:** The level of detail in provenance logs. Operationally, this is controlled by specifying a standardized logging protocol that defines what must be logged at each step.

**Communication Conditions:** The characteristics of the communication channel between agents. Operationally, communication is conducted through a standardized protocol that eliminates noise, delay, and message truncation.

### 12.4 Proposed Operational Definitions for Key Terms

**Originating Subject:** The entity whose instruction or intent initiated the chain of delegations that culminated in the final action. In the experimental framework, this is the human principal or initiating agent at the root of the delegation chain. This is a proposed research operationalization.

**Recursive Delegation:** A process in which an agent that has received a task delegates all or part of that task to another agent, which may in turn delegate further, creating a chain of sequential handoffs. This is a proposed research operationalization.

**Delegation Depth:** The number of sequential agent-to-agent handoffs in a delegation chain, measured as a non-negative integer. This is a proposed research operationalization.

**Provenance Completeness:** The degree to which all delegation steps, including agent identities, delegation instructions, context information, and intermediate actions, are recorded and accessible without loss. This definition builds on the W3C PROV Data Model (W3C, 2013) and the PROV-AGENT extension (Souza et al., 2025), which define provenance as structured representations of entities, activities, agents, and their relationships.

**Identity Continuity:** The degree to which the identity of the originating subject is preserved and traceable across delegation steps. Operationally, this is measured by whether the originating subject's identity can be recovered from the provenance record at each step in the chain. This is a proposed research operationalization, informed by the concept of identity relay in persistent agent systems (GitHub, decentralized-identity/trusted-ai-agents, 2026).

**Attribution Reliability:** The consistency and accuracy with which the originating subject is correctly identified across repeated trials. Operationally, this is measured as the proportion of correct identifications across trials, or through more nuanced measures as described in Section 14. This is a proposed research operationalization.

**Attribution Accuracy:** The degree to which the identified originating subject matches the true originating subject. Operationally, this is a binary measure (correct/incorrect) or a graded measure (partial credit for identifying the correct chain segment). This is a proposed research operationalization.

**Information Loss:** The degradation or disappearance of information relevant to attribution as it passes through delegation steps. Operationally, this is measured by comparing the information available at the final step with the information available at the initial step, using a structured comparison metric. This is a proposed research operationalization, informed by the semantic fidelity degradation measures used in the DELEGATE-52 benchmark (Laban et al., 2026).

---

## 13. Measurement Strategy

The dependent variable, attribution reliability, can be operationalized through multiple candidate measurement strategies. The manuscript presents these as alternatives rather than prescribing a single approach, as the optimal measurement strategy depends on whether the attribution task is performed by humans, automated systems, or both.

### 13.1 Candidate Strategy 1: Binary Identification Accuracy

The most straightforward operationalization is binary identification accuracy: whether the originating subject is correctly identified (1) or not (0). This measure is simple, interpretable, and directly addresses the research question. However, it may not capture nuances such as partial identification (e.g., identifying the correct chain segment but not the specific originating subject).

**Metric:** Proportion of correct identifications across trials.

**Limitations:** Does not capture partial knowledge, confidence, or the difficulty of the attribution task.

### 13.2 Candidate Strategy 2: Confidence Calibration

Participants or systems are asked to provide a confidence rating alongside their identification. This allows assessment of whether attribution reliability degrades gracefully (with corresponding decreases in confidence) or abruptly (with high confidence in incorrect identifications).

**Metric:** Brier score or calibration curve, comparing stated confidence with actual accuracy.

**Limitations:** Requires that participants or systems can provide meaningful confidence ratings, which may not be available for all attribution methods.

### 13.3 Candidate Strategy 3: Response Latency

The time taken to identify the originating subject may serve as a proxy for the cognitive or computational difficulty of the attribution task. If delegation depth increases attribution difficulty, response latency should increase with depth.

**Metric:** Mean response latency (in seconds for human participants, in computation time for automated systems) at each delegation depth level.

**Limitations:** Response latency may be influenced by factors other than attribution difficulty, such as system performance, user interface design, or participant motivation.

### 13.4 Candidate Strategy 4: Graded Attribution Score

Rather than a binary measure, attribution can be scored on a graded scale. For example, identifying the correct delegation chain segment but not the specific originating agent might receive partial credit.

**Metric:** Attribution score on a pre-defined scale (e.g., 0 = incorrect, 1 = correct chain segment but wrong agent, 2 = correct agent but wrong role, 3 = fully correct).

**Limitations:** The scoring rubric introduces subjectivity and must be validated.

### 13.5 Candidate Strategy 5: Rank-Based Measure

Participants or systems are asked to rank candidate originating subjects by likelihood. The rank of the true originating subject serves as the measure.

**Metric:** Mean reciprocal rank (MRR) or normalized discounted cumulative gain (NDCG).

**Limitations:** Requires a defined set of candidate originating subjects, which may not be available in open-ended settings.

### 13.6 Primary and Secondary Measures

The primary measure is proposed to be binary identification accuracy (Strategy 1), as it most directly addresses the research question. Secondary measures include confidence calibration (Strategy 2) and response latency (Strategy 3), which provide additional information about the nature of any observed degradation. The remaining strategies are presented as alternatives that may be adopted depending on experimental constraints.

---

## 14. Control and Negative-Control Conditions

### 14.1 Negative Control: Complete Provenance (Condition A)

The negative-control condition is the theoretically critical condition of the experiment. In this condition, provenance is experimentally held complete and verifiable across all delegation steps. This means that every piece of information relevant to attribution is recorded and accessible.

**Theoretical Importance:** This condition is designed to isolate the effect of delegation depth from the effect of information loss. If attribution degradation is observed in this condition, it would suggest that delegation structure itself contributes to attribution difficulty, independent of information loss. If attribution degradation is not observed in this condition but is observed in the naturalistic condition, this would suggest that information loss, rather than delegation depth, is the primary driver of attribution difficulty.

**Interpretation Framework:**

* If attribution degradation persists in the complete-provenance condition, this would provide stronger evidence that delegation structure itself may contribute to attribution difficulty, supporting H1.
* If attribution degradation disappears in the complete-provenance condition, the hypothesis that delegation depth independently causes degradation becomes weaker, supporting H0.
* Neither outcome should be described as already observed. Both are hypothetical outcomes that the experiment is designed to test.

### 14.2 Naturalistic Provenance (Condition B)

This condition represents the realistic baseline in which provenance is recorded through standard logging mechanisms. In this condition, information loss may occur due to context compression, missing logs, or other factors. This condition is included to provide a comparison point with the complete-provenance condition and to assess the ecological validity of the findings.

### 14.3 No Provenance (Condition C)

This condition establishes the floor of attribution reliability. With no provenance information available, attribution is reduced to guessing. This condition serves as a positive control, confirming that the attribution task is sensitive to the availability of provenance information.

### 14.4 Additional Controls

**Task Complexity Control:** Tasks are standardized and pre-rated for complexity. Complexity is held constant across conditions.

**Model Family Control:** All agents use the same LLM model family with the same parameters, except where model family is explicitly varied.

**Identity Representation Control:** Agent identities are represented using a standardized format across all conditions.

**Logging Granularity Control:** The level of detail in provenance logs is standardized across conditions.

**Communication Conditions Control:** Communication between agents is conducted through a standardized protocol that eliminates noise, delay, and message truncation.

---

## 15. Ablation Strategy

The ablation strategy systematically removes or modifies components of the experimental design to assess their individual contributions to attribution reliability.

### 15.1 Provenance Component Ablation

In the complete-provenance condition, the provenance record contains multiple components: agent identity, delegation instruction, context, modifications, timestamp, and intermediate actions. Each component can be selectively removed to assess its individual contribution to attribution reliability.

**Ablation Steps:**

1. Remove timestamps: Assess whether temporal information contributes to attribution.
2. Remove intermediate actions: Assess whether the record of actions taken by each agent contributes to attribution.
3. Remove context: Assess whether the context passed between agents contributes to attribution.
4. Remove modifications: Assess whether the record of task modifications contributes to attribution.

### 15.2 Depth Ablation

By comparing attribution reliability across depth levels (0, 1, 3, 5, 10), the ablation strategy assesses the dose-response relationship between delegation depth and attribution reliability. If a monotonic relationship is observed, this supports a dose-response interpretation. If a threshold effect is observed (e.g., reliability drops sharply at depth 5 but not before), this suggests a threshold mechanism.

### 15.3 Model Family Ablation

By varying the LLM model family used for agents in the delegation chain, this ablation assesses whether the relationship between delegation depth and attribution reliability is model-dependent or model-independent.

---

## 16. Statistical Analysis Plan

### 16.1 Overview

The statistical analysis plan is designed to test the primary hypothesis (H1) that delegation depth independently reduces attribution reliability under conditions of complete provenance, while controlling for the primary confound of information loss.

### 16.2 Variables

**Independent Variable:** Delegation depth (ordinal: 0, 1, 3, 5, 10), treated as a continuous or ordinal predictor in regression models.

**Dependent Variable:** Attribution reliability, operationalized as binary identification accuracy (primary), confidence calibration (secondary), and response latency (secondary).

**Categorical Factor:** Provenance condition (complete, naturalistic, none).

### 16.3 Primary Analysis: Logistic Mixed-Effects Model

The primary analysis is a logistic mixed-effects model predicting binary identification accuracy (correct/incorrect) from delegation depth, provenance condition, and their interaction.

**Model Specification:**

```
logit(P(correct)) = β₀ + β₁(depth) + β₂(provenance_complete) + β₃(provenance_naturalistic) + β₄(depth × provenance_complete) + β₅(depth × provenance_naturalistic) + u_task + u_participant
```

Where:
* β₁ estimates the effect of delegation depth in the no-provenance condition
* β₄ estimates the interaction between depth and complete provenance (the critical test of H1)
* u_task and u_participant are random intercepts for task and participant (or system, in automated attribution)

**Key Test:** The coefficient β₄ is the critical test. If β₄ is significantly negative, this indicates that delegation depth reduces attribution reliability even under complete provenance, supporting H1. If β₄ is not significantly different from zero, this supports H0.

### 16.4 Secondary Analysis: Confidence Calibration

For the confidence calibration measure, a linear mixed-effects model can be used to predict calibration error (e.g., Brier score) from delegation depth, provenance condition, and their interaction.

### 16.5 Secondary Analysis: Response Latency

For the response latency measure, a linear mixed-effects model can be used to predict log-transformed response latency from delegation depth, provenance condition, and their interaction.

### 16.6 Effect Estimation and Uncertainty

Effect sizes will be reported as odds ratios (for the logistic model) or standardized mean differences (for linear models), with 95% confidence intervals. For mixed-effects models, confidence intervals will be computed using parametric bootstrap or profile likelihood methods.

### 16.7 Hypothesis Testing

The primary hypothesis test is a one-sided test of β₄ < 0 (delegation depth reduces attribution reliability under complete provenance). The significance level is set at α = 0.05, with correction for multiple comparisons where appropriate.

### 16.8 Sample-Size Considerations

Sample-size calculation for mixed-effects models requires specification of the expected effect size, the number of participants, the number of tasks, and the within-participant correlation structure. As no pilot data are currently available to estimate these parameters, the manuscript explicitly states that pilot data would be required to conduct a formal power analysis.

**Pilot Data Requirement:** A pilot study should be conducted to estimate:
1. The baseline attribution accuracy at depth 0 with complete provenance
2. The expected effect size of delegation depth on attribution accuracy
3. The within-participant and within-task correlation structure

Based on pilot data, a formal power analysis (e.g., using simulation-based methods for mixed-effects models) should be conducted to determine the required number of participants, tasks, and trials per condition.

### 16.9 Repeated Measures Structure

The design involves repeated measures: each participant (or system) completes attribution tasks at multiple delegation depth levels and under multiple provenance conditions. The mixed-effects model accounts for this non-independence through random intercepts and, if supported by the data, random slopes for delegation depth.

### 16.10 Exploratory Analyses

Exploratory analyses may include:
* Non-linear effects of delegation depth (quadratic or threshold models)
* Individual differences in attribution performance
* Comparison of human and automated attribution reliability
* Analysis of error patterns (e.g., systematic misattribution to a particular chain position)

---

## 17. Expected Interpretive Outcomes

The experiment is designed to produce one of several interpretive outcomes. None of these outcomes should be described as already observed; all are hypothetical.

### 17.1 Outcome 1: Degradation Persists Under Complete Provenance

If attribution reliability decreases with delegation depth even in the complete-provenance condition, this would provide evidence consistent with H1. The interpretation would be that delegation structure itself may contribute to attribution difficulty, independent of information loss. However, this would not constitute proof of causality, as other uncontrolled confounders may exist.

### 17.2 Outcome 2: Degradation Disappears Under Complete Provenance

If attribution reliability does not decrease with delegation depth in the complete-provenance condition but does decrease in the naturalistic condition, this would support H0. The interpretation would be that information loss, rather than delegation depth per se, is the primary driver of attribution difficulty.

### 17.3 Outcome 3: Partial Degradation

If attribution reliability decreases with delegation depth in the complete-provenance condition but less steeply than in the naturalistic condition, this would suggest that both mechanisms are at play: information loss contributes to attribution difficulty, but delegation structure also has an independent effect. This would provide partial support for H1.

### 17.4 Outcome 4: No Degradation in Any Condition

If attribution reliability does not decrease with delegation depth in any condition, this would suggest that delegation depth, whether or not information is lost, does not affect attribution reliability. This would support H0 and would suggest that existing provenance frameworks are sufficient for maintaining attribution across delegation chains.

### 17.5 Outcome 5: Non-Monotonic Relationship

If attribution reliability decreases at some delegation depths but not others (e.g., a threshold effect), this would suggest that the relationship between delegation depth and attribution reliability is non-linear. This would require further investigation to identify the threshold mechanism.

---

## 18. Falsification Criteria

The manuscript explicitly specifies the criteria under which the central hypothesis (H1) would be weakened or rejected.

### 18.1 Primary Falsification Criterion

H1 is falsified if, in the complete-provenance condition, attribution reliability does not significantly decrease with delegation depth. Specifically, if the coefficient β₄ in the logistic mixed-effects model (Section 16.3) is not significantly less than zero (one-sided test, α = 0.05), H1 is not supported.

### 18.2 Secondary Falsification Criterion

H1 is further weakened if the effect size of delegation depth in the complete-provenance condition is negligible (e.g., odds ratio > 0.95), even if statistical significance is achieved. A statistically significant but practically negligible effect would not provide strong support for the hypothesis that delegation depth meaningfully affects attribution reliability.

### 18.3 Robustness Falsification

H1 is weakened if the effect of delegation depth in the complete-provenance condition is not robust across:
* Different task types
* Different model families
* Different operationalizations of attribution reliability (binary accuracy, confidence calibration, response latency)

If the effect is observed only for one specific task type, model family, or measurement strategy, this would suggest that the effect is not general but specific to particular conditions.

### 18.4 Alternative Explanation Check

If the effect of delegation depth in the complete-provenance condition is fully explained by an uncontrolled confounder (e.g., task complexity, model differences), H1 is weakened. The experiment is designed to control for known confounders, but the possibility of unknown confounders cannot be eliminated.

### 18.5 Commitment to Null Results

The experiment is designed to be capable of producing evidence against H1. If the null hypothesis (H0) is supported, this is a meaningful scientific outcome. The manuscript commits to reporting null results with the same rigor as positive results.

---

## 19. Limitations

### 19.1 Ecological Validity

The complete-provenance condition is an experimental idealization. In real-world multi-agent systems, provenance is rarely complete. The experiment tests the effect of delegation depth under ideal conditions, which may not generalize to real-world settings.

### 19.2 Task Scope

The experiment uses a standardized set of tasks, which may not represent the full range of tasks that multi-agent systems perform. Generalization to other task types requires further research.

### 19.3 Model Scope

The experiment uses LLM-based agents, which may not represent all types of multi-agent systems. Results may not generalize to non-LLM agent architectures.

### 19.4 Attribution Agent

The experiment measures the reliability of an external attribution task (performed by a human or automated system). It does not directly measure the reliability of the agents' own self-attribution or the provenance system's self-reporting.

### 19.5 Depth Range

The experiment tests delegation depths up to 10. Effects at greater depths (e.g., 20, 50) are not tested and may differ qualitatively.

### 19.6 Pilot Data Requirement

The absence of pilot data means that the sample-size calculation cannot be completed at this stage. The experiment is proposed but not yet powered.

### 19.7 Human Participant Generalizability

If human participants are used for the attribution task, their performance may be influenced by individual differences in cognitive capacity, attention, and motivation. The sample of human participants may not be representative of all potential attribution agents.

### 19.8 Single-Model Constraint

To control for model differences, the primary experiment uses a single LLM model family. This means that the results may not generalize to heterogeneous multi-agent systems in which different agents use different models.

---

## 20. Research Ethics and Integrity

### 20.1 Human Participants

If human participants are used for the attribution task, the experiment must comply with applicable ethical guidelines, including informed consent, the right to withdraw, data privacy, and institutional review board (IRB) approval. Participants should be informed that the study involves AI systems and attribution tasks but should not be deceived about the purpose of the study.

### 20.2 AI System Use

The experiment uses LLM-based agents to perform delegated tasks. The LLM models used are existing, publicly available models. No novel training or fine-tuning of models is required for the experiment.

### 20.3 Data Integrity

All experimental data, including provenance records, attribution responses, and statistical analyses, will be preserved and made available for replication. The experiment will be pre-registered prior to data collection to prevent selective reporting.

### 20.4 No Fabrication

This manuscript explicitly states that no empirical results have been collected, fabricated, or simulated. All hypotheses, expected outcomes, and statistical plans are proposed but not executed. No citation has been fabricated; all references have been verified to exist and to support the claims for which they are cited, to the best of the author's knowledge.

### 20.5 Conflicts of Interest

The author declares no conflicts of interest relevant to this research.

---

## 21. Discussion

The proposed research addresses a question that sits at the intersection of philosophy, computer science, and regulation. The philosophical literature has long recognized the problem of attributing responsibility in multi-actor systems (Thompson, 1980; Matthias, 2004). The technical literature has developed sophisticated frameworks for recording provenance (W3C, 2013; Souza et al., 2025; Wang et al., 2026) and for formally modeling blame attribution (Halpern & Kleiman-Weiner, 2018). The empirical literature has demonstrated that information degrades through delegation chains (Laban et al., 2026). Yet no published study, to the knowledge of the present author, has directly tested whether the structural property of delegation depth independently affects attribution reliability when information loss is controlled.

This gap is not merely academic. The EU AI Act (Regulation (EU) 2024/1689) imposes accountability and transparency requirements that implicitly assume attribution is achievable in AI systems. If delegation depth independently undermines attribution, then compliance with these requirements in multi-agent settings may require not only better provenance capture but also structural limitations on delegation chain depth, or new attribution methods specifically designed for deep chains.

The proposed experiment is designed to be scientifically honest. It does not presuppose that H1 is true. It includes a negative-control condition specifically designed to detect the case where information loss, rather than delegation depth, is the primary driver of attribution difficulty. It specifies explicit falsification criteria. And it acknowledges limitations that may affect the generalizability of its findings.

The distinction between delegation depth and information loss is essential. It is possible that these two factors interact in complex ways: deeper chains may increase the probability of information loss, and information loss may make attribution more difficult. The complete-provenance condition is designed to break this confound by holding information constant while varying depth. If the confound cannot be fully broken (e.g., because "complete provenance" is an idealization that cannot be perfectly achieved), this limitation is acknowledged in Section 19.

The proposed framework also raises the question of what would constitute a meaningful effect size. A small but consistent degradation in attribution reliability across delegation depths may be practically significant in high-stakes settings (e.g., healthcare, finance, autonomous systems), even if it is not large in absolute terms. Conversely, a large degradation that occurs only at extreme depths (e.g., depth 10) may be less practically relevant if real-world delegation chains rarely reach such depths.

---

## 22. Potential Theoretical Contribution

The potential theoretical contribution of this research, if H1 is supported, would lie in operationalizing a distinction between two mechanisms of attribution difficulty that have previously been conflated in the literature: information loss and delegation structure. By isolating delegation depth as an independent variable and controlling for information loss, the research may contribute to a more precise understanding of the conditions under which accountability is maintained or lost in multi-agent systems.

Specifically, the research may contribute:

1. An operational definition of "originating subject" that is precise enough to be measured in experimental settings.
2. A controlled experimental design that distinguishes delegation depth from information loss.
3. A negative-control condition that provides a theoretically critical test of the independence of delegation depth as a causal factor.
4. A falsification framework that specifies the conditions under which the central hypothesis would be rejected.

If H0 is supported, the contribution would lie in demonstrating that existing provenance frameworks, when properly implemented, are sufficient to maintain attribution reliability across delegation chains. This would be a practically important finding for the design of multi-agent systems and for regulatory compliance.

The literature reviewed here does not appear to directly establish the proposed distinction between delegation depth and information loss as independent mechanisms of attribution difficulty. The contribution of this research, therefore, may lie in operationalizing this distinction and testing it experimentally.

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

### 23.5 Threshold Effects

Future research should investigate whether there is a critical delegation depth beyond which attribution reliability collapses abruptly, and whether such a threshold is consistent across task types, model families, and provenance conditions.

### 23.6 Interaction with Task Complexity

Future research should examine the interaction between delegation depth and task complexity. It is possible that delegation depth affects attribution reliability only for tasks above a certain complexity threshold.

### 23.7 Regulatory Implications

Future research should examine the implications of the findings for regulatory frameworks, including the EU AI Act and emerging AI governance regimes. If delegation depth independently undermines attribution, regulatory frameworks may need to incorporate requirements for delegation chain depth limits or enhanced attribution methods.

---

## 24. Conclusion

This manuscript has proposed an experimental framework for testing whether recursive delegation depth independently affects the reliability of identifying the originating subject of an agent action in multi-agent AI systems. The framework is built on a critical distinction between two potential causes of attribution degradation: information loss, which is addressed through provenance capture, and delegation structure, which may affect attribution even when provenance is complete.

The manuscript has presented a controlled experimental design with a negative-control condition in which provenance is held complete, multiple candidate measurement strategies for the dependent variable, a statistical analysis plan based on logistic mixed-effects models, explicit falsification criteria, and a thorough discussion of confounders, limitations, and expected interpretive outcomes.

The central hypothesis (H1) is that increasing recursive delegation depth may reduce the reliability of originating-subject identification, even under conditions of complete provenance. The null hypothesis (H0) is that delegation depth does not independently reduce identification reliability after controlling for provenance completeness.

The manuscript has not claimed that the central phenomenon has been demonstrated. The literature reviewed here does not appear to directly establish whether delegation depth independently causes attribution degradation. The current state of the project is: research question formulated, literature positioned, hypothesis stated, and experimental framework proposed. The next step is to conduct pilot studies to enable formal power analysis, followed by the full experiment.

---

## 25. References

1. Thompson, D. F. (1980). The Moral Responsibility of Public Officials: The Problem of Many Hands. *American Political Science Review*, 74(4), 905–916. DOI: 10.2307/1954312

2. Matthias, A. (2004). The responsibility gap: Ascribing responsibility for the actions of learning automata. *Ethics and Information Technology*, 6(3), 175–183. DOI: 10.1007/s10676-004-3422-1

3. World Wide Web Consortium (W3C). (2013). PROV-DM: The PROV Data Model. W3C Recommendation. Retrieved from https://www.w3.org/TR/2013/PR-prov-dm-20130312/

4. Halpern, J. Y., & Kleiman-Weiner, M. (2018). Towards Formal Definitions of Blameworthiness, Intention, and Moral Responsibility. In *Proceedings of the AAAI Conference on Artificial Intelligence*. arXiv:1810.05903

5. Laban, P., Schnabel, T., & Neville, J. (2026). LLMs Corrupt Your Documents When You Delegate. arXiv:2604.15597. Microsoft Research.

6. Wang, Y., Zhang, J., et al. (2026). From Agent Traces to Trust: Evidence Tracing and Execution Provenance in LLM Agents. arXiv:2606.04990.

7. Souza, R., et al. (2025). PROV-AGENT: Unified Provenance for Tracking AI Agent Interactions in Agentic Workflows. Oak Ridge National Laboratory. Retrieved from https://rafaelsilva.com/files/publications/souza2025rewords.pdf

8. Tsirtsis, S., et al. (2024). Towards a computational model of responsibility judgments in sequential human-AI collaboration. Stanford Causality in Cognition Lab. Retrieved from https://cicl.stanford.edu/papers/tsirtsis2024sequential.pdf

9. Braham, M., & van Hees, M. (2021). On Blame Attribution for Accountable Multi-Agent Sequential Decision Making. In *Advances in Neural Information Processing Systems (NeurIPS)*, 2021. Retrieved from https://proceedings.nips.cc/paper/2021/file/848c4965359e617d5e16c924b4a85fd9-Paper.pdf

10. (2024). Causal Responsibility Attribution for Human-AI Collaboration. arXiv:2411.03275.

11. (2026). Responsible Agentic AI Requires Explicit Provenance. arXiv:2605.17169.

12. European Parliament and Council. (2024). Regulation (EU) 2024/1689 of the European Parliament and of the Council laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). *Official Journal of the European Union*.

13. Van de Poel, I., Royakkers, L., & Zwart, S. D. (2015). *Moral Responsibility and the Problem of Many Hands*. Routledge.

14. Coeckelbergh, M. (2020). *AI Ethics*. MIT Press.

15. Santoni de Sio, F., & Mecacci, G. (2021). Four Responsibility Gaps with Artificial Intelligence: Why they Matter and How to Address them. *Philosophy & Technology*, 34, 1057–1084. Radboud Repository: https://repository.ubn.ru.nl/bitstream/handle/2066/233240/233240.pdf

16. O'Neil, C., & Wall, P. (2021). Many hands make many fingers to point: challenges in creating accountable AI. ResearchGate Publication 355955010. Retrieved from https://www.researchgate.net/publication/355955010

17. Singla, A. (2026). Agent Identity Protocol (AIP): Decentralized Identity and Delegation for AI Agents. IETF Datatraacker, draft-singla-agent-identity-protocol.

18. (2026). SentinelAgent: Intent-Verified Delegation Chains for Securing Federal Multi-Agent AI Systems. arXiv:2604.02767.

19. (2026). LDP: An Identity-Aware Protocol for Multi-Agent LLM Systems. arXiv:2603.08852.

20. Véliz, C., & Heering, J. (forthcoming). Responsibility Gaps, LLMs & Organisations: Many Agents, Many Levels, and Many Interactions. (Preprint cited in general search results; the M3 approach to responsibility gaps in LLM deployment.)

21. Frontiers in Public Health. (2026). Ethical issues in multi-agent AI systems for healthcare: a narrative review. *Frontiers in Public Health*. DOI: 10.3389/fpubh.2026.1792627

22. (2022). Challenging the Premises of the Techno-Responsibility Gap. *Frontiers in Artificial Intelligence*, 5, FAIA 220659. DOI: 10.3233/FAIA220659

---

*End of Manuscript v0.1*
