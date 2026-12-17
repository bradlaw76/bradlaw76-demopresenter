# P010-B · SSA Direct Deposit canonical runbook — Version 3

**December 15, 2026 · Version 3 · 40 minutes excluding Q&A.** Lead presenter throughout; switch between fictional constituent, CSR and specialist. Demonstration data only; no production SSA, banking or Treasury integration is claimed. The live route uses Elena's existing Case and active Task; the approved fictional demonstration Case number is displayed once beneath the HTML presenter route. Click / show / do includes concise actions for chat context and conditional authorized Task updates. Native Task context and Generate/Apply/Save were exercised in three controlled sessions; specialist completion, Case return and end-to-end operation remain conditional. The final 55-slide v6 deck was verified in the approved order. Slides 1–7 have individual expandable speaker notes in the HTML; slides 8–55 are in the expandable appendix-notes library. Slide 8 has 11 internal category links and each appendix slide links back. The 40-minute HTML timing remains authoritative; the deck's Slide 4 note suggests a longer speaking time.

[p010-15-presenter-40min-v3.html](p010-15-presenter-40min-v3.html) · [Version 2](p010-13-presenter-40min-v2.html) · [Version 1](p010-11-presenter-40min.html) · [Collection](index.html) · [Quality](p010-q-quality.md) · [Grade](p010-g-grade.md) · [Score](p010-s-score.json) · [Improvements](p010-i-improvements.md)

[Version 3 speaker notes](p010-16-presenter-40min-v3.md)

## Preflight
Open the demo portal, Contact Center, previously populated Elena Case in a separate tab, Payment Research Operations and supervisor dashboards; confirm that the active Task and availability of embedded agent match the rehearsed path. Use the existing Task rather than duplicating a referral. No production transaction, verification override or real outbound message. Demonstrate conversation wrap-up and Case closure only when the selected demonstration record is eligible and authorized. If a screen or agent is unavailable, use the referenced appendix slide and describe the actual/conditional boundary.

| Phase | Presenter | Screen | Minutes |
|---|---|---|---:|
| 1. Opening and scope | Lead presenter | Slides 1–4 — vision, journey, scope and connected workspace | 2.5 |
| 2. Elena's online experience | Lead presenter | Slide 5 — Meet Elena Martinez → my Social Security demonstration portal → Direct deposit → Benefits & payments | 2 |
| 3. Stage 1A · Voice with Sam | Lead presenter | Telephone or rehearsed voice preview | 4 |
| 4. Stage 1B · Portal chat | Lead presenter | my Social Security → Overview → chat | 2 |
| 5. Stage 2 · Chat handoff | Lead presenter | Portal → Contact Center → Inbox → Open work items | 3 |
| 6. Stage 3 · Customer Intent Agent | Lead presenter | Contact Center → Copilot → Intent-based suggestions | 3 |
| 7. Super Six — guided verification | Lead presenter | Existing Elena Case → SSA Agent Support → Super Six | 3 |
| 8. Case workspace and service classification | Lead presenter | Existing Elena Case → Case Overview / Benefits & Payments / AI Recommendations | 2.5 |
| 9. Research Hub — resolve and investigate | Lead presenter | SSA Agent Support → SSA Research Hub → Knowledge Center / Research / Human Review | 6 |
| 10. Payment Research Operations — A through G | Lead presenter | Research Hub → Human Review → Payment Research Operations | 6 |
| 11. Return, communicate and resolve | Lead presenter | Originating Case → Research Hub → Human Review / Communicate / Review & Resolution | 3 |
| 12. Dashboards and executive close | Lead presenter | SSA Benefits Management → Agent Workload / Supervisor Operations / Supervisor Dashboard | 3 |
| **Total** | | | **40** |

## Opening and scope — Phase 01 / 12 · 00:00–02:30 · 2.5 min
**Screen:** Slides 1–4 — vision, journey, scope and connected workspace
**Owner:** Lead presenter.

**Say this**
Today we will follow one constituent through three connected experiences: engagement, CSR-assisted service, and research and resolution. Our primary scenario is CT-07 Direct Deposit; Elena’s reported missing payment is a related concern within that same scenario.

Throughout today's demonstration, you'll see AI working alongside SSA employees, not replacing their professional judgment. AI helps gather information, organize evidence, and recommend next steps. The authorized SSA employee remains accountable for the determination. In a production implementation, those capabilities would operate within established security, authorization, and auditing controls.

**QUESTION CHECKPOINTS · opening**

Say: I've built in a couple of natural checkpoints for brief questions along the way, and we'll have a dedicated discussion following the demonstration.

Two brief pauses: end of Phase 6 (16:30) and Phase 8 (22:00). 30–60 seconds, time permitting. Keep the timer running; skip if behind and defer deeper questions to the dedicated discussion. Recover time from optional demonstrations, not the research-to-resolution journey.

### Introduce the demonstration
**Click / show / do**
Slides 1–4 in order: 1 — Connected Constituent Service Experience (0:30); 2 — End-to-End Constituent Journey (0:45); 3 — One Service Scenario (0:45); 4 — From Multiple Systems to One Connected Workspace (0:30).

**Say this**
The journey has three connected experiences: constituent engagement, CSR-assisted service, and research and resolution. Of the 38 identified call types, we'll focus on one scenario; the capabilities may extend to other service processes. A CSR may need information from many systems to understand one concern. Rather than replacing those systems, the goal is to bring relevant information into one Dynamics 365 workspace through authorized integrations.

**Close & Transition · say this**
That is the vision: a connected experience across channels, people and systems. Let’s meet Elena and see why that matters to her.

## Elena's online experience — Phase 02 / 12 · 02:30–04:30 · 2 min
**Screen:** Slide 5 — Meet Elena Martinez → my Social Security demonstration portal → Direct deposit → Benefits & payments
**Owner:** Lead presenter.

**Say this**
Meet Elena Martinez. She recently changed banks, could not complete her online direct deposit update because additional verification was required, and reports that her expected payment has not arrived. We do not yet know whether the two concerns are related. Her online account provides access to benefits, payment history, direct deposit information, messages and contextual assistance through chat.

### Explore the portal and the online obstacle
**Click / show / do**
Show slide 5 — Meet Elena Martinez (approximately 45 seconds). Switch to the portal. Select Direct deposit (or Manage direct deposit); point to the additional-verification notice. Then select Benefits & payments in the left navigation; highlight the $1,875 monthly benefit, October 21, 2026 last displayed payment and November 18, 2026 next scheduled payment.

**Say this**
This is where Elena can review information and attempt to manage her payment destination. When the online process needs additional verification, she can seek assistance without having to navigate away from the service context.

**Appendix (optional):**
- Slide 17 — Assistance Where the Constituent Needs It: Elena can ask for help from her online account, right beside the verification notice.

**Rehearsal note · only if needed**
Use the prepared portal notice or slide 17 if portal rendering is unavailable.

**Close & Transition · say this**
What we’re looking at here is Elena’s my Social Security portal. She can review her benefits, payment history, direct deposit information and communications, and get assistance when needed. Her primary concern is that her online direct deposit change requires additional verification. [Select Benefits & payments in the left navigation.] In addition, Elena has another concern. Her monthly benefit is $1,875, and the last payment displayed is October 21, 2026. Her next scheduled payment is shown as November 18, 2026, which she reports has not arrived. We now understand both concerns: the direct deposit change and the missing payment. We do not yet know whether they are connected. Let’s see how conversational AI can assist her by phone.

## Stage 1A · Voice with Sam — Phase 03 / 12 · 04:30–08:30 · 4 min
**Screen:** Telephone or rehearsed voice preview
**Owner:** Lead presenter.

**Say this**
Listen for what happens when Elena interrupts, asks for simpler wording and switches languages. Can Sam keep track of the question without making her start over?

### 04:30–05:10 · Holiday question
**Click / show / do**
Call the rehearsed number; let Sam finish the greeting. Ask the holiday question.

**Say this**
First, listen to how the assistant responds to a routine question in natural language.

**Elena · say aloud**
> With the holidays coming up, what happens if my Social Security payment is scheduled for a federal holiday?

### 05:10–05:30 · Interrupt once
**Click / show / do**
As Sam begins explaining, ask the weekend question. If the answer finishes first, use it as a follow-up.

**Say this**
We can ask a follow-up the way we would in a conversation.

**Elena · say aloud**
> Sorry, Sam, does that apply to weekends too?

### 05:30–05:50 · Ask for simpler wording
**Click / show / do**
Let Sam finish. Ask for a slower, simpler explanation.

**Say this**
The constituent can ask for information in a way that is easier to understand.

**Elena · say aloud**
> Could you say that a little more slowly, in simpler words?

### 05:50–06:20 · Switch to Spanish
**Click / show / do**
Ask for Spanish. If past 06:20, skip D and E and go to F.

**Say this**
I can request a different language without restating the entire question.

**Elena · say aloud**
> Could you explain that in Spanish?

### 06:20–06:40 · Return to English
**Click / show / do**
After the Spanish answer, ask to return to English.

**Say this**
Now I can return to English and continue the conversation.

**Elena · say aloud**
> Thank you, Sam. Let’s go back to English.

### 06:40–07:15 · Describe both concerns
**Click / show / do**
State both concerns together.

**Say this**
Now let’s move from general information to Elena’s specific service needs.

**Elena · say aloud**
> Thank you. My latest Social Security payment is missing. I did not receive it. I recently changed banks, and when I tried to update my direct deposit online, the website said I needed additional verification.

### 07:15–08:00 · Check the readback
**Click / show / do**
When asked, say Elena’s name and May 14, 1958. If readback differs, say No and repeat; confirm only the matching details.Listen for MAY 14, 1958. Give Elena’s name and date together when asked. If you hear March or any other mismatch, say No, wait for the prompt and repeat the correct details. Confirm only when both match.

**Say this**
This preliminary information helps establish context; it is not completed identity verification.

**Elena · if asked**
> My name is Elena Martinez, and my date of birth is May 14, 1958.

**Accurate readback**
> Yes.

**Incorrect readback**
> No.

### 08:00–08:30 · STOP · End the phone call
**Click / show / do**
After Sam names both concerns, end the call. If routing begins earlier, hang up. Switch to the portal.

**Say this**
We have illustrated voice intake. Next I’ll start a separate chat interaction.

**Appendix (optional):**
- Slide 13 — From Traditional Self-Service to Conversational AI: By phone or chat, constituents should be able to say what they need.
- Slide 14 — A More Natural Starting Point: Elena calls and speaks with Sam, the conversational voice assistant, instead of a fixed telephone menu.
- Slide 15 — Conversational Intelligence: Specialized AI agents supporting a unified constituent experience.
- Slide 16 — Multiple Ways to Begin the Same Service Journey: Conversational voice and digital chat are parallel ways for Elena to ask for help.

**Rehearsal note · only if needed**
If voice stalls, skip optional warm-up prompts and continue with the separate chat. Readback alone does not verify identity.

**Close & Transition · say this**
The voice experience illustrates how conversational AI can respond to natural questions and changing communication needs. Let’s now end the call and see how Elena can request assistance through a separate portal chat.

## Stage 1B · Portal chat — Phase 04 / 12 · 08:30–10:30 · 2 min
**Screen:** my Social Security → Overview → chat
**Owner:** Lead presenter.

**Say this**
Elena sees a request for additional verification. She can ask for help right here while the notice is in front of her.

### Start a fresh chat
**Click / show / do**
On the portal notice, open Ask the assistant or the chat icon. Start a fresh chat, paste Elena’s message and wait for the reply.

**Say this**
The assistant is available where the obstacle occurs. Elena can describe both concerns in her own words.

**Elena · paste into chat**
> I recently changed banks and tried to update my direct deposit online. The website says my direct deposit change needs additional verification. I haven’t received my latest Social Security payment. Can you help me with both?

### Pause at the offer
**Click / show / do**
Pause at Yes / No when offered a CSR. If needed, paste the follow-up once.

**Say this**
When self-service is not sufficient, Elena can request human assistance.

**Elena · only if needed**
> Could I speak with a representative about my missing payment and the verification message?

**Appendix (optional):**
- Slide 17 — Assistance Where the Constituent Needs It: Elena can ask for help from her online account, right beside the verification notice.
- Slide 18 — From Digital Self-Service to Human Assistance: Elena accepts the offer, and the assistant requests a CSR.

**Rehearsal note · only if needed**
Use slide 17–18 as earlier examples if chat is unavailable.

**Close & Transition · say this**
Portal chat gives Elena a way to explain her concerns while the verification notice is in front of her. Let’s see how that request can reach a representative.

## Stage 2 · Chat handoff — Phase 05 / 12 · 10:30–13:30 · 3 min
**Screen:** Portal → Contact Center → Inbox → Open work items
**Owner:** Lead presenter.

**Say this**
Watch what the Human Agent – Customer Service Representative (CSR) receives when Elena selects Yes. We’ll check the assignment first and then look at what the conversation tells us.

### Request a CSR
**Click / show / do**
Select Yes once; point to the acknowledgement.

**Say this**
Elena can request a person directly from the conversation.

### Accept the chat
**Click / show / do**
Switch to Contact Center → Inbox. Open the matching chat work item; Accept if prompted. Stay in the live conversation and the Case opened from this interaction.

**Say this**
The request reaches the CSR’s assigned workspace, rather than requiring Elena to start another channel.

### Confirm the handoff context
**Click / show / do**
Locate the assistant’s handoff summary in the conversation. Point to Elena’s missing payment and the additional verification message from her online direct deposit attempt.

**Say this**
The representative receives both concerns with the conversation, without asking Elena to start over.

### Explain the conversation window
**Click / show / do**
Start at the top, then work down each area from left to right: Open work items and queue assignment; conversation header, elapsed time, sentiment, chat history, handoff summary and reply composer; center workspace with the open Case, navigation tabs, classification, SLA timers and Case details; right-side Copilot assistance. Save the Intent Agent detail for Phase 6.

**Say this**
The representative can manage the interaction, review the conversation history, access the Case and leverage Copilot assistance, all within a single workspace.

**Appendix (optional):**
- Slide 20 — One Conversation. Two Issues. One Intelligent Handoff.: Each concern is evaluated independently, then combined into one coordinated handoff.
- Slide 21 — Intelligent Routing and Assignment: The chat reaches the CSR through the right queue.
- Slide 22 — From Conversational AI to Human Assistance: The objective: keep context intact as Elena moves from the assistant to a CSR.
- Slide 23 — Preserving Context Through the Handoff: The CSR sees what Elena said, the assistant's handoff and an AI summary.

**Rehearsal note · only if needed**
If no work item arrives, use slides 21–23 as explanatory fallback; do not present an acknowledgement as actual assignment.

**Close & Transition · say this**
When routing succeeds, the chat handoff brings the conversation and its context into the CSR’s workspace. Let’s see how the Intent Agent turns that conversation into actionable service context.

## Stage 3 · Customer Intent Agent — Phase 06 / 12 · 13:30–16:30 · 3 min
**Screen:** Contact Center → Copilot → Intent-based suggestions
**Owner:** Lead presenter.

**Say this**
Elena described two concerns. The Intent Agent picked up the obstacle she encountered online and kept her missing payment visible alongside it.

### Show the identified issue
**Click / show / do**
Expand Copilot → Intent-based suggestions. Point to the identified issue once displayed.

**Say this**
The Intent Agent turns the conversation into a specific service concern.

### Review captured attributes
**Click / show / do**
Point to Confirmed items: online change attempted, additional verification required and missing benefit payment.

**Say this**
The attributes give the CSR more context than a generic classification, while reported details remain distinct from a verified finding.

### Review the suggested response
**Click / show / do**
Open the suggested response and compare it with the message composer.

**Say this**
The CSR can use this guidance as a starting point and tailor the response before communicating.

**Representative · review only**
> I see that your direct deposit update needs additional verification and that your payment hasn’t arrived. Let’s verify your identity first so we can review each concern separately.

**Appendix (optional):**
- Slide 24 — Understanding Why the Constituent Is Contacting Us: The Intent Agent connects each need to relevant knowledge, attributes and recommended actions.
- Slide 25 — Understanding the Constituent's Intent: The conversation becomes an identified issue and confirmed details.
- Slide 26 — From Intent Recognition to Suggested Assistance: Guidance and a prepared response appear beside the conversation, for the CSR to review.

**Rehearsal note · only if needed**
If the Intent Agent is slow, use slides 24–26. One confirmed intent may carry several attributes; use what is actually visible.

**QUESTION CHECKPOINT 1 · 16:30**

Say: Before we move into verification and the case workspace, are there any brief questions about the constituent interaction or the representative handoff?

30–60 seconds, time permitting. Keep the timer running; skip if behind and defer deeper questions to the dedicated discussion. Recover time from optional demonstrations, not the research-to-resolution journey.

**Close & Transition · say this**
Up to this point, you've seen how a constituent interaction can reach a representative and how the Intent Agent helps identify the reason for the contact. For the remainder of the demonstration, I'm going to open a previously populated Case for Elena so we can explore verification, research and specialist collaboration without spending time recreating the information.

## Super Six — guided verification — Phase 07 / 12 · 16:30–19:30 · 3 min
**Screen:** Existing Elena Case → SSA Agent Support → Super Six
**Owner:** Lead presenter.

**SWITCH TO PREVIOUSLY POPULATED CASE**
Open Elena Martinez’s prepared Case before introducing the SSA Agent Support sidecar (copy the Case number from the highlighted HTML callout).

**The SSA Agent Support sidecar**
The sidecar gives the CSR a dedicated space for guided work without crowding the main case form. It begins with a ten-step service guide; as I drill into a step or select a specific concern, more contextual information and research options appear. An embedded agent can assist with that work in the same pane. With appropriate tools, authorization and controls, this pattern could also support an agent executing permitted steps directly from the sidecar.

**Say this**
A chat summary does not establish identity or authorize a payment destination change. Super Six brings a structured verification experience directly into the workspace so the representative can understand what has been completed and what remains outstanding.

### Guided Super Six verification
**Click / show / do**
Open the SSA Agent Support sidecar and select Super Six. Walk through the contextual guidance displayed within the sidecar.

**Say this**
The representative can access structured verification guidance directly alongside the constituent’s Case, without navigating away from their workspace.

**Appendix (optional):**
- Slide 27 — Protecting Sensitive Constituent Information: Super Six structures verification before sensitive information is discussed or changed.
- Slide 28 — Guided Constituent Verification: The case tracks verification readiness and outstanding checks before changes proceed.
- Slide 29 — Super Six Verification in the Case: The identity and verification view, with verification status and checklist items in context.

**Rehearsal note · only if needed**
Keep actual Verification Required state; no real answers, codes, overrides or completed verification claims.

**Close & Transition · say this**
Super Six brings the verification requirements into a structured experience without treating a conversation as proof of identity. Let’s now look at how the representative organizes the service concerns and available information in the Case workspace.

## Case workspace and service classification — Phase 08 / 12 · 19:30–22:00 · 2.5 min
**Screen:** Existing Elena Case → Case Overview / Benefits & Payments / AI Recommendations
**Owner:** Lead presenter.

**Say this**
When a constituent contacts Social Security about a direct deposit change (CT-07), the CSR needs to understand more than just the reason for the call. They need access to the constituent's benefit information, payment history, previous interactions and any outstanding service requests.

Rather than requiring the CSR to piece this information together across multiple applications, we're bringing the relevant information into a single workspace.

### Case Overview and classification
**Click / show / do**
Select Case Overview. Scroll to constituent details and Service Type / Call Type; point to the existing values and classification hierarchy.

**Say this**
The case provides the constituent context and organizes the service request. Service Type narrows the applicable Call Types.

### Benefits & Payments
**Click / show / do**
Select Benefits & Payments. Scroll to benefit and payment history, the masked destination, request status and related history.

**Say this**
The CSR can review recorded payment and request information together. A recorded request is not proof of a payment outcome.

### AI Recommendations
**Click / show / do**
Select AI Recommendations. Point to the displayed recommendation and its basis.

**Say this**
Guidance helps the CSR identify what to review next. This existing recommendation is rule-based; AI-assisted research is the next step.

**Appendix (optional):**
- Slide 30 — The Information CSRs Need, in Context: Relevant constituent and case information, organized around Elena's situation.
- Slide 31 — A Connected View of the Constituent and Case: Case Overview brings classification, the reported issue and related activities together.
- Slide 32 — Bringing Benefits and Payment Information Together: Contact, benefit and payment destination information, inside Elena's case.
- Slide 33 — Direct Deposit Case Readiness: A read-only summary of the case, its verification readiness and what remains outstanding.

**Rehearsal note · only if needed**
Use actual labels and values; do not mutate classification for a test or infer settlement.

**QUESTION CHECKPOINT 2 · 22:00**

Say: Before we move into research and specialist collaboration, are there any brief questions about verification or the connected case workspace?

30–60 seconds, time permitting. Keep the timer running; skip if behind and defer deeper questions to the dedicated discussion. Recover time from optional demonstrations, not the research-to-resolution journey.

**Close & Transition · say this**
The Case workspace brings relevant information and service classification together without asking the CSR to reconstruct the constituent’s story. We’ll use the Research Hub first for CT-07 Direct Deposit, then switch to the related missing-payment concern on the same Case.

## Research Hub — resolve and investigate — Phase 09 / 12 · 22:00–28:00 · 6 min
**Screen:** SSA Agent Support → SSA Research Hub → Knowledge Center / Research / Human Review
**Owner:** Lead presenter.

**Say this**
The Research Hub provides a guided resolution experience that adapts to the constituent's concern and the current state of the Case. Rather than requiring the CSR to determine which tools to use, the workspace guides them through resolution, AI-assisted research, human specialist collaboration and constituent communication. Each stage identifies what has been completed, what remains outstanding and what the CSR needs to do next.

An experienced CSR may already know which systems to check, which questions to ask and when additional investigation is necessary. However, that knowledge takes time to develop.

By embedding that guidance directly into the workspace, we can help representatives follow a more consistent approach to researching and resolving constituent concerns.

### Primary concern · CT-07 Direct Deposit
**Click / show / do**
Open SSA Agent Support → SSA Research Hub → All Topics → 1. Direct deposit destination-change request. Choose the question matching Elena’s additional-verification notice. Briefly point to the corresponding concern and required verification guidance. Return to All Topics.

**Say this**
Elena tried to update her bank information online, but additional verification was required. The CSR can see guidance for that specific concern. That explains why the online change could not proceed; it does not establish why her payment is missing.

### SWITCH CONCERN · Missing payment
**Click / show / do**
All Topics → 2. Direct deposit & banking → Deposit not received → Missing direct deposit payment → Continue to Resolve. Briefly show 1. Resolve, then select 2. Research. Scroll to the embedded research agent if available and use the initial guidance prompt.

**Say this**
Up to this point, we’ve focused on CT-07 Direct Deposit. I’m now switching to Elena’s related missing-payment concern, not a different scenario or Case. The missing payment requires its own investigation. The Research Hub adapts the guidance to that concern; the contextual assistant can help identify evidence gaps and possible next steps.

**Agent prompt 1 — initial guidance**
> What should I review for a constituent who has not received her expected Social Security payment and was unable to update her direct deposit information online because additional verification was required?

**Agent prompt 2 — separate the issues**
> What information should I review to determine whether the missing payment and the attempted direct deposit change are related? Separate confirmed facts from assumptions.

**Agent prompt 3 — escalation decision**
> What additional information or verification is required before this concern can be resolved, and when should I request assistance from a payment research specialist? Do not authorize or change anything.

### Review the evidence and gaps
**Click / show / do**
On 2. Research, review the agent’s response if available. Point to evidence already recorded and the unanswered question of whether the payment was issued, returned or received.

**Say this**
A failed online banking change does not establish the cause of a missing payment. The CSR needs evidence of payment issuance, destination and receipt before explaining what happened.

**Optional agent question — guidance and sources**
> What official SSA guidance should a representative review for a reported missing direct deposit payment? Identify limitations and cite the sources.

### Decision to request human research
**Click / show / do**
With Missing direct deposit payment still selected, select 3. Human Review (or View Research Progress in the Case banner if the investigation is already active). Expand 1. Research request status. Point to the existing investigation status; pause here for Slide 6.

**Say this**
The cause of the missing payment remains unresolved, so specialist expertise is needed. Instead of transferring Elena or making her call back, the CSR can pass the question and Case context to a specialist and retain ownership. Here we can follow the investigation already associated with Elena’s Case.

**Appendix (optional):**
- Slide 34 — Beyond Information Access: Guided Resolution: “The Research Hub provides a guided resolution experience that adapts to the constituent's concern and the current state of the Case.”
- Slide 35 — Guided Resolution Through the Research Hub: The Research Hub guides each stage of resolution, right beside Elena's case.
- Slide 36 — Start with the Concern, Not the Tool: The CSR selects the specific concern, and the guidance becomes more relevant.
- Slide 37 — Understanding the Constituent's Specific Concern: The first step confirms which concern Elena reported before research begins.
- Slide 38 — A Structured Path from Concern to Resolution: The same four stages organize the Research Hub. Human Review is used only when it is needed.
- Slide 39 — Empowering CSRs with Contextual AI: A Copilot Studio research assistant supports the research. People make the sensitive decisions.
- Slide 40 — AI-Assisted Payment Research: Copilot Studio agents open inside the case, so research stays in the workspace.

**Rehearsal note · only if needed**
If the banner says Historical findings; separate concern not researched, return to All Topics and reselect topic 2 → Deposit not received → Missing direct deposit payment. If the agent is unavailable, explain the evidence gaps and continue to the active investigation; use slides 34–41 if needed.

**Close & Transition · say this**
We’ve reviewed the verification requirements for CT-07 Direct Deposit and switched to the related missing-payment investigation. The same Case remains with the CSR. Let’s see how the existing investigation moves into the payment specialist’s workspace.

## Payment Research Operations — A through G — Phase 10 / 12 · 28:00–34:00 · 6 min
**Screen:** Research Hub → Human Review → Payment Research Operations
**Owner:** Lead presenter.

**Say this**
We are now following the related missing-payment investigation, still within Elena’s CT-07 Direct Deposit Case. Not every constituent concern can be resolved during the initial interaction. In some circumstances, additional research or specialized expertise is required.

Rather than requiring the CSR to reconstruct the situation for another employee, the research request carries forward the relevant Case context, the question that needs to be answered and the information already collected.

The specialist can focus on investigating the issue while the originating CSR retains responsibility for the constituent's Case. The assigned Task is intended to load the investigation context automatically. AI assists with the investigation, but the authorized SSA employee remains accountable for the determination: the specialist reviews the evidence and records the human determination.

**POWERPOINT · Slide 6 — When Additional Expertise Is Required**
Show slide 6. Say: “We are escalating the investigation, not the constituent relationship. The CSR prepares a structured request; the specialist investigates and returns findings to the same Case.” Return to the same missing-payment Human Review screen.

### A — Payment Research Operations Dashboard
**Action**
In SSA Research Hub, confirm the missing-payment concern and active accepted research request. Switch to the SSA Payment Research Operations dashboard. Show workload metrics, the In Progress worklist and specialist assignment; point to Elena’s existing Task.

**Say this**
The CSR can see that the investigation has been accepted and follow its progress while retaining ownership of the Case. The dedicated specialist dashboard provides a view of investigations, workloads and assignments, so work can be managed independently of the original constituent conversation.

### B — Open the Specialist Investigation
**Action**
Open Elena Martinez’s existing Payment Research Task from the In Progress worklist (Payment Research - CAS-01526-T2C5Q7). Confirm Status Reason: In Progress. If the dashboard is unavailable, use Open Investigation from the originating Human Review research request status.

**Say this**
While this may not reflect the exact organizational structure or business process that SSA uses today, what I want to demonstrate is the ability of Dynamics 365 to provide purpose-built applications for different roles and responsibilities, while maintaining a connected view of the constituent and their case.

Here, the payment specialist has a workspace designed specifically for investigating payment-related concerns. The specialist could have access to additional information and research tools subject to appropriate security and access controls.

### C — Explain the Investigation Workspace
**Action**
Orient the audience to Investigation Details in the upper left, the Conversation panel on the right, and Specialist Findings & Determination below the investigation details on the left.

**Say this**
On the upper left, the specialist has the context provided by the originating representative, including the associated case, the research question and supporting information.

On the right, the specialist can work directly with an AI agent to investigate the issue, explore the available evidence and ask follow-up questions.

Below the investigation details is where the specialist documents their findings and ultimately records their determination.

The specialist has everything they need to conduct the investigation without having to reconstruct the original conversation or start their research from scratch.

**Research question**
> Investigate the reported missing Social Security payment and determine whether the attempted direct deposit change requires further specialist review.

**Supporting information**
> The constituent reports that her latest Social Security payment has not been received. She recently changed banks and attempted to update her direct deposit information online. The update could not be completed because additional verification was required. Review the available payment records, direct deposit change history and outstanding verification requirements to determine appropriate next steps.

### D — Conduct AI-Assisted Research
**Action**
Use the embedded Payment Research Operations Copilot in the right-hand Conversation panel. Allow it to load the existing Task context. Explore payment history, the recorded direct deposit destination, verification and supporting evidence using the existing follow-up prompts only as needed. If the agent is still connecting, explain the populated Task context and continue.

**Say this**
The specialist can interact with the AI agent conversationally, asking additional questions and exploring the evidence before reaching a determination.

This gives the specialist the flexibility to investigate the specific circumstances of the case while benefiting from AI-assisted research.

**Optional follow-up 1 — evidence**
> Review the permitted selected research context. Separate confirmed facts, missing information and policy guidance. Do not infer payment settlement.

**Optional follow-up 2 — evidence gaps**
> Which recorded evidence supports that explanation, and what is still unknown? Is there an authoritative payment trace, bank confirmation or Treasury return, or is it unavailable?

**Optional follow-up 3 — verification**
> Is that a persisted verification outcome or only session readiness? Do not perform or override verification.

### E — Generate and Apply Findings
**Action**
Select Generate Findings in the Conversation panel when the agent is ready. Pause to review the proposed findings.

**Say this**
Once the specialist has completed their investigation, they can ask the AI agent to consolidate the research into a proposed set of findings.

Instead of manually reconstructing the investigation from the conversation, the specialist can begin with an AI-generated draft.

**Action**
Where authorized and available, select Apply Findings. Direct attention to the lower-left Specialist Findings & Determination section: Classification; Investigation summary; Confirmed evidence and policy references; Outstanding questions and recommended next steps. Otherwise show existing saved values.

**Say this**
Those findings can then be applied directly to the structured investigation record, capturing the classification, investigation summary, supporting evidence and recommended next steps.

**Optional refinement prompt**
> Revise the draft using only the evidence already confirmed. State the outstanding questions and supported classification. Do not treat my conversational response as authorization.

### F — Human Review and Determination
**Action**
Review the populated fields in Specialist Findings & Determination. Demonstrate editing an existing finding using the available editing experience. If authorized, review the adjustment and Save; if editing or Save is unavailable, show the existing findings and explain the review.

**Say this**
This is an important distinction in how we're approaching AI within this experience.

AI assists with the research, analysis and documentation. The specialist retains responsibility for reviewing the evidence, correcting or supplementing the findings and making the final determination.

The specialist can make adjustments based on their professional judgment before returning the results to the originating representative.

### G — Return Findings to the Representative
**Action**
Point to Status Reason and Mark Complete. If enabled, the reviewed Task is saved and completion is authorized, select Mark Complete; otherwise leave it In Progress. Switch back to the originating Contact Center Case.

**Say this**
Once the specialist has completed their review, the findings become available to the originating representative within the context of the original case.

The representative can continue working with the constituent with the benefit of that specialist investigation, without requiring the constituent to repeat their story. If the investigation remains in progress, explain the next step rather than presenting historical findings as the current outcome.

**Appendix (optional):**
- Slide 41 — When Additional Expertise Is Required: The CSR attempts resolution first and requests specialist research only when it is needed.
- Slide 42 — Six Specialist Handoff Activities: The CSR keeps Elena's case; the specialist investigates and returns findings.
- Slide 43 — Requesting Payment Specialist Assistance: For deeper expertise, the CSR prepares a structured request.
- Slide 44 — A Dedicated Workspace for Payment Research Specialists: A separate operational experience where specialists identify and accept available investigations.
- Slide 45 — Visibility into the Specialist Investigation: A specialist investigates; Elena's case stays with her CSR.
- Slide 46 — Bringing the Right Information to the Specialist: AI helps review information and guidance; the specialist owns the determination.
- Slide 47 — Returning Findings to the CSR: The specialist's findings return to Elena's case for the originating CSR.

**Rehearsal note · only if needed**
Allow up to a minute for the research agent to initialize. Use the existing investigation and show its actual status.

**Close & Transition · say this**
The specialist can record the investigation outcome against the linked Task without taking ownership of Elena’s Case. Let’s return to the CSR and review the current findings and determination for that same missing-payment concern.

## Return, communicate and resolve — Phase 11 / 12 · 34:00–37:00 · 3 min
**Screen:** Originating Case → Research Hub → Human Review / Communicate / Review & Resolution
**Owner:** Lead presenter.

**Say this**
From the constituent's perspective, it shouldn't matter how many people or departments were involved in investigating their concern.

What matters is that someone understands their situation, can explain the outcome and can outline what happens next.

By bringing the specialist's recorded findings back into the originating Case, the CSR can review the outcome, prepare an appropriate response and document the interaction. This is the intended closed-loop experience; receiving a proposal alone does not resolve the concern.

### Review the investigation outcome
**Click / show / do**
Return to Elena’s original Case → SSA Agent Support → SSA Research Hub → 3. Human Review. Confirm Missing direct deposit payment is still selected. Expand 2. Review findings, then 3. Review determination. Review the matching Task status and findings actually available.

**Say this**
The CSR can follow the specialist’s investigation in the originating Case. If it is still in progress, the CSR can explain what remains outstanding. If reviewed findings have returned for this concern, they inform the response; historical findings for a different concern are not the current outcome.

### Prepare constituent communication
**Click / show / do**
Expand 4. Continue to communication, then select 4. Communicate. Open the channel actually available (Phone or Chat; SMS only if present). Review the draft wording without sending.

**Say this**
The CSR can prepare a response based on the recorded findings, not an unsupported assumption. The message can explain the outcome or what additional information is needed.

**Pending investigation response**
> Elena, thank you for your patience. We are reviewing your reported missing payment and your attempted online direct deposit update separately. Additional evidence or verification is still required. We will explain the appropriate next steps when the review is complete.

**Completed investigation opening — conditional**
> Elena, thank you for your patience. Our payment research specialist has completed the review. I'd like to explain the recorded findings and any remaining verification or next steps.

**AI response prompt**
> Draft a concise constituent-facing response based only on the recorded, human-reviewed findings and current verification status. Clearly state what remains unknown. Do not promise payment, change a destination, send or close anything.

### Review case disposition
**Click / show / do**
Open Review & Resolution. Point to the case brief, remaining checklist and resolution fields. Confirm whether the Case is ready to resolve before returning to the conversation.

**Say this**
We’re now back to the full CT-07 Direct Deposit Case, reviewing both the banking-change requirements and the related missing-payment findings separately. The investigation, follow-up and Case disposition are different milestones. The CSR determines when the matter is ready for appropriate resolution.

### Complete the service interaction
**Action (green)**
Copy the reviewed response prepared in Step B, including the recorded findings and any outstanding next steps. Return to Elena’s original live demonstration chat from Phase 5. Paste the response into the reply composer, review it and send it to Elena. If the investigation is incomplete, use the pending-investigation response instead. Select End, then briefly show the conversation wrap-up if available. Return to the previously populated Elena Case and resolve it only when eligible and authorized; otherwise explain closure verbally and leave it open. If the original chat is unavailable, walk through the response verbally.

**Say this**
The representative can use the reviewed findings to prepare a clear response for Elena. AI assists with drafting, but the CSR reviews and sends the message in the original conversation so Elena understands the outcome and what happens next.

After completing the conversation and documenting the interaction, the representative can resolve the Case once all outstanding requirements have been satisfied.

### Knowledge Management Agent
**Action (green)**
On the same Elena Case after resolution, open Propose new knowledge if available. Point to Generate draft, the draft editor, revision instructions and Create proposal. If the Case cannot be resolved or the feature is unavailable, explain the capability verbally; no need to switch Cases.

**Say this**
Closing the Case doesn't have to be the end of the value we derive from this interaction. The Knowledge Management Agent can help turn the work performed into reusable organizational knowledge by drafting content for human review that could help other representatives address similar concerns in the future.

**Appendix (optional):**
- Slide 48 — Returning the Outcome to the Constituent: AI helps prepare the message from the returned findings; the CSR reviews it before it is shared.
- Slide 49 — Preparing a Constituent Communication: Returned findings become a reviewed response to Elena.
- Slide 50 — Completing the Service Process: Three distinct operational milestones lead to an appropriate case resolution.
- Slide 51 — Review and Resolution: The case brief, checklist review and resolution fields the CSR completes.

**Rehearsal note · only if needed**
If findings have not returned, use the pending-investigation response. Keep the Case open if verification or authorization remains outstanding. Explain the knowledge proposal verbally if unavailable on Elena’s Case.

**Close & Transition · say this**
We've followed Elena’s journey from the initial interaction through AI-assisted research, specialist collaboration, constituent communication and the proposed capture of reusable knowledge. Let’s now look at how supervisors gain visibility across these service activities.

## Dashboards and executive close — Phase 12 / 12 · 37:00–40:00 · 3 min
**Screen:** SSA Benefits Management → Agent Workload / Supervisor Operations / Supervisor Dashboard
**Owner:** Lead presenter.

**Say this**
We've been looking at this experience from the perspective of an individual constituent and CSR. But what happens when an organization is managing thousands of these interactions?

Supervisors need visibility into workloads, outstanding investigations, employee capacity and where additional attention may be required.

The same connected service experience can provide the foundation for that operational visibility.

### CSR workload
**Click / show / do**
Open Agent Workload. Point to assigned cases, tasks and current filters.

**Say this**
CSRs can see what needs their attention and prioritize service work.

### Supervisor operations
**Click / show / do**
Open Supervisor Operations, then Supervisor Dashboard. Point to workload, investigation status and available trend visualizations.

**Say this**
Supervisors gain visibility into the work across the team, not just an isolated interaction.

### Executive recap
**POWERPOINT · Slide 7 — One Constituent. One Connected Service Journey.**
Show slide 7 after supervisor dashboards. Recap the six outcomes as intended capabilities and what was actually demonstrated; then invite questions.

**Click / show / do**
Switch to PowerPoint slide 7. Point to the six outcomes.

**Say this**
One constituent, one connected service journey: natural engagement, a unified CSR experience, AI-assisted work, specialist collaboration, accountable resolution and operational visibility. This pattern could be adapted to additional service processes.

**Appendix (optional):**
- Slide 52 — Completing the Service Interaction: Supervisors see case status, task completion and resolution trends across the team.
- Slide 53 — CSR and Supervisor Insights: Different perspectives on the same service operation.
- Slide 54 — CSR Workload Dashboard: Each CSR sees their workload, task progress and verification readiness.
- Slide 55 — Direct Deposit Requests Across the Team: Direct deposit requests with status, priority, owner and timing in one shared view.

**Rehearsal note · only if needed**
Use only actual dashboard values; close with observed results and clearly conditional planned capabilities.

**Close & Transition · say this**
Operational dashboards connect individual service interactions with broader workload, ownership and accountability. Together, these capabilities illustrate a proposed connected constituent service experience, and I welcome your questions.


