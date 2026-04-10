<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<title>EasyM - EDM Production App</title>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">
	<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap" rel="stylesheet">
</svelte:head>

<div class="flex h-screen flex-col overflow-hidden bg-zinc-950 text-zinc-100 font-['Outfit']">
	<!-- Top Header (Optional, but good for branding) -->
	<header class="flex h-14 items-center justify-between border-b border-white/5 px-6 bg-zinc-900/30 backdrop-blur-xl">
		<h1 class="text-xl font-bold tracking-tight text-white/90">Easy<span class="text-indigo-400">M</span></h1>
		<div class="flex items-center gap-4 text-sm font-medium text-white/40">
			<span>v0.1.0</span>
		</div>
	</header>

	<!-- Main Content Area -->
	<main class="flex-1 overflow-auto">
		{@render children()}
	</main>

	<!-- Bottom Control Panel -->
	<footer class="h-28 border-t border-white/5 bg-zinc-900/80 backdrop-blur-2xl px-8">
		<div class="flex h-full items-center justify-between max-w-7xl mx-auto">
			<!-- Track Info -->
			<div class="w-1/4">
				<div class="text-sm font-semibold text-white/80">New Project</div>
				<div class="text-xs text-white/40 tracking-wider uppercase">128 BPM</div>
			</div>

			<!-- Main Controls -->
			<div class="flex flex-col items-center gap-2">
				<div class="flex items-center gap-6">
					<button class="text-white/40 hover:text-white transition-colors" aria-label="Previous Track">
						<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m11 17-5-5 5-5"/><path d="m18 17-5-5 5-5"/></svg>
					</button>
					<button class="flex h-14 w-14 items-center justify-center rounded-full bg-indigo-500 text-white shadow-lg shadow-indigo-500/20 hover:scale-105 transition-transform active:scale-95" aria-label="Play/Pause">
						<svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="currentColor"><path d="m7 4 12 8-12 8V4z"/></svg>
					</button>
					<button class="text-white/40 hover:text-white transition-colors" aria-label="Next Track">
						<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m13 17 5-5-5-5"/><path d="m6 17 5-5-5-5"/></svg>
					</button>
				</div>
			</div>

			<!-- Master Volume / Settings -->
			<div class="w-1/4 flex justify-end items-center gap-4">
				<div class="flex items-center gap-2">
					<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-white/40"><path d="M11 5L6 9H2v6h4l5 4V5z"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/></svg>
					<div class="h-1 w-24 rounded-full bg-white/10 overflow-hidden">
						<div class="h-full w-3/4 bg-white/40"></div>
					</div>
				</div>
			</div>
		</div>
	</footer>
</div>
