---
theme: ../../theme
layout: cover
title: Requirements engineering · Chapter 4
info: COSC 3506 · Software Engineering
transition: fade
---

<div class="cover-scene">
  <div class="cover-copy">
    <div class="eyebrow">COSC 3506 · CHAPTER 04 · STUDY EDITION</div>
    <div class="cover-title">Requirements engineering</div>
    <div class="cover-sub">Discover what people need. Describe it clearly. Keep it useful as the world changes.</div>
    <div style="margin-top:2rem;color:#737782;font-size:.9rem">Stakeholders · Evidence · Specification · Change</div>
  </div>
  <div class="orbit" aria-hidden="true"><div class="orbit-node one">Discover</div><div class="orbit-node two">Validate</div><div class="orbit-node three">Specify</div><div class="orbit-node four">Evolve</div></div>
</div>

<!-- Introduce requirements as the shared agreement between stakeholders and the people building a system. Explain that the chapter follows discovery through change, and that examples include a campus shuttle booking app plus the book’s Mentcare and insulin pump cases. -->

---

<div class="eyebrow">Chapter 4 · learning goals</div>
<h1>By the end, you should be able to…</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div>
    <div class="study-key"><strong>Classify</strong><span>Distinguish user and system requirements, then functional, non-functional, and domain requirements.</span></div>
    <div class="study-key"><strong>Discover</strong><span>Choose stakeholder, interview, observation, story, and scenario techniques.</span></div>
    <div class="study-key"><strong>Specify</strong><span>Write requirements that are clear, separate, and testable.</span></div>
  </div>
  <div>
    <div class="study-key"><strong>Validate</strong><span>Check validity, consistency, completeness, realism, and verifiability.</span></div>
    <div class="study-key"><strong>Manage</strong><span>Assess a proposed change and trace its effects through the system.</span></div>
    <div class="study-key"><strong>Explain trade-offs</strong><span>Choose a suitable level of detail and notation for an audience and project.</span></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Running case: a campus shuttle app</strong><p>Students search routes and reserve seats. Drivers, accessibility staff, campus IT, and service managers may all see different needs.</p></div></div>

<!-- Set the expectation that examples are practice in applying vocabulary, not extra decoration. Ask who might be missing from this stakeholder list. -->

---

<div class="eyebrow">The central idea</div>
<h1>Requirements describe services and constraints.</h1>
<p class="deck-subtitle">Requirements engineering establishes the services customers need and the constraints under which a system operates and is developed.</p>
<div class="three-col" style="margin-top:1.2rem">
  <div class="clean-panel"><div class="eyebrow">Service</div><h3>What must the system do?</h3><p>Find the capability people need and the situation in which they use it.</p></div>
  <div class="clean-panel"><div class="eyebrow">Constraint</div><h3>What limits the solution?</h3><p>Account for timing, security, standards, hardware, policy, and the development context.</p></div>
  <div class="clean-panel"><div class="eyebrow">Evidence</div><h3>How will we know?</h3><p>Capture enough detail to review, build, test, and agree on the result.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>“Students can reserve a shuttle seat” is only a start.</strong><p>Who counts as a student? Which trips can be reserved? What happens when the shuttle is full? Constraints and exceptions make the need implementable.</p></div></div>

<!-- Explain that a requirement can range from an abstract need to a detailed specification. The right level depends on its audience and purpose. -->

---

<div class="eyebrow">Two levels · two audiences</div>
<h1>User requirements explain the need; system requirements guide implementation.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><span class="tag">User requirement</span><h2 style="font-size:1.45rem;margin-top:.8rem">Readable by customers</h2><p>High-level statements, natural language, and diagrams describe services and operational constraints in terms customers can understand.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A student can view shuttle routes and request an available seat.</strong></div></div></div>
  <div class="clean-panel"><span class="tag" style="background:var(--mint-soft);color:var(--mint)">System requirement</span><h2 style="font-size:1.45rem;margin-top:.8rem">Detailed enough to build</h2><p>A structured description specifies functions, services, interfaces, and constraints. It may become part of a contract.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>When an authenticated student selects an available trip, the system shall create a reservation and return its status.</strong></div></div></div>
</div>
<p class="small-copy">A bid may need room for competing solutions; an awarded contract needs enough detail for agreement and validation.</p>

<!-- Emphasize audience and purpose rather than assuming that “requirement” means one fixed level of precision. Ask which statement a student could validate and which could guide an API design. -->

---

<div class="eyebrow">Stakeholders</div>
<h1>A stakeholder is anyone with a legitimate interest in the system.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div>
    <div class="study-key"><strong>End users</strong><span>Use the system directly or are affected by its outputs.</span></div>
    <div class="study-key"><strong>Managers & owners</strong><span>Fund, oversee, or are accountable for system outcomes.</span></div>
    <div class="study-key"><strong>Operations</strong><span>Install, maintain, support, and secure the service.</span></div>
    <div class="study-key"><strong>External parties</strong><span>Regulators, partner systems, communities, or other affected groups.</span></div>
  </div>
  <div class="clean-panel"><h3>Mentcare example from the text</h3><p>Patients, doctors, nurses, receptionists, IT staff, ethics managers, healthcare managers, and medical records staff all have relevant concerns.</p><div class="rule"></div><p>The people who pay for a system and the people who use it may differ. Requirements can conflict because their goals differ.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Who is affected when a shuttle booking is cancelled?</strong><p>The student needs a clear update; the driver needs an accurate passenger list; the service manager needs an audit trail; campus IT needs a reliable integration.</p></div></div>

<!-- Use the Mentcare roles to show how broad stakeholder analysis can be. Then ask students to add one stakeholder and one requirement that person might contribute. -->

---

<div class="eyebrow">Requirement types</div>
<h1>Classify what the statement describes.</h1>
<RequirementsFigure kind="classify" title="Three useful requirement categories" subtitle="Select a card to see the distinction" />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>“Only registered students may reserve a seat.”</strong><p>This is a domain rule that implies functional behavior: check eligibility and explain rejection.</p></div></div>

<!-- Clarify that domain requirements come from the application domain and may appear as functional rules or constraints. Categories help analysis; they do not always form isolated boxes. -->

---

<div class="eyebrow">Functional requirements</div>
<h1>Describe a service, response, or computation.</h1>
<div class="two-col" style="margin-top:.8rem;align-items:start">
  <div>
    <div class="clean-panel"><h3>State the observable behavior</h3><p>Say what the system does for an input, event, or situation. A requirement can also state what the system must not do.</p></div>
    <div class="clean-panel" style="margin-top:.8rem"><h3>Match the level of detail</h3><p>A user requirement may state the service broadly. A system requirement describes the service precisely enough to implement and verify.</p></div>
  </div>
  <div class="clean-panel"><div class="eyebrow">Mentcare examples from the text</div><ul><li>A user can search appointment lists for all clinics.</li><li>The system generates a daily patient list for each clinic.</li><li>Each staff member is identified by a unique eight-digit employee number.</li></ul></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Weak: “The app supports bookings.”</strong><p>Stronger: “When a student selects an available trip, the system records one seat reservation and displays its status.” This gives reviewers a specific behavior to discuss.</p></div></div>

<!-- Note that functional requirements depend on the system, its users, and its context. Ask what still needs clarification in the stronger shuttle statement, such as duplicate requests or cancellation. -->

---

<div class="eyebrow">Ambiguity</div>
<h1>One vague word can create two different systems.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="clean-panel"><span class="tag">Mentcare example</span><h2 style="font-size:1.4rem;margin-top:.8rem">“Search the appointment lists for all clinics.”</h2><p><b>User’s interpretation:</b> search across every clinic.</p><p style="margin-top:.55rem"><b>Developer’s interpretation:</b> choose one clinic, then search its list.</p></div>
  <div class="clean-panel"><div class="eyebrow">Resolve it with questions</div><div class="study-key"><strong>Scope</strong><span>Which clinics and which dates are included?</span></div><div class="study-key"><strong>Input</strong><span>Patient name, ID, or both?</span></div><div class="study-key"><strong>Result</strong><span>What should happen when multiple records match?</span></div><div class="study-key"><strong>Access</strong><span>Which users can see the results?</span></div></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Replace “fast search” with an agreed measure.</strong><p>For instance, the team and users could set a response-time target under a defined data size and load. The number is a stakeholder decision, not a universal value.</p></div></div>

<!-- Show how ambiguity creates implementation gaps even when both sides believe they agree. Ask students to rewrite “show nearby stops” as questions that uncover scope. -->

---

<div class="eyebrow">Completeness & consistency</div>
<h1>Look for missing cases and conflicting rules.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><span class="tag">Complete</span><h3 style="margin-top:.8rem">Are all necessary services and situations represented?</h3><p>Consider normal behavior, exceptions, roles, data, and system boundaries.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Seat booking also needs the full-trip case.</strong><p>What does a student see when no seats remain?</p></div></div></div>
  <div class="clean-panel"><span class="tag" style="background:var(--coral-soft);color:var(--coral)">Consistent</span><h3 style="margin-top:.8rem">Do statements contradict each other?</h3><p>Compare policies, users, timing, and ownership across requirements.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>“Students may cancel anytime” conflicts with “cancellations close one hour before departure.”</strong><p>Resolve the policy with the relevant stakeholders.</p></div></div></div>
</div>
<p class="small-copy">For complex systems, perfect completeness and consistency are difficult to achieve. Review them deliberately and keep unresolved questions visible.</p>

<!-- Don’t claim a requirements document can be proven perfectly complete for a complex system. The practical goal is to systematically find omissions and contradictions and resolve the important ones. -->

---

<div class="eyebrow">Non-functional requirements</div>
<h1>Quality constraints can shape the whole system.</h1>
<p class="deck-subtitle">These requirements constrain services or the system as a whole. They can be more critical than an individual feature: if a critical constraint fails, the system may be useless.</p>
<div class="three-col" style="margin-top:1rem">
  <div class="clean-panel"><div class="eyebrow">Product</div><h3>How the delivered system behaves</h3><p>Performance, reliability, availability, usability, robustness, or portability.</p></div>
  <div class="clean-panel"><div class="eyebrow">Organizational</div><h3>How the organization works</h3><p>Required standards, tools, implementation language, or development practices.</p></div>
  <div class="clean-panel"><div class="eyebrow">External</div><h3>What the environment requires</h3><p>Legal, regulatory, ethical, or interoperability constraints.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Mentcare examples from the text</strong><p>Availability during clinic hours is a product requirement; health-authority identity-card authentication is organizational; patient-privacy provisions are external.</p></div></div>

<!-- Explain why quality requirements affect architecture: meeting a performance target may require fewer component communications; security requirements may also imply functional controls. -->

---

<div class="eyebrow">Goals → verifiable requirements</div>
<h1>“Easy to use” expresses intent; a measure makes it checkable.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><span class="tag">Goal</span><h2 style="font-size:1.45rem;margin-top:.8rem">“The system should be easy for medical staff to use.”</h2><p>This tells the team what matters, but different people can judge “easy” differently.</p></div>
  <div class="clean-panel"><span class="tag" style="background:var(--mint-soft);color:var(--mint)">Verifiable example from the text</span><h2 style="font-size:1.25rem;margin-top:.8rem">Training + observed error rate</h2><p>After four hours of training, experienced medical staff can use all functions and average no more than two errors per hour.</p></div>
</div>
<div class="example-box"><div class="example-label">Make it testable</div><div class="example-content"><strong>Name the measure, conditions, and evidence.</strong><p>Speed: response time under stated load. Reliability: time between failures. Usability: training time or observed errors. Availability: proportion of agreed service hours operational.</p></div></div>

<!-- The book’s numerical usability requirement is an example, not a universal target. A verifiable requirement states measurement conditions clearly enough that two reviewers can agree on the result. -->

---

<div class="eyebrow">Requirements engineering is iterative</div>
<h1>Discovery, analysis, specification, and validation loop.</h1>
<RequirementsFigure kind="spiral" title="A spiral view of requirements work" subtitle="The activities are revisited as understanding changes" />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A conversation reveals a late cancellation rule.</strong><p>Classify the rule, negotiate its timing, document it, and review it with students and service staff. The agreed detail may reveal another question.</p></div></div>

<!-- The source lists elicitation, analysis, validation, and management as generic activities; elicitation and analysis include discovery, classification, negotiation, and specification. Explain that teams interleave these activities and repeat them. -->

---

<div class="eyebrow">Requirements elicitation</div>
<h1>Discover the work, the services, and the constraints.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div><p>Engineers work with stakeholders to learn the application domain, existing processes, needed services, performance expectations, hardware limits, and interactions with other systems.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Before designing a booking screen, learn how the shuttle desk handles a full vehicle.</strong><p>The current workaround may reveal a policy, a notification need, or an exception.</p></div></div></div>
  <div class="clean-panel"><h3>Discovery is difficult because…</h3><ul><li>Stakeholders may not know what they want until they see options.</li><li>People use local language developers may not understand.</li><li>Stakeholders may disagree.</li><li>Organizational and political concerns can influence priorities.</li><li>Requirements and stakeholders can change during analysis.</li></ul></div>
</div>

<!-- Emphasize that elicitation is not simply asking “what do you want?” The engineer gathers evidence, checks assumptions, and returns with concrete proposals. -->

---

<div class="eyebrow">Interviewing</div>
<h1>Mix prepared questions with open exploration.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><span class="tag">Closed</span><h3 style="margin-top:.7rem">Ask a focused question</h3><p>“Can students cancel a reservation after boarding closes?”</p><div class="rule"></div><span class="tag" style="background:var(--mint-soft);color:var(--mint)">Open</span><h3 style="margin-top:.7rem">Invite a story</h3><p>“Walk me through the last time a student missed a shuttle.”</p></div>
  <div class="clean-panel"><h3>Interview well</h3><ul><li>Listen without assuming the solution.</li><li>Use a proposal, scenario, or prototype to prompt discussion.</li><li>Probe terms and exceptions that people take for granted.</li><li>Combine open-ended and focused questions.</li></ul><p class="small-copy" style="margin-top:.7rem">Interviews reveal broad work practices, but familiar domain knowledge can be hard for experts to articulate.</p></div>
</div>
<div class="example-box"><div class="example-label">Practice</div><div class="example-content"><strong>Follow “drivers need an accurate passenger list.”</strong><p>Ask when it is generated, who can change it, what happens after a cancellation, and what the driver does when connectivity is lost.</p></div></div>

<!-- Model one follow-up question: “What happens next?” Remind students that questions should uncover rules and real work, not push the interviewee toward a favored design. -->

---

<div class="eyebrow">Ethnography · observe real work</div>
<h1>People’s actual work can differ from the official process.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div><p>Ethnography means spending time observing and analyzing how people work. People do not need to explain every routine; the observer can notice collaboration, interruptions, and adaptations.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Observe a shuttle dispatcher during a disruption.</strong><p>They may coordinate by radio, check a paper list, and use local knowledge to reroute riders—work that an official flowchart omits.</p></div></div></div>
  <div class="clean-panel"><h3>What it reveals</h3><ul><li>Requirements grounded in actual practice.</li><li>Coordination and awareness between people.</li><li>Social and organizational factors that affect the system.</li></ul><div class="rule"></div><p><b>Limit:</b> observation explains existing practice; it may not reveal valuable new features.</p></div>
</div>

<!-- Contrast what people say they do with what an observer sees, without treating either as a complete account. Focused ethnography can pair observation with prototypes that raise specific questions. -->

---

<div class="eyebrow">Stories & scenarios</div>
<h1>Concrete situations help stakeholders reason about requirements.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="clean-panel"><h3>A useful scenario includes</h3><div class="study-key"><strong>Start</strong><span>Initial situation and assumptions.</span></div><div class="study-key"><strong>Normal flow</strong><span>Typical events and system response.</span></div><div class="study-key"><strong>Exceptions</strong><span>What can go wrong and how people respond.</span></div><div class="study-key"><strong>Concurrent work</strong><span>Other activity happening at the same time.</span></div><div class="study-key"><strong>Finish</strong><span>System state when the situation ends.</span></div></div>
  <div class="clean-panel"><span class="tag">Shuttle scenario</span><h3 style="margin-top:.8rem">Reserve one seat</h3><p>A signed-in student chooses a trip. The system checks availability and eligibility, confirms the reservation, and updates the passenger list.</p><p style="margin-top:.6rem"><b>Exceptions:</b> full trip, registration not confirmed, duplicate request, or service unavailable.</p></div>
</div>
<div class="example-box"><div class="example-label">Why scenarios?</div><div class="example-content"><strong>Stakeholders can relate to a specific situation.</strong><p>They can correct assumptions, identify missing steps, and propose exceptions that abstract statements hide.</p></div></div>

<!-- Walk students through the normal flow, then ask them to add an exception and state the resulting system state. Mention that use cases structure actors and interactions; a set should cover possible interactions. -->

---

<div class="eyebrow">From discovery to specification</div>
<h1>Write for the reader and the decision being made.</h1>
<div class="three-col" style="margin-top:1rem">
  <div class="clean-panel"><div class="eyebrow">Natural language</div><h3>Readable sentences</h3><p>Expressive and familiar to users; can become ambiguous or combine several requirements.</p></div>
  <div class="clean-panel"><div class="eyebrow">Structured form</div><h3>Consistent fields</h3><p>Use a template for function, inputs, outputs, action, preconditions, postconditions, and side effects.</p></div>
  <div class="clean-panel"><div class="eyebrow">Models & tables</div><h3>Show relationships or cases</h3><p>Use diagrams for actors and interactions; tables clarify alternative conditions and outcomes.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Requirement record: Shuttle booking</strong><p><b>Function:</b> reserve a seat. <b>Input:</b> student ID and trip ID. <b>Output:</b> reservation status. <b>Precondition:</b> student is signed in. <b>Postcondition:</b> seat is reserved or a reason is returned. <b>Side effect:</b> passenger list is updated.</p></div></div>

<!-- Structured specifications are useful when a domain has well-defined rules, especially embedded control, but may feel too rigid for business systems. Different notations serve different readers. -->

---

<div class="eyebrow">Write requirements clearly</div>
<h1>Make each statement precise and reviewable.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="clean-panel"><h3>Good writing habits</h3><ul><li>Use a standard format.</li><li>Keep one requirement per sentence.</li><li>Use terms consistently; define domain language.</li><li>Use <b>shall</b> for mandatory and <b>should</b> for desirable requirements when that convention is adopted.</li><li>Explain why the requirement is needed.</li></ul></div>
  <div class="clean-panel"><h3>Common natural-language problems</h3><div class="study-key"><strong>Unclear</strong><span>“The service should respond quickly.”</span></div><div class="study-key"><strong>Confused</strong><span>A feature and a quality constraint are mixed together.</span></div><div class="study-key"><strong>Amalgamated</strong><span>One sentence combines separate behaviors that need separate tests.</span></div><div class="study-key"><strong>Jargon-heavy</strong><span>Readers do not share the writer’s technical vocabulary.</span></div></div>
</div>
<div class="example-box"><div class="example-label">Rewrite</div><div class="example-content"><strong>“The app shall be simple and quickly show trips and let students book.”</strong><p>Separate into a route-search service, a booking service, and a measurable response-time requirement with agreed test conditions.</p></div></div>

<!-- Point out the combination of search, booking, simplicity, and speed in the weak statement. Ask students which stakeholder should agree on the response-time target. -->

---

<div class="eyebrow">Requirements & design</div>
<h1>Requirements say what; design says how—with some overlap.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><span class="tag">Requirement</span><h3 style="margin-top:.8rem">Needed service or constraint</h3><p>“Reservation status must reach the driver’s passenger list before departure.”</p></div>
  <div class="clean-panel"><span class="tag" style="background:var(--violet-soft,#f1edff);color:var(--violet)">Design decision</span><h3 style="margin-top:.8rem">How the system will meet it</h3><p>Choose a synchronization mechanism, architecture, and recovery behavior.</p></div>
</div>
<div class="example-box"><div class="example-label">Overlap</div><div class="example-content"><strong>Some constraints influence the architecture.</strong><p>Interoperability, safety, regulatory, or performance requirements may constrain design. Keep the need explicit and record the design choice separately where possible.</p></div></div>

<!-- Requirements and design cannot always be separated cleanly. The system’s environment and quality constraints can force architectural decisions; distinguish the stakeholder need from the chosen solution when that helps future change. -->

---

<div class="eyebrow">The requirements document</div>
<h1>A shared statement of what developers must deliver.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="clean-panel"><h3>It should help customers and developers.</h3><p>Include user requirements and a more detailed system requirements specification. Explain what the system should do; avoid turning the document into a design manual.</p><div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A stable reference for review, implementation, and acceptance.</strong><p>Organize it so readers can find a requirement, its rationale, and the evidence used to verify it.</p></div></div></div>
  <div class="clean-panel"><h3>A useful structure may include</h3><ul><li>Preface, version history, and introduction.</li><li>Glossary and user requirements.</li><li>System architecture overview and detailed requirements.</li><li>System models, assumptions, and anticipated evolution.</li><li>Appendices and indexes.</li></ul><p class="small-copy" style="margin-top:.6rem">The level of detail depends on system risk, contract needs, and development approach.</p></div>
</div>

<!-- Make clear that a requirements document is not always one fixed template. Incremental projects may document less detail up front; large systems engineering projects may use standards and fuller specifications. -->

---

<div class="eyebrow">Requirements validation</div>
<h1>Check that the requirements describe the system people need.</h1>
<RequirementsFigure kind="validate" title="Five validation questions" subtitle="Select a question to see what reviewers ask" />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>“The app will show nearby shuttles.”</strong><p>Valid: do riders need this? Complete: does “nearby” include walking distance? Realistic: is location data available? Verifiable: what measurement or test proves it?</p></div></div>

<!-- Define each criterion carefully. The source emphasizes that late requirements errors are expensive; use this as motivation for early review, not as a guaranteed cost ratio. -->

---

<div class="eyebrow">Validation techniques</div>
<h1>Use reviews, prototypes, and tests as evidence.</h1>
<div class="three-col" style="margin-top:1rem">
  <div class="clean-panel"><div class="eyebrow">Requirements review</div><h3>Read together</h3><p>Customer and contractor staff examine requirements systematically; reviews can be formal or informal.</p></div>
  <div class="clean-panel"><div class="eyebrow">Prototype</div><h3>Make an idea tangible</h3><p>An executable model helps stakeholders discover whether a proposed interaction matches their needs.</p></div>
  <div class="clean-panel"><div class="eyebrow">Test-case generation</div><h3>Ask how to prove it</h3><p>Draft a test for each requirement. If no test can be described, clarify the requirement.</p></div>
</div>
<div class="example-box"><div class="example-label">Review checklist</div><div class="example-content"><strong>Ask about verifiability, comprehensibility, traceability, and adaptability.</strong><p>Can we test it? Do readers understand it? Is its origin known? Can we change it without an unexpectedly large impact?</p></div></div>

<!-- Encourage regular reviews while requirements are being formulated, with both client and contractor participation. Clear communication catches misunderstandings before they are embedded in the system. -->

---

<div class="eyebrow">Requirements change</div>
<h1>Change is normal in business and technical environments.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="clean-panel"><h3>Why requirements change</h3><ul><li>New hardware or partner systems appear.</li><li>Business priorities and budgets shift.</li><li>Law, regulation, or policy changes.</li><li>Users gain experience and refine needs.</li><li>Different user groups need competing things.</li></ul></div>
  <div class="clean-panel"><span class="tag">Running example</span><h3 style="margin-top:.8rem">A new campus mobility policy</h3><p>Bookings must now be accessible to students with an accommodation plan. This may change eligibility, data access, user workflow, security, tests, and driver instructions.</p><div class="rule"></div><p class="small-copy">Customer constraints and end-user needs may differ; the final requirements may represent a negotiated compromise.</p></div>
</div>

<!-- Describe change as a normal consequence of learning and environment shifts. Large systems serve diverse user communities, so requirements often balance conflicting priorities. -->

---

<div class="eyebrow">Requirements management</div>
<h1>Keep requirements identifiable and connected.</h1>
<RequirementsFigure kind="change" title="A controlled change process" subtitle="Trace dependencies before deciding" />
<div class="example-box"><div class="example-label">Traceability</div><div class="example-content"><strong>Link a requirement to its source, related requirements, design, implementation, and tests.</strong><p>If eligibility rules change, the team can find every affected workflow and check that the updated system still enforces the policy.</p></div></div>

<!-- Explain requirements identification, change control, traceability policy, and tool support. A spreadsheet may be enough for a small project; complex systems may require specialist tooling. -->

---

<div class="eyebrow">Change request · worked example</div>
<h1>Estimate the impact before accepting the change.</h1>
<div class="three-col" style="margin-top:1rem">
  <div class="clean-panel"><div class="eyebrow">1 · Analyze</div><h3>Clarify the proposal</h3><p>What problem is being solved? Who requested it? What exactly should change?</p></div>
  <div class="clean-panel"><div class="eyebrow">2 · Assess</div><h3>Follow the links</h3><p>Identify affected requirements, interfaces, data, code, tests, cost, and schedule.</p></div>
  <div class="clean-panel"><div class="eyebrow">3 · Decide & implement</div><h3>Record the outcome</h3><p>Accept, defer, or reject. If accepted, update the specification and system, then verify.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>“Let riders cancel a reservation from the app.”</strong><p>Check cancellation policy, passenger lists, notifications, duplicate actions, data retention, interface design, and tests before estimating the work.</p></div></div>

<!-- Describe the three stages in the source: problem analysis and change specification; impact analysis and costing; implementation in requirements and system. Ask which links would matter for the cancellation example. -->

---

<div class="eyebrow">Exam-ready summary</div>
<h1>Remember the chain: discover → specify → validate → manage.</h1>
<div class="two-col" style="margin-top:.8rem;align-items:start">
  <div>
    <div class="study-key"><strong>Functional</strong><span>Services or behavior.</span></div>
    <div class="study-key"><strong>Non-functional</strong><span>Quality or process constraints; may shape architecture.</span></div>
    <div class="study-key"><strong>Elicitation</strong><span>Gather and analyze needs with stakeholders and domain evidence.</span></div>
    <div class="study-key"><strong>Specification</strong><span>Record user and system requirements for their readers.</span></div>
  </div>
  <div>
    <div class="study-key"><strong>Validation</strong><span>Check validity, consistency, completeness, realism, verifiability.</span></div>
    <div class="study-key"><strong>Management</strong><span>Identify requirements, trace links, assess and control change.</span></div>
    <div class="study-key"><strong>Stakeholder</strong><span>Anyone affected by the system with a legitimate interest.</span></div>
    <div class="study-key"><strong>Scenario</strong><span>A concrete use situation with normal and exceptional paths.</span></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Study move</div><div class="example-content"><strong>For any requirement, ask four questions.</strong><p>Who needs it? What type is it? How could we verify it? What else would change if it changed?</p></div></div>

<!-- Invite students to use the final four questions when studying. They force a connection between definitions, examples, tests, and change impact. -->
