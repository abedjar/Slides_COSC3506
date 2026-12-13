---
theme: ../../theme
layout: cover
title: Software processes
info: COSC 3506 · Software Engineering · Chapter 2
transition: fade
---

<div class="cover-scene">
  <div class="cover-copy">
    <div class="eyebrow">COSC 3506 · CHAPTER 02</div>
    <div class="cover-title">Good software is a process.</div>
    <div class="cover-sub">How teams turn uncertain needs into systems people can trust—and keep useful.</div>
    <div style="margin-top:2.3rem;color:#8b8e97;font-size:.82rem">Software Engineering · Third year</div>
  </div>
  <div class="orbit" aria-hidden="true"><div class="orbit-node one">Need</div><div class="orbit-node two">Learn</div><div class="orbit-node three">Build</div><div class="orbit-node four">Check</div></div>
</div>

<!-- Open with a pause. Ask what “process” means to students before revealing any definition. The orbit is intentionally continuous: software work rarely ends at delivery. Concepts are reorganized from Ian Sommerville, Software Engineering, 10th ed., Chapter 2. -->

---

<div class="eyebrow">A system we can reason about</div>
<h1>The campus shuttle app is almost ready.</h1>
<div class="two-col" style="margin-top:2.2rem;align-items:start">
  <div>
    <p style="font-size:1.38rem;line-height:1.42;max-width:600px">Then the university changes its policy: only registered students may book a seat.</p>
    <p class="small-copy" style="margin-top:1.5rem">The team has already designed the booking flow and started implementation.</p>
  </div>
  <div style="padding:1.1rem 0;border-top:1px solid var(--line)">
    <div class="eyebrow">Your first move?</div>
    <div style="font-size:1.12rem;line-height:1.6">Stop and re-plan?<br>Keep building?<br>Change how the work is organized?</div>
    <p class="small-copy" style="margin-top:1.2rem">Turn to a neighbour. Pick one move and name its trade-off.</p>
  </div>
</div>

<!-- Give pairs 45 seconds. Ask one group to explain what they need to learn before deciding. Use that answer to frame process as a way to organize learning and change, not as paperwork. -->

---

<div class="eyebrow">Today’s route</div>
<h1>Four questions shape a software process.</h1>
<div class="three-col" style="margin-top:2.8rem">
  <div class="clean-panel"><div class="eyebrow">01 · Shape</div><h3>How is work organized?</h3><p>Phases, increments, or assembled components?</p></div>
  <div class="clean-panel"><div class="eyebrow">02 · Evidence</div><h3>How do we know it works?</h3><p>Requirements, design, tests, and user feedback.</p></div>
  <div class="clean-panel"><div class="eyebrow">03 · Change</div><h3>What happens when needs move?</h3><p>Anticipate change; make some change cheaper.</p></div>
</div>
<div class="clean-panel" style="margin-top:1.5rem;max-width:32rem"><div class="eyebrow">04 · Improve</div><h3>How does the team get better?</h3><p>Measure a process, find friction, change it, learn again.</p></div>

<!-- Orient students to the chapter’s arc, not to the book’s slide order. The same shuttle scenario will return when discussing requirements, change, delivery, and testing. -->

---

<div class="eyebrow">01 · Shape the work</div>
<h1>A process is a way to turn intent into evidence.</h1>
<ProcessExplorer />

<!-- Start on Incremental. Ask what the Validate step could produce besides a passing test. Elicit a working feature, a user observation, a revised requirement, or a decision to stop. Then compare the other models with the tabs. -->

---

<div class="eyebrow">A process has more than steps</div>
<h1>A useful process description names four things.</h1>
<div class="three-col" style="margin-top:2.2rem">
  <div class="clean-panel"><div class="eyebrow">Activities</div><h3>What happens?</h3><p>Specify, design, implement, validate, evolve.</p></div>
  <div class="clean-panel"><div class="eyebrow">Products</div><h3>What is produced?</h3><p>Code, tests, models, decisions, releases.</p></div>
  <div class="clean-panel"><div class="eyebrow">Roles</div><h3>Who is responsible?</h3><p>People coordinate decisions and work.</p></div>
</div>
<div class="clean-panel" style="margin-top:1.4rem;max-width:42rem"><div class="eyebrow">Conditions</div><h3>What must be true before or after?</h3><p>For example: a release is ready only when its acceptance checks pass.</p></div>
<div class="note-prompt" style="margin-top:1.7rem">A diagram of boxes is incomplete if no one can tell who decides or what “done” means.</div>

<!-- Link to the shuttle app: what product would show that registration checks are implemented? What precondition should hold before a seat can be booked? Separate a process model from the exact method a team follows. -->

---

<div class="eyebrow">Process choice is contextual</div>
<h1>Plan-driven and agile work sit on a spectrum.</h1>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:3rem;margin-top:2.2rem">
  <div class="clean-panel"><span class="tag">Plan-driven</span><h2 style="font-size:1.55rem;margin-top:1rem">Make dependencies visible early.</h2><p class="small-copy">More planning and stable baselines help coordinate large teams, sites, contracts, and regulated work.</p></div>
  <div class="clean-panel"><span class="tag" style="background:var(--mint-soft);color:var(--mint)">Agile</span><h2 style="font-size:1.55rem;margin-top:1rem">Learn in short cycles.</h2><p class="small-copy">Frequent feedback and incremental plans help when needs are uncertain or likely to change.</p></div>
</div>
<div style="height:2px;background:linear-gradient(90deg,var(--blue),#a9b2c8,var(--mint));margin:2.2rem 0 .9rem;position:relative"><span style="position:absolute;width:1rem;height:1rem;border-radius:50%;background:#fff;border:3px solid var(--blue);left:47%;top:-.42rem"></span></div>
<div style="display:flex;justify-content:space-between;color:var(--muted);font-size:.78rem"><span>More up-front coordination</span><span>More frequent adaptation</span></div>
<p class="small-copy" style="margin-top:1.4rem">Most real projects combine both. Choose by risk, constraints, and feedback—not by fashion.</p>

<!-- Ask which side a team building a medical device should move toward, then what could still be agile inside a regulated process. Emphasize that “agile” does not mean “no plan.” -->

---

<div class="eyebrow">One model · waterfall</div>
<h1>Waterfall makes the sequence explicit.</h1>
<div style="display:flex;align-items:center;gap:.55rem;margin:2.3rem 0 1.7rem">
  <template v-for="(step,i) in ['Requirements','Design','Implement','Integrate & test','Operate']" :key="step"><div v-click class="clean-panel" style="flex:1;text-align:center;padding:.9rem .35rem"><div class="eyebrow">0{{i+1}}</div><strong style="font-size:.86rem">{{step}}</strong></div><span v-if="i<4" style="color:#b3b6be">→</span></template>
</div>
<div class="two-col" style="align-items:start">
  <div><h3>It helps when</h3><p class="small-copy">Requirements are understood, changes are limited, and multiple teams need a shared plan.</p></div>
  <div><h3>It strains when</h3><p class="small-copy">Important assumptions are tested late, after many decisions depend on them.</p></div>
</div>

<!-- Reveal the phases one click at a time. Ask what feedback arrives at each boundary, and where a risky assumption gets tested. Waterfall is not automatically wrong: separate phases can support coordination when requirements and interfaces are stable. -->

---

<div class="eyebrow">Another model · incremental development</div>
<h1>Make a small slice real. Learn from it.</h1>
<div class="two-col" style="margin-top:1.8rem">
  <div>
    <div style="font-size:1.7rem;line-height:1.4;font-weight:600;letter-spacing:-.04em">Specify a little.<br><span class="accent-green">Build a little.</span><br>Validate. Repeat.</div>
    <p class="small-copy" style="margin-top:1.2rem">Analysis, development, and validation overlap across increments.</p>
  </div>
  <div style="border-left:1px solid var(--line);padding-left:2rem">
    <div class="eyebrow">Shuttle app · slice one</div>
    <div style="font-size:1.15rem;line-height:1.5">A student can find a route and see the next departure.</div>
    <div class="rule"></div>
    <p class="small-copy">Show it to students. Learn what they expect before building every feature.</p>
  </div>
</div>
<div style="margin-top:1.7rem;display:flex;gap:1.6rem;color:var(--muted);font-size:.78rem"><span><b style="color:var(--mint)">Benefit</b> Earlier feedback and useful delivery</span><span><b style="color:var(--coral)">Risk</b> Structure can erode without refactoring</span></div>

<!-- Distinguish an increment from a throwaway prototype: an increment is intended to remain part of the evolving product. Ask what engineering investment keeps later changes affordable. -->

---

<div class="eyebrow">Change is where process design becomes visible</div>
<h1>When a requirement moves, how far does the work travel?</h1>
<ChangeLab />

<!-- Let students operate both controls. The colored segments are a conceptual map of likely rework, not measured cost. Correct a common misconception: incremental work does not make every change cheap; shared architecture and released behavior still create dependencies. -->

---

<div class="eyebrow">A third model · reuse and configuration</div>
<h1>Sometimes the system is assembled, not built from zero.</h1>
<div class="two-col" style="margin-top:2rem">
  <div>
    <div style="font-size:1.65rem;line-height:1.36;font-weight:620;letter-spacing:-.045em">Discover → evaluate → configure → integrate</div>
    <p class="small-copy" style="margin-top:1.2rem">Reuse can mean a configurable application, a framework component, or a remote service.</p>
  </div>
  <div class="clean-panel">
    <div class="eyebrow">A real engineering trade</div>
    <h3>Less to create</h3><p>Potentially lower cost, risk, and delivery time.</p>
    <div class="rule"></div>
    <h3>Less control</h3><p>Requirements may bend around the reused system; its roadmap may be outside your hands.</p>
  </div>
</div>
<div class="note-prompt" style="margin-top:1.8rem">Reuse transfers some work from implementation to evaluation, fit, and integration.</div>

<!-- Name familiar examples: payment providers, campus identity services, mapping APIs, commercial off-the-shelf systems. Reuse creates dependencies and vendor risk; “we did not write it” is not a verification strategy. -->

---

<div class="eyebrow">02 · Evidence that matters</div>
<h1>Requirements are claims about a real need.</h1>
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:2.5rem">
  <div v-click class="clean-panel"><div class="eyebrow">Listen</div><h3>Who needs what?</h3><p class="small-copy">Elicit needs, context, and constraints.</p></div>
  <div v-click class="clean-panel"><div class="eyebrow">Resolve</div><h3>Where do needs conflict?</h3><p class="small-copy">Analyze priorities and assumptions.</p></div>
  <div v-click class="clean-panel"><div class="eyebrow">Specify</div><h3>What will we build?</h3><p class="small-copy">Make requirements clear enough to guide work.</p></div>
  <div v-click class="clean-panel"><div class="eyebrow">Validate</div><h3>Is this the right thing?</h3><p class="small-copy">Review with stakeholders and test scenarios.</p></div>
</div>
<div class="clean-panel" style="margin-top:2rem;max-width:40rem"><strong>“Only registered students can reserve seats.”</strong><span class="small-copy"> — useful only when we also define what counts as registered and how we check.</span></div>

<!-- Contrast “build the requested feature” with “understand why it is requested.” Ask students for an edge case: an expired registration, a guest, or a seat held during a failed payment. -->

---

<div class="eyebrow">Design makes decisions explicit</div>
<h1>Design connects the need to the code.</h1>
<div style="display:grid;grid-template-columns:.7fr 1fr;gap:2.5rem;margin-top:2rem;align-items:start">
  <div style="font-size:1.55rem;line-height:1.35;font-weight:600;letter-spacing:-.04em">A design is a set of decisions about how the system will work.</div>
  <div class="three-col" style="grid-template-columns:1fr 1fr">
    <div class="clean-panel"><div class="eyebrow">Structure</div><h3>Architecture</h3><p>Major parts and their relationships.</p></div>
    <div class="clean-panel"><div class="eyebrow">Information</div><h3>Data</h3><p>How the system represents its world.</p></div>
    <div class="clean-panel"><div class="eyebrow">Boundaries</div><h3>Interfaces</h3><p>How parts and people interact.</p></div>
    <div class="clean-panel"><div class="eyebrow">Building blocks</div><h3>Components</h3><p>What to reuse, adapt, or create.</p></div>
  </div>
</div>
<p class="small-copy" style="margin-top:1.8rem">Design and implementation often inform each other. A decision may change when a constraint becomes visible.</p>

<!-- Use the registration rule: where should the eligibility check live? Is it only a screen rule, or a service rule that protects every entry point? Connect design boundaries to security and testability. -->

---

<div class="eyebrow">Validation · verification and validation</div>
<h1>Testing links design decisions to evidence.</h1>
<div class="two-col" style="margin-top:1.4rem;align-items:center">
  <div><TestingMap /></div>
  <div>
    <div class="clean-panel"><div class="eyebrow">Verification</div><h3>Did we build it according to the specification?</h3><p>Check behavior against stated requirements.</p></div>
    <div class="clean-panel" style="margin-top:1.4rem"><div class="eyebrow">Validation</div><h3>Does it meet the user’s real need?</h3><p>Check with realistic data, workflows, and people.</p></div>
    <p class="small-copy" style="margin-top:1.3rem">Tests are evidence. Reviews and conversations are evidence too.</p>
  </div>
</div>

<!-- Click the V levels. Emphasize that tests should be designed alongside requirements and design, even when execution happens later. A passing unit test cannot establish that the product solves the right problem. -->

---

<div class="eyebrow">The system after release</div>
<h1>Delivery changes the setting. It does not end the process.</h1>
<div style="display:flex;align-items:center;justify-content:center;gap:1.1rem;margin:2rem auto 1.8rem;max-width:900px">
  <div class="clean-panel" style="width:23%;text-align:center"><div class="eyebrow">Use</div><h3>Real workflows</h3></div><span class="accent">→</span>
  <div class="clean-panel" style="width:23%;text-align:center"><div class="eyebrow">Learn</div><h3>New constraints</h3></div><span class="accent">→</span>
  <div class="clean-panel" style="width:23%;text-align:center"><div class="eyebrow">Change</div><h3>New software</h3></div><span class="accent">↺</span>
</div>
<div class="note-prompt" style="max-width:790px;margin:auto">Business conditions, platforms, and user expectations change. Useful software must evolve with them.</div>

<!-- Bring back the shuttle scenario: a new accessibility policy, a new payment provider, or a new operating system. Ask which parts of the system should be designed to change safely. -->

---

<div class="eyebrow">Change · anticipation and tolerance</div>
<h1>Reduce rework in two different ways.</h1>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:3rem;margin-top:2.1rem">
  <div class="clean-panel"><span class="tag">Anticipate</span><h2 style="font-size:1.65rem;margin-top:1rem">Learn before a costly commitment.</h2><p class="small-copy">Prototype a risky interaction. Check a design assumption with a user. Explore an integration before depending on it.</p></div>
  <div class="clean-panel"><span class="tag" style="background:var(--mint-soft);color:var(--mint)">Tolerate</span><h2 style="font-size:1.65rem;margin-top:1rem">Make some change local.</h2><p class="small-copy">Use small increments, clear boundaries, and refactoring so change can fit without restarting the whole project.</p></div>
</div>
<p class="small-copy" style="margin-top:2rem">Neither removes change. Each changes what the team has to redo when change arrives.</p>

<!-- Ask which strategy best addresses unknown demand for a new feature. Then ask which strategy protects the system if the change happens anyway. Point out that anticipation and tolerance work together. -->

---

<div class="eyebrow">Prototyping · make an assumption visible</div>
<h1>A prototype is a question made tangible.</h1>
<div class="two-col" style="margin-top:2rem">
  <div>
    <div style="font-size:1.75rem;line-height:1.3;font-weight:620;letter-spacing:-.05em">“Can students book a seat in under a minute?”</div>
    <p class="small-copy" style="margin-top:1rem">A quick prototype can expose confusing steps before the team commits to a design.</p>
  </div>
  <div style="background:#f3f5f9;border-radius:1.2rem;padding:1.3rem 1.5rem;max-width:450px">
    <div class="eyebrow">Booking flow · prototype</div>
    <div style="background:white;border:1px solid #e6e8ed;padding:.8rem;border-radius:.7rem;margin:.6rem 0">Route 4 · 8:20 AM</div>
    <div style="background:white;border:1px solid #e6e8ed;padding:.8rem;border-radius:.7rem;margin:.6rem 0">Eligible student ✓</div>
    <div style="background:var(--blue);color:white;text-align:center;padding:.7rem;border-radius:999px;margin-top:.8rem">Reserve seat</div>
  </div>
</div>
<div class="three-col" style="margin-top:1.8rem">
  <div class="clean-panel"><h3>Requirements</h3><p>Explore what users mean.</p></div><div class="clean-panel"><h3>Design</h3><p>Compare interface choices.</p></div><div class="clean-panel"><h3>Testing</h3><p>Try scenarios and failure cases.</p></div>
</div>

<!-- This is a concept sketch, not a real application. Ask what it cannot tell us: production reliability, accessibility at scale, security, or actual willingness to use it. -->

---

<div class="eyebrow">Prototype ≠ production</div>
<h1>Fast learning has a boundary.</h1>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:3rem;margin-top:2.4rem">
  <div class="clean-panel"><div class="eyebrow" style="color:var(--coral)">Throw away</div><h2 style="font-size:1.75rem">When the code exists to learn.</h2><p class="small-copy">A quick prototype may be incomplete, undocumented, insecure, or hard to change. Rebuild it with production needs in mind.</p></div>
  <div class="clean-panel"><div class="eyebrow" style="color:var(--mint)">Evolve</div><h2 style="font-size:1.75rem">When the slice is product software.</h2><p class="small-copy">An increment belongs in the system. Give it tests, maintainable structure, and appropriate quality from the start.</p></div>
</div>
<div class="note-prompt" style="margin-top:1.7rem">Be clear with stakeholders about which one they are seeing.</div>

<!-- The source chapter recommends discarding throwaway prototypes because they often lack product quality. Explain the decision: reuse prototype code only after assessing whether it can meet production requirements and standards. -->

---

<div class="eyebrow">Incremental development and delivery</div>
<h1>A working increment and a released increment are different.</h1>
<div style="display:grid;grid-template-columns:1fr auto 1fr;gap:1.6rem;align-items:center;margin-top:2.6rem">
  <div class="clean-panel"><div class="eyebrow">Development</div><h2 style="font-size:1.7rem">Build → evaluate → adapt</h2><p class="small-copy">A customer or proxy reviews each increment as the team develops the system.</p></div>
  <div style="font-size:2rem;color:#b0b3bb">→</div>
  <div class="clean-panel"><div class="eyebrow">Delivery</div><h2 style="font-size:1.7rem">Release → use → learn</h2><p class="small-copy">End users receive functionality. Feedback reflects real work, but partial releases may be difficult.</p></div>
</div>
<p class="small-copy" style="margin-top:2.1rem">Early delivery can reduce risk and provide value sooner. A replacement system may still need a complete baseline before release.</p>

<!-- Ask whether a campus shuttle app could launch with route lookup but no booking. Distinguish the technical ability to build an increment from the organizational ability to deploy it safely and usefully. -->

---

<div class="eyebrow">04 · Improve the way we work</div>
<h1>Improvement is a learning loop.</h1>
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:1.2rem;margin-top:2.4rem">
  <div class="clean-panel"><div class="eyebrow">01 · Measure</div><h2 style="font-size:1.55rem">Choose a signal.</h2><p class="small-copy">Use a baseline to understand what is happening.</p></div>
  <div class="clean-panel"><div class="eyebrow">02 · Analyze</div><h2 style="font-size:1.55rem">Find friction.</h2><p class="small-copy">Look for bottlenecks, defects, and handoff delays.</p></div>
  <div class="clean-panel"><div class="eyebrow">03 · Change</div><h2 style="font-size:1.55rem">Try one improvement.</h2><p class="small-copy">Check whether the change helped, then repeat.</p></div>
</div>
<div style="font-size:1.55rem;text-align:center;color:var(--blue);margin-top:1.8rem">↺</div>
<div class="note-prompt" style="max-width:800px;margin:0 auto">Let organizational goals guide measurement. A metric is a signal, not a substitute for judgment.</div>

<!-- Offer an example: a team sees long waits for code review. Measure the delay, investigate why it happens, try a change, and watch the same signal. A metric should help ask a question, not punish a team. -->

---

<div class="eyebrow">Process measures</div>
<h1>Measure the work, not just the activity.</h1>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:2.5rem;margin-top:2.3rem;align-items:start">
  <div>
    <div class="clean-panel"><div class="eyebrow">Time</div><h3>How long does work take?</h3><p>Calendar time or effort for a process or activity.</p></div>
    <div class="clean-panel" style="margin-top:1rem"><div class="eyebrow">Resources</div><h3>What effort does it require?</h3><p>For example, person-days spent on a task.</p></div>
    <div class="clean-panel" style="margin-top:1rem"><div class="eyebrow">Events</div><h3>What happens, and how often?</h3><p>For example, defects found during testing.</p></div>
  </div>
  <div style="background:#f3f5f9;border-radius:1rem;padding:1.4rem">
    <div class="eyebrow">Interpret with care</div>
    <div style="font-size:1.18rem;line-height:1.5;font-weight:600">A shorter cycle time can mean faster learning.<br><span style="color:var(--coral)">It can also mean skipped checks.</span></div>
    <p class="small-copy" style="margin-top:1rem">Pair measures with context and quality evidence. Do not let a target distort the work.</p>
  </div>
</div>

<!-- Ask what additional evidence would distinguish healthy speed from rushed work. Tie this to the distinction between collecting process data and letting the data choose an improvement for you. -->

---

<div class="eyebrow">Process maturity</div>
<h1>Organizations can make good practice more repeatable.</h1>
<MaturityLadder />

<!-- The source uses the SEI capability maturity model as an example. Present the ladder as a plain-language summary, not as a current certification checklist. Higher maturity is not a guarantee that a particular project will succeed. -->

---

<div class="eyebrow">Case studio · work the decision</div>
<h1>The shuttle team has one semester.</h1>
<div class="two-col" style="margin-top:2rem;align-items:start">
  <div>
    <div class="eyebrow">Constraints</div>
    <p style="font-size:1.2rem;line-height:1.55">Registration rules are still changing. Routes come from a vendor feed. A release must be usable before term begins.</p>
  </div>
  <div class="clean-panel">
    <div class="eyebrow">In teams of three</div>
    <ol style="font-size:1rem;line-height:1.65;padding-left:1.2rem;margin-top:.7rem"><li>Choose a process shape and explain the trade-off.</li><li>Name the first slice and one assumption to test.</li><li>Choose evidence that would show the slice works.</li><li>Identify a likely change and how to absorb it.</li></ol>
  </div>
</div>
<div class="small-copy" style="margin-top:1.4rem">3 minutes to sketch · 2 minutes to compare</div>

<!-- This is the synthesis activity. Ask each team to defend its choice using constraints, not labels such as “agile is better.” Probe vendor integration risk and the term-start deadline. -->

---

<div class="eyebrow">Bring it together</div>
<h1>A process should make learning and delivery possible.</h1>
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-top:2.3rem">
  <div class="clean-panel"><div class="eyebrow">Organize</div><h3>Shape the work</h3><p>Phases, increments, reuse—or a mix.</p></div>
  <div class="clean-panel"><div class="eyebrow">Check</div><h3>Build evidence</h3><p>Requirements, tests, reviews, user feedback.</p></div>
  <div class="clean-panel"><div class="eyebrow">Adapt</div><h3>Handle change</h3><p>Anticipate risk; contain rework where possible.</p></div>
  <div class="clean-panel"><div class="eyebrow">Improve</div><h3>Learn as a team</h3><p>Measure, analyze, change, and observe.</p></div>
</div>
<div class="big-claim" style="margin-top:2.1rem;font-size:2.1rem">The best process is the one that fits the problem—and helps the team learn.</div>

<!-- End with a round of one-sentence answers: what makes change expensive? What evidence shows a system meets a need? What is one reason a team combines process approaches? Use answers to check the session outcomes. -->
