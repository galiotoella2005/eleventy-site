---
title: Explore the best rated wearables
order: 6
---

<is-land on:visible>

<div id="gallery" v-scope="{ active: 'all' }">
  <div class="filters">
    <button @click="active = 'all'" :class="{ on: active === 'all' }" :aria-pressed="active === 'all'">All</button>
    <button @click="active = 'smartwatches'" :class="{ on: active === 'smartwatches' }" :aria-pressed="active === 'sketches'">Smartwatches</button>
    <button @click="active = 'vr'" :class="{ on: active === 'vr' }" :aria-pressed="active === 'vr'">VR headsets</button>
    <button @click="active = 'type'" :class="{ on: active === 'type' }" :aria-pressed="active === 'type'">Type</button>
  </div>
  <section class="topic" v-show="active === 'all' || active === 'smartwatches'">
    <h3>Smartwatches</h3>
    <img src="garmin.webp" alt="Image of Garmin Fenix 7 Pro">
    <img src="withingswatch.avif" alt="Image of Withings ScanWatch 2">
  </section>
  <section class="topic" v-show="active === 'all' || active === 'vr'">
    <h3>VR headsets</h3>
    <img src="images/photos/vrheadset_girl.jpg" alt="Girl wearing a VR headset with a colorful background">
    <img src="images/photos/vrheadset_pink.jpeg" alt="Vr headset with colorful background">
  </section>
  <section class="topic" v-show="active === 'all' || active === 'type'">
    <h3>Type</h3>
    <img src="images/type/smartwatch.jpeg" alt="$ wrists with smartwatches on all">
    <img src="images/type/smartwatch2.jpeg" alt="Smartwatch with a colorful background">
  </section>
</div>

  <template data-island>
    <script type="module">
      import { createApp } from './js/petite-vue.js'
      createApp().mount('#gallery')
    </script>
  </template>

</is-land>

If you would like to read more about **why** these devices are the top rated <a href="https://medium.com/@hassanali001/wearable-tech-that-doesnt-harvest-your-soul-a-ranked-list-of-privacy-conscious-devices-4b18072ed68a">read more here</a>

Check out my zotero library <a href="https://www.zotero.org/groups/6650821/tech_issue_research/library">click here</a>