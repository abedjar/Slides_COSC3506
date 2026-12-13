---
theme: ../../theme
layout: cover
title: Software processes · Chapter 2
info: COSC 3506 · Software Engineering
transition: fade
---

<div class="cover-scene">
  <div class="cover-copy">
    <div class="eyebrow">COSC 3506 · CHAPTER 02 · STUDY EDITION</div>
    <div class="cover-title">Software processes</div>
    <div class="cover-sub">How teams specify, build, validate, and evolve useful systems.</div>
    <div style="margin-top:2rem;color:#737782;font-size:.9rem">Models · Activities · Change · Improvement</div>
  </div>
  <div class="orbit" aria-hidden="true"><div class="orbit-node one">Specify</div><div class="orbit-node two">Validate</div><div class="orbit-node three">Develop</div><div class="orbit-node four">Evolve</div></div>
</div>

<!-- Introduce the chapter as a study guide as well as a lecture. The next slides expand the source concepts and use the shuttle booking system as a shared example. Core concepts are reorganized from Ian Sommerville, Software Engineering, 10th ed., Chapter 2. -->

---

<div class="eyebrow">Chapter 2 · learning goals</div>
<h1>By the end, you should be able to explain…</h1>
<div class="two-col" style="margin-top:1.2rem;align-items:start">
  <div>
    <div class="study-key"><strong>Process model</strong><span>An abstract view of how development activities are organized.</span></div>
    <div class="study-key"><strong>Process activity</strong><span>Specification, design and implementation, validation, or evolution.</span></div>
    <div class="study-key"><strong>Change strategy</strong><span>How a team anticipates change or reduces the cost of rework.</span></div>
  </div>
  <div>
    <div class="study-key"><strong>Model trade-offs</strong><span>When waterfall, incremental development, or reuse may fit.</span></div>
    <div class="study-key"><strong>Testing evidence</strong><span>How component, integration, system, and customer tests differ.</span></div>
    <div class="study-key"><strong>Improvement cycle</strong><span>Measure a process, analyze it, make a change, and measure again.</span></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>One system will connect the chapter</strong><p>A campus shuttle app lets students find routes and reserve seats. We will use it to compare process choices, requirements, tests, and change.</p></div></div>

<!-- Give students a short preview of the assessment language: define a term, compare models, then apply it to a concrete system. -->

---

<div class="eyebrow">Running example · campus shuttle app</div>
<h1>The policy changes after the team starts building.</h1>
<div class="two-col" style="margin-top:1.2rem;align-items:start">
  <div>
    <p style="font-size:1.04rem;line-height:1.5">The university wants an app for shuttle routes and seat reservations. The team has started designing the booking flow.</p>
    <div class="example-box"><div class="example-label">New rule</div><div class="example-content"><strong>Only registered students may reserve seats.</strong><p>The team must check registration, explain why a booking is rejected, and protect the reservation service.</p></div></div>
  </div>
  <div class="clean-panel">
    <h3>What does the team need to decide?</h3>
    <p>Is the requirement clear? Which design decisions depend on it? What should be built first? How will the team prove the rule works?</p>
    <div class="rule"></div>
    <p><strong>These are process questions.</strong> A process organizes the work and the evidence used to make decisions.</p>
  </div>
</div>

<!-- Ask for one detail that “registered” could mean. Surface that a process creates a place to discover ambiguity before it becomes an expensive defect. -->

---

<div class="eyebrow">Software process · definition</div>
<h1>A software process organizes the work that produces a system.</h1>
<p class="deck-subtitle">A process is a structured set of activities required to develop software. A process model is an abstract representation of that process from a particular viewpoint.</p>
<div class="three-col" style="margin-top:1.35rem">
  <div class="clean-panel"><div class="eyebrow">Specify</div><h3>Decide what is needed</h3><p>Describe the system’s services and the constraints on operation and development.</p></div>
  <div class="clean-panel"><div class="eyebrow">Develop</div><h3>Design and implement</h3><p>Choose a system structure and turn it into an executable system.</p></div>
  <div class="clean-panel"><div class="eyebrow">Validate</div><h3>Check the result</h3><p>Show that the system conforms to its specification and meets user needs.</p></div>
</div>
<div class="clean-panel" style="margin-top:.85rem"><div class="eyebrow">Evolve</div><h3>Keep the system useful</h3><p>Change existing software as business circumstances, platforms, and customer requirements change.</p></div>

<!-- Distinguish a process model from a detailed method. A model shows a selected view of the work; a team’s actual process also includes people, products, decisions, and constraints. -->

---

<div class="eyebrow">The four basic activities</div>
<h1>Development, validation, and evolution influence each other.</h1>
<ProcessFigure kind="evolution" title="A simple view of ongoing software work" subtitle="Feedback from use can change the next specification." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Route data looks correct in the test environment but fails on campus.</strong><p>Validation reveals an issue; the team may revise a requirement, redesign the data import, implement a fix, and test again.</p></div></div>

<!-- Point out that the diagram is a simple view, not a universal order. Ask students which activity a requirements review belongs to, and whether development can continue while requirements are clarified. -->

---

<div class="eyebrow">Describing a process</div>
<h1>Steps alone do not explain how a process works.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div>
    <div class="study-key"><strong>Activities</strong><span>Actions such as specifying data, designing an interface, or testing a component.</span></div>
    <div class="study-key"><strong>Products</strong><span>Outcomes such as requirements, code, test results, or a release.</span></div>
    <div class="study-key"><strong>Roles</strong><span>Responsibilities held by the people involved in the work.</span></div>
    <div class="study-key"><strong>Conditions</strong><span>What must be true before an activity starts or after a product is accepted.</span></div>
  </div>
  <div>
    <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Reserve a shuttle seat</strong><p><b>Activity:</b> check eligibility. <b>Product:</b> booking decision. <b>Role:</b> booking service. <b>Precondition:</b> student is signed in. <b>Postcondition:</b> a seat is held or a clear reason is returned.</p></div></div>
    <p class="small-copy">A process description is useful when the team can tell who does what, what is produced, and how completion is checked.</p>
  </div>
</div>

<!-- Use this slide to reinforce the four terms from the text. Ask students to name the product and postcondition for a payment activity. -->

---

<div class="eyebrow">Choosing a process model</div>
<h1>Plan-driven and agile processes make different trade-offs.</h1>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:2.2rem;margin-top:1.2rem">
  <div class="clean-panel"><span class="tag">Plan-driven</span><h2 style="font-size:1.45rem;margin-top:.8rem">Plan activities in advance.</h2><p>Progress is measured against a plan. Explicit stages and documentation help coordinate large teams, multiple sites, contracts, and work with stable requirements.</p><p class="small-copy"><b>Risk:</b> adapting the plan can be difficult once many decisions depend on it.</p></div>
  <div class="clean-panel"><span class="tag" style="background:var(--mint-soft);color:var(--mint)">Agile</span><h2 style="font-size:1.45rem;margin-top:.8rem">Plan in short increments.</h2><p>Frequent feedback helps the team change its plan as requirements become clearer. Working software is delivered in small, useful increments.</p><p class="small-copy"><b>Risk:</b> progress and system structure can be hard to see without deliberate practices.</p></div>
</div>
<div style="height:2px;background:linear-gradient(90deg,var(--blue),#a9b2c8,var(--mint));margin:1.5rem 0 .7rem;position:relative"><span style="position:absolute;width:1rem;height:1rem;border-radius:50%;background:#fff;border:3px solid var(--blue);left:48%;top:-.42rem"></span></div>
<p class="small-copy">Most practical processes combine both. There is no universally correct process: fit the approach to requirements, risks, team, customer access, and coordination needs.</p>

<!-- “Agile” is not “no planning.” Ask which controls remain valuable in an agile project, and what plan-driven practices are still useful when requirements change. -->

---

<div class="eyebrow">Process model 1 · waterfall</div>
<h1>Waterfall separates development into distinct phases.</h1>
<ProcessFigure kind="waterfall" title="Waterfall phases" subtitle="A phase is normally completed before the next one begins." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Shuttle infrastructure across several campuses</strong><p>Stable requirements and many teams may benefit from agreed system interfaces and a shared plan before implementation begins.</p></div></div>

<!-- Click through the stages and ask which deliverable should be reviewed at each boundary. The model helps coordinate work, but phase completion does not prove the requirement is correct. -->

---

<div class="eyebrow">Waterfall · strengths and limits</div>
<h1>The main drawback is the cost of late change.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div class="clean-panel"><div class="eyebrow">Useful when</div><h3>Requirements are well understood.</h3><p>Changes are expected to be limited. Separate phases and documented outputs can support planning, reviews, and coordination across sites.</p><p class="small-copy">This is why plan-driven approaches remain useful in some large systems engineering projects.</p></div>
  <div class="clean-panel"><div class="eyebrow">Difficult when</div><h3>Requirements change during development.</h3><p>Work may need to return to an earlier phase. Inflexible phase boundaries make it harder to incorporate new customer needs.</p><p class="small-copy">Few business systems have perfectly stable requirements.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>The eligibility rule arrives after the booking design is approved.</strong><p>The team may need to revise the requirements, change the design, update code, and repeat tests. The cost includes all of that rework—not only the new code.</p></div></div>

<!-- Clarify: the problem is not that teams must never use stages. The problem is assuming earlier decisions will remain valid when the team has not tested important assumptions. -->

---

<div class="eyebrow">Process model 2 · incremental development</div>
<h1>Build and evaluate the system in small increments.</h1>
<ProcessFigure kind="incremental" title="An incremental development loop" subtitle="Specification, development, and validation overlap across increments." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Increment 1: show routes and departure times.</strong><p>Validate the route information with students, then use what they learn to shape the next increment, such as seat reservation.</p></div></div>

<!-- Emphasize that an increment is a usable, integrated part of the intended product. The work still includes specification, design, implementation, and validation; those activities are repeated on a smaller scope. -->

---

<div class="eyebrow">Incremental development · trade-offs</div>
<h1>Feedback arrives sooner; system structure needs attention.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div>
    <div class="clean-panel"><div class="eyebrow" style="color:var(--mint)">Benefits</div><h3>Changing requirements cost less to accommodate.</h3><p>Less analysis and documentation must be redone. Customers can comment on demonstrations, and useful software can reach them earlier.</p></div>
    <div class="clean-panel" style="margin-top:.9rem"><h3>Value arrives sooner.</h3><p>Customers can use early functionality before the entire system is complete.</p></div>
  </div>
  <div>
    <div class="clean-panel"><div class="eyebrow" style="color:var(--coral)">Problems</div><h3>Progress may be less visible.</h3><p>Managers still need regular evidence of progress. Detailed documents for every fast-changing version may not be cost-effective.</p></div>
    <div class="clean-panel" style="margin-top:.9rem"><h3>Structure can degrade.</h3><p>Without refactoring, changes can corrupt the architecture and make later changes harder and more expensive.</p></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Keep the booking code easy to change.</strong><p>Refactor shared eligibility rules into a clear component instead of duplicating them across screens and services.</p></div></div>

<!-- Explain refactoring as improving internal structure without changing externally visible behavior. Ask how a manager could see progress without demanding a large document for every increment. -->

---

<div class="eyebrow">Process model 3 · reuse and configuration</div>
<h1>Some systems are assembled from existing software.</h1>
<ProcessFigure kind="reuse" title="Reuse-oriented software engineering" subtitle="Discovery and evaluation lead to configuration, adaptation, and integration." />
<p class="small-copy">Reusable elements include configurable applications, collections of framework components, and web services available for remote use.</p>

<!-- The source chapter calls configurable commercial systems COTS. Define the abbreviation if it comes up: commercial off-the-shelf. The key process work is evaluating fit and integrating reused software safely. -->

---

<div class="eyebrow">Reuse · a concrete example</div>
<h1>Reuse shifts effort from coding to fit and integration.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div>
    <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Use campus identity to check student registration.</strong><p>The shuttle app may call an existing identity service instead of creating a new account system.</p></div></div>
  </div>
  <div class="clean-panel">
    <div class="eyebrow">Advantages</div><h3>Lower cost and risk</h3><p>Less software is developed from scratch.</p>
    <div class="rule"></div>
    <h3>Earlier delivery</h3><p>A reused service or application can provide needed functions sooner.</p>
    <div class="rule"></div>
    <div class="eyebrow" style="color:var(--coral)">Trade-offs</div><p>Requirements may need to be compromised. The team has less control over a reused component’s evolution.</p>
  </div>
</div>
<div class="note-prompt" style="margin-top:.8rem">Reuse is not free: evaluate behavior, quality, compatibility, ownership, and future support.</div>

<!-- Ask students which requirement should not be compromised in this example. A trusted source of registration status may be reused, while the user-facing booking policy remains the university’s responsibility. -->

---

<div class="eyebrow">Compare the three general models</div>
<h1>Model choice depends on the project’s constraints.</h1>
<table style="width:100%;border-collapse:collapse;margin-top:1.2rem;font-size:.82rem;line-height:1.38">
  <thead><tr style="border-bottom:1px solid var(--line);text-align:left"><th style="padding:.65rem">Model</th><th style="padding:.65rem">Work pattern</th><th style="padding:.65rem">Strength</th><th style="padding:.65rem">Main concern</th></tr></thead>
  <tbody>
    <tr style="border-bottom:1px solid var(--line)"><td style="padding:.72rem"><b>Waterfall</b></td><td style="padding:.72rem">Separate, ordered phases</td><td style="padding:.72rem">Visible plan and clear phase outputs</td><td style="padding:.72rem">Late changes can cause extensive rework</td></tr>
    <tr style="border-bottom:1px solid var(--line)"><td style="padding:.72rem"><b>Incremental</b></td><td style="padding:.72rem">Repeated small build and feedback cycles</td><td style="padding:.72rem">Earlier feedback and useful delivery</td><td style="padding:.72rem">Progress visibility and architecture need care</td></tr>
    <tr style="border-bottom:1px solid var(--line)"><td style="padding:.72rem"><b>Reuse-oriented</b></td><td style="padding:.72rem">Discover, configure, adapt, integrate</td><td style="padding:.72rem">Less development from scratch</td><td style="padding:.72rem">Fit, compromises, and external control</td></tr>
  </tbody>
</table>
<div class="example-box"><div class="example-label">Exam cue</div><div class="example-content"><strong>Do not answer “agile is always best.”</strong><p>Name the project condition, the benefit of the model, and the trade-off it creates.</p></div></div>

<!-- Have students compare one model by naming both the fit condition and the risk. -->

---

<div class="eyebrow">02 · Process activities</div>
<h1>Real projects interleave technical and team activities.</h1>
<div class="four-activities" style="display:grid;grid-template-columns:repeat(4,1fr);gap:.8rem;margin-top:1rem">
  <div class="clean-panel"><div class="eyebrow">01</div><h3>Specification</h3><p>Establish required services and constraints.</p></div>
  <div class="clean-panel"><div class="eyebrow">02</div><h3>Development</h3><p>Design the system and implement it.</p></div>
  <div class="clean-panel"><div class="eyebrow">03</div><h3>Validation</h3><p>Check conformance and user needs.</p></div>
  <div class="clean-panel"><div class="eyebrow">04</div><h3>Evolution</h3><p>Change the system as needs change.</p></div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A failed test can send work back to specification.</strong><p>If students misunderstand “available seat,” the team may need to clarify the requirement before changing code.</p></div></div>
<p class="small-copy">A waterfall model tends to organize these activities in sequence. Incremental development interleaves them within each increment.</p>

<!-- Reinforce the sequence-versus-interleaving distinction. Ask students to locate customer feedback in each model. -->

---

<div class="eyebrow">Requirements engineering · specification</div>
<h1>Requirements turn stakeholder needs into a testable agreement.</h1>
<ProcessFigure kind="requirements" title="Requirements engineering process" subtitle="Elicitation, analysis, specification, and validation inform each other." />
<div class="study-key"><strong>Requirement</strong><span>A statement of a required service or a constraint on system operation or development.</span></div>
<div class="study-key"><strong>Validation question</strong><span>Do the requirements describe the system users actually need?</span></div>

<!-- Explain that requirements work is iterative. A validation review may discover a conflict, missing case, or misunderstanding and send the team back to analysis or elicitation. -->

---

<div class="eyebrow">Requirements · shuttle booking example</div>
<h1>Make a policy specific enough to implement and test.</h1>
<div class="two-col" style="margin-top:.8rem;align-items:start">
  <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Requirement: only a registered student may reserve a seat.</strong><p>When a signed-in student selects an available trip, the system checks current registration status before confirming the reservation.</p><p class="example-takeaway">If registration is inactive, the system rejects the request and explains why.</p></div></div>
  <div class="clean-panel">
    <div class="eyebrow">Questions to resolve</div>
    <p>What does “current” mean? What happens if the identity service is unavailable? Can a student hold more than one seat? What information should a rejection message reveal?</p>
    <div class="rule"></div>
    <div class="eyebrow">Validation evidence</div><p>Review scenarios with the registrar and students; check normal, rejected, and service-failure cases.</p>
  </div>
</div>

<!-- Let students distinguish a functional requirement from an operational constraint. Invite them to make the requirement more precise without hard-coding an unsupported policy. -->

---

<div class="eyebrow">Software design and implementation</div>
<h1>Design decisions connect the specification to executable software.</h1>
<ProcessFigure kind="design" title="A general model of the design process" subtitle="Architecture, data, interfaces, and components all contribute to implementation." />

<!-- Use the four design categories from the chapter. Design and implementation are closely related and may be interleaved as technical constraints become visible. -->

---

<div class="eyebrow">Design · apply the model</div>
<h1>Decide where each responsibility belongs.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div>
    <div class="study-key"><strong>Architecture</strong><span>Identify the app, booking service, identity provider, and route-data source.</span></div>
    <div class="study-key"><strong>Database</strong><span>Represent trips, available seats, users, and reservations.</span></div>
    <div class="study-key"><strong>Interfaces</strong><span>Define how the app asks the service to reserve a seat and receives a result.</span></div>
    <div class="study-key"><strong>Components</strong><span>Reuse or design modules that implement each responsibility.</span></div>
  </div>
  <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Enforce eligibility in the booking service.</strong><p>A screen-only check can be bypassed by another client. A service-side check protects every request path.</p><p class="example-takeaway">A design boundary can improve security and testability.</p></div></div>
</div>

<!-- Ask students which part should own the eligibility decision. Point out that interface design includes human-facing screens and interfaces between software components. -->

---

<div class="eyebrow">Implementation</div>
<h1>Implementation turns a design into an executable system.</h1>
<div class="two-col" style="margin-top:1rem;align-items:start">
  <div>
    <div class="clean-panel"><h3>Program or configure</h3><p>Software may be implemented by writing programs or configuring an existing application system.</p></div>
    <div class="clean-panel" style="margin-top:.9rem"><h3>Design and code together</h3><p>For many systems, implementation exposes design constraints, so the two activities overlap.</p></div>
  </div>
  <div>
    <div class="clean-panel"><h3>Programming is individual work</h3><p>There is no single standard programming process. Teams still need shared conventions and review practices.</p></div>
    <div class="clean-panel" style="margin-top:.9rem"><h3>Debugging finds and fixes faults</h3><p>A fault is a defect in the software. Debugging locates its cause and corrects it.</p></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A booking request creates two reservations for one seat.</strong><p>Reproduce the case, inspect the concurrent requests, fix the cause, and add a regression test so the fault does not return.</p></div></div>

<!-- Distinguish testing, debugging, and fixing: a test reveals an observed failure; debugging investigates its cause; a code change attempts to remove the fault. -->

---

<div class="eyebrow">Validation · levels of testing</div>
<h1>Test components, their integration, and the whole system.</h1>
<ProcessFigure kind="testing" title="Stages of testing" subtitle="Customer tests use realistic workflows and data to check user needs." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Seat reservation checks</strong><p>Component: eligibility rule returns the right decision. Integration: booking service communicates with identity. System: a student completes a reservation. Customer: students try realistic trips and data.</p></div></div>

<!-- Ask why a system test cannot replace a component test. Component tests isolate faults; system tests cover interactions and emergent behavior; customer tests check the system in the customer’s context. -->

---

<div class="eyebrow">Verification and validation · V-model</div>
<h1>Plan test evidence while making design decisions.</h1>
<ProcessFigure kind="vmodel" title="V-model: pair each development level with a test level" subtitle="Each test checks a decision made during development." />
<div class="study-key"><strong>Verification</strong><span>Does the system conform to its specification?</span></div>
<div class="study-key"><strong>Validation</strong><span>Does the system meet the customer’s real needs?</span></div>

<!-- Trace one pair at a time: user needs ↔ acceptance tests; system requirements ↔ system tests; architecture ↔ integration tests; component design ↔ unit tests. Code appears at the bottom of the V. The model is a planning aid, not a claim that every project must wait to test. -->

---

<div class="eyebrow">Software evolution</div>
<h1>Software must change to remain useful.</h1>
<ProcessFigure kind="evolution" title="System evolution" subtitle="Operation reveals new needs that feed back into specification and development." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>The university changes shuttle routes each semester.</strong><p>The route-data feed and the app may need updates. The old boundary between “development” and “maintenance” matters less when teams continually change running systems.</p></div></div>

<!-- Connect evolution to the earlier four activities. It is not merely fixing old code: new business conditions and technology can change system requirements. -->

---

<div class="eyebrow">Coping with change</div>
<h1>Change creates rework as well as new implementation work.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div>
    <div class="study-key"><strong>Business change</strong><span>Creates new or changed requirements.</span></div>
    <div class="study-key"><strong>Technology change</strong><span>Opens new ways to improve an implementation.</span></div>
    <div class="study-key"><strong>Platform change</strong><span>Can require application changes so software keeps running.</span></div>
  </div>
  <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>A new privacy policy limits what booking data may be stored.</strong><p>The team may re-analyze requirements, redesign data storage, implement changes, migrate existing records, and repeat validation.</p></div></div>
</div>
<div class="clean-panel" style="margin-top:.7rem"><h3>Two ways to reduce the cost of rework</h3><p><b>Anticipate change:</b> run activities that reveal likely changes early. <b>Tolerate change:</b> organize work so some changes can be absorbed at lower cost, often through incremental development.</p></div>

<!-- Ask whether a prototype or a modular architecture anticipates change, tolerates change, or can do both. The distinction is about why the activity is used. -->

---

<div class="eyebrow">Prototyping</div>
<h1>Build a quick version to answer a specific question.</h1>
<ProcessFigure kind="prototype" title="Prototype development" subtitle="A prototype explores uncertain requirements or design choices through feedback." />
<div class="study-key"><strong>Requirements</strong><span>Support elicitation and validation by making ideas easier to discuss.</span></div>
<div class="study-key"><strong>Design</strong><span>Explore alternatives, especially for a user interface or an uncertain technical choice.</span></div>
<div class="study-key"><strong>Testing</strong><span>Run back-to-back tests against a reference implementation or expected behavior.</span></div>

<!-- A prototype is an initial version used to demonstrate concepts or try design options. Its value is the evidence it generates, not how close it looks to a finished product. -->

---

<div class="eyebrow">Prototyping · good boundaries</div>
<h1>Prototype the uncertain part, then decide what survives.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div>
    <div class="clean-panel"><div class="eyebrow">Focus</div><h3>Work on what is not understood.</h3><p>Test the confusing booking flow or an uncertain route-data interface before committing to the full design.</p></div>
    <div class="clean-panel" style="margin-top:.9rem"><div class="eyebrow">Limit</div><h3>Some qualities may be missing.</h3><p>A quick prototype may omit error recovery, reliability, security, documentation, and normal quality controls.</p></div>
  </div>
  <div>
    <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Prototype the reservation screen with students.</strong><p>Observe whether students understand seat availability and eligibility messages.</p><p class="example-takeaway">The prototype can guide interface design; it does not prove the production service is secure.</p></div></div>
    <p class="small-copy"><b>Throw it away</b> when the code was built only to learn and cannot meet product requirements. Reuse it only after assessing structure, quality, and maintainability.</p>
  </div>
</div>

<!-- The source text recommends discarding prototypes because they are often undocumented, structurally degraded, and unable to meet non-functional requirements. Keep the rule practical rather than absolute: evaluate before reusing. -->

---

<div class="eyebrow">Incremental delivery</div>
<h1>Deliver useful functionality in a sequence of releases.</h1>
<ProcessFigure kind="delivery" title="Incremental delivery" subtitle="Prioritize requirements; each release adds functionality that customers can use." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Release 1: route lookup. Release 2: seat reservation.</strong><p>Students can use route information while the team refines booking requirements and prepares the next release.</p></div></div>

<!-- Requirements for the increment being developed are normally stabilized while later increments can continue to evolve. Ask whether releasing a partial system makes sense when it is replacing a complete existing service. -->

---

<div class="eyebrow">Incremental development vs delivery</div>
<h1>Evaluation can happen before or after a release.</h1>
<div style="display:grid;grid-template-columns:1fr auto 1fr;gap:1.2rem;align-items:center;margin-top:1.2rem">
  <div class="clean-panel"><div class="eyebrow">Incremental development</div><h2 style="font-size:1.35rem">Build → evaluate → continue</h2><p>Develop each increment and evaluate it before proceeding. A user or customer proxy may provide feedback.</p></div>
  <div style="font-size:1.7rem;color:var(--blue)">→</div>
  <div class="clean-panel"><div class="eyebrow">Incremental delivery</div><h2 style="font-size:1.35rem">Release → use → learn</h2><p>Deploy an increment so end users can use it. Feedback is more realistic, but a partial replacement may have too little functionality.</p></div>
</div>
<div class="clean-panel" style="margin-top:.8rem"><div class="eyebrow">Advantages</div><p>Customers receive value earlier; early increments help elicit later requirements; overall failure risk can be lower; high-priority services receive substantial testing.</p></div>
<div class="clean-panel" style="margin-top:.8rem"><div class="eyebrow" style="color:var(--coral)">Challenges</div><p>Shared facilities may be hard to identify before detailed requirements are known. Some organizations also require a complete specification as part of procurement.</p></div>

<!-- Use the two phrases precisely: development is incremental construction and evaluation; delivery puts an increment into use by end users. -->

---

<div class="eyebrow">Process improvement</div>
<h1>Improve a process by measuring, analyzing, and changing it.</h1>
<ProcessFigure kind="improvement" title="The process improvement cycle" subtitle="Collect evidence again to see whether the change helped." />
<div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Code reviews are delaying shuttle releases.</strong><p>Measure review wait time, analyze where work queues up, try a focused change, then measure again.</p></div></div>

<!-- Remind students that a process model can help map current work. Improvement begins by understanding the process that actually happens, not only the one written in a policy. -->

---

<div class="eyebrow">Process measurement</div>
<h1>Use metrics as signals, not as the goal.</h1>
<div class="two-col" style="margin-top:.8rem;align-items:start">
  <div>
    <div class="study-key"><strong>Time</strong><span>Calendar time or effort to complete an activity or process.</span></div>
    <div class="study-key"><strong>Resources</strong><span>Effort required, such as total person-days.</span></div>
    <div class="study-key"><strong>Occurrences</strong><span>How often an event happens, such as defects found.</span></div>
  </div>
  <div class="example-box"><div class="example-label">Example</div><div class="example-content"><strong>Track defects found during system testing.</strong><p>Compare the measure before and after a process change, and inspect defect severity and context.</p><p class="example-takeaway">A lower count alone does not prove quality improved; fewer tests could also find fewer defects.</p></div></div>
</div>
<p class="small-copy">Collect quantitative data where possible. If process standards are unclear, define the process before deciding what to measure. Organizational objectives should drive improvement—not the metric by itself.</p>

<!-- Ask how a team could accidentally improve the measured number while making the product worse. Use this to introduce metric gaming and incomplete measures. -->

---

<div class="eyebrow">Process maturity · SEI model in the chapter</div>
<h1>Process maturity is about consistent practice.</h1>
<ProcessFigure kind="maturity" title="Five capability maturity levels" subtitle="Initial to Optimizing; a process framework, not a product quality score." />

<!-- Use the chapter’s five level names as a framework. Clarify that maturity concerns organizational process practice, not an individual programmer’s skill or a product’s quality score. -->

---

<div class="eyebrow">Case review · put the ideas together</div>
<h1>The shuttle team has one semester and three constraints.</h1>
<div class="two-col" style="margin-top:.9rem;align-items:start">
  <div class="example-box"><div class="example-label">Scenario</div><div class="example-content"><strong>Registration rules may change; routes come from a vendor feed; the app must be ready before term.</strong><p>Teams must decide how to coordinate work, learn about risk, and deliver something useful in time.</p></div></div>
  <div class="clean-panel"><div class="eyebrow">Answer with evidence</div><p>1. Which process model or combination fits, and why?</p><p>2. What is the first useful increment?</p><p>3. Which requirement or integration risk should be prototyped?</p><p>4. What tests would show the booking feature works?</p><p>5. What process measure would help the team improve?</p></div>
</div>
<div class="note-prompt" style="margin-top:.9rem">For each answer: state the choice, connect it to a constraint, then name its trade-off.</div>

<!-- Give small groups two minutes to prepare. Invite answers that disagree, then compare the constraints each team prioritized. There is no single process model that the scenario mechanically determines. -->

---

<div class="eyebrow">Chapter 2 · exam review</div>
<h1>Remember the distinctions that explain the trade-offs.</h1>
<div class="two-col" style="margin-top:.8rem;align-items:start">
  <div>
    <div class="study-key"><strong>Process vs model</strong><span>The process is the work; the model is an abstract view of how the work is organized.</span></div>
    <div class="study-key"><strong>Verification vs validation</strong><span>Conforms to specification vs meets real user needs.</span></div>
    <div class="study-key"><strong>Development vs delivery</strong><span>Evaluate increments during construction vs release them for end-user use.</span></div>
    <div class="study-key"><strong>Prototype vs increment</strong><span>Prototype explores an uncertainty; an increment is intended to become part of the product.</span></div>
  </div>
  <div>
    <div class="study-key"><strong>Waterfall</strong><span>Distinct phases; useful coordination; difficult late change.</span></div>
    <div class="study-key"><strong>Incremental</strong><span>Small cycles; earlier feedback; requires architectural care.</span></div>
    <div class="study-key"><strong>Reuse-oriented</strong><span>Assemble existing software; assess fit, compromise, and external control.</span></div>
    <div class="study-key"><strong>Improvement</strong><span>Measure → analyze → change → measure again.</span></div>
  </div>
</div>
<div class="example-box"><div class="example-label">Exam method</div><div class="example-content"><strong>Define → apply → compare → qualify.</strong><p>Give the term, apply it to a concrete situation, name its benefit, and explain a limitation.</p></div></div>

<!-- Close by asking students to define and apply one distinction without reading from the slide. -->
