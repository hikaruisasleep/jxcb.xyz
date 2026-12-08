<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();
</script>

<div class="relative flex h-full w-full items-center overflow-hidden text-slate-950 select-none">
  <svg
    viewBox="0 0 400 400"
    class="pointer-events-none absolute -top-24 -right-24 h-[28rem] w-[28rem] lg:h-[36rem] lg:w-[36rem]"
    aria-hidden="true"
  >
    <circle cx="400" cy="0" r="140" class="fill-none stroke-slate-900/[0.06] stroke-1"></circle>
    <circle cx="400" cy="0" r="240" class="fill-none stroke-slate-900/[0.05] stroke-1"></circle>
    <circle cx="400" cy="0" r="340" class="fill-none stroke-slate-900/[0.04] stroke-1"></circle>
  </svg>

  <div
    class={[
      "relative z-10 mx-auto w-full max-w-5xl px-8 lg:px-16 lg:pt-16 transition-opacity duration-700",
      active ? "opacity-100" : "opacity-85"
    ]}
  >
    <a href="icarus" class="group inline-block">
      <h2 class="text-7xl font-extrabold tracking-[-0.05em] text-slate-950 transition-opacity group-hover:opacity-75 sm:text-8xl lg:text-9xl">
        icarus
      </h2>
    </a>

    <p class="mt-4 max-w-sm text-sm leading-relaxed text-slate-600 sm:text-base">
      Curated engineering &amp; creative-tech portfolio — shipped tools, not a raw archive.
    </p>

    <a
      href="icarus"
      class="mt-6 inline-block text-sm text-slate-900 underline decoration-slate-900/30 underline-offset-4 transition-colors hover:decoration-slate-900"
    >
      view works
    </a>
  </div>
</div>
