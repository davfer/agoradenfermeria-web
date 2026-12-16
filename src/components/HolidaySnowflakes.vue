<template>
  <div v-if="showSnowflakes" class="snowflakes" aria-hidden="true">
    <div
      v-for="(flake, index) in snowflakes"
      :key="index"
      class="snowflake"
      :style="{
        left: flake.left,
        opacity: flake.opacity,
        animationDuration: flake.fallDuration,
        animationDelay: flake.fallDelay,
      }"
    >
      <div
        class="snowflake__inner"
        :style="{
          width: flake.size,
          height: flake.size,
          animationDuration: flake.swayDuration,
          animationDelay: flake.swayDelay,
        }"
      >
        <svg
          v-if="flake.variant === 'crystal'"
          viewBox="0 0 24 24"
          class="snowflake__svg"
          fill="none"
          stroke="currentColor"
          stroke-width="1.6"
          stroke-linecap="round"
        >
          <path d="M12 2v20M4.93 6.5l14.14 11M19.07 6.5L4.93 17.5" />
          <path d="M9.5 4.2L12 6.5l2.5-2.3M9.5 19.8L12 17.5l2.5 2.3" />
          <path d="M4.2 9.5L7.2 8.2 6.8 5.2M19.8 14.5l-3 1.3.4 3" />
          <path d="M17.2 5.2l-.4 3 3 1.3M6.8 18.8l.4-3-3-1.3" />
        </svg>
        <svg
          v-else
          viewBox="0 0 16 16"
          class="snowflake__svg"
          fill="currentColor"
        >
          <circle cx="8" cy="8" r="5" />
        </svg>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
interface Snowflake {
  left: string;
  size: string;
  opacity: number;
  fallDuration: string;
  fallDelay: string;
  swayDuration: string;
  swayDelay: string;
  variant: "crystal" | "dot";
}

// Hide snowflakes from January 8, 2027 (00:00 local time) onwards
const showSnowflakes = new Date() < new Date(2027, 0, 8);

const snowflakes: Snowflake[] = [
  { left: "3%", size: "16px", opacity: 0.8, fallDuration: "12s", fallDelay: "-3s", swayDuration: "4.5s", swayDelay: "-1s", variant: "crystal" },
  { left: "7%", size: "10px", opacity: 0.55, fallDuration: "15s", fallDelay: "-9s", swayDuration: "5.5s", swayDelay: "-2s", variant: "dot" },
  { left: "11%", size: "20px", opacity: 0.85, fallDuration: "10.5s", fallDelay: "-5s", swayDuration: "4s", swayDelay: "-0.5s", variant: "crystal" },
  { left: "15%", size: "12px", opacity: 0.65, fallDuration: "14s", fallDelay: "-11s", swayDuration: "6s", swayDelay: "-3s", variant: "dot" },
  { left: "19%", size: "18px", opacity: 0.75, fallDuration: "11.5s", fallDelay: "-2s", swayDuration: "5s", swayDelay: "-1.5s", variant: "crystal" },
  { left: "23%", size: "11px", opacity: 0.5, fallDuration: "16.5s", fallDelay: "-14s", swayDuration: "4.8s", swayDelay: "-2.2s", variant: "dot" },
  { left: "27%", size: "15px", opacity: 0.7, fallDuration: "13s", fallDelay: "-7s", swayDuration: "5.2s", swayDelay: "-0.8s", variant: "crystal" },
  { left: "31%", size: "10px", opacity: 0.6, fallDuration: "17s", fallDelay: "-4s", swayDuration: "6.5s", swayDelay: "-3.5s", variant: "dot" },
  { left: "35%", size: "22px", opacity: 0.9, fallDuration: "9.5s", fallDelay: "-8s", swayDuration: "3.8s", swayDelay: "-1.2s", variant: "crystal" },
  { left: "39%", size: "13px", opacity: 0.65, fallDuration: "14.5s", fallDelay: "-16s", swayDuration: "5.4s", swayDelay: "-2.6s", variant: "crystal" },
  { left: "43%", size: "10px", opacity: 0.5, fallDuration: "16s", fallDelay: "-6s", swayDuration: "4.6s", swayDelay: "-1.8s", variant: "dot" },
  { left: "47%", size: "17px", opacity: 0.8, fallDuration: "11s", fallDelay: "-12s", swayDuration: "5.8s", swayDelay: "-0.4s", variant: "crystal" },
  { left: "51%", size: "12px", opacity: 0.6, fallDuration: "13.5s", fallDelay: "-1s", swayDuration: "4.2s", swayDelay: "-2.1s", variant: "dot" },
  { left: "55%", size: "19px", opacity: 0.85, fallDuration: "10s", fallDelay: "-10s", swayDuration: "5s", swayDelay: "-3.1s", variant: "crystal" },
  { left: "59%", size: "11px", opacity: 0.55, fallDuration: "15.5s", fallDelay: "-13s", swayDuration: "6.2s", swayDelay: "-1.4s", variant: "dot" },
  { left: "63%", size: "16px", opacity: 0.75, fallDuration: "12.5s", fallDelay: "-3.5s", swayDuration: "4.4s", swayDelay: "-2.8s", variant: "crystal" },
  { left: "67%", size: "14px", opacity: 0.7, fallDuration: "14s", fallDelay: "-8.5s", swayDuration: "5.6s", swayDelay: "-0.9s", variant: "crystal" },
  { left: "71%", size: "10px", opacity: 0.45, fallDuration: "18s", fallDelay: "-17s", swayDuration: "7s", swayDelay: "-2.5s", variant: "dot" },
  { left: "75%", size: "21px", opacity: 0.85, fallDuration: "9.8s", fallDelay: "-5.5s", swayDuration: "4.1s", swayDelay: "-1.7s", variant: "crystal" },
  { left: "79%", size: "12px", opacity: 0.6, fallDuration: "15s", fallDelay: "-11.5s", swayDuration: "5.3s", swayDelay: "-3.3s", variant: "dot" },
  { left: "83%", size: "17px", opacity: 0.8, fallDuration: "11.8s", fallDelay: "-0.5s", swayDuration: "4.7s", swayDelay: "-0.6s", variant: "crystal" },
  { left: "87%", size: "11px", opacity: 0.55, fallDuration: "16s", fallDelay: "-9.5s", swayDuration: "6.1s", swayDelay: "-2.3s", variant: "dot" },
  { left: "91%", size: "18px", opacity: 0.8, fallDuration: "10.8s", fallDelay: "-14.5s", swayDuration: "4.3s", swayDelay: "-1.1s", variant: "crystal" },
  { left: "95%", size: "13px", opacity: 0.65, fallDuration: "13.2s", fallDelay: "-6.5s", swayDuration: "5.9s", swayDelay: "-2.9s", variant: "dot" },
  { left: "5%", size: "14px", opacity: 0.7, fallDuration: "13.8s", fallDelay: "-15.5s", swayDuration: "4.9s", swayDelay: "-1.9s", variant: "crystal" },
  { left: "29%", size: "15px", opacity: 0.75, fallDuration: "12.2s", fallDelay: "-18s", swayDuration: "3.9s", swayDelay: "-0.7s", variant: "crystal" },
  { left: "61%", size: "13px", opacity: 0.6, fallDuration: "14.8s", fallDelay: "-4.5s", swayDuration: "5.7s", swayDelay: "-3.4s", variant: "dot" },
  { left: "97%", size: "16px", opacity: 0.75, fallDuration: "12.8s", fallDelay: "-7.5s", swayDuration: "4.5s", swayDelay: "-1.6s", variant: "crystal" },
];
</script>

<style scoped>
.snowflakes {
  position: fixed;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 1500;
}

.snowflake {
  position: absolute;
  top: -32px;
  will-change: transform;
  animation-name: snowfall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}

.snowflake__inner {
  color: #ffffff;
  filter: drop-shadow(0 1px 3px rgba(55, 95, 35, 0.45));
  will-change: transform;
  animation-name: snowsway;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
}

.snowflake__svg {
  display: block;
  width: 100%;
  height: 100%;
}

@keyframes snowfall {
  0% {
    transform: translate3d(0, 0, 0);
  }
  100% {
    transform: translate3d(0, calc(100vh + 64px), 0);
  }
}

@keyframes snowsway {
  0%,
  100% {
    transform: translate3d(-14px, 0, 0) rotate(0deg);
  }
  50% {
    transform: translate3d(14px, 0, 0) rotate(180deg);
  }
}

@media (max-width: 600px) {
  .snowflake:nth-child(even) {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .snowflakes {
    display: none;
  }
}
</style>
