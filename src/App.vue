<template>
  <div class="app">
    <h1>Cooking Masterclass Checkout</h1>
    <div class="container">
      <div class="catalogue">
        <CourseCard v-for="course in courses" :key="course.id" :course="course" @add-to-cart="addToCart"/>
      </div>
      <CourseCart
        :cart-items="cart"
        @update-quantity="updateQuantity"
        @remove-item="removeItem"
        @clear-cart="clearCart"
      />
    </div>
  </div>
</template>

<script>
import courses from "./courses.js";
import CourseCard from "./components/CourseCard.vue";
import CourseCart from "./components/CourseCart.vue";

export default {
  name: "App",
  components: { CourseCard, CourseCart },
  data() {
    return { courses, cart: JSON.parse(localStorage.getItem("cart")) || [] };
  },
  methods: {
    addToCart(course) {
      if (!course.available) return;
      const item = this.cart.find(i => i.id === course.id);
      if (item) item.quantity++;
      else this.cart.push({ ...course, quantity: 1 });
      this.saveCart();
    },
    updateQuantity(courseId, qty) {
      const item = this.cart.find(i => i.id === courseId);
      if (item) {
        item.quantity = qty;
        if (item.quantity <= 0) this.removeItem(courseId);
        this.saveCart();
      }
    },
    removeItem(courseId) { this.cart = this.cart.filter(i => i.id !== courseId); this.saveCart(); },
    clearCart() { this.cart = []; this.saveCart(); },
    saveCart() { localStorage.setItem("cart", JSON.stringify(this.cart)); }
  }
};
</script>

<style>
body { margin: 0; font-family: 'Segoe UI', sans-serif; background-color: #f0f2f5; }
.app { max-width: 1400px; margin: auto; padding: 20px; }
h1 { text-align: center; margin-bottom: 25px; color: #333; }
.container { display: grid; grid-template-columns: 2fr 1fr; gap: 20px; }
.catalogue { display: grid; grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); gap: 20px; }
@media (max-width: 1024px) { .container { grid-template-columns: 1fr; } }
</style>
