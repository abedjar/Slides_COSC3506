---
theme: ../../theme
layout: cover
title: Requirements engineering · Chapter 4 study edition
info: COSC 3506 · Software Engineering
transition: fade
---


<div class="cover-scene"><div class="cover-copy"><div class="eyebrow">COSC 3506 · CHAPTER 04 · COMPLETE STUDY EDITION</div><div class="cover-title">Requirements engineering</div><div class="cover-sub">A requirement is a shared understanding of what a system must do—and the constraints it must respect.</div><div style="margin-top:2rem;color:#737782;font-size:.9rem">Discover · Specify · Validate · Manage change</div></div><div class="orbit" aria-hidden="true"><div class="orbit-node one">Discover</div><div class="orbit-node two">Validate</div><div class="orbit-node three">Specify</div><div class="orbit-node four">Evolve</div></div></div>

<!-- Introduce requirements as the agreement between people who need a system and the team that will build and maintain it. Preview the chapter sections and explain that the examples include Mentcare, the insulin pump, classroom photo sharing, and campus transport. -->

---

<div class="eyebrow">Chapter 4 · source slide 02</div>
<h1>Learning objectives</h1>
<div class="objectives-grid">
<div class="objective-item"><span>4.1</span><strong>Functional and non-functional requirements</strong></div>
<div class="objective-item"><span>4.2</span><strong>Requirements engineering processes</strong></div>
<div class="objective-item"><span>4.3</span><strong>Requirements elicitation</strong></div>
<div class="objective-item"><span>4.4</span><strong>Requirements specification</strong></div>
<div class="objective-item"><span>4.5</span><strong>Requirements validation</strong></div>
<div class="objective-item"><span>4.6</span><strong>Requirements change</strong></div>
</div>

<!-- Preview each section. Tell students to use the objectives as an exam checklist: define, distinguish, apply, and evaluate each concept. -->

---

<div class="eyebrow">Chapter 4 · source slide 03 · core concept</div>
<h1>Requirements Engineering</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The process of establishing the services that acustomer requires from a system and the constraints under which it operates and is developed.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The system requirements are the descriptions of the system services and constraints that are generated during the requirements engineering process.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 3. -->

---

<div class="eyebrow">Chapter 4 · source slide 04 · core concept</div>
<h1>What is a Requirement?</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>It may range from a high-level abstract statement of a service or of a system constraint to a detailed mathematical functional specification.</p></div>
<div class="source-point"><span class="point-index">02</span><p>This is inevitable as requirements may serve a dual function</p></div>
<div class="source-point"><span class="point-index">03</span><p>May be the basis for a bid for a contract - therefore must be open to interpretation;</p></div>
<div class="source-point"><span class="point-index">04</span><p>May be the basis for the contract itself - therefore must be defined in detail;</p></div>
<div class="source-point"><span class="point-index">05</span><p>Both these statements may be called requirements.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 4. -->

---

<div class="eyebrow">Chapter 4 · source slide 05 · core concept</div>
<h1>Requirements Abstraction (Davis)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>“If a company wishes to let a contract for a large software development project, it must define its needs in a sufficiently abstract way that a solution is not pre-defined.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The requirements must be written so that several contractors can bid for the contract, offering, perhaps, different ways of meeting the client organization’s needs.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Once a contract has been awarded, the contractor must write a system definition for the client in more detail so that the client understands and can validate what the software will do. Both of these documents may be called the requirements document for the system.”</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 5. -->

---

<div class="eyebrow">Chapter 4 · source slide 06 · core concept</div>
<h1>Types of Requirement</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>User requirements: Statements in natural language plus diagrams of the services the system provides and its operational constraints. Written for customers.</p></div>
<div class="source-point"><span class="point-index">02</span><p>System requirements: A structured document setting out detailed descriptions of the system’s functions, services and operational constraints. Defines what should be implemented so may be part of a contract between client and contractor.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 6. -->

---

<div class="eyebrow">Chapter 4 · source slide 06 · worked example</div>
<h1>User need → system rule</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>User need: “A rider can book a seat.” System detail: “After the rider chooses an available trip, the service records one reservation, returns its status, and updates the passenger list.”</p>
</div></div>

<!-- Show how the high-level need becomes a statement a team can implement and verify. -->

---

<div class="eyebrow">Chapter 4 · source slide 07 · recreated figure</div>
<h1>User and system requirements</h1>
<RequirementsFigure kind="user-system" title="User and system requirements" subtitle="The same need is expressed at different levels of detail." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 08 · recreated figure</div>
<h1>Readers of different requirement specifications</h1>
<RequirementsFigure kind="readers" title="Readers of different requirement specifications" subtitle="Different readers need different levels of detail and notation." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 09 · core concept</div>
<h1>System Stakeholders</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Any person or organization who is affected by the system in some way and so who has a legitimate interest</p></div>
<div class="source-point"><span class="point-index">02</span><p>Stakeholder types</p></div>
<div class="source-point"><span class="point-index">03</span><p>End users</p></div>
<div class="source-point"><span class="point-index">04</span><p>System managers</p></div>
<div class="source-point"><span class="point-index">05</span><p>System owners</p></div>
<div class="source-point"><span class="point-index">06</span><p>External stakeholders</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 9. -->

---

<div class="eyebrow">Chapter 4 · source slide 10 · core concept</div>
<h1>Stakeholders in the Mentcare System (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Patients whose information is recorded in the system.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Doctors who are responsible for assessing and treating patients.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Nurses who coordinate the consultations with doctors and administer some treatments.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Medical receptionists who manage patients’ appointments.</p></div>
<div class="source-point"><span class="point-index">05</span><p>IT staff who are responsible for installing and maintaining the system.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 10. -->

---

<div class="eyebrow">Chapter 4 · source slide 11 · core concept</div>
<h1>Stakeholders in the Mentcare System (2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>A medical ethics manager who must ensure that the system meets current ethical guidelines for patient care.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Health care managers who obtain management information from the system.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Medical records staff who are responsible for ensuring that system information can be maintained and preserved, and that record keeping procedures have been properly implemented.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 11. -->

---

<div class="eyebrow">Chapter 4 · source slide 12 · core concept</div>
<h1>Agile Methods and Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Many agile methods argue that producing detailed system requirements is a waste of time as requirements change so quickly.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The requirements document is therefore always out of date.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Agile methods usually use incremental requirements engineering and may express requirements as ‘user stories’ (discussed in Chapter 3).</p></div>
<div class="source-point"><span class="point-index">04</span><p>This is practical for business systems but problematic for systems that require pre-delivery analysis (e.g. critical systems) or systems developed by several teams.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 12. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.1</div><h1>Functional and non-functional requirements</h1><p class="deck-subtitle">First classify each requirement. Then ask whether the system can meet it and how we would verify it.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to functional and non-functional requirements. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 14 · core concept</div>
<h1>Functional and Non-Functional Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Functional requirements: Statements of services the system should provide, how the system should react to particular inputs and how the system should behave in particular situations.</p></div>
<div class="source-point"><span class="point-index">02</span><p>May state what the system should not do.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Non-functional requirements: Constraints on the services or functions offered by the system such as timing constraints, constraints on the development process, standards, etc.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Often apply to the system as a whole rather than individual features or services.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Domain requirements: Constraints on the system from the domain of operation</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 14. -->

---

<div class="eyebrow">Chapter 4 · source slide 14 · worked example</div>
<h1>One scenario, three requirement types</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Functional: the system confirms a seat reservation. Non-functional: the confirmation must arrive within a stakeholder-agreed time under a stated load. Domain: only registered students may reserve.</p>
</div></div>

<!-- Ask students to classify each statement and explain what evidence would verify it. -->

---

<div class="eyebrow">Chapter 4 · source slide 15 · core concept</div>
<h1>Functional Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Describe functionality or system services.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Depend on the type of software, expected users and the type of system where the software is used.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Functional user requirements may be high-level statements of what the system should do.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Functional system requirements should describe the system services in detail.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 15. -->

---

<div class="eyebrow">Chapter 4 · source slide 16 · core concept</div>
<h1>Mentcare System: Functional Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>A user shall be able to search the appointments lists for all clinics.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The system shall generate each day, for each clinic, a list of patients who are expected to attend appointments that day.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Each staff member using the system shall be uniquely identified by his or her 8-digit employee number.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 16. -->

---

<div class="eyebrow">Chapter 4 · source slide 17 · core concept</div>
<h1>Requirements Imprecision</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Problems arise when functional requirements are not precisely stated.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Ambiguous requirements may be interpreted in different ways by developers and users.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Consider the term ‘search’ in requirement 1</p></div>
<div class="source-point"><span class="point-index">04</span><p>User intention - search for a patient name across all appointments in all clinics;</p></div>
<div class="source-point"><span class="point-index">05</span><p>Developer interpretation - search for a patient name in an individual clinic. User chooses clinic then search.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 17. -->

---

<div class="eyebrow">Chapter 4 · source slide 18 · core concept</div>
<h1>Requirements Completeness and Consistency</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>In principle, requirements should be both complete and consistent.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Complete: They should include descriptions of all facilities required.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Consistent: There should be no conflicts or contradictions in the descriptions of the system facilities.</p></div>
<div class="source-point"><span class="point-index">04</span><p>In practice, because of system and environmental complexity, it is impossible to produce a complete and consistent requirements document.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 18. -->

---

<div class="eyebrow">Chapter 4 · source slide 18 · worked example</div>
<h1>Find the missing case and conflict</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Requirement A: “Students may cancel a booking.” Requirement B: “A booking cannot be changed after the passenger list is finalized.” What is the deadline, and what should happen after it?</p>
</div></div>

<!-- Invite the class to resolve the apparent conflict and identify the requirement that remains unspecified. -->

---

<div class="eyebrow">Chapter 4 · source slide 19 · core concept</div>
<h1>Non-Functional Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>These define system properties and constraints e.g. reliability, response time and storage requirements. Constraints are I/O device capability, system representations, etc.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Process requirements may also be specified mandating a particular IDE, programming language or development method.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Non-functional requirements may be more critical than functional requirements. If these are not met, the system may be useless.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 19. -->

---

<div class="eyebrow">Chapter 4 · source slide 20 · recreated figure</div>
<h1>Types of non-functional requirements</h1>
<RequirementsFigure kind="nfrtypes" title="Types of non-functional requirements" subtitle="Product, organizational, and external constraints." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 21 · core concept</div>
<h1>Non-Functional Requirements Implementation</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Non-functional requirements may affect the overall architecture of a system rather than the individual components.</p></div>
<div class="source-point"><span class="point-index">02</span><p>For example, to ensure that performance requirements are met, you may have to organize the system to minimize communications between components.</p></div>
<div class="source-point"><span class="point-index">03</span><p>A single non-functional requirement, such as a security requirement, may generate a number of related functional requirements that define system services that are required.</p></div>
<div class="source-point"><span class="point-index">04</span><p>It may also generate requirements that restrict existing requirements.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 21. -->

---

<div class="eyebrow">Chapter 4 · source slide 22 · core concept</div>
<h1>Non-Functional Classifications</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Product requirements: Requirements which specify that the delivered product must behave in a particular way e.g. execution speed, reliability, etc.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Organisational requirements: Requirements which are a consequence of organisational policies and procedures e.g. process standards used, implementation requirements, etc.</p></div>
<div class="source-point"><span class="point-index">03</span><p>External requirements: Requirements which arise from factors which are external to the system and its development process e.g. interoperability requirements, legislative requirements, etc.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 22. -->

---

<div class="eyebrow">Chapter 4 · source slide 23 · core concept</div>
<h1>Examples of Nonfunctional Requirements in the Mentcare System</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Product requirement: The Mentcare system shall be available to all clinics during normal working hours (Mon–Fri, 0830–17.30). Downtime within normal working hours shall not exceed five seconds in any one day.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Organizational requirementUsers of the Mentcare system shall authenticate themselves using their health authority identity card.</p></div>
<div class="source-point"><span class="point-index">03</span><p>External requirementThe system shall implement patient privacy provisions as set out in HStan-03-2006-priv.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 23. -->

---

<div class="eyebrow">Chapter 4 · source slide 23 · worked example</div>
<h1>Translate the categories to campus transport</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Product: the booking service is available during published shuttle hours. Organizational: sign-in uses the university identity service. External: accessibility rules constrain the booking process.</p>
</div></div>

<!-- These are illustrative requirements; the actual targets and policy wording must be agreed with the institution. -->

---

<div class="eyebrow">Chapter 4 · source slide 24 · core concept</div>
<h1>Goals and Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Non-functional requirements may be very difficult to state precisely and imprecise requirements may be difficult to verify.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Goal: A general intention of the user such as ease of use.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Verifiable non-functional requirement: A statement using some measure that can be objectively tested.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Goals are helpful to developers as they convey the intentions of the system users.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 24. -->

---

<div class="eyebrow">Chapter 4 · source slide 25 · core concept</div>
<h1>Usability Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The system should be easy to use by medical staff and should be organized in such a way that user errors are minimized. (Goal)</p></div>
<div class="source-point"><span class="point-index">02</span><p>Medical staff shall be able to use all the system functions after four hours of training. After this training, the average number of errors made by experienced users shall not exceed two per hour of system use. (Testable non-functional requirement)</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 25. -->

---

<div class="eyebrow">Chapter 4 · source slide 26 · reference table</div>
<h1>Metrics for specifying non-functional requirements</h1>
<div class="reference-table">
<div class="reference-row"><strong>Speed</strong><p>Processed transactions per second; user/event response time; screen refresh time.</p></div>
<div class="reference-row"><strong>Size</strong><p>Megabytes; number of ROM chips.</p></div>
<div class="reference-row"><strong>Ease of use</strong><p>Training time; number of help frames.</p></div>
<div class="reference-row"><strong>Reliability</strong><p>Mean time to failure; probability of unavailability; rate of failure occurrence; availability.</p></div>
<div class="reference-row"><strong>Robustness</strong><p>Time to restart after failure; percentage of events causing failure; probability of data corruption on failure.</p></div>
<div class="reference-row"><strong>Portability</strong><p>Percentage of target-dependent statements; number of target systems.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 26. -->

---

<div class="eyebrow">Chapter 4 · source slide 26 · worked example</div>
<h1>Choose a measure before a number</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>For “fast route search,” define the operation, dataset size, concurrent load, and response-time measure before agreeing on a target.</p>
</div></div>

<!-- Emphasize that a number without test conditions is not a complete metric. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.2</div><h1>Requirements engineering processes</h1><p class="deck-subtitle">Requirements work is iterative: teams discover needs, analyze them, record decisions, and check them with stakeholders.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to requirements engineering processes. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 28 · core concept</div>
<h1>Requirements Engineering Processes</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The processes used for RE vary widely depending on the application domain, the people involved and the organisation developing the requirements.</p></div>
<div class="source-point"><span class="point-index">02</span><p>However, there are a number of generic activities common to all processes</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements elicitation;</p></div>
<div class="source-point"><span class="point-index">04</span><p>Requirements analysis;</p></div>
<div class="source-point"><span class="point-index">05</span><p>Requirements validation;</p></div>
<div class="source-point"><span class="point-index">06</span><p>Requirements management.: In practice, RE is an iterative activity in which these processes are interleaved.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 28. -->

---

<div class="eyebrow">Chapter 4 · source slide 29 · recreated figure</div>
<h1>Spiral view of requirements engineering</h1>
<RequirementsFigure kind="spiral" title="Spiral view of requirements engineering" subtitle="Discovery, analysis, documentation, and negotiation are revisited." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.3</div><h1>Requirements elicitation</h1><p class="deck-subtitle">Learn about people, work practices, the application domain, system services, and operating constraints.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to requirements elicitation. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 31 · core concept</div>
<h1>Requirements Elicitation and Analysis</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Sometimes called requirements elicitation or requirements discovery.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Involves technical staff working with customers to find out about the application domain, the services that the system should provide and the system’s operational constraints.</p></div>
<div class="source-point"><span class="point-index">03</span><p>May involve end-users, managers, engineers involved in maintenance, domain experts, trade unions, etc. These are called stakeholders.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 31. -->

---

<div class="eyebrow">Chapter 4 · source slide 32 · recreated figure</div>
<h1>Elicitation and analysis</h1>
<RequirementsFigure kind="elicitation" title="Elicitation and analysis" subtitle="Work with multiple stakeholders and multiple sources of evidence." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 33 · core concept</div>
<h1>Requirements Elicitation</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Software engineers work with a range of system stakeholders to find out about the application domain, the services that the system should provide, the required system performance, hardware constraints, other systems, etc.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Stages include:</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements discovery,</p></div>
<div class="source-point"><span class="point-index">04</span><p>Requirements classification and organization,</p></div>
<div class="source-point"><span class="point-index">05</span><p>Requirements prioritization and negotiation,</p></div>
<div class="source-point"><span class="point-index">06</span><p>Requirements specification.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 33. -->

---

<div class="eyebrow">Chapter 4 · source slide 34 · core concept</div>
<h1>Problems of Requirements Elicitation</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Stakeholders don’t know what they really want.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Stakeholders express requirements in their own terms.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Different stakeholders may have conflicting requirements.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Organisational and political factors may influence the system requirements.</p></div>
<div class="source-point"><span class="point-index">05</span><p>The requirements change during the analysis process. New stakeholders may emerge and the business environment may change.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 34. -->

---

<div class="eyebrow">Chapter 4 · source slide 34 · worked example</div>
<h1>Elicitation problem in practice</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Students want last-minute bookings. Drivers need a stable passenger list. Managers want predictable dispatch. Ask whose goals conflict and which policy decision must be negotiated.</p>
</div></div>

<!-- This illustrates competing stakeholder needs and organizational constraints. -->

---

<div class="eyebrow">Chapter 4 · source slide 35 · recreated figure</div>
<h1>Elicitation and analysis process</h1>
<RequirementsFigure kind="spiral" title="Elicitation and analysis process" subtitle="Discover, classify, negotiate, and specify; then revisit." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 36 · core concept</div>
<h1>Process Activities</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements discovery: Interacting with stakeholders to discover their requirements. Domain requirements are also discovered at this stage.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements classification and organisation: Groups related requirements and organises them into coherent clusters.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Prioritisation and negotiation: Prioritising requirements and resolving requirements conflicts.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Requirements specification: Requirements are documented and input into the next round of the spiral.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 36. -->

---

<div class="eyebrow">Chapter 4 · source slide 37 · core concept</div>
<h1>Requirements Discovery</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The process of gathering information about the required and existing systems and distilling the user and system requirements from this information.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Interaction is with system stakeholders from managers to external regulators.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Systems normally have a range of stakeholders.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 37. -->

---

<div class="eyebrow">Chapter 4 · source slide 38 · core concept</div>
<h1>Interviewing</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Formal or informal interviews with stakeholders are part of most RE processes.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Types of interview: Closed interviews based on pre-determined list of questions</p></div>
<div class="source-point"><span class="point-index">03</span><p>Open interviews where various issues are explored with stakeholders.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Effective interviewing: Be open-minded, avoid pre-conceived ideas about the requirements and are willing to listen to stakeholders.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Prompt the interviewee to get discussions going using a springboard question, a requirements proposal, or by working together on a prototype system.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 38. -->

---

<div class="eyebrow">Chapter 4 · source slide 39 · core concept</div>
<h1>Interviews in Practice</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Normally a mix of closed and open-ended interviewing.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Interviews are good for getting an overall understanding of what stakeholders do and how they might interact with the system.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Interviewers need to be open-minded without pre-conceived ideas of what the system should do</p></div>
<div class="source-point"><span class="point-index">04</span><p>You need to prompt the use to talk about the system by suggesting requirements rather than simply asking them what they want.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 39. -->

---

<div class="eyebrow">Chapter 4 · source slide 39 · worked example</div>
<h1>A short interview sequence</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Start open: “Walk me through a disrupted trip.” Probe: “What do you do next?” Focus: “Who updates the passenger list?” Confirm: “If a rider cancels after dispatch, what should the driver see?”</p>
</div></div>

<!-- Model an open question followed by specific probes and a confirmation. -->

---

<div class="eyebrow">Chapter 4 · source slide 40 · core concept</div>
<h1>Problems with Interviews</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Application specialists may use language to describe their work that isn’t easy for the requirements engineer to understand.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Interviews are not good for understanding domain requirements</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements engineers cannot understand specific domain terminology;</p></div>
<div class="source-point"><span class="point-index">04</span><p>Some domain knowledge is so familiar that people find it hard to articulate or think that it isn’t worth articulating.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 40. -->

---

<div class="eyebrow">Chapter 4 · source slide 41 · core concept</div>
<h1>Ethnography</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>A social scientist spends a considerable time observing and analysing how people actually work.</p></div>
<div class="source-point"><span class="point-index">02</span><p>People do not have to explain or articulate their work.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Social and organisational factors of importance may be observed.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Ethnographic studies have shown that work is usually richer and more complex than suggested by simple system models.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 41. -->

---

<div class="eyebrow">Chapter 4 · source slide 42 · core concept</div>
<h1>Scope of Ethnography</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements that are derived from the way that people actually work rather than the way in which process definitions suggest that they ought to work.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements that are derived from cooperation and awareness of other people’s activities.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Awareness of what other people are doing leads to changes in the ways in which we do things.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Ethnography is effective for understanding existing processes but cannot identify new features that should be added to a system.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 42. -->

---

<div class="eyebrow">Chapter 4 · source slide 42 · worked example</div>
<h1>Observe what a process chart misses</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>During a service disruption, a dispatcher checks a paper list, calls a driver, and messages campus staff. The coordination itself may be a requirement.</p>
</div></div>

<!-- Ask which facts came from observation rather than the formal process description. -->

---

<div class="eyebrow">Chapter 4 · source slide 43 · core concept</div>
<h1>Focused Ethnography</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Developed in a project studying the air traffic control process</p></div>
<div class="source-point"><span class="point-index">02</span><p>Combines ethnography with prototyping: Prototype development results in unanswered questions which focus the ethnographic analysis.</p></div>
<div class="source-point"><span class="point-index">03</span><p>The problem with ethnography is that it studies existing practices which may have some historical basis which is no longer relevant.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 43. -->

---

<div class="eyebrow">Chapter 4 · source slide 44 · recreated figure</div>
<h1>Ethnography and prototyping</h1>
<RequirementsFigure kind="ethnography" title="Ethnography and prototyping" subtitle="Observation raises questions; a prototype helps focus what to observe next." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 45 · core concept</div>
<h1>Stories and Scenarios</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Scenarios and user stories are real-life examples of how a system can be used.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Stories and scenarios are a description of how a system may be used for a particular task.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Because they are based on a practical situation, stakeholders can relate to them and can comment on their situation with respect to the story.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 45. -->

---

<div class="eyebrow">Chapter 4 · source slide 46 · core concept</div>
<h1>Photo Sharing in the Classroom (iLearn)(1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Jack is a primary school teacher in Ullapool (a village in northern Scotland). He has decided that a class project should be focused around the fishing industry in the area, looking at the history, development and economic impact of fishing.</p></div>
<div class="source-point"><span class="point-index">02</span><p>As part of this, pupils are asked to gather and share reminiscences from relatives, use newspaper archives and collect old photographs related to fishing and fishing communities in the area. Pupils use an iLearn wiki to gather together fishing stories and SCRAN (a history resources site) to access newspaper archives and photographs.</p></div>
<div class="source-point"><span class="point-index">03</span><p>However, Jack also needs a photo sharing site as he wants pupils to take and comment on each others’ photos and to upload scans of old photographs that they may have in their families.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 46. -->

---

<div class="eyebrow">Chapter 4 · source slide 47 · core concept</div>
<h1>Photo Sharing in the Classroom (iLearn)(2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Jack sends an email to a primary school teachers group, which he is a member of to see if anyone can recommend an appropriate system. Two teachers reply and both suggest that he uses KidsTakePics, a photo sharing site that allows teachers to check and moderate content.</p></div>
<div class="source-point"><span class="point-index">02</span><p>As KidsTakePics is not integrated with the iLearn authentication service, he sets up a teacher and a class account.</p></div>
<div class="source-point"><span class="point-index">03</span><p>He uses the iLearn setup service to add KidsTakePics to the services seen by the pupils in his class so that when they log in, they can immediately use the system to upload photos from their mobile devices and class computers.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 47. -->

---

<div class="eyebrow">Chapter 4 · source slide 48 · core concept</div>
<h1>Scenarios</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>A structured form of user story</p></div>
<div class="source-point"><span class="point-index">02</span><p>Scenarios should include: A description of the starting situation;</p></div>
<div class="source-point"><span class="point-index">03</span><p>A description of the normal flow of events;</p></div>
<div class="source-point"><span class="point-index">04</span><p>A description of what can go wrong;</p></div>
<div class="source-point"><span class="point-index">05</span><p>Information about other concurrent activities;</p></div>
<div class="source-point"><span class="point-index">06</span><p>A description of the state when the scenario finishes.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 48. -->

---

<div class="eyebrow">Chapter 4 · source slide 48 · worked example</div>
<h1>A shuttle reservation scenario</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Start: the rider is signed in and a trip is open. Normal flow: select trip, check eligibility and capacity, confirm booking. Exception: the trip is full. Finish: no seat is reserved and the rider sees the next available option.</p>
</div></div>

<!-- Use this to demonstrate starting assumptions, normal flow, exception, and final state. -->

---

<div class="eyebrow">Chapter 4 · source slide 49 · core concept</div>
<h1>Uploading Photos iLearn)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Initial assumption: A user or a group of users have one or more digital photographs to be uploaded to the picture sharing site. These are saved on either a tablet or laptop computer. They have successfully logged on to KidsTakePics.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Normal: The user chooses upload photos and they are prompted to select the photos to be uploaded on their computer and to select the project name under which the photos will be stored. They should also be given the option of inputting keywords that should be associated with each uploaded photo.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Uploaded photos are named by creating a conjunction of the user name with the filename of the photo on the local computer.</p></div>
<div class="source-point"><span class="point-index">04</span><p>On completion of the upload, the system automatically sends an email to the project moderator asking them to check new content and generates an on-screen message to the user that this has been done.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 49. -->

---

<div class="eyebrow">Chapter 4 · source slide 50 · core concept</div>
<h1>Uploading Photos (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>What can go wrong:: No moderator is associated with the selected project. An email is automatically generated to the school administrator asking them to nominate a project moderator. Users should be informed that there could be a delay in making their photos visible.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Photos with the same name have already been uploaded by the same user. The user should be asked if they wish to re-upload the photos with the same name, rename the photos or cancel the upload. If they chose to re-upload the photos, the originals are overwritten.</p></div>
<div class="source-point"><span class="point-index">03</span><p>If they chose to rename the photos, a new name is automatically generated by adding a number to the existing file name.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 50. -->

---

<div class="eyebrow">Chapter 4 · source slide 51 · core concept</div>
<h1>Uploading Photos (2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Other activities: The moderator may be logged on to the system and may approve photos as they are uploaded.</p></div>
<div class="source-point"><span class="point-index">02</span><p>System state on completion: User is logged on. The selected photos have been uploaded and assigned a status ‘awaiting moderation’. Photos are visible to the moderator and to the user who uploaded them.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 51. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.4</div><h1>Requirements specification</h1><p class="deck-subtitle">Turn what the team has learned into a clear record that customers and developers can use.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to requirements specification. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 53 · core concept</div>
<h1>Requirements Specification</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The process of writing donw the user and system requirements in a requirements document.</p></div>
<div class="source-point"><span class="point-index">02</span><p>User requirements have to be understandable by end-users and customers who do not have a technical background.</p></div>
<div class="source-point"><span class="point-index">03</span><p>System requirements are more detailed requirements and may include more technical information.</p></div>
<div class="source-point"><span class="point-index">04</span><p>The requirements may be part of a contract for the system development</p></div>
<div class="source-point"><span class="point-index">05</span><p>It is therefore important that these are as complete as possible.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 53. -->

---

<div class="eyebrow">Chapter 4 · source slide 54 · reference table</div>
<h1>Ways to write a system requirements specification</h1>
<div class="reference-table">
<div class="reference-row"><strong>Natural language</strong><p>Requirements use numbered sentences in natural language. Each sentence should express one requirement.</p></div>
<div class="reference-row"><strong>Structured natural language</strong><p>Requirements use natural language on a standard form or template. Each field provides information about one aspect of the requirement.</p></div>
<div class="reference-row"><strong>Design description languages</strong><p>A language like a programming language, but with more abstract features, specifies requirements by defining an operational model of the system. This approach is now rarely used, although it can be useful for interface specifications.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 54. -->

---

<div class="eyebrow">Chapter 4 · source slide 54 · reference table</div>
<h1>Ways to write a system requirements specification</h1>
<div class="reference-table">
<div class="reference-row"><strong>Graphical notations</strong><p>Graphical models, supplemented by text annotations, define functional requirements. UML use-case and sequence diagrams are common examples.</p></div>
<div class="reference-row"><strong>Mathematical specifications</strong><p>These notations use mathematical concepts such as finite-state machines or sets. They can reduce ambiguity, but most customers do not understand a formal specification well enough to check that it represents what they want, and may be reluctant to accept it as a system contract.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 54. -->

---

<div class="eyebrow">Chapter 4 · source slide 55 · core concept</div>
<h1>Requirements and Design</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>In principle, requirements should state what the system should do and the design should describe how it does this.</p></div>
<div class="source-point"><span class="point-index">02</span><p>In practice, requirements and design are inseparable</p></div>
<div class="source-point"><span class="point-index">03</span><p>A system architecture may be designed to structure the requirements;</p></div>
<div class="source-point"><span class="point-index">04</span><p>The system may inter-operate with other systems that generate design requirements;</p></div>
<div class="source-point"><span class="point-index">05</span><p>The use of a specific architecture to satisfy non-functional requirements may be a domain requirement.</p></div>
<div class="source-point"><span class="point-index">06</span><p>This may be the consequence of a regulatory requirement.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 55. -->

---

<div class="eyebrow">Chapter 4 · source slide 56 · core concept</div>
<h1>Natural Language Specification</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements are written as natural language sentences supplemented by diagrams and tables.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Used for writing requirements because it is expressive, intuitive and universal. This means that the requirements can be understood by users and customers.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 56. -->

---

<div class="eyebrow">Chapter 4 · source slide 57 · core concept</div>
<h1>Guidelines for Writing Requirements</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Invent a standard format and use it for all requirements.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Use language in a consistent way. Use shall for mandatory requirements, should for desirable requirements.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Use text highlighting to identify key parts of the requirement.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Avoid the use of computer jargon.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Include an explanation (rationale) of why a requirement is necessary.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 57. -->

---

<div class="eyebrow">Chapter 4 · source slide 57 · worked example</div>
<h1>Improve an ambiguous requirement</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Weak: “The system should quickly show nearby shuttles.” Clarify “nearby,” the location source, the response-time conditions, and what to show if location is unavailable.</p>
</div></div>

<!-- Have students rewrite the statement with a measurable target they choose and justify. -->

---

<div class="eyebrow">Chapter 4 · source slide 58 · core concept</div>
<h1>Problems with Natural Language</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Lack of clarity: Precision is difficult without making the document difficult to read.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements confusion: Functional and non-functional requirements tend to be mixed-up.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements amalgamation: Several different requirements may be expressed together.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 58. -->

---

<div class="eyebrow">Chapter 4 · source slide 59 · core concept</div>
<h1>Example Requirements for the Insulin Pump Software System</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>3.2 The system shall measure the blood sugar and deliver insulin, if required, every 10 minutes. (Changes in blood sugar are relatively slow so more frequent measurement is unnecessary; less frequent measurement could lead to unnecessarily high sugar levels.)</p></div>
<div class="source-point"><span class="point-index">02</span><p>3.6 The system shall run a self-test routine every minute with the conditions to be tested and the associated actions defined in Table 1. (A self-test routine can discover hardware and software problems and alert the user to the fact the normal operation may be impossible.)</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 59. -->

---

<div class="eyebrow">Chapter 4 · source slide 60 · core concept</div>
<h1>Structured Specifications</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>An approach to writing requirements where the freedom of the requirements writer is limited and requirements are written in a standard way.</p></div>
<div class="source-point"><span class="point-index">02</span><p>This works well for some types of requirements e.g. requirements for embedded control system but is sometimes too rigid for writing business system requirements.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 60. -->

---

<div class="eyebrow">Chapter 4 · source slide 61 · core concept</div>
<h1>Form-based specification</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Definition of the function or entity.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Description of inputs and where they come from.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Description of outputs and where they go to.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Information about the information needed for the computation and other entities used.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Description of the action to be taken.</p></div>
<div class="source-point"><span class="point-index">06</span><p>Pre and post conditions (if appropriate).</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 61. -->

---

<div class="eyebrow">Chapter 4 · source slide 61 · continued</div>
<h1>Form-based specification</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The side effects (if any) of the function.</p></div>
</div>

<!-- Continue the previous idea. Ask students which point would affect implementation or testing most, and why. Source chapter slide 61. -->

---

<div class="eyebrow">Chapter 4 · source slide 61 · worked example</div>
<h1>A structured reservation requirement</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Function: reserve seat. Input: rider and trip IDs. Output: booking status. Precondition: rider is authenticated. Postcondition: one seat is held or a reason is returned. Side effect: passenger list is updated.</p>
</div></div>

<!-- Point out how a form reveals details hidden by a single natural-language sentence. -->

---

<div class="eyebrow">Chapter 4 · source slide 62 · core concept</div>
<h1>A Structured Specification of a Requirement for an Insulin Pump (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Insulin Pump/Control Software/SRS/3.3.2: Function Compute insulin dose: safe sugar level</p></div>
<div class="source-point"><span class="point-index">02</span><p>Description</p></div>
<div class="source-point"><span class="point-index">03</span><p>Computes the dose of insulin to be delivered when the current measured sugar level is in the safe zone between 3 and 7 units.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Inputs Current sugar reading (r2); the previous two readings (ro and r 1).</p></div>
<div class="source-point"><span class="point-index">05</span><p>Source Current sugar reading from sensor. Other readings from memory.</p></div>
<div class="source-point"><span class="point-index">06</span><p>Outputs CompDose&mdash;the dose in insulin to be delivered.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 62. -->

---

<div class="eyebrow">Chapter 4 · source slide 62 · continued</div>
<h1>A Structured Specification of a Requirement for an Insulin Pump (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Destination Main control loop.</p></div>
</div>

<!-- Continue the previous idea. Ask students which point would affect implementation or testing most, and why. Source chapter slide 62. -->

---

<div class="eyebrow">Chapter 4 · source slide 63 · core concept</div>
<h1>A Structured Specification of a Requirement for an Insulin Pump (2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Action</p></div>
<div class="source-point"><span class="point-index">02</span><p>CompDose is zero if the sugar level is stable or falling or if the level is increasing but the rate of increase is decreasing.</p></div>
<div class="source-point"><span class="point-index">03</span><p>If the level is increasing and the rate of increase is increasing, then CompDose is computed by dividing the difference between the current sugar level and the previous level by 4 and rounding the result.</p></div>
<div class="source-point"><span class="point-index">04</span><p>If the result, is rounded to zero then CompDose is set to the minimum dose that can be delivered.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Requirements: Two previous readings so that the rate of change of sugar level can be computed.</p></div>
<div class="source-point"><span class="point-index">06</span><p>Pre-condition: The insulin reservoir contains at least the maximum allowed single dose of insulin.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 63. -->

---

<div class="eyebrow">Chapter 4 · source slide 63 · continued</div>
<h1>A Structured Specification of a Requirement for an Insulin Pump (2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Post-condition ro is replaced by rl then rl is replaced by r2.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Side effects None.</p></div>
</div>

<!-- Continue the previous idea. Ask students which point would affect implementation or testing most, and why. Source chapter slide 63. -->

---

<div class="eyebrow">Chapter 4 · source slide 64 · core concept</div>
<h1>Tabular Specification</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Used to supplement natural language.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Particularly useful when you have to define a number of possible alternative courses of action.</p></div>
<div class="source-point"><span class="point-index">03</span><p>For example, the insulin pump systems bases its computations on the rate of change of blood sugar level and the tabular specification explains how to calculate the insulin requirement for different scenarios.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 64. -->

---

<div class="eyebrow">Chapter 4 · source slide 64 · worked example</div>
<h1>Use a table for alternatives</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Condition: trip has seats and rider is eligible → create reservation. Trip full → return full status. Rider ineligible → reject and explain.</p>
</div></div>

<!-- Tables make mutually exclusive conditions and actions easy to compare. -->

---

<div class="eyebrow">Chapter 4 · source slide 65 · reference table</div>
<h1>Tabular Specification of Computation for an Insulin Pump</h1>
<div class="reference-table">
<div class="reference-row"><strong>Sugar level falling (r2 &lt; r1)</strong><p>CompDose = 0</p></div>
<div class="reference-row"><strong>Sugar level stable (r2 = r1)</strong><p>CompDose = 0</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 65. -->

---

<div class="eyebrow">Chapter 4 · source slide 65 · reference table</div>
<h1>Tabular Specification of Computation for an Insulin Pump</h1>
<div class="reference-table">
<div class="reference-row"><strong>Sugar level increasing and rate of increase decreasing ((r2 − r1) &lt; (r1 − r0))</strong><p>CompDose = 0</p></div>
<div class="reference-row"><strong>Sugar level increasing and rate of increase stable or increasing ((r2 − r1) ≥ (r1 − r0))</strong><p>CompDose = round((r2 − r1) / 4). If the rounded result is 0, CompDose = MinimumDose.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 65. -->

---

<div class="eyebrow">Chapter 4 · source slide 66 · core concept</div>
<h1>Use Cases</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Use-cases are a kind of scenario that are included in the UML.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Use cases identify the actors in an interaction and which describe the interaction itself.</p></div>
<div class="source-point"><span class="point-index">03</span><p>A set of use cases should describe all possible interactions with the system.</p></div>
<div class="source-point"><span class="point-index">04</span><p>High-level graphical model supplemented by more detailed tabular description (see Chapter 5).</p></div>
<div class="source-point"><span class="point-index">05</span><p>UML sequence diagrams may be used to add detail to use-cases by showing the sequence of event processing in the system.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 66. -->

---

<div class="eyebrow">Chapter 4 · source slide 66 · worked example</div>
<h1>Use case: reserve a shuttle seat</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Actor: student. Goal: reserve an available seat. Main interaction: choose trip, submit request, receive confirmation. Alternative: no seats remain; system offers another trip.</p>
</div></div>

<!-- Ask which interactions are missing from this one use case, such as cancellation or checking a reservation. -->

---

<div class="eyebrow">Chapter 4 · source slide 67 · recreated figure</div>
<h1>Mentcare system use cases</h1>
<RequirementsFigure kind="usecase" title="Mentcare system use cases" subtitle="Actors and the interactions they have with the system." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 68 · core concept</div>
<h1>The Software Requirements Document</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The software requirements document is the official statement of what is required of the system developers.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Should include both a definition of user requirements and a specification of the system requirements.</p></div>
<div class="source-point"><span class="point-index">03</span><p>It is NOT a design document. As far as possible, it should state WHAT the system should do rather than HOW it should do it.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 68. -->

---

<div class="eyebrow">Chapter 4 · source slide 69 · recreated figure</div>
<h1>Users of a requirements document</h1>
<RequirementsFigure kind="readers" title="Users of a requirements document" subtitle="Customers, managers, engineers, developers, testers, and maintainers use it differently." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 70 · core concept</div>
<h1>Requirements Document Variability</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Information in requirements document depends on type of system and the approach to development used.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Systems developed incrementally will, typically, have less detail in the requirements document.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements documents standards have been designed e.g. I E E E standard. These are mostly applicable to the requirements for large systems engineering projects.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 70. -->

---

<div class="eyebrow">Chapter 4 · source slide 71 · reference table</div>
<h1>The Structure of a Requirements Document (1 of 2)</h1>
<div class="reference-table">
<div class="reference-row"><strong>Preface</strong><p>Define the expected readership and version history, including why a new version was created and a summary of changes in each version.</p></div>
<div class="reference-row"><strong>Introduction</strong><p>Describe the need for the system, its functions, how it works with other systems, and how it fits the commissioning organization’s business or strategic objectives.</p></div>
<div class="reference-row"><strong>Glossary</strong><p>Define technical terms. Do not assume the reader’s experience or expertise.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 71. -->

---

<div class="eyebrow">Chapter 4 · source slide 71 · reference table</div>
<h1>The Structure of a Requirements Document (1 of 2)</h1>
<div class="reference-table">
<div class="reference-row"><strong>User requirements definition</strong><p>Describe user services and non-functional system requirements using language, diagrams, or notations customers can understand. Specify required product and process standards.</p></div>
<div class="reference-row"><strong>System architecture</strong><p>Present a high-level view of the anticipated architecture and how functions are distributed across modules. Highlight reused architectural components.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 71. -->

---

<div class="eyebrow">Chapter 4 · source slide 71 · worked example</div>
<h1>A requirements document helps several readers</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>A student services owner checks that the user need is represented. A developer finds detailed behavior. A tester derives acceptance checks. A maintainer finds assumptions and dependencies.</p>
</div></div>

<!-- Tie document sections to reader questions; structure should support the audience. -->

---

<div class="eyebrow">Chapter 4 · source slide 72 · reference table</div>
<h1>The Structure of a Requirements Document (2 of 2)</h1>
<div class="reference-table">
<div class="reference-row"><strong>System requirements specification</strong><p>Describe functional and non-functional requirements in more detail. Add further detail where needed and define interfaces to other systems.</p></div>
<div class="reference-row"><strong>System models</strong><p>Show relationships between system components and the system environment. Examples include object, data-flow, and semantic data models.</p></div>
<div class="reference-row"><strong>System evolution</strong><p>Describe the fundamental assumptions and anticipated changes from hardware evolution, changing user needs, and other factors. This can help designers avoid choices that constrain likely future changes.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 72. -->

---

<div class="eyebrow">Chapter 4 · source slide 72 · reference table</div>
<h1>The Structure of a Requirements Document (2 of 2)</h1>
<div class="reference-table">
<div class="reference-row"><strong>Appendices</strong><p>Provide application-specific details such as hardware and database descriptions. Hardware requirements define minimum and optimal configurations. Database requirements define the logical organization of data and relationships between data.</p></div>
<div class="reference-row"><strong>Index</strong><p>Include an alphabetical index and, where useful, indexes of diagrams, functions, and other content.</p></div>
</div>

<!-- Use this table to compare the entries. Ask students to explain why the notation or measure fits its purpose. Source chapter slide 72. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.5</div><h1>Requirements validation</h1><p class="deck-subtitle">Review the requirements before implementation makes misunderstandings more expensive to correct.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to requirements validation. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 74 · core concept</div>
<h1>Requirements Validation</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Concerned with demonstrating that the requirements define the system that the customer really wants.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements error costs are high so validation is very important</p></div>
<div class="source-point"><span class="point-index">03</span><p>Fixing a requirements error after delivery may cost up to 100 times the cost of fixing an implementation error.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 74. -->

---

<div class="eyebrow">Chapter 4 · source slide 75 · core concept</div>
<h1>Requirements Checking</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Validity. Does the system provide the functions which best support the customer’s needs?</p></div>
<div class="source-point"><span class="point-index">02</span><p>Consistency. Are there any requirements conflicts?</p></div>
<div class="source-point"><span class="point-index">03</span><p>Completeness. Are all functions required by the customer included?</p></div>
<div class="source-point"><span class="point-index">04</span><p>Realism. Can the requirements be implemented given available budget and technology</p></div>
<div class="source-point"><span class="point-index">05</span><p>Verifiability. Can the requirements be checked?</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 75. -->

---

<div class="eyebrow">Chapter 4 · source slide 75 · worked example</div>
<h1>Validate a concrete statement</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>“The app will show nearby shuttles.” Valid? Do riders need this? Complete? What does nearby mean? Realistic? Is location data available? Verifiable? What test demonstrates the result?</p>
</div></div>

<!-- Demonstrate the five checks rather than memorizing the list alone. -->

---

<div class="eyebrow">Chapter 4 · source slide 76 · core concept</div>
<h1>Requirements Validation Techniques</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements reviews: Systematic manual analysis of the requirements.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Prototyping: Using an executable model of the system to check requirements. Covered in Chapter 2.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Test-case generation: Developing tests for requirements to check testability.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 76. -->

---

<div class="eyebrow">Chapter 4 · source slide 77 · core concept</div>
<h1>Requirements Reviews</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Regular reviews should be held while the requirements definition is being formulated.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Both client and contractor staff should be involved in reviews.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Reviews may be formal (with completed documents) or informal. Good communications between developers, customers and users can resolve problems at an early stage.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 77. -->

---

<div class="eyebrow">Chapter 4 · source slide 78 · core concept</div>
<h1>Review Checks</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Verifiability: Is the requirement realistically testable?</p></div>
<div class="source-point"><span class="point-index">02</span><p>Comprehensibility: Is the requirement properly understood?</p></div>
<div class="source-point"><span class="point-index">03</span><p>Traceability: Is the origin of the requirement clearly stated?</p></div>
<div class="source-point"><span class="point-index">04</span><p>Adaptability: Can the requirement be changed without a large impact on other requirements?</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 78. -->

---

<div class="section-intro"><div class="eyebrow">Chapter 4 · 4.6</div><h1>Requirements change</h1><p class="deck-subtitle">Requirements evolve. Identify each one, trace dependencies, and assess change proposals deliberately.</p><div class="section-roadmap"><span>Concepts</span><i></i><span>Worked examples</span><i></i><span>Review</span></div></div>

<!-- Use this divider to orient students to requirements change. Preview the sequence on the next slides and connect it to the running campus shuttle example. -->

---

<div class="eyebrow">Chapter 4 · source slide 80 · core concept</div>
<h1>Changing Requirements (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The business and technical environment of the system always changes after installation.</p></div>
<div class="source-point"><span class="point-index">02</span><p>New hardware may be introduced, it may be necessary to interface the system with other systems, business priorities may change (with consequent changes in the system support required), and new legislation and regulations may be introduced that the system must necessarily abide by.</p></div>
<div class="source-point"><span class="point-index">03</span><p>The people who pay for a system and the users of that system are rarely the same people.</p></div>
<div class="source-point"><span class="point-index">04</span><p>System customers impose requirements because of organizational and budgetary constraints. These may conflict with end-user requirements and, after delivery, new features may have to be added for user support if the system is to meet its goals.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 80. -->

---

<div class="eyebrow">Chapter 4 · source slide 81 · core concept</div>
<h1>Changing Requirements (2 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Large systems usually have a diverse user community, with many users having different requirements and priorities that may be conflicting or contradictory.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The final system requirements are inevitably a compromise between them and, with experience, it is often discovered that the balance of support given to different users has to be changed.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 81. -->

---

<div class="eyebrow">Chapter 4 · source slide 82 · recreated figure</div>
<h1>Requirements evolution</h1>
<RequirementsFigure kind="evolution" title="Requirements evolution" subtitle="Changing needs lead to changed requirements and system versions." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 83 · core concept</div>
<h1>Requirements Management</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements management is the process of managing changing requirements during the requirements engineering process and system development.</p></div>
<div class="source-point"><span class="point-index">02</span><p>New requirements emerge as a system is being developed and after it has gone into use.</p></div>
<div class="source-point"><span class="point-index">03</span><p>You need to keep track of individual requirements and maintain links between dependent requirements so that you can assess the impact of requirements changes. You need to establish a formal process for making change proposals and linking these to system requirements.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 83. -->

---

<div class="eyebrow">Chapter 4 · source slide 83 · worked example</div>
<h1>Trace the effect of a policy change</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>If eligibility changes, find the source policy, booking requirement, identity interface, rejection message, passenger-list rule, and related tests.</p>
</div></div>

<!-- Show why unique IDs and trace links reduce the chance of a partial change. -->

---

<div class="eyebrow">Chapter 4 · source slide 84 · core concept</div>
<h1>Requirements Management Planning</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Establishes the level of requirements management detail that is required.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements management decisions:: Requirements identification Each requirement must be uniquely identified so that it can be cross-referenced with other requirements.</p></div>
<div class="source-point"><span class="point-index">03</span><p>A change management process This is the set of activities that assess the impact and cost of changes. I discuss this process in more detail in the following section.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Traceability policies These policies define the relationships between each requirement and between the requirements and the system design that should be recorded.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Tool support Tools that may be used range from specialist requirements management systems to spreadsheets and simple database systems.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 84. -->

---

<div class="eyebrow">Chapter 4 · source slide 85 · core concept</div>
<h1>Requirements Change Management (1 of 2)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Deciding if a requirements change should be accepted</p></div>
<div class="source-point"><span class="point-index">02</span><p>Problem analysis and change specification</p></div>
<div class="source-point"><span class="point-index">03</span><p>During this stage, the problem or the change proposal is analyzed to check that it is valid. This analysis is fed back to the change requestor who may respond with a more specific requirements change proposal, or decide to withdraw the request.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Change analysis and costing: The effect of the proposed change is assessed using traceability information and general knowledge of the system requirements. Once this analysis is completed, a decision is made whether or not to proceed with the requirements change.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Change implementation: The requirements document and, where necessary, the system design and implementation, are modified. Ideally, the document should be organized so that changes can be easily implemented.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 85. -->

---

<div class="eyebrow">Chapter 4 · source slide 85 · worked example</div>
<h1>Walk a change request through the process</h1>
<div class="example-box example-large"><div class="example-label">Example</div><div class="example-content"><strong>Apply the concept</strong>
<p>Request: “Allow riders to cancel until departure.” Clarify the exact deadline, assess affected requirements and interfaces, estimate work, decide, then update the specification and tests.</p>
</div></div>

<!-- Ask students to identify one cost or risk before accepting the change. -->

---

<div class="eyebrow">Chapter 4 · source slide 86 · recreated figure</div>
<h1>Change management</h1>
<RequirementsFigure kind="change" title="Change management" subtitle="Clarify, assess impact and cost, decide, and implement." />

<!-- Walk students through the diagram from left to right. Use it to reconstruct the idea from memory, then connect the figure to the example in this section. -->

---

<div class="eyebrow">Chapter 4 · source slide 87 · core concept</div>
<h1>Key Points (1 of 4)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements for a software system set out what the system should do and define constraints on its operation and implementation.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Functional requirements are statements of the services that the system must provide or are descriptions of how some computations must be carried out.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Non-functional requirements often constrain the system being developed and the development process being used.</p></div>
<div class="source-point"><span class="point-index">04</span><p>They often relate to the emergent properties of the system and therefore apply to the system as a whole.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 87. -->

---

<div class="eyebrow">Chapter 4 · source slide 88 · core concept</div>
<h1>Key Points (2 of 4)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>The requirements engineering process is an iterative process that includes requirements elicitation, specification and validation.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Requirements elicitation is an iterative process that can be represented as a spiral of activities - requirements discovery, requirements classification and organization, requirements negotiation and requirements documentation.</p></div>
<div class="source-point"><span class="point-index">03</span><p>You can use a range of techniques for requirements elicitation including interviews and ethnography. User stories and scenarios may be used to facilitate discussions.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 88. -->

---

<div class="eyebrow">Chapter 4 · source slide 89 · core concept</div>
<h1>Key Points (3 of 4)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements specification is the process of formally documenting the user and system requirements and creating a software requirements document.</p></div>
<div class="source-point"><span class="point-index">02</span><p>The software requirements document is an agreed statement of the system requirements. It should be organized so that both system customers and software developers can use it.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 89. -->

---

<div class="eyebrow">Chapter 4 · source slide 90 · core concept</div>
<h1>Key Points (4 of 4)</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements validation is the process of checking the requirements for validity, consistency, completeness, realism and verifiability.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Business, organizational and technical changes inevitably lead to changes to the requirements for a software system. Requirements management is the process of managing and controlling these changes.</p></div>
</div>

<!-- Walk through the points in order. Pause on the distinction between the concepts, and ask students to apply it to the shuttle example. Source chapter slide 90. -->

---

<div class="eyebrow">Chapter 4 · review</div>
<h1>Use this checklist to study the chapter.</h1>
<div class="source-points">
<div class="source-point"><span class="point-index">01</span><p>Requirements express services and constraints at different levels of detail.</p></div>
<div class="source-point"><span class="point-index">02</span><p>Functional requirements describe services and behavior; non-functional requirements constrain qualities, operation, or development.</p></div>
<div class="source-point"><span class="point-index">03</span><p>Requirements engineering is iterative: elicit and analyze, specify, validate, and manage change.</p></div>
<div class="source-point"><span class="point-index">04</span><p>Elicitation combines stakeholder discovery, classification, prioritization, negotiation, and documentation.</p></div>
<div class="source-point"><span class="point-index">05</span><p>Use interviews, observation, stories, scenarios, and use cases to discover and communicate needs.</p></div>
<div class="source-point"><span class="point-index">06</span><p>Specifications can use natural language, structured forms, diagrams, tables, or mathematical notations.</p></div>
<div class="source-point"><span class="point-index">07</span><p>Validate requirements for validity, consistency, completeness, realism, and verifiability.</p></div>
<div class="source-point"><span class="point-index">08</span><p>Manage change with unique IDs, traceability, impact analysis, decisions, and controlled implementation.</p></div>
</div>
<!-- Ask students to explain each point and give one example. Then use the shuttle reservation as a short oral review: identify requirement types, a stakeholder, a test, and a possible change. -->
