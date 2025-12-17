<template>
  <div class="graph-container">
    <div class="sidebar" v-if="selected && sidebarVisible">
      <div class="sidebar-header">
        <button class="close" @click="closeChildren">✕</button>
      </div>
      <h2>{{ selected.name }}</h2>
      <p>{{ selected.description }}</p>
    </div>

   

    <div class="graph-area" @click.self="deselect">
      <div class="tree-root">
        <div class="root-wrapper">
          <div class="roots">
            <tree-node
              v-for="node in treeRoots"
              :key="node.name"
              :node="node"
              :selected-name="selectedName"
              @select="selectNode"
              @toggle="toggleExpand"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import TreeNode from './TreeNode.vue'

// small helper: build a name->node map and attach children
function buildTree(list) {
  const map = {}
  list.forEach(n => { map[n.name] = { ...n, children: [], expanded: false } })
  const roots = []
  list.forEach(n => {
    const node = map[n.name]
    if (n.parent) {
      const parent = map[n.parent]
      if (parent) parent.children.push(node)
    } else {
      roots.push(node)
    }
  })
  return roots
}

export default {
  name: 'GraphView',
  components: { TreeNode },
  data() {
    return {
      raw: [],
      selected: null,
      treeRoots: [],
      sidebarVisible: true
    }
  },
  computed: {
    selectedName() {
      return this.selected ? this.selected.name : null
    }
  },
  async created() {
    // load data at runtime from public folder
    try {
      const res = await fetch('/data/graph.json')
      const payload = await res.json()
      const list = Array.isArray(payload) ? payload : payload.data || []
      this.raw = list
      this.treeRoots = buildTree(this.raw)
    } catch (err) {
      // fallback to empty
      console.error('Failed to fetch graph.json', err)
    }
  },
  methods: {
    selectNode(node) {
      this.selected = node
    },
    deselect() {
      this.selected = null
    },
    
    toggleExpand(node) {
      if (!node) return
      node.expanded = !node.expanded
    },
    
    closeChildren() {
      if (!this.selected) return
      const collapse = (node) => {
        if (!node) return
        node.expanded = false
        if (node.children && node.children.length) node.children.forEach(collapse)
      }
      if (this.selected.children && this.selected.children.length) this.selected.children.forEach(collapse)
      this.selected.expanded = false
    }
  }
}
</script>

<style scoped>
.graph-container {
  display: flex;
  height: calc(100vh - 40px);
  gap: 16px;
  padding: 20px;
  box-sizing: border-box;
}
.sidebar {
  width: 320px;
  border-right: 1px solid #eee;
  padding: 24px;
  background: #fff;
}
.sidebar-header { position:relative; height:0 }
.close { position:absolute; right:-18px; top:8px; width:36px; height:36px; border-radius:4px; background:#2f3e4a; color:white; border:none; cursor:pointer; display:flex; align-items:center; justify-content:center }
.graph-area { flex: 1; overflow: auto; background: #fafafa; display:flex; align-items:center; justify-content:center; padding: 40px 60px }
.tree-root { display:flex; align-items:center; gap: 24px; padding: 20px 0; width:100% }
.root-wrapper { width: 100%; display:flex; justify-content:center }
.roots { display:flex; gap: 28px; align-items:center; justify-content:center }
.sidebar-toggle {
  position: absolute;
  left: calc(320px + (100vw - 320px)/2 - 16px);
  top: 12px;
  width: 36px;
  height: 36px;
  border-radius: 6px;
  border: none;
  background: #1b5e20;
  color: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.08);
}

.graph-container { position: relative }

.roots { padding-left: 40px }

</style>
