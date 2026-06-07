<template>
  <div class="editor-page">
    <Toolbar />
    <div class="editor-body">
      <ComponentPanel />
      <Canvas />
      <PropertyPanel />
    </div>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import Toolbar from '../components/Toolbar.vue'
import ComponentPanel from '../components/ComponentPanel.vue'
import Canvas from '../components/Canvas.vue'
import PropertyPanel from '../components/PropertyPanel.vue'
import { useEditorStore } from '../stores/editor.js'

const store = useEditorStore()

onMounted(() => {
  try {
    const tpl = sessionStorage.getItem('datav_template')
    if (tpl) {
      store.importJSON(tpl)
      sessionStorage.removeItem('datav_template')
    }
  } catch (e) {}
})
</script>

<style scoped>
.editor-page {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background: #0d1b2a;
  color: #e0e0e0;
}
.editor-body {
  display: flex;
  flex: 1;
  overflow: hidden;
}
</style>
