<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();
</script>

<div class="relative flex h-full w-full items-center overflow-hidden text-slate-900 select-none">
  <div class="pointer-events-none absolute inset-x-0 top-1/2 h-64 -translate-y-1/2 overflow-hidden" aria-hidden="true">
    <svg viewBox="0 0 2880 320" preserveAspectRatio="none" class="wave-flow-a absolute inset-0 h-full w-[200%]">
      <path
        d="M 0 160 Q 180 60, 360 160 T 720 160 T 1080 160 T 1440 160 T 1800 160 T 2160 160 T 2520 160 T 2880 160"
        class="fill-none stroke-blue-900/20 stroke-[1.75]"
      ></path>
    </svg>
    <svg viewBox="0 0 2880 320" preserveAspectRatio="none" class="wave-flow-b absolute inset-0 h-full w-[200%]">
      <path
        d="M 0 180 Q 240 280, 480 180 T 960 180 T 1440 180 T 1920 180 T 2400 180 T 2880 180"
        class="fill-none stroke-blue-800/15 stroke-[1.25]"
      ></path>
    </svg>
    <svg viewBox="0 0 2880 320" preserveAspectRatio="none" class="wave-flow-c absolute inset-0 h-full w-[200%]">
      <path
        d="M 0 145 Q 120 95, 240 145 T 480 145 T 720 145 T 960 145 T 1200 145 T 1440 145 T 1680 145 T 1920 145 T 2160 145 T 2400 145 T 2640 145 T 2880 145"
        class="fill-none stroke-indigo-900/10 stroke-[1]"
      ></path>
    </svg>
  </div>

  <div
    class={[
      "relative z-10 mx-auto w-full max-w-5xl px-8 lg:px-16 lg:pt-16 transition-opacity duration-700",
      active ? "opacity-100" : "opacity-85"
    ]}
  >
    <a href="hikaru" class="group inline-block">
      <h2 class="text-7xl font-bold tracking-tight text-slate-900 transition-transform duration-300 group-hover:-translate-y-0.5 sm:text-8xl lg:text-9xl">
        hikaru
      </h2>
      <span class="mt-2 block h-0.5 w-0 bg-slate-900/60 transition-all duration-300 group-hover:w-full"></span>
    </a>

    <p class="translate-x-2 -translate-y-1 text-sm tracking-wide text-slate-700/80 sm:text-base lg:translate-x-4">
      music · vocal synth · streams
    </p>

    <p class="mt-8 max-w-sm text-sm leading-relaxed text-slate-700/80 sm:text-base">
      Music production, vocal synth, and variety/puzzle streams under one roof.
    </p>
  </div>
</div>

<style lang="scss">
  .wave-flow-a {
    animation: waveFlowLeft 9s linear infinite;
  }

  .wave-flow-b {
    animation: waveFlowRight 14s linear infinite;
  }

  .wave-flow-c {
    animation: waveFlowLeft 6.5s linear infinite;
  }

  @keyframes waveFlowLeft {
    from {
      transform: translateX(0);
    }
    to {
      transform: translateX(-50%);
    }
  }

  @keyframes waveFlowRight {
    from {
      transform: translateX(-50%);
    }
    to {
      transform: translateX(0);
    }
  }
</style>
