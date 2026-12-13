<script setup>
import { ref } from 'vue'
const focus = ref(0)
const rows = [
  { left:'User need', right:'Acceptance test', note:'Does it solve the customer’s problem?' },
  { left:'System requirements', right:'System test', note:'Do the parts work as one system?' },
  { left:'Architecture & design', right:'Integration test', note:'Do components work together at their boundaries?' },
  { left:'Component design', right:'Unit test', note:'Does each component behave as intended?' },
]
</script>
<template>
  <div class="testing-map">
    <div class="vm-head"><span>Define the system</span><span>Check the system</span></div>
    <button v-for="(row,i) in rows" :key="row.left" class="vm-row" :class="{selected:focus===i}" @click="focus=i">
      <span class="vm-side left">{{ row.left }}</span><span class="vm-link"><i></i><b>›</b></span><span class="vm-side right">{{ row.right }}</span>
    </button>
    <p class="vm-note"><strong>{{ rows[focus].right }} asks:</strong> {{ rows[focus].note }}</p>
    <div class="vm-caption">The V shape links a design decision to evidence that can test it.</div>
  </div>
</template>
<style scoped>
.testing-map{color:#17181c}.vm-head{display:flex;justify-content:space-between;color:#868a93;font-size:.68rem;text-transform:uppercase;letter-spacing:.1em;padding:0 .6rem .6rem}.vm-row{width:100%;display:grid;grid-template-columns:1fr .55fr 1fr;align-items:center;border:0;background:transparent;padding:.58rem;border-radius:.6rem;text-align:left;cursor:pointer;color:#777b84;font:inherit;transition:.2s}.vm-row.selected{background:#edf3ff;color:#17181c}.vm-side{font-size:.84rem;font-weight:600}.vm-side.right{text-align:right}.vm-link{display:flex;align-items:center;justify-content:center;color:#aab0bc}.vm-link i{height:1px;background:currentColor;width:80%}.vm-link b{font-size:1rem;font-weight:400;margin-left:-.3rem}.vm-note{margin:1.1rem 0 .3rem;padding:.85rem 1rem;border-left:2px solid #246bfd;color:#60646e;font-size:.9rem;line-height:1.4}.vm-note strong{color:#17181c}.vm-caption{color:#91949d;font-size:.68rem;margin-top:.65rem}
</style>
