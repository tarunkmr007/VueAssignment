<template>
  <div class="tree-node">
    <div class="node-row">
      <div :class="['node-box', {selected: selectedName === node.name}]" @click="handleClick($event)">
        {{ node.name }}
      </div>
    </div>

    <transition name="fade-slide">
      <div v-if="node.children && node.children.length && node.expanded" class="children">
        <tree-node
          v-for="c in node.children"
          :key="c.name"
          :node="c"
          :selected-name="selectedName"
          @select="$emit('select', $event)"
          @toggle="$emit('toggle', $event)"
        />
      </div>
    </transition>
  </div>
</template>

<script>
export default {
  name: 'TreeNode',
  props: {
    node: { type: Object, required: true },
    selectedName: { type: String, default: null }
  },
  emits: ['select', 'toggle'],
  methods: {
    handleClick(e) {
      e.stopPropagation()
      this.$emit('toggle', this.node)
      this.$emit('select', this.node)
    }
  }
}
</script>

<style scoped>
.tree-node { display:flex; align-items:center; position:relative }
.node-row { display:flex; align-items:center; position: relative }
.node-box {
  padding: 14px 22px;
  border: 1px solid #e6e6e6;
  border-radius: 8px;
  background: #fff;
  cursor: pointer;
  min-width: 100px;
  text-align: center;
  font-size: 16px;
  box-shadow: 0 1px 2px rgba(0,0,0,0.04);
}
.node-box.selected { background: #e8f5e9; border-color: #66bb6a }
.children {
  margin-left: 36px;
  display:flex;
  flex-direction:column;
  gap:18px;
  position:relative;
}

.children::before {
  content: '';
  position: absolute;
  left: -17px;
  top: 0;
  bottom: 0;
  width: 1px;
  background: #ececec;
}

.children .tree-node .node-row::before {
  content: '';
  position: absolute;
  left: -16px;
  top: 50%;
  transform: translateY(-50%);
  width: 16px;
  height: 1px;
  background: #ececec;
}

.node-row::after {
  content: '';
  position: absolute;
  left: calc(100% + 0px);
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 1px;
  background: #ececec;
}

/* transition for children */
.fade-slide-enter-active, .fade-slide-leave-active {
  transition: all 260ms ease;
}
.fade-slide-enter-from, .fade-slide-leave-to {
  opacity: 0;
  transform: translateX(-8px);
  max-height: 0;
}
.fade-slide-enter-to, .fade-slide-leave-from {
  opacity: 1;
  transform: translateX(0);
  max-height: 1000px;
}
</style>
