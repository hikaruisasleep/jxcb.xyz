<script lang="ts">
  interface Props {
    active?: boolean;
    progress?: number;
    titleProgress?: number;
    showCornerX?: boolean;
    leavingDown?: boolean;
  }

  let {
    active = false,
    progress = 0,
    titleProgress = 1,
    showCornerX = true,
    leavingDown = false
  }: Props = $props();

  let scrollTracking = $derived((1 - titleProgress * titleProgress * (3 - 2 * titleProgress)) * 0.14);

  const pluses = Array.from({ length: 6 }, (_, i) => i);

  function plusStyle(index: number, p: number, flipOrder: boolean) {
    const order = flipOrder ? pluses.length - 1 - index : index;
    const start = order * 0.10;
    const duration = 0.45;
    const raw = Math.max(0, Math.min(1, (p - start) / duration));
    const opacity = raw > 0 ? 1 : 0;
    const eased = 1 - (1 - raw) * (1 - raw);
    const scale = 2.0 - eased;
    return `opacity: ${opacity}; transform: scale(${scale});`;
  }
</script>

<div
  class={[
    "relative grid h-full w-full place-items-center overflow-x-clip px-6 text-white select-none transition-opacity duration-500",
    active ? "opacity-100" : "opacity-85"
  ]}
>
  <!-- Thin frame border ~2em from canvas edges -->
  <div
    class="pointer-events-none absolute inset-[2em] border border-white/25 lg:top-[calc(3.75rem+2em)]"
    aria-hidden="true"
  ></div>

  <!-- Big thick symmetrical X at bottom-left corner, rotating clockwise slowly -->
  <svg
    viewBox="0 0 100 100"
    class={[
      "corner-x pointer-events-none absolute bottom-0 left-0 -translate-x-[36%] translate-y-[36%] overflow-visible blur-[3px] transition-opacity duration-500",
      showCornerX ? "opacity-[0.07]" : "opacity-0"
    ]}
    aria-hidden="true"
  >
    <g class="x-cw-slow fill-white">
      <rect x="39" y="0" width="22" height="100" transform="rotate(45 50 50)"></rect>
      <rect x="39" y="0" width="22" height="100" transform="rotate(-45 50 50)"></rect>
    </g>
  </svg>
  <div class="relative inline-flex w-[19rem] flex-col items-center sm:w-[24rem]">
    <!-- Big outer hexagon (~size of text section, rotates clockwise) -->
    <svg
      viewBox="-12 -12 124 124"
      class="pointer-events-none absolute top-1/2 left-1/2 h-72 w-72 -translate-x-1/2 -translate-y-1/2 overflow-visible sm:h-96 sm:w-96"
      aria-hidden="true"
    >
      <polygon
        points="50,0 100,30 100,70 50,100 0,70 0,25"
        class="hex-cw-slow fill-none stroke-white/25 stroke-[0.75]"
      ></polygon>
    </svg>

    <!-- Thick hexagon (top-left of text, rotates clockwise) -->
    <svg
      viewBox="-12 -12 124 124"
      class="pointer-events-none absolute -top-12 -left-4 h-20 w-20 overflow-visible sm:-top-14 sm:-left-5 sm:h-24 sm:w-24"
      aria-hidden="true"
    >
      <polygon
        points="50,0 93.3,25 93.3,75 50,100 6.7,75 6.7,25"
        class="hex-cw fill-none stroke-white stroke-[2.25]"
      ></polygon>
    </svg>

    <!-- Thinner hexagon (behind & slightly under "through", rotates counter-clockwise) -->
    <svg
      viewBox="-12 -12 124 124"
      class="pointer-events-none absolute -bottom-6 left-[67%] h-14 w-14 -translate-x-1/2 overflow-visible sm:-bottom-7 sm:h-16 sm:w-16"
      aria-hidden="true"
    >
      <polygon
        points="50,0 93.3,25 93.3,75 50,100 6.7,75 6.7,25"
        class="hex-ccw fill-none stroke-white/75 stroke-[1]"
      ></polygon>
    </svg>

    <!-- Triangle (middle-right of text, rotates counter-clockwise) -->
    <svg
      viewBox="0 0 100 100"
      class="pointer-events-none absolute top-[30%] -right-3 h-10 w-10 -translate-y-1/2 overflow-visible sm:-right-4 sm:h-12 sm:w-12"
      aria-hidden="true"
    >
      <polygon
        points="50,2 91.6,74 8.4,74"
        class="tri-ccw fill-none stroke-white/75 stroke-[1.5]"
      ></polygon>
    </svg>

    <!-- Text block -->
    <div class="relative z-10 text-center">
      <a href="crystallize" class="group inline-flex flex-col items-center gap-1.5">
        <p
          class="crystx-title whitespace-nowrap font-['SFMono','JetBrains_Mono',monospace] text-4xl text-white sm:text-5xl"
          style="--scroll-tracking: {scrollTracking}em;"
        >
          crystxllize
        </p>
        <p class="font-['SFMono','JetBrains_Mono',monospace] text-xs italic text-white/80 sm:text-sm">
          the power to give life through motion
        </p>
      </a>
    </div>

    <!-- Vertical column of 6 '+' characters scrubbed by scroll position -->
    <div
      class="pointer-events-none absolute top-full right-2 mt-2.5 flex flex-col items-center gap-1 font-['SFMono','JetBrains_Mono',monospace] text-sm leading-none text-white/80 sm:right-3"
      aria-hidden="true"
    >
      {#each pluses as i (i)}
        <span class="inline-block will-change-transform" style={plusStyle(i, progress, leavingDown)}>
          +
        </span>
      {/each}
    </div>
  </div>
</div>

<style lang="scss">
  .hex-cw-slow {
    transform-box: fill-box;
    transform-origin: center;
    animation: spinCW 52s linear infinite;
  }

  .hex-cw {
    transform-box: fill-box;
    transform-origin: center;
    animation: spinCW 17s linear infinite;
  }

  .hex-ccw {
    transform-box: fill-box;
    transform-origin: center;
    animation: spinCCW 7s linear infinite;
  }

  .tri-ccw {
    transform-box: view-box;
    transform-origin: 50% 50%;
    animation: spinCCW 11s linear infinite;
  }

  .x-cw-slow {
    transform-box: fill-box;
    transform-origin: center;
    animation: spinCW 48s linear infinite;
  }

  .corner-x {
    width: min(75dvh, 80vw);
    height: min(75dvh, 80vw);
  }

  .crystx-title {
    letter-spacing: var(--scroll-tracking);
    padding-left: var(--scroll-tracking);
    transition:
      letter-spacing 320ms cubic-bezier(0.16, 1, 0.3, 1),
      padding-left 320ms cubic-bezier(0.16, 1, 0.3, 1);
  }

  .group:hover .crystx-title {
    letter-spacing: calc(var(--scroll-tracking) + 0.14em);
    padding-left: calc(var(--scroll-tracking) + 0.14em);
  }

  @keyframes spinCW {
    from {
      transform: rotate(0deg);
    }
    to {
      transform: rotate(360deg);
    }
  }

  @keyframes spinCCW {
    from {
      transform: rotate(360deg);
    }
    to {
      transform: rotate(0deg);
    }
  }
</style>
