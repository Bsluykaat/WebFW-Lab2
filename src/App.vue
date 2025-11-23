<script setup lang="jsx">
import HelloWorld from './components/HelloWorld.vue'

import Button from './components/Button.vue'
import SearchableDropdown from './components/SearchableDropdown.vue'

const countries = ["Україна", "Польща", "Німеччина", "Франція", "Іспанія"];

function CustomItem({ item }) {
  return (
    <div class="flex items-center gap-2">
      🌍 {{ item }}
    </div>
  );
}
</script>

<template>
    <section>
      <h2 class="text-xl font-semibold mb-3">Button</h2>
      <div class="flex gap-4">
        <Button label="Primary" color="primary" icon="" />
        <Button label="Red" color="red" />
        <Button label="Large" size="lg" />
        <Button label="З іконкою" color="green" icon="🔥" />
      </div>
    </section>

    <section>
      <h2 class="text-xl font-semibold mb-3">SearchableDropdown</h2>

      <SearchableDropdown
        :items="countries"
        @select="console.log('Вибрано:', $event)"
      />

      <SearchableDropdown
        multiple
        placeholder="Виберіть декілька"
        :items="countries"
        @select="console.log('Мультивибір:', $event)"
      />

      <SearchableDropdown
        :items="countries"
        :renderItem="({ item }) => h('div', { class: 'flex gap-2 items-center' }, ['🌍', item])"
      />
    </section>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
