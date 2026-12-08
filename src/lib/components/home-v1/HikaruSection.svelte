<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();
</script>

<div class="hikaru-shell relative h-full w-full overflow-hidden text-slate-900 select-none">
  <div class="pointer-events-none absolute -top-20 -left-16 h-72 w-72 rounded-full bg-white/60 blur-3xl"></div>
  <div class="pointer-events-none absolute -bottom-24 -right-12 h-80 w-80 rounded-full bg-blue-300/40 blur-3xl"></div>

  <div
    class={[
      "relative z-10 mx-auto flex h-full max-w-5xl flex-col justify-between px-6 py-8 lg:px-12 lg:pt-20 lg:pb-10 transition-all duration-700",
      active ? "opacity-100" : "opacity-90"
    ]}
  >
    <div class="flex items-center justify-between">
      <span class="inline-flex items-center gap-2 rounded-full bg-white/80 px-3.5 py-1 font-creator text-xs font-bold tracking-wide text-blue-700 shadow-sm backdrop-blur-sm">
        <span class="h-2 w-2 rounded-full bg-pink-500"></span>
        CREATOR UMBRELLA // MUSIC · STREAMS
      </span>
      <span class="hidden sm:inline font-creator text-xs font-semibold text-slate-600">04 // HIKARU</span>
    </div>

    <div class="my-auto flex flex-col gap-6 lg:gap-8">
      <div class="text-center lg:text-left">
        <h2 class="font-creator text-5xl font-extrabold tracking-tight text-slate-900 sm:text-6xl lg:text-7xl">
          hikaru
        </h2>
        <p class="mx-auto mt-3 max-w-xl font-creator text-sm leading-relaxed text-slate-700 sm:text-base lg:mx-0">
          Outward-facing creator persona pulling music production, vocal synth work, and variety/puzzle gaming streams together under one roof.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
        <div class="group flex items-start justify-between gap-4 rounded-2xl border border-white/80 bg-white/75 p-5 shadow-sm backdrop-blur-md transition-all duration-300 hover:-translate-y-1 hover:shadow-md">
          <div>
            <span class="inline-block rounded-lg bg-blue-100 px-2.5 py-1 font-creator text-[11px] font-bold text-blue-700">
              AUDIO
            </span>
            <h3 class="mt-2.5 font-creator text-lg font-bold text-slate-900">
              Music &amp; Vocal Synth
            </h3>
            <p class="mt-1 font-creator text-xs leading-relaxed text-slate-600 sm:text-sm">
              Original tracks, arrangements, and vocal synth tuning.
            </p>
          </div>
          <div class="flex h-10 items-end gap-1 pt-2" aria-hidden="true">
            <span class="eq-bar w-1.5 rounded-full bg-blue-500" style="animation-delay: 0ms;"></span>
            <span class="eq-bar w-1.5 rounded-full bg-pink-500" style="animation-delay: 180ms;"></span>
            <span class="eq-bar w-1.5 rounded-full bg-blue-600" style="animation-delay: 340ms;"></span>
            <span class="eq-bar w-1.5 rounded-full bg-emerald-500" style="animation-delay: 120ms;"></span>
          </div>
        </div>

        <div class="group flex items-start justify-between gap-4 rounded-2xl border border-white/80 bg-white/75 p-5 shadow-sm backdrop-blur-md transition-all duration-300 hover:-translate-y-1 hover:shadow-md">
          <div>
            <span class="inline-block rounded-lg bg-pink-100 px-2.5 py-1 font-creator text-[11px] font-bold text-pink-700">
              YOUTUBE / LIVE
            </span>
            <h3 class="mt-2.5 font-creator text-lg font-bold text-slate-900">
              Streaming &amp; Puzzles
            </h3>
            <p class="mt-1 font-creator text-xs leading-relaxed text-slate-600 sm:text-sm">
              Variety games, puzzle runs, and live community sessions.
            </p>
          </div>
          <div class="grid grid-cols-2 gap-1 pt-1" aria-hidden="true">
            <span class="h-3.5 w-3.5 rounded-sm bg-blue-500 transition-transform group-hover:scale-110"></span>
            <span class="h-3.5 w-3.5 rounded-sm bg-pink-500 transition-transform group-hover:scale-110"></span>
            <span class="h-3.5 w-3.5 rounded-sm bg-emerald-500 transition-transform group-hover:scale-110"></span>
            <span class="h-3.5 w-3.5 rounded-sm bg-amber-400 transition-transform group-hover:scale-110"></span>
          </div>
        </div>
      </div>
    </div>

    <div class="flex items-center justify-between pt-2">
      <span class="font-creator text-xs font-medium text-slate-600">One roof, no split audience</span>
      <a
        href="/hikaru"
        class="inline-flex items-center gap-2 rounded-full bg-blue-600 px-6 py-2.5 font-creator text-sm font-bold text-white shadow-sm transition-all hover:bg-blue-700 hover:shadow-md"
      >
        <span>Enter hikaru</span>
        <span aria-hidden="true">→</span>
      </a>
    </div>
  </div>
</div>

<style lang="scss">
  .font-creator {
    font-family: 'Plus Jakarta Sans', 'Wix Madefor Display', sans-serif;
  }

  .eq-bar {
    height: 12px;
    animation: eqBounce 1.1s ease-in-out infinite alternate;
  }

  @keyframes eqBounce {
    0% {
      height: 8px;
    }
    100% {
      height: 28px;
    }
  }
</style>
