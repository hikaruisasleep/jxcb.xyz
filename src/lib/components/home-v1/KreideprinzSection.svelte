<script lang="ts">
  interface Props {
    active?: boolean;
  }

  let { active = false }: Props = $props();

  const swatches = [
    { name: "bg", hex: "#282828" },
    { name: "fg", hex: "#ebdbb2" },
    { name: "orange", hex: "#fe8019" },
    { name: "yellow", hex: "#fabd2f" },
    { name: "aqua", hex: "#8ec07c" }
  ];

  const focusTags = ["figure & form", "color & light", "visual studies", "post-grad log"];
</script>

<div class="kreide-shell relative h-full w-full overflow-hidden text-[#ebdbb2] select-none">
  <div class="sketch-dots pointer-events-none absolute inset-0"></div>

  <div
    class={[
      "relative z-10 mx-auto flex h-full max-w-6xl flex-col justify-between px-6 py-8 lg:px-12 lg:pt-20 lg:pb-10 transition-opacity duration-700",
      active ? "opacity-100" : "opacity-90"
    ]}
  >
    <div class="flex items-center justify-between border-b border-[#504945] pb-3 font-atelier-mono text-xs tracking-widest text-[#a89984]">
      <span>02 // LIFELONG LEARNING LOG</span>
      <span class="hidden sm:inline text-[#fabd2f]">POST-GRADUATE ATELIER</span>
    </div>

    <div class="my-auto grid grid-cols-1 items-center gap-6 lg:grid-cols-12 lg:gap-10">
      <div class="flex flex-col gap-5 lg:col-span-7">
        <div>
          <h2 class="font-atelier-serif text-5xl font-bold tracking-tight text-[#ebdbb2] sm:text-6xl lg:text-7xl">
            kreideprinz
          </h2>
          <p class="mt-2 font-atelier-serif text-lg italic text-[#fe8019] sm:text-xl">
            digital art, illustration &amp; deliberate practice
          </p>
        </div>

        <div class="border-l-2 border-[#fe8019] bg-[#3c3836]/75 p-4 text-sm leading-relaxed text-[#ebdbb2]/90 sm:text-base">
          Documenting the ongoing digital art and illustration journey post-graduation — keeping the study notes, sketches, and essays alive in one sketchbook.
        </div>

        <div class="flex flex-wrap items-center gap-2.5 font-atelier-mono text-xs">
          <a
            href="/kreideprinz"
            class="border border-[#fe8019] bg-[#fe8019] px-4 py-2 font-bold text-[#282828] transition-colors hover:bg-[#fabd2f] hover:border-[#fabd2f]"
          >
            open kreideprinz →
          </a>
          <a
            href="/kreideprinz/blog"
            class="border border-[#504945] bg-[#3c3836] px-3.5 py-2 text-[#ebdbb2] transition-colors hover:border-[#fabd2f] hover:text-[#fabd2f]"
          >
            /blog
          </a>
          <a
            href="/kreideprinz/notes"
            class="border border-[#504945] bg-[#3c3836] px-3.5 py-2 text-[#ebdbb2] transition-colors hover:border-[#8ec07c] hover:text-[#8ec07c]"
          >
            /notes
          </a>
          <a
            href="/kreideprinz/projects"
            class="border border-[#504945] bg-[#3c3836] px-3.5 py-2 text-[#ebdbb2] transition-colors hover:border-[#fe8019] hover:text-[#fe8019]"
          >
            /projects
          </a>
        </div>
      </div>

      <div class="hidden lg:block lg:col-span-5">
        <div class="border border-[#504945] bg-[#3c3836] p-6 shadow-[6px_6px_0_0_rgba(20,20,20,0.45)]">
          <div class="mb-4 flex items-center justify-between border-b border-[#504945] pb-2 font-atelier-mono text-[11px] text-[#a89984]">
            <span>STUDY_SHEET.MD</span>
            <span class="text-[#8ec07c]">ACTIVE</span>
          </div>

          <p class="font-atelier-serif text-sm italic text-[#ebdbb2]/85">
            &ldquo;Chalk dust, warm ink, and steady mileage — one study at a time.&rdquo;
          </p>

          <div class="mt-5">
            <p class="mb-2 font-atelier-mono text-[11px] uppercase tracking-wider text-[#a89984]">Palette</p>
            <div class="flex items-center gap-2">
              {#each swatches as swatch (swatch.name)}
                <div class="flex flex-col items-center gap-1">
                  <span
                    class="h-6 w-8 border border-[#ebdbb2]/20"
                    style="background-color: {swatch.hex};"
                  ></span>
                  <span class="font-atelier-mono text-[10px] text-[#a89984]">{swatch.name}</span>
                </div>
              {/each}
            </div>
          </div>

          <div class="mt-5">
            <p class="mb-2 font-atelier-mono text-[11px] uppercase tracking-wider text-[#a89984]">Current Focus</p>
            <div class="flex flex-wrap gap-1.5 font-atelier-mono text-[11px]">
              {#each focusTags as tag (tag)}
                <span class="border border-[#504945] bg-[#282828] px-2.5 py-1 text-[#ebdbb2]/85">{tag}</span>
              {/each}
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="flex items-center justify-between border-t border-[#504945] pt-3 font-atelier-mono text-[11px] text-[#a89984]">
      <span>GRUVBOX // WARM ARCHIVE</span>
      <span>CONTINUOUS STUDY</span>
    </div>
  </div>
</div>

<style lang="scss">
  .font-atelier-serif {
    font-family: 'Fraunces', Georgia, serif;
  }

  .font-atelier-mono {
    font-family: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
  }

  .sketch-dots {
    background-image: radial-gradient(rgba(235, 219, 178, 0.09) 1px, transparent 1px);
    background-size: 24px 24px;
  }
</style>
