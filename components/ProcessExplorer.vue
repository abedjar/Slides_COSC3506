<script setup>
import { computed, ref } from 'vue'
const models = {
  waterfall: {
    label: 'Waterfall', color: '#246bfd',
    steps: ['Specify', 'Design', 'Build', 'Test', 'Operate'],
    thesis: 'Work moves through distinct phases. Each phase creates a reviewable baseline for the next.',
    strength: 'Coordination across teams and sites',
    tension: 'Late learning can reopen earlier decisions',
  },
  incremental: {
    label: 'Incremental', color: '#2aa879',
    steps: ['Discover', 'Build a slice', 'Validate', 'Adapt'],
    thesis: 'A small part of the system becomes real, gets feedback, and shapes the next slice.',
    strength: 'Useful feedback arrives earlier',
    tension: 'Shared architecture needs deliberate care',
  },
  reuse: {
    label: 'Reuse & configure', color: '#805ad5',
    steps: ['Need', 'Find', 'Fit', 'Integrate'],
    thesis: 'The team assembles a solution from existing systems, services, and components.',
    strength: 'Less functionality starts from zero',
    tension: 'The product’s limits become design constraints',
  },
}
const selected = ref('incremental')
const model = computed(() => models[selected.value])
</script>

<template>
  <div class="process-explorer" :style="{ '--model': model.color }">
    <div class="px-tabs" role="tablist" aria-label="Choose a process model">
      <button v-for="(item, key) in models" :key="key" :class="{ active: selected === key }" role="tab" :aria-selected="selected === key" @click="selected = key">{{ item.label }}</button>
    </div>
    <div class="px-flow" :class="{ loop: selected === 'incremental' }">
      <template v-for="(step, i) in model.steps" :key="step">
        <div class="px-step" :style="{ animationDelay: `${i * 90}ms` }"><span class="px-index">0{{ i + 1 }}</span><strong>{{ step }}</strong></div>
        <span v-if="i < model.steps.length - 1" class="px-arrow" aria-hidden="true">{{ selected === 'incremental' ? '↗' : '→' }}</span>
      </template>
    </div>
    <div v-if="selected === 'incremental'" class="px-return"><span>each result informs the next slice</span><i></i></div>
    <p class="px-thesis">{{ model.thesis }}</p>
    <div class="px-tradeoffs">
      <div><small>Useful when</small><strong>{{ model.strength }}</strong></div>
      <div><small>Watch for</small><strong>{{ model.tension }}</strong></div>
    </div>
  </div>
</template>

<style scoped>
.process-explorer { color: #17181c; }
.px-tabs { display:flex; gap:.45rem; border-bottom:1px solid #e8e9ed; padding-bottom:.7rem; }
.px-tabs button { appearance:none; border:0; background:transparent; color:#737782; border-radius:999px; padding:.55rem .9rem; font:600 .84rem inherit; cursor:pointer; transition:.2s; }
.px-tabs button.active { background:var(--model); color:white; }
.px-flow { display:flex; align-items:center; justify-content:center; gap:.55rem; margin:2.15rem 0 1.1rem; }
.px-step { display:flex; flex-direction:column; gap:.6rem; min-width:6.1rem; padding:.8rem .9rem; border-radius:1rem; border:1px solid #e8e9ed; background:white; animation:rise .45s both; box-shadow:0 7px 24px rgba(20,30,55,.04); }
.px-step strong { font-size:.86rem; font-weight:650; }
.px-index { color:var(--model); font:650 .68rem inherit; letter-spacing:.12em; }
.px-arrow { color:#a4a8b0; font-size:1.1rem; }
.px-return { display:flex; flex-direction:column; align-items:center; color:var(--model); font-size:.72rem; margin-top:-.3rem; }
.px-return i { display:block; width:62%; height:1rem; border:1px solid var(--model); border-top:0; border-radius:0 0 1rem 1rem; opacity:.42; }
.px-thesis { margin:1.3rem 0 1.1rem; color:#565b65; font-size:1.04rem; line-height:1.5; max-width:780px; }
.px-tradeoffs { display:grid; grid-template-columns:1fr 1fr; gap:1.3rem; border-top:1px solid #e8e9ed; padding-top:1rem; }
.px-tradeoffs div { display:flex; flex-direction:column; gap:.34rem; }
.px-tradeoffs small { color:#8b8e97; font-size:.68rem; text-transform:uppercase; letter-spacing:.1em; }
.px-tradeoffs strong { font-size:.83rem; line-height:1.4; font-weight:600; }
@keyframes rise { from { opacity:0; transform:translateY(8px) } to { opacity:1; transform:translateY(0) } }
@media(max-width:760px){.px-flow{gap:.2rem}.px-step{min-width:0;padding:.6rem}.px-step strong{font-size:.72rem}.px-arrow{font-size:.8rem}}
</style>
