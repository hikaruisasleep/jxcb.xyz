<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();

  const projects = [
    {
      index: "01",
      name: "pro-bilingual-gen",
      tag: "TOOLING",
      summary: "Bilingual generation & presentation tooling built for fast, repeatable output."
    },
    {
      index: "02",
      name: "QuestBridge",
      tag: "SYSTEMS",
      summary: "Structured workflow & quest architecture with clear state boundaries."
    },
    {
      index: "03",
      name: "Gurindam",
      tag: "CREATIVE TECH",
      summary: "Linguistic craft & interactive web engineering under a tight aesthetic."
    }
  ];
</script>

<div class="icarus-shell relative h-full w-full overflow-hidden text-slate-900 select-none">
  <div class="arch-grid pointer-events-none absolute inset-0"></div>

  <div
    class={[
      "relative z-10 mx-auto flex h-full max-w-6xl flex-col justify-between px-6 py-8 lg:px-12 lg:pt-20 lg:pb-10 transition-all duration-700",
      active ? "opacity-100 translate-y-0" : "opacity-90"
    ]}
  >
    <div class="flex items-center justify-between border-b border-slate-200 pb-3 font-mono-tech text-[11px] tracking-[0.18em] text-slate-500 uppercase">
      <span>01 // ENGINEERING &amp; CREATIVE TECH</span>
      <span class="hidden sm:inline">CURATED PORTFOLIO</span>
    </div>

    <div class="my-auto flex flex-col gap-6 lg:gap-8">
      <div class="flex flex-col gap-3 lg:flex-row lg:items-end lg:justify-between">
        <div>
          <h2 class="text-5xl font-extrabold tracking-[-0.04em] text-slate-950 sm:text-6xl lg:text-7xl">
            icarus
          </h2>
        </div>
        <p class="max-w-md text-sm leading-relaxed text-slate-600 sm:text-base">
          Curated engineering &amp; creative-tech portfolio — shipped tools with weight, not a chronological archive.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-3 md:grid-cols-3 md:gap-4">
        {#each projects as project (project.index)}
          <div class="group flex flex-col justify-between border border-slate-200 bg-white/80 p-4 transition-colors duration-200 hover:border-slate-900 sm:p-5">
            <div>
              <div class="mb-3 flex items-center justify-between font-mono-tech text-[11px] tracking-widest text-slate-400">
                <span>{project.index}</span>
                <span>{project.tag}</span>
              </div>
              <h3 class="font-mono-tech text-base font-bold text-slate-900 sm:text-lg">
                {project.name}
              </h3>
              <p class="mt-1.5 text-xs leading-relaxed text-slate-600 sm:text-sm">
                {project.summary}
              </p>
            </div>
            <div class="mt-4 h-px w-6 bg-slate-300 transition-all duration-300 group-hover:w-full group-hover:bg-slate-900"></div>
          </div>
        {/each}
      </div>
    </div>

    <div class="flex items-center justify-between border-t border-slate-200 pt-4">
      <span class="font-mono-tech text-xs text-slate-400">INDEX: 03 SHIPPED</span>
      <a
        href="/icarus"
        class="inline-flex items-center gap-2 bg-slate-950 px-5 py-2.5 font-mono-tech text-xs font-medium tracking-wider text-white uppercase transition-colors hover:bg-slate-800"
      >
        <span>Explore portfolio</span>
        <span aria-hidden="true">→</span>
      </a>
    </div>
  </div>
</div>

<style lang="scss">
  .font-mono-tech {
    font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  .arch-grid {
    background-image:
      linear-gradient(to right, rgb(15 23 42 / 0.045) 1px, transparent 1px),
      linear-gradient(to bottom, rgb(15 23 42 / 0.045) 1px, transparent 1px);
    background-size: 48px 48px;
  }
</style>
