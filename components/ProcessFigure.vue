<script setup>
import { computed, ref, useId } from 'vue'

const props = defineProps({
  kind: { type: String, required: true },
  title: { type: String, default: '' },
  subtitle: { type: String, default: '' },
})
const selected = ref(0)
const specs = {
  waterfall: {
    nodes: [
      ['Requirements',80,90,150,66,'Establish and document what the system must do and the constraints it must meet.'],
      ['System design',270,90,150,66,'Decide the system structure, data, interfaces, and component responsibilities.'],
      ['Implement & unit test',460,90,165,66,'Build components and check each one against its design.'],
      ['Integrate & system test',665,90,165,66,'Combine components and test the complete system against its requirements.'],
      ['Operate & maintain',870,90,125,66,'Run the system, fix faults, and adapt it as needs change.'],
    ], edges:[[0,1],[1,2],[2,3],[3,4]], feedback:[]
  },
  incremental: {
    nodes:[
      ['Specify a slice',95,80,170,62,'Select a small set of useful requirements for this increment.'],
      ['Develop',405,80,170,62,'Design and implement the selected functionality.'],
      ['Validate',715,80,170,62,'Test the increment and review it with a customer or proxy.'],
      ['Next increment',405,180,180,52,'Use what was learned to choose and shape the next slice.'],
    ], edges:[[0,1],[1,2],[2,3],[3,0]], feedback:[[2,3],[3,0]]
  },
  reuse: {
    nodes:[
      ['System needs',85,100,155,64,'Define the needed services and the limits the solution must respect.'],
      ['Discover & evaluate',310,100,180,64,'Find candidate applications, components, or services; check their fit and risks.'],
      ['Configure application',610,42,185,56,'Set up a reusable application to match the intended environment.'],
      ['Adapt component',610,112,185,56,'Change a component or connect it to the surrounding system.'],
      ['Use a service',610,182,185,56,'Call a remote service through its published interface.'],
      ['Integrated system',870,100,130,64,'Validate the assembled solution as a whole.'],
    ], edges:[[0,1],[1,2],[1,3],[1,4],[2,5],[3,5],[4,5]], feedback:[]
  },
  requirements: {
    nodes:[
      ['Elicit',90,95,155,64,'Ask stakeholders about goals, work practices, and constraints.'],
      ['Analyze',310,95,155,64,'Resolve conflicts, prioritize needs, and examine feasibility.'],
      ['Specify',530,95,155,64,'Describe requirements clearly enough to guide design and tests.'],
      ['Validate',750,95,155,64,'Check that the requirements are complete, feasible, consistent, and useful.'],
    ], edges:[[0,1],[1,2],[2,3]], feedback:[[3,0],[3,1],[3,2]]
  },
  design: {
    nodes:[
      ['System specification',400,30,200,54,'The requirements the design must realize.'],
      ['Architecture',105,145,175,64,'Identify subsystems, components, relationships, and deployment.'],
      ['Database',315,145,175,64,'Design the data structures and how they are represented.'],
      ['Interfaces',525,145,175,64,'Define how components and external systems communicate.'],
      ['Component design',735,145,175,64,'Choose reusable components or design what is missing.'],
      ['Implementation',400,250,200,54,'Translate the design into an executable system.'],
    ], edges:[[0,1],[0,2],[0,3],[0,4],[1,5],[2,5],[3,5],[4,5]], feedback:[]
  },
  testing: {
    nodes:[
      ['Component tests',100,90,180,64,'Test functions, objects, or cohesive modules in isolation.'],
      ['Integration tests',340,90,180,64,'Test the interfaces and interactions between combined components.'],
      ['System tests',580,90,180,64,'Test the complete system, including emergent properties.'],
      ['Customer tests',820,90,180,64,'Use customer workflows and data to check that needs are met.'],
    ], edges:[[0,1],[1,2],[2,3]], feedback:[]
  },
  vmodel: {
    nodes:[
      ['User needs',45,12,210,54,'Acceptance tests ask whether the system meets real customer needs.'],
      ['System requirements',145,74,210,54,'System tests check the integrated system against requirements.'],
      ['Architecture & interfaces',245,136,210,54,'Integration tests check that components work together as designed.'],
      ['Component design',345,198,185,54,'Unit tests check each component against its detailed design.'],
      ['Unit tests',550,198,155,54,'Run component-level checks.'],
      ['Integration tests',605,136,190,54,'Check interactions across component boundaries.'],
      ['System tests',730,74,160,54,'Check the complete system.'],
      ['Acceptance tests',805,12,210,54,'Check the system with customer scenarios.'],
    ], edges:[], feedback:[], vshape:true
  },
  evolution: {
    nodes:[
      ['Specify',140,95,165,64,'Change the system requirements as needs and conditions evolve.'],
      ['Develop',420,95,165,64,'Implement and verify the required changes.'],
      ['Operate',700,95,165,64,'Use the system in its real environment and discover new needs.'],
    ], edges:[[0,1],[1,2]], feedback:[[2,0]]
  },
  prototype: {
    nodes:[
      ['Choose an uncertainty',105,95,185,64,'Target a requirement or design decision that is not yet understood.'],
      ['Build quickly',405,95,185,64,'Create only enough of a version to explore the question.'],
      ['Evaluate',705,95,185,64,'Observe users or test the design assumption.'],
      ['Refine the question',405,195,185,58,'Use the evidence to revise requirements or design; repeat as needed.'],
    ], edges:[[0,1],[1,2],[2,3],[3,0]], feedback:[[2,3],[3,0]]
  },
  delivery: {
    nodes:[
      ['Increment 1',135,86,175,72,'Deliver the highest-priority useful functionality first.'],
      ['Increment 2',415,86,175,72,'Add the next useful capability after feedback and refinement.'],
      ['Increment 3',695,86,175,72,'Continue extending the system while keeping it usable.'],
      ['Working system',900,185,135,60,'Each delivered slice provides value and learning.'],
    ], edges:[[0,1],[1,2],[2,3]], feedback:[[3,1]]
  },
  improvement: {
    nodes:[
      ['Measure',400,15,190,62,'Collect a baseline for relevant process or product attributes.'],
      ['Analyze',700,95,190,62,'Assess the current process and locate weaknesses or bottlenecks.'],
      ['Change',400,175,190,62,'Introduce a focused process improvement and observe what happens.'],
      ['Measure again',100,95,190,62,'Compare evidence after the change; keep learning.'],
    ], edges:[[0,1],[1,2],[2,3],[3,0]], feedback:[]
  },
  maturity: {
    nodes:[
      ['Initial',75,198,150,56,'Work is largely uncontrolled and depends on individuals.'],
      ['Repeatable',260,164,150,56,'Teams can repeat useful practices on similar projects.'],
      ['Defined',445,130,150,56,'Shared process practices are described and used.'],
      ['Managed',630,96,150,56,'Quality and process performance are actively managed.'],
      ['Optimizing',815,62,150,56,'The organization uses process learning to improve.'],
    ], edges:[[0,1],[1,2],[2,3],[3,4]], feedback:[]
  },
}
const diagram = computed(() => specs[props.kind] || specs.waterfall)
const activeNode = computed(() => diagram.value.nodes[selected.value] || diagram.value.nodes[0])
const arrowId = `pf-arrow-${useId()}`
const edges = computed(() => diagram.value.edges.map(([a,b]) => ({a:diagram.value.nodes[a], b:diagram.value.nodes[b]})))
function edgePath(edge) {
  const [ax, ay, aw, ah] = edge.a.slice(1, 5), [bx, by, bw, bh] = edge.b.slice(1, 5)
  const dx = (bx + bw/2) - (ax + aw/2), dy = (by + bh/2) - (ay + ah/2)
  const length = Math.hypot(dx, dy) || 1, ux = dx/length, uy = dy/length
  const padA = Math.min(Math.abs((aw/2)/(ux || 1e-6)), Math.abs((ah/2)/(uy || 1e-6))) + 3
  const padB = Math.min(Math.abs((bw/2)/(ux || 1e-6)), Math.abs((bh/2)/(uy || 1e-6))) + 6
  return `M ${ax+aw/2+ux*padA} ${ay+ah/2+uy*padA} L ${bx+bw/2-ux*padB} ${by+bh/2-uy*padB}`
}
</script>

<template>
  <figure class="process-figure" :class="`kind-${kind}`">
    <div class="pf-caption-top"><strong>{{ title }}</strong><span v-if="subtitle">{{ subtitle }}</span></div>
    <svg class="pf-svg" :viewBox="kind==='design'?'0 0 1000 320':kind==='vmodel'?'0 0 1060 320':'0 0 1060 270'" role="img" :aria-label="title || kind">
      <defs><marker :id="arrowId" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0,0 L8,4 L0,8 Z" fill="#9ca3b1" /></marker><marker :id="`${arrowId}-back`" markerWidth="8" markerHeight="8" refX="1" refY="4" orient="auto"><path d="M8,0 L0,4 L8,8 Z" fill="#246bfd" /></marker></defs>
      <g v-if="kind==='maturity'" aria-hidden="true"><path d="M 60 252 H 240 V 212 H 425 V 172 H 610 V 132 H 795 V 92 H 990" fill="none" stroke="#dbe5fb" stroke-width="4" /></g>
      <g v-if="kind==='vmodel'" aria-hidden="true">
        <path d="M 150 55 L 530 255 L 910 55" fill="none" stroke="#246bfd" stroke-opacity=".32" stroke-width="3" />
        <line v-for="y in [39,101,163,225]" :key="y" x1="255" :y1="y" x2="805" :y2="y" stroke="#bcc3ce" stroke-width="1.5" stroke-dasharray="4 6" />
        <rect x="470" y="272" width="120" height="38" rx="12" fill="#17181c" />
        <text x="530" y="296" text-anchor="middle" fill="white" class="code-label">Code</text>
      </g>
      <path v-for="(edge,i) in edges" :key="`e${i}`" :d="edgePath(edge)" fill="none" stroke="#b8bfcb" stroke-width="2" :marker-end="`url(#${arrowId})`" />
      <path v-for="(edge,i) in diagram.feedback.map(([a,b])=>({a:diagram.nodes[a],b:diagram.nodes[b]}))" :key="`f${i}`" :d="kind==='evolution'?'M 782 165 C 700 245, 300 245, 222 165':kind==='requirements'?'M 830 165 C 830 220, 170 220, 170 165':kind==='incremental'?'M 800 115 C 900 220, 560 235, 495 205':kind==='prototype'?'M 800 165 C 900 245, 470 260, 495 220':kind==='delivery'?'M 955 215 C 940 250, 500 250, 500 158':''" fill="none" stroke="#246bfd" stroke-width="2" stroke-dasharray="5 6" :marker-end="`url(#${arrowId}-back)`" />
      <g v-for="(node,i) in diagram.nodes" :key="node[0]" class="pf-node" :class="{active:selected===i}" role="button" tabindex="0" :aria-label="node[0]" @click="selected=i" @keydown.enter="selected=i" @keydown.space.prevent="selected=i">
        <rect :x="node[1]" :y="node[2]" :width="node[3]" :height="node[4]" rx="15" :class="selected===i?'node-active':'node-base'" />
        <text :x="node[1]+node[3]/2" :y="node[2]+node[4]/2+4" text-anchor="middle">{{ node[0] }}</text>
      </g>
    </svg>
    <div class="pf-node-note"><span>SELECT A STEP</span><strong>{{ activeNode[0] }}</strong><p>{{ activeNode[5] }}</p></div>
  </figure>
</template>

<style scoped>
.process-figure{margin:1.2rem 0 0;color:#17181c}.pf-caption-top{display:flex;align-items:baseline;justify-content:space-between;gap:1rem;border-bottom:1px solid #e8e9ed;padding:0 0 .6rem}.pf-caption-top strong{font-size:.85rem;font-weight:650}.pf-caption-top span{color:#858a94;font-size:.69rem}.pf-svg{width:100%;height:auto;max-height:310px;overflow:visible;margin:.45rem 0 0}.pf-node{cursor:pointer}.pf-node rect{transition:fill .2s,stroke .2s,transform .2s;transform-box:fill-box;transform-origin:center}.node-base{fill:#fff;stroke:#dfe3ea;stroke-width:1.5}.node-active{fill:#edf3ff;stroke:#246bfd;stroke-width:2}.pf-node text{font:600 14px -apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;fill:#252831;pointer-events:none}.code-label{fill:#fff!important}.pf-node-note{display:grid;grid-template-columns:8rem 10rem 1fr;gap:.6rem;align-items:baseline;border-top:1px solid #e8e9ed;padding-top:.75rem}.pf-node-note span{font-size:.62rem;color:#858a94;letter-spacing:.1em}.pf-node-note strong{font-size:.8rem}.pf-node-note p{margin:0;color:#5b616c;font-size:.78rem;line-height:1.4}.kind-vmodel .pf-svg{max-height:315px}.kind-maturity .pf-svg{max-height:285px}
@media(max-width:800px){.pf-caption-top{display:block}.pf-caption-top span{display:block;margin-top:.25rem}.pf-node-note{grid-template-columns:1fr 1fr}.pf-node-note p{grid-column:1/-1}.pf-svg{max-height:260px}.pf-node text{font-size:12px}}
</style>
