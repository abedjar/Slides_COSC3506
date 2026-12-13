<script setup>
import { ref } from 'vue'
const current = ref(2)
const levels = [
  { name:'Ad hoc', detail:'Outcomes depend heavily on individuals and local workarounds.' },
  { name:'Repeatable', detail:'Teams can repeat useful practices across similar projects.' },
  { name:'Defined', detail:'Shared processes are described and used across the organization.' },
  { name:'Measured', detail:'Teams use evidence to understand process performance.' },
  { name:'Improving', detail:'The organization deliberately changes its process using what it learns.' },
]
</script>
<template>
  <div class="maturity-ladder">
    <button v-for="(level,i) in levels" :key="level.name" :class="{active:current===i}" @click="current=i"><span class="ml-index">0{{i+1}}</span><span class="ml-name">{{ level.name }}</span><i :style="{width:`${42+i*12}%`}"></i></button>
    <p><strong>{{ levels[current].name }}:</strong> {{ levels[current].detail }}</p>
    <small>Maturity describes how an organization works. It does not certify that a specific product is good.</small>
  </div>
</template>
<style scoped>
.maturity-ladder{color:#17181c}.maturity-ladder button{width:100%;display:grid;grid-template-columns:2.8rem 7.5rem 1fr;align-items:center;gap:.6rem;padding:.35rem .5rem;border:0;background:transparent;text-align:left;border-radius:.5rem;cursor:pointer;color:#878b94;font:inherit}.maturity-ladder button.active{background:#f1f4fa;color:#17181c}.ml-index{font-size:.66rem;color:#a0a3ab}.ml-name{font-size:.82rem;font-weight:600;text-transform:capitalize}.maturity-ladder i{height:.42rem;background:linear-gradient(90deg,#b7cbff,#246bfd);border-radius:99px;transition:width .4s}.maturity-ladder p{font-size:.94rem;line-height:1.45;color:#5d626c;margin:1rem .5rem .45rem}.maturity-ladder p strong{color:#17181c}.maturity-ladder small{display:block;color:#8a8e97;font-size:.68rem;margin:.3rem .5rem}
</style>
