<template>
  <div class="course-cart">
    <h2>Course Cart</h2>
    <div v-if="cartItems.length === 0" class="empty-cart">Your cart is empty 🛒</div>
    <div v-else>
      <div v-for="item in cartItems" :key="item.id" class="cart-item">
        <div class="item-info">
          <p class="item-title">{{ item.title }}</p>
          <p class="item-price">R {{ item.price.toLocaleString() }}</p>
        </div>
        <div class="item-controls">
          <input type="number" min="1" v-model.number="item.quantity" @change="updateQuantity(item.id, item.quantity)" />
          <p class="line-total">Line Total: R {{ (item.price * item.quantity).toLocaleString() }}</p>
          <button @click="$emit('remove-item', item.id)">Remove</button>
        </div>
      </div>
      <hr />
      <div class="totals">
        <p>Subtotal: R {{ subtotal.toLocaleString() }}</p>
        <p>Tax (15% VAT): R {{ tax.toLocaleString() }}</p>
        <p><strong>Grand Total: R {{ grandTotal.toLocaleString() }}</strong></p>
      </div>
      <button class="clear-btn" @click="$emit('clear-cart')">Clear Cart</button>
    </div>
  </div>
</template>

<script>
export default {
  name: "CourseCart",
  props: { cartItems: Array },
  computed: {
    subtotal() { return this.cartItems.reduce((sum, item) => sum + item.price * item.quantity, 0); },
    tax() { return this.subtotal * 0.15; },
    grandTotal() { return this.subtotal + this.tax; }
  },
  methods: {
    updateQuantity(id, qty) { this.$emit("update-quantity", id, qty); }
  }
};
</script>

<style scoped>
.course-cart {
  background-color: #f8f9fa;
  color: #222;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 6px 15px rgba(0,0,0,0.15);
}
h2 { margin-bottom: 15px; color: #333; text-align: center; }
.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid #ddd;
}
.item-info p, .item-controls p {
  margin: 4px 0;
}
.item-title { font-weight: bold; color: #111; }
.item-price, .line-total { color: #333; }
.item-controls input {
  width: 60px;
  padding: 4px;
  margin-bottom: 5px;
  border-radius: 4px;
  border: 1px solid #ccc;
}
button {
  padding: 6px 10px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 5px;
  background-color: #007bff;
  color: white;
  transition: background-color 0.2s;
}
button:hover { background-color: #0056b3; }
button.clear-btn { width: 100%; margin-top: 10px; }
.empty-cart { text-align: center; color: #555; font-size: 1rem; }
.totals p { margin: 5px 0; font-weight: bold; color: #222; }
hr { border: none; border-top: 1px solid #ccc; margin: 15px 0; }
</style>
