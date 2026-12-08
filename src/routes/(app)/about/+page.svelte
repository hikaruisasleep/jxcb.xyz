<svelte:head>
	<title>About | jxcb</title>
</svelte:head>

<div class="container w-full h-full grid grid-cols-1 md:grid-cols-2 md:grid-rows-3 gap-4 p-2">
	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">01 / Thesis</p>
			<h1 class="text-xl font-bold tracking-tight mb-3">
				most people look at a system to see what it does; i look at it to see where the seams are.
			</h1>
			<p class="text-sm text-slate-700 leading-relaxed">
				by day, i live inside timelines and post-production workflows, cutting social media content for brands and obsessing over pacing, retention, and visual rhythm. by night, i switch over to computer science and game design, building systems from the ground up. on paper, video editing and software architecture look like two completely different worlds, but they run on the exact same logic: tempo control. whether i'm trimming three frames off a cut so a joke lands harder, or structuring an enemy spawner in unity so an encounter escalates without overwhelming the player, it's all about manipulating flow and resource economy.
			</p>
		</div>
	</section>

	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">02 / Approach</p>
			<h2 class="text-xl font-bold mb-3">information broker</h2>
			<p class="text-sm text-slate-700 leading-relaxed">
				i don't really believe in brute-forcing solutions. across everything i touch—from writing code and designing levels to building rogue decks in trading card games or solving knowledge-gated puzzles—i'm usually acting as an information broker. i want to understand the underlying rules engine, map out the edge cases, and find the cleanest, highest-leverage way to break a stalemate.
			</p>
		</div>
		<div class="flex flex-wrap gap-2 mt-4">
			<span class="px-2 py-1 text-xs font-mono border border-black bg-slate-100">tempo control</span>
			<span class="px-2 py-1 text-xs font-mono border border-black bg-slate-100">rules engines</span>
			<span class="px-2 py-1 text-xs font-mono border border-black bg-slate-100">edge cases</span>
		</div>
	</section>

	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">03 / Active Process</p>
			<h2 class="text-xl font-bold mb-3">gurindam</h2>
			<p class="text-sm text-slate-700 leading-relaxed">
				right now, my primary focus is gurindam, an action-adventure game rooted in local cultural folklore that i'm developing in unity. it's been my main sandbox for testing procedural dungeon encounters, enemy AI behaviors, and narrative progression.
			</p>
		</div>
		<p class="text-xs font-mono text-slate-500 mt-4">unity · procedural encounters · enemy AI</p>
	</section>

	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">04 / Current Loadout</p>
			<h2 class="text-xl font-bold mb-3">daily stack</h2>
			<p class="text-sm text-slate-700 leading-relaxed mb-4">
				outside of engine work, my daily stack revolves around premiere pro, neovim, c#, c++, and whatever automation scripts i've cobbled together to keep my workflow fast.
			</p>
		</div>
		<div class="flex flex-wrap gap-2">
			<span class="px-2.5 py-1 text-xs font-mono border border-black">premiere pro</span>
			<span class="px-2.5 py-1 text-xs font-mono border border-black">neovim</span>
			<span class="px-2.5 py-1 text-xs font-mono border border-black">c#</span>
			<span class="px-2.5 py-1 text-xs font-mono border border-black">c++</span>
			<span class="px-2.5 py-1 text-xs font-mono border border-black">unity</span>
			<span class="px-2.5 py-1 text-xs font-mono border border-black">automation scripts</span>
		</div>
	</section>

	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">05 / Off the Clock</p>
			<h2 class="text-xl font-bold mb-3">stress-testing systems</h2>
			<p class="text-sm text-slate-700 leading-relaxed">
				when i'm off the clock, i'm usually stress-testing other people's systems. that means hunting down unconventional lines of play in grand archive and pokémon tcg, optimizing logistics chains in modded minecraft, or dissecting why certain game mechanics feel good while others fall flat. (yes, i will always defend high-defense, stall-heavy strategies if the math checks out.)
			</p>
		</div>
	</section>

	<section class="border-2 border-black p-6 bg-white flex flex-col justify-between min-h-0 overflow-y-auto">
		<div>
			<p class="text-xs font-mono uppercase tracking-widest text-slate-500 mb-2">06 / Open Lobby</p>
			<h2 class="text-xl font-bold mb-3">talk shop</h2>
			<p class="text-sm text-slate-700 leading-relaxed">
				i'm always down to talk shop about game feel, rules-engine edge cases, post-production pipelines, or weird audio dsp projects. if you're working on an indie title, need someone to poke holes in a game mechanic, or just want to debate deck theory, feel free to reach out. skip the formal cover letter; just tell me what system you're currently trying to figure out.
			</p>
		</div>
		<div class="flex gap-4 mt-4 text-xs font-mono">
			<a href="/" class="underline underline-offset-4 hover:text-slate-600">home</a>
			<a href="/kreideprinz/projects" class="underline underline-offset-4 hover:text-slate-600">projects</a>
			<a href="/kreideprinz/blog" class="underline underline-offset-4 hover:text-slate-600">blog</a>
		</div>
	</section>
</div>

<style>
	section {
		scrollbar-width: none;
		-ms-overflow-style: none;
	}

	section::-webkit-scrollbar {
		display: none;
	}
</style>
