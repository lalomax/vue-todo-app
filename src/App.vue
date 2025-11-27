<template>
  <div class="shopping-list">
    <div class="header">
      <h1>{{ header || 'Welcome' }}</h1>
      <button v-if="editing" @click="doEdit(false)" class="btn btn-cancel">
        Cancel
      </button>
      <button v-else @click="doEdit(true)" class="btn btn-primary">
        Add Item
      </button>
    </div>
    <form v-if="editing" class="add-item-form" @submit.prevent="addItem">
      <input 
        type="text" 
        @keyup.enter="addItem" 
        v-model="newItem" 
        placeholder="Add an item" 
      />
      <p class="counter">{{ charactercount }}/200</p>
      <button :disabled="newItem.length <= 5" class="btn btn-primary">Add</button>
    </form>
    <ul>
      <li 
        v-for="item in reversedItems" 
        :key="item.id" 
        :class="{'strikeout': item.purchased}" 
        @click="togglePurchased(item)"
      >
        {{ item.label }}
      </li>
    </ul>
    <p v-if="!items.length">You've bought all your items</p>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      header: 'Shopping List!',
      editing: false,
      newItem: '',
      items: [
        { id: 1, label: 'Milk', purchased: false },
        { id: 2, label: 'Eggs', purchased: false },
        { id: 3, label: 'Bread', purchased: true },
      ],
    };
  },
  computed: {
    charactercount() {
      return this.newItem.length;
    },
    reversedItems() {
      return this.items.slice().reverse();
    },
  },
  methods: {
    addItem() {
      if (!this.newItem) return;
      this.items.push({ id: this.items.length + 1, label: this.newItem });
      this.newItem = '';
    },
    doEdit(editing) {
      this.editing = editing;
      this.newItem = '';
    },
    togglePurchased(item) {
      item.purchased = !item.purchased;
    },
  },
};
</script>

<style scoped>
.shopping-list {
  background: #fff;
  padding: 2rem;
  margin: 1rem;
  border-radius: 3px;
  box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.12), 0 2px 4px 0 rgba(0, 0, 0, 0.08);
  width: 95%;
  max-width: 900px;
}

h1 {
  color: #3d4852;
  margin: 0;
}

ul {
  list-style: none;
  padding: 0;
}

li, p {
  display: flex;
  align-items: center;
  line-height: 1.75;
  letter-spacing: 0.5px;
  color: #3d4852;
  font-size: 1.25rem;
  cursor: pointer;
  transition: all 0.1s ease-in;
}

li:hover {
  color: #22292f;
}

.add-item-form,
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1rem;
}

.add-item-form {
  gap: 10px;
  flex-wrap: wrap;
}

.add-item-form input {
  flex-grow: 1;
  min-width: 200px;
  border-radius: 3px;
  box-shadow: 0 2px 4px 0 rgba(0, 0, 0, 0.1);
  border: 1px solid #f1f5f8;
  color: #606f7b;
  padding: 0.5rem 0.75rem;
  box-sizing: border-box;
  font-size: 1rem;
  letter-spacing: 0.5px;
}

.counter {
  font-size: 0.8rem;
  padding: 0 10px;
  margin: 0;
  color: #606f7b;
}

.btn {
  border: none;
  border-radius: 3px;
  padding: 0.5rem 0.75rem;
  flex-shrink: 0;
  cursor: pointer;
  font-size: 0.9rem;
  letter-spacing: 0.5px;
  transition: all 0.1s ease-in;
}

.btn[disabled] {
  background: #8795a1;
  cursor: not-allowed;
}

.btn[disabled]:hover {
  background: #606f7b;
}

.btn-primary {
  background: #6cb2eb;
  color: #fff;
}

.btn-primary:hover:not(:disabled) {
  background: #3490dc;
}

.btn-cancel {
  background: #ef5753;
  color: #fff;
}

.btn-cancel:hover {
  background: #e3342f;
}

.strikeout {
  text-decoration: line-through;
  color: #b8c2cc;
}

.strikeout:hover {
  color: #8795a1;
}
</style>
