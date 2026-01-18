<template>
  <section
    class="min-h-screen max-w-screen overflow-hidden flex flex-col justify-center items-center cbg"
  >
    <h1 class="font-bold text-5xl text-black bangla mt-3.5">📿 তসবিহ গণনা</h1>

    <div
      class="mt-5 p-2.5 w-75 md:w-150 bg-white rounded-xl shadow-lg shadow-gray-400 text-center"
    >
      <h2 class="text-2xl md:text-4xl text-amber-700 arabic font-bold">
        سُبْحَانَ اللَّهِ
      </h2>
      <h3 class="text-xl md:text-2xl mt-3.5 bangla">সুবহা-নাল্লহ</h3>
      <p class="text-4xl md:text-6xl mt-2 text-amber-800 font-black">{{ container[0].count }}</p>
      <div class="h-7.5 w-[14%] md:w-[8%] rounded-full bg-amber-900 text-white text-2sm font-semibold relative left-[43%] md:left-[46%] mt-2.5 flex items-center justify-center">33</div>
      <div class="w-full h-3 bg-amber-100 mt-3.5 rounded-full">
        <div class="h-full rounded-full bg-amber-900"
        :style="{width:`${(container[0].count.value / 33)*100}%`}"
        >
      </div>
      </div>
      <div class="w-full mt-4.5 flex justify-between gap-[2%]">
        <button
        :disabled="container[0].count.value>=33"
        :class="container[0].count.value>=33? 'cursor-not-allowed hover:bg-amber-400':'cursor-pointer hover:bg-amber-600'"
        @click="increase(container[0].id)"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl  hover:border-none hover:text-white"
        >
          +১
        </button>
        <button
        @click="reset(container[0].id)"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl cursor-pointer hover:bg-red-300"
        >
          পুনরায়
        </button>
      </div>
    </div>

    <div
      class="mt-5 p-2.5 w-75 md:w-150 bg-white rounded-xl shadow-lg shadow-gray-400 text-center"
    >
      <h2 class="text-2xl md:text-4xl text-green-700 arabic font-bold">
        الْحَمْدُ لِلَّهِ
      </h2>
      <h3 class="text-xl md:text-2xl mt-3.5 bangla">আলহামদুলিল্লাহ</h3>
      <p class="text-4xl md:text-6xl mt-2 text-green-800 font-black">{{ container[1].count }}</p>
      <div class="h-7.5  rounded-full bg-green-900 text-white text-2sm font-semibold relative w-[14%] md:w-[8%] left-[43%] md:left-[46%] mt-2.5 flex items-center justify-center">33</div>
      <div class="w-full h-3 bg-green-100 mt-3.5 rounded-full">
         <div class="h-full rounded-full bg-green-900"
        :style="{width:`${(container[1].count.value / 33)*100}%`}"
        >
      </div>
      </div>
      <div class="w-full mt-4.5 flex justify-between gap-[2%]">
        <button
         :disabled="container[1].count.value>=33"
        :class="container[1].count.value>=33? 'cursor-not-allowed hover:bg-green-400':'cursor-pointer hover:bg-green-600'"
        @click="increase(container[1].id)"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl  hover:border-none hover:text-white"
        >
          +১
        </button>
        <button
        @click="reset(container[1].id)"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl cursor-pointer hover:bg-red-300"
        >
          পুনরায়
        </button>
      </div>
    </div>

    <div
      class="mt-5 p-2.5 w-75 md:w-150 bg-white rounded-xl shadow-lg shadow-gray-400 text-center"
    >
      <h2 class="text-2xl md:text-4xl text-blue-700 arabic font-bold">
        اللَّهُ أَكْبَرُ
      </h2>
      <h3 class="text-xl md:text-2xl mt-3.5 bangla">আল্লহু আকবার</h3>
      <p class="text-4xl md:text-6xl mt-2 text-blue-800 font-black">{{ container[2].count }}</p>
      <div class="h-7.5 rounded-full bg-blue-900 text-white text-2sm font-semibold relative w-[14%] md:w-[8%] left-[43%] md:left-[46%] mt-2.5 flex items-center justify-center">34</div>
      <div class="w-full h-3 bg-blue-100 mt-3.5 rounded-full">
         <div class="h-full rounded-full bg-blue-900"
        :style="{width:`${(container[2].count.value / 34)*100}%`}"
        >
      </div>
      </div>
      <div class="w-full mt-4.5 flex justify-between gap-[2%]">
        <button
        :disabled="container[2].count.value>=34"
        @click="increase(container[2].id)"
        :class="container[2].count.value>=34? 'cursor-not-allowed hover:bg-blue-400':'cursor-pointer hover:bg-blue-600'"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl  hover:border-none hover:text-white"
        >
          +১
        </button>
        <button
        @click="reset(container[2].id)"
          class="w-[49%] h-10 border rounded-2xl bangla text-xl md:text-2xl cursor-pointer hover:bg-red-300"
        >
          পুনরায়
        </button>
      </div>
    </div>

     <div class="mt-4 text-center">
      <p class="text-gray-700">
        Developed by
        <a 
          href="https://github.com/fatintawsifhoque" 
          target="_blank" 
          class="text-blue-800 font-bold hover:underline"
        >
          Fatin Tawsif Hoque
        </a>
      </p>
    </div>
  </section>
</template>

<script setup>
import { ref } from "vue";

let container = [
  {
    id: 0,
    main: 'subhanallah',
    count: ref(0),
  },
  {
    id: 1,
    main: 'alhamdulillah',
    count: ref(0),
  },
  {
    id: 2,
    main: 'allhu akbar',
    count: ref(0),
  },
];

const increase = (num)=>{
container[num].count.value++
}

const reset = (num) => {
  container[num].count.value =0
}
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Galada&display=swap");
.bangla {
  font-family: "Galada", cursive;
}
.arabic {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

.cbg {
  background-image: radial-gradient(
    circle farthest-corner at 10% 20%,
    rgba(255, 192, 203, 1) 0%,
    rgba(203, 160, 236, 1) 96.6%
  );
}
</style>
