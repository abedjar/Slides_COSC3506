<script setup>
import { computed, ref } from 'vue'
const mode = ref('phase')
const change = ref('late')
const pattern = computed(() => mode.value === 'phase' && change.value === 'late' ? 'cascade' : mode.value === 'phase' ? 'upstream' : 'slice')
const explanation = computed(() => ({
  cascade: 'A late requirement change can reopen several completed decisions. The team pays in re-analysis, rework, and re-coordination.',
  upstream: 'A change discovered early is cheaper to discuss because few downstream decisions depend on it yet.',
  slice: 'With small increments, a change can often enter a later slice. If it affects shared foundations, refactoring still matters.',
}[pattern.value]))
const labels = ['Need', 'Design', 'Build', 'Test', 'Release']
</script>

<template>
  <div class="change-lab">
    <div class="lab-controls">
      <div><span>Work is organized as</span><div class="segmented"><button :class="{on:mode==='phase'}" @click="mode='phase'">Large phases</button><button :class="{on:mode==='slice'}" @click="mode='slice'">Small slices</button></div></div>
      <div><span>The change appears</span><div class="segmented"><button :class="{on:change==='early'}" @click="change='early'">Early</button><button :class="{on:change==='late'}" @click="change='late'">Late</button></div></div>
    </div>
    <div class="lab-track" :class="pattern">
      <div v-for="(label,i) in labels" :key="label" class="lab-stage" :class="{affected: pattern==='cascade' && i>=1 || pattern==='upstream' && i===0 || pattern==='slice' && i===2}">
        <span>{{ label }}</span><i></i>
      </div>
    </div>
    <div class="change-mark" :class="{late:change==='late'}"><span>requirement changes</span><b>↓</b></div>
    <p class="lab-explanation">{{ explanation }}</p>
    <div class="lab-foot"><span class="dot affected-dot"></span>likely rework <span class="dot calm-dot"></span>work continues</div>
  </div>
</template>

<style scoped>
.change-lab{--blue:#246bfd;--coral:#ff6b54;color:#17181c}.lab-controls{display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap;margin-bottom:2rem}.lab-controls>div{display:grid;gap:.55rem}.lab-controls span{font-size:.7rem;color:#858993;text-transform:uppercase;letter-spacing:.1em}.segmented{display:flex;background:#f0f1f4;padding:.2rem;border-radius:999px}.segmented button{background:transparent;border:0;padding:.5rem .8rem;border-radius:999px;color:#747883;font:600 .77rem inherit;cursor:pointer}.segmented button.on{background:white;color:#17181c;box-shadow:0 1px 5px #17181c18}.lab-track{display:grid;grid-template-columns:repeat(5,1fr);gap:.6rem;position:relative;padding-top:1.6rem}.lab-stage{text-align:center;color:#7e828c;font-size:.75rem;position:relative}.lab-stage i{display:block;margin:.7rem auto 0;width:100%;height:.35rem;border-radius:99px;background:#dfe2e9;position:relative;z-index:1;transition:.4s}.lab-stage:first-child i{border-radius:99px 0 0 99px}.lab-stage:last-child i{border-radius:0 99px 99px 0}.lab-stage.affected i{background:linear-gradient(90deg,#ffb29f,#ff6b54)}.lab-stage.affected{color:#d24d3b}.change-mark{position:absolute;margin-top:-4.45rem;left:9%;display:flex;align-items:center;flex-direction:column;color:#dd5845;font-size:.66rem;transition:left .4s}.change-mark.late{left:67%}.change-mark b{font-size:1.2rem;line-height:1.1}.lab-explanation{margin:2.25rem 0 1rem;font-size:1rem;color:#555a64;line-height:1.55;max-width:800px}.lab-foot{display:flex;align-items:center;gap:.5rem;color:#898d96;font-size:.68rem}.dot{width:.5rem;height:.5rem;border-radius:50%;display:inline-block;margin-left:.55rem}.affected-dot{background:#ff806c}.calm-dot{background:#dfe2e9}
</style>
