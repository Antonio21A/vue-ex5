<template>
  <div class="course-card">
    <img :src="course.image" :alt="course.title" />
    <div class="card-content">
      <h3>{{ course.title }}</h3>
      <p class="chef">Chef: {{ course.chef }}</p>
      <p class="level">Level: {{ course.level }}</p>
      <p class="price">R {{ course.price.toLocaleString() }}</p>
      <button :disabled="!course.available" @click="$emit('add-to-cart', course)">
        {{ course.available ? 'Add to Cart' : 'Sold Out' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "CourseCard",
  props: { course: Object }
};
</script>

<style scoped>
.course-card {
  display: flex;
  flex-direction: column;
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.15);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}
.course-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}
.course-card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}
.card-content {
  padding: 15px;
}
h3 {
  font-size: 1.3rem;
  margin: 0 0 8px;
  color: #222;
}
.chef, .level {
  font-size: 0.95rem;
  color: #555;
  margin-bottom: 5px;
}
.price {
  font-weight: bold;
  color: #1e7e34;
  margin-bottom: 10px;
  font-size: 1rem;
}
button {
  width: 100%;
  padding: 10px 0;
  background-color: #007bff;
  color: #fff;
  font-weight: bold;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.2s;
}
button:hover:not(:disabled) {
  background-color: #0056b3;
}
button:disabled {
  background-color: #aaa;
  cursor: not-allowed;
}
</style>
