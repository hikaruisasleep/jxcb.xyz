<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();
</script>

<div class="crystx-shell relative h-full w-full overflow-hidden text-white select-none">
  <span class="pointer-events-none absolute top-5 left-5 font-hud text-xs text-white/40 lg:top-20">+</span>
  <span class="pointer-events-none absolute top-5 right-5 font-hud text-xs text-white/40 lg:top-20">+</span>
  <span class="pointer-events-none absolute bottom-5 left-5 font-hud text-xs text-white/40">+</span>
  <span class="pointer-events-none absolute bottom-5 right-5 font-hud text-xs text-white/40">+</span>

  <div
    class={[
      "relative z-10 mx-auto flex h-full max-w-6xl flex-col justify-between px-6 py-8 lg:px-12 lg:pt-20 lg:pb-10 transition-opacity duration-500",
      active ? "opacity-100" : "opacity-90"
    ]}
  >
    <div class="flex items-center justify-between font-hud text-[11px] tracking-[0.22em] text-white/60 uppercase">
      <span>03 // CRYSTXLLIZE.SYS</span>
      <span class="hidden sm:inline">60FPS // SYNC: BEAT</span>
      <span>LYRIC-EDIT</span>
    </div>

    <div class="my-auto grid place-items-center">
      <svg
        viewBox="0 0 100 100"
        class="pointer-events-none h-56 w-56 opacity-25 sm:h-72 sm:w-72"
        style="grid-area: 1 / 1 / 1 / 1;"
        aria-hidden="true"
      >
        <polygon
          points="50,0 100,30 100,70 50,100 0,70 0,25"
          class="crystal-spin fill-none stroke-white stroke-[0.5]"
        ></polygon>
      </svg>

      <svg
        viewBox="0 0 100 100"
        class="h-44 w-44 border-2 border-white/90 sm:h-56 sm:w-56"
        style="grid-area: 1 / 1 / 1 / 1;"
        aria-hidden="true"
      >
        <polygon
          points="50,0 100,30 100,70 50,100 0,70 0,25"
          class="fill-none stroke-white stroke-1"
        ></polygon>
        <line x1="50" y1="0" x2="50" y2="100" class="stroke-white/25 stroke-[0.5]"></line>
        <line x1="0" y1="25" x2="100" y2="70" class="stroke-white/25 stroke-[0.5]"></line>
        <line x1="100" y1="30" x2="0" y2="70" class="stroke-white/25 stroke-[0.5]"></line>
      </svg>

      <div style="grid-area: 1 / 1 / 1 / 1;" class="z-10 px-4 text-center">
        <a href="/crystallize" class="group flex flex-col items-center gap-2">
          <p class="font-hud text-4xl font-bold tracking-tight text-white transition-all duration-300 group-hover:tracking-widest sm:text-6xl">
            crystxllize
          </p>
          <p class="font-hud max-w-md text-xs italic text-white/80 sm:text-sm">
            micro-visual lyric edits &amp; high-impact rhythmic typography
          </p>
        </a>
      </div>
    </div>

    <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
      <div class="flex flex-1 items-center gap-3 font-hud text-[10px] tracking-widest text-white/50">
        <span>00:00</span>
        <div class="relative h-px flex-1 bg-white/25">
          <div class="timeline-playhead absolute top-1/2 left-1/3 h-2 w-2 -translate-y-1/2 bg-white"></div>
        </div>
        <span>00:15</span>
      </div>

      <a
        href="/crystallize"
        class="inline-flex items-center justify-center gap-2 border border-white bg-white px-5 py-2 font-hud text-xs font-bold tracking-[0.18em] text-black uppercase transition-colors hover:bg-black hover:text-white"
      >
        <span>ENTER ARCHIVE</span>
        <span aria-hidden="true">↗</span>
      </a>
    </div>
  </div>
</div>

<style lang="scss">
  .font-hud {
    font-family: 'SFMono', 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
  }

  .crystal-spin {
    transform-origin: 50% 50%;
    animation: crystalSlowSpin 28s linear infinite;
  }

  .timeline-playhead {
    animation: playheadPulse 2.4s ease-in-out infinite;
  }

  @keyframes crystalSlowSpin {
    from {
      transform: rotate(0deg) scale(1.08);
    }
    to {
      transform: rotate(360deg) scale(1.08);
    }
  }

  @keyframes playheadPulse {
    0%,
    100% {
      opacity: 1;
    }
    50% {
      opacity: 0.35;
    }
  }
</style>
