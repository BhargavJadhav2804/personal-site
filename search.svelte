<script>
	import { onMount } from 'svelte';

	// Svelte 5 runes for state management
	let sidebarMobileOpen = $state(false);
	let sidebarDesktopClosed = $state(false);
	let loaderVisible = $state(true);
	let heroTextOpacity = $state(0);
	let suggestionsOpacity = $state(0);
	let dashboardGridOpacity = $state(0);
	let loaderBarWidth = $state('0%');
	let loaderYPercent = $state(0);
	let searchContainerScale = $state(1);

	// DOM element references
	let sidebar;
	let textarea;
	let searchContainer;

	// Toggle Functions
	function toggleMobileSidebar() {
		sidebarMobileOpen = !sidebarMobileOpen;
	}

	function toggleDesktopSidebar() {
		sidebarDesktopClosed = !sidebarDesktopClosed;
	}

	function handleTextareaFocus() {
		searchContainerScale = 1.01;
	}

	function handleTextareaBlur() {
		searchContainerScale = 1;
	}

	onMount(() => {
		// GSAP is loaded via script tag in svelte:head
		const gsap = window.gsap;

		// Loader Logic with GSAP
		const tl = gsap.timeline();

		tl.to(
			{},
			{
				duration: 1.5,
				ease: 'power2.inOut',
				onUpdate: function () {
					loaderBarWidth = `${this.progress() * 100}%`;
				}
			}
		)
			.to(
				{},
				{
					duration: 0.8,
					ease: 'power4.inOut',
					onUpdate: function () {
						loaderYPercent = -this.progress() * 100;
					},
					onComplete: () => {
						loaderVisible = false;
					}
				}
			)
			.to(
				{},
				{
					duration: 0.8,
					ease: 'power2.out',
					onUpdate: function () {
						const progress = this.progress();
						heroTextOpacity = progress;
					}
				},
				'-=0.2'
			)
			.to(
				{},
				{
					duration: 0.8,
					ease: 'power2.out',
					onUpdate: function () {
						suggestionsOpacity = this.progress();
					}
				},
				'-=0.6'
			)
			.to(
				{},
				{
					duration: 0.8,
					ease: 'power2.out',
					onUpdate: function () {
						dashboardGridOpacity = this.progress();
					}
				},
				'-=0.6'
			);
	});
</script>

<svelte:head>
	<title>SHOPLOX | Command Center</title>
	<!-- Tailwind CSS -->
	<script src="https://cdn.tailwindcss.com"></script>
	<!-- Fonts -->
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Unbounded:wght@200;300;400;500;600;700;900&display=swap"
		rel="stylesheet"
	/>
	<!-- GSAP for Animations -->
	<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
</svelte:head>

<div class="flex w-full relative h-[100dvh]">
	<div class="grid-bg"></div>

	<!-- Initial Loader -->
	{#if loaderVisible}
		<div
			class="loader-overlay"
			style="transform: translateY({loaderYPercent}%)"
		>
			<div class="text-center">
				<div class="display-font text-xl md:text-2xl text-white mb-2 tracking-widest">
					AUTHENTICATING NODE
				</div>
				<div class="w-48 h-1 bg-white/10 mx-auto overflow-hidden">
					<div class="h-full bg-[#D9FF00]" style="width: {loaderBarWidth}"></div>
				</div>
			</div>
		</div>
	{/if}

	<!-- Mobile Backdrop -->
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="fixed inset-0 bg-black/80 z-40 backdrop-blur-sm md:hidden {sidebarMobileOpen
			? ''
			: 'hidden opacity-0'}"
		onclick={toggleMobileSidebar}
	></div>

	<!-- Sidebar Navigation -->
	<aside
		bind:this={sidebar}
		class="fixed inset-y-0 left-0 bg-[#050505] border-r border-white/10 flex flex-col justify-between z-50 md:relative flex-shrink-0 whitespace-nowrap overflow-hidden
		{sidebarMobileOpen ? '' : '-translate-x-full'} md:translate-x-0
		{sidebarDesktopClosed ? 'desktop-closed' : ''}"
		id="sidebar"
	>
		<div>
			<div
				class="sidebar-header p-6 md:p-8 border-b border-white/10 flex justify-between items-center"
			>
				<div class="sidebar-header-text transition-opacity duration-200">
					<div class="text-xl font-bold tracking-tighter display-font text-white">SHOPLOX</div>
					<div class="text-[9px] text-white/40 tracking-[0.2em] mt-1 font-bold">
						USER_ID: 9942-A
					</div>
				</div>

				<!-- Close Button (Mobile) -->
				<button
					class="md:hidden text-white/50 hover:text-white p-2"
					onclick={toggleMobileSidebar}
				>
					<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"
						><path stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg
					>
				</button>

				<!-- Toggle Button (Desktop) - Rotates when collapsed -->
				<button
					class="hidden md:block text-white/30 hover:text-[#D9FF00] transition-all duration-300 p-1"
					title="Toggle Sidebar"
					onclick={toggleDesktopSidebar}
				>
					<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"
						><path stroke-width="2" d="M11 19l-7-7 7-7m8 14l-7-7 7-7"></path></svg
					>
				</button>
			</div>

			<nav class="p-4 space-y-2">
				<a
					href="#"
					class="nav-item active flex items-center gap-3 p-3 text-sm font-medium tracking-wide text-white/80 hover:bg-white/5 transition-colors group rounded-sm"
					title="New Search"
				>
					<svg
						class="w-5 h-5 text-[#D9FF00] flex-shrink-0"
						fill="none"
						stroke="currentColor"
						viewBox="0 0 24 24"
						><path stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg
					>
					<span class="nav-text transition-opacity duration-200">New Search</span>
				</a>
				<a
					href="#"
					class="nav-item flex items-center gap-3 p-3 text-sm font-medium tracking-wide text-white/50 hover:text-white hover:bg-white/5 transition-colors group rounded-sm"
					title="Active Trackers"
				>
					<div class="relative flex-shrink-0">
						<svg
							class="w-5 h-5 group-hover:text-[#D9FF00] transition-colors"
							fill="none"
							stroke="currentColor"
							viewBox="0 0 24 24"
							><path
								stroke-width="2"
								d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 002 2h2a2 2 0 002-2z"
							></path></svg
						>
						<!-- Notification dot for collapsed state -->
						<span
							class="absolute -top-1 -right-1 w-2 h-2 bg-[#D9FF00] rounded-full md:hidden group-[.desktop-closed]:block"
						></span>
					</div>
					<span
						class="nav-text transition-opacity duration-200 flex-1 flex justify-between items-center"
					>
						Active Trackers <span
							class="bg-[#D9FF00] text-black text-[9px] px-1.5 py-0.5 rounded-full font-bold">4</span
						>
					</span>
				</a>
				<a
					href="#"
					class="nav-item flex items-center gap-3 p-3 text-sm font-medium tracking-wide text-white/50 hover:text-white hover:bg-white/5 transition-colors group rounded-sm"
					title="History"
				>
					<svg
						class="w-5 h-5 group-hover:text-[#D9FF00] transition-colors flex-shrink-0"
						fill="none"
						stroke="currentColor"
						viewBox="0 0 24 24"
						><path stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg
					>
					<span class="nav-text transition-opacity duration-200">History</span>
				</a>
				<a
					href="#"
					class="nav-item flex items-center gap-3 p-3 text-sm font-medium tracking-wide text-white/50 hover:text-white hover:bg-white/5 transition-colors group rounded-sm"
					title="Saved Collections"
				>
					<svg
						class="w-5 h-5 group-hover:text-[#D9FF00] transition-colors flex-shrink-0"
						fill="none"
						stroke="currentColor"
						viewBox="0 0 24 24"
						><path
							stroke-width="2"
							d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"
						></path></svg
					>
					<span class="nav-text transition-opacity duration-200">Saved Collections</span>
				</a>
			</nav>
		</div>

		<!-- Bottom Widgets -->
		<div class="p-4 border-t border-white/10">
			<div
				class="bg-white/5 p-4 border border-white/5 rounded-sm sidebar-widget transition-opacity duration-200"
			>
				<div class="flex justify-between items-center mb-2">
					<span class="text-[10px] uppercase tracking-widest font-bold text-white/40"
						>SERVER LOAD</span
					>
					<span class="text-[10px] uppercase tracking-widest font-bold text-[#D9FF00]">LOW</span>
				</div>
				<div class="w-full bg-white/10 h-1 rounded-full overflow-hidden">
					<div class="bg-[#D9FF00] h-full w-[24%] animate-pulse"></div>
				</div>
			</div>

			<div class="mt-4 flex items-center gap-3 justify-center md:justify-start nav-item">
				<div
					class="w-8 h-8 bg-gradient-to-br from-gray-700 to-black rounded-full border border-white/20 flex-shrink-0"
				></div>
				<div class="text-xs font-medium tracking-wide text-white/70 nav-text transition-opacity duration-200">
					bhargav_dev
				</div>
			</div>
		</div>
	</aside>

	<!-- Main Content Area -->
	<main class="flex-1 flex flex-col h-full relative overflow-hidden w-full">
		<!-- Top Mobile Nav (Visible only on small screens, High Z-Index) -->
		<header
			class="md:hidden flex justify-between items-center p-5 border-b border-white/10 bg-[#030303] sticky top-0 z-40 flex-shrink-0 w-full"
		>
			<div class="text-lg font-bold display-font text-white">SHOPLOX</div>
			<button
				class="text-white hover:text-[#D9FF00] transition-colors p-2 -mr-2"
				onclick={toggleMobileSidebar}
			>
				<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"
					><path stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg
				>
			</button>
		</header>

		<!-- Main Workspace -->
		<div
			class="flex-1 overflow-y-auto custom-scroll relative px-4 py-8 md:p-12 flex flex-col items-center w-full"
		>
			<!-- Central Search Interface -->
			<div class="w-full max-w-3xl mt-4 md:mt-24 mb-12 md:mb-16 relative z-10">
				<div
					class="text-center mb-8 md:mb-10"
					style="opacity: {heroTextOpacity}"
				>
					<h1 class="text-3xl sm:text-4xl md:text-5xl font-light text-white mb-3 display-font break-words">
						Identify. Analyze. <span class="text-[#D9FF00]">Acquire.</span>
					</h1>
					<p class="text-white/40 text-xs md:text-sm tracking-wide max-w-md mx-auto">
						Deploy autonomous agents to find products across the global inventory.
					</p>
				</div>

				<!-- Input Box -->
				<div
					bind:this={searchContainer}
					class="search-container relative bg-[#0a0a0a] border border-white/20 rounded-lg p-1 w-full"
					style="transform: scale({searchContainerScale}); transition: transform 0.3s"
				>
					<!-- Corner Decos -->
					<div class="absolute top-0 left-0 w-2 h-2 border-t border-l border-[#D9FF00]"></div>
					<div class="absolute top-0 right-0 w-2 h-2 border-t border-r border-[#D9FF00]"></div>
					<div class="absolute bottom-0 left-0 w-2 h-2 border-b border-l border-[#D9FF00]"></div>
					<div class="absolute bottom-0 right-0 w-2 h-2 border-b border-r border-[#D9FF00]"></div>

					<textarea
						bind:this={textarea}
						class="w-full bg-transparent text-white text-base md:text-base p-4 md:p-6 outline-none resize-none placeholder-white/20 leading-relaxed"
						rows="3"
						placeholder="Describe target: 'Vintage Leica M6 under $2500, mint condition'..."
						onfocus={handleTextareaFocus}
						onblur={handleTextareaBlur}
					></textarea>

					<div
						class="flex flex-col sm:flex-row justify-between items-center px-4 md:px-6 pb-4 pt-2 gap-4 sm:gap-0"
					>
						<div class="flex gap-4 w-full sm:w-auto justify-center sm:justify-start">
							<button
								class="text-white/40 hover:text-[#D9FF00] transition-colors text-[10px] font-bold tracking-widest flex items-center gap-1 uppercase"
							>
								<svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"
									><path
										stroke-width="2"
										d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13"
									></path></svg
								>
								IMAGE
							</button>
							<button
								class="text-white/40 hover:text-[#D9FF00] transition-colors text-[10px] font-bold tracking-widest flex items-center gap-1 uppercase"
							>
								<svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"
									><path
										stroke-width="2"
										d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"
									></path></svg
								>
								FILTERS
							</button>
						</div>
						<button
							class="w-full sm:w-auto bg-white text-black hover:bg-[#D9FF00] transition-colors px-6 py-3 sm:py-2 text-xs font-bold uppercase tracking-widest rounded-sm"
						>
							Initialize
						</button>
					</div>
				</div>

				<!-- Suggestions -->
				<div
					class="mt-6 flex flex-wrap justify-center gap-2 md:gap-3 w-full"
					style="opacity: {suggestionsOpacity}"
				>
					<button
						class="border border-white/10 hover:border-white/40 text-white/40 hover:text-white px-3 py-1.5 rounded-full text-[10px] tracking-wide transition-all"
					>
						"Find Herman Miller Aeron"
					</button>
					<button
						class="border border-white/10 hover:border-white/40 text-white/40 hover:text-white px-3 py-1.5 rounded-full text-[10px] tracking-wide transition-all"
					>
						"Track PS5 Pro restocks"
					</button>
					<button
						class="border border-white/10 hover:border-white/40 text-white/40 hover:text-white px-3 py-1.5 rounded-full text-[10px] tracking-wide transition-all"
					>
						"Compare Sony A7IV prices"
					</button>
				</div>
			</div>

			<!-- Active Dashboard Grid -->
			<div
				class="w-full max-w-6xl mt-4 md:mt-8"
				style="opacity: {dashboardGridOpacity}"
			>
				<div class="flex items-center gap-2 mb-6 border-b border-white/10 pb-4">
					<div class="w-1.5 h-1.5 bg-[#D9FF00] animate-pulse"></div>
					<h3 class="text-xs text-white/60 uppercase tracking-widest font-bold">
						Live Surveillance Feed
					</h3>
				</div>

				<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
					<!-- Tracker Card 1 -->
					<div
						class="tracker-card bg-[#0a0a0a] border border-white/10 p-5 relative overflow-hidden group rounded-sm"
					>
						<div class="absolute top-0 right-0 p-3">
							<span
								class="text-[9px] text-[#D9FF00] border border-[#D9FF00] px-1.5 py-0.5 font-bold tracking-wider"
								>ALERT</span
							>
						</div>
						<div class="flex items-start gap-4">
							<div class="w-16 h-16 bg-white/5 rounded-sm overflow-hidden flex-shrink-0">
								<img
									src="https://images.unsplash.com/photo-1611186871348-b1ce696e52c9?q=80&w=200&auto=format&fit=crop"
									class="w-full h-full object-cover opacity-70 grayscale group-hover:grayscale-0 transition-all"
									alt="MacBook Pro M3"
								/>
							</div>
							<div class="min-w-0">
								<h4 class="text-white text-sm font-medium mb-1 truncate">MacBook Pro M3</h4>
								<div class="text-xs text-white/40 mb-2 tracking-wide">Target: &lt; $1,400</div>
								<div class="text-[#D9FF00] font-bold text-sm tracking-wide">
									$1,349 <span class="text-[9px] text-white/40 ml-1 font-normal">(-$150)</span>
								</div>
							</div>
						</div>
						<div class="mt-4 pt-4 border-t border-white/5 flex justify-between items-center">
							<span class="text-[9px] uppercase tracking-widest text-white/30 font-bold"
								>Found @ B&H Photo</span
							>
							<button
								class="text-[10px] text-white underline decoration-white/30 hover:decoration-[#D9FF00] transition-all"
								>View</button
							>
						</div>
					</div>

					<!-- Tracker Card 2 -->
					<div
						class="tracker-card bg-[#0a0a0a] border border-white/10 p-5 relative overflow-hidden group rounded-sm"
					>
						<div class="flex items-start gap-4">
							<div class="w-16 h-16 bg-white/5 rounded-sm overflow-hidden flex-shrink-0">
								<img
									src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?q=80&w=200&auto=format&fit=crop"
									class="w-full h-full object-cover opacity-70 grayscale group-hover:grayscale-0 transition-all"
									alt="Nike Dunk Low"
								/>
							</div>
							<div class="min-w-0">
								<h4 class="text-white text-sm font-medium mb-1 truncate">Nike Dunk Low</h4>
								<div class="text-xs text-white/40 mb-2 tracking-wide">Target: Restock</div>
								<div class="text-white/60 text-sm tracking-wide">Monitoring...</div>
							</div>
						</div>
						<div class="mt-4 pt-4 border-t border-white/5 flex justify-between items-center">
							<span class="text-[9px] uppercase tracking-widest text-white/30 font-bold"
								>Checking 12 retailers</span
							>
							<div class="flex gap-1">
								<span class="w-1 h-1 bg-white/20 rounded-full animate-bounce"></span>
								<span
									class="w-1 h-1 bg-white/20 rounded-full animate-bounce"
									style="animation-delay: 0.1s"></span>
								<span
									class="w-1 h-1 bg-white/20 rounded-full animate-bounce"
									style="animation-delay: 0.2s"></span>
							</div>
						</div>
					</div>

					<!-- Trending Card -->
					<div
						class="tracker-card bg-gradient-to-br from-white/5 to-transparent border border-white/10 p-5 rounded-sm"
					>
						<h4 class="text-white/50 text-xs uppercase mb-4 tracking-widest font-bold">
							Global Trend Spike
						</h4>
						<div class="space-y-4">
							<div>
								<div class="flex justify-between items-center mb-1">
									<span class="text-white text-sm truncate">Sony WH-1000XM5</span>
									<span class="text-[#D9FF00] text-xs font-bold tracking-wide">+14% Vol</span>
								</div>
								<div class="w-full bg-white/10 h-0.5">
									<div class="bg-white/40 h-full w-[60%]"></div>
								</div>
							</div>
							<div>
								<div class="flex justify-between items-center mb-1">
									<span class="text-white text-sm truncate">Stanley Tumbler</span>
									<span class="text-[#D9FF00] text-xs font-bold tracking-wide">+8% Vol</span>
								</div>
								<div class="w-full bg-white/10 h-0.5">
									<div class="bg-white/40 h-full w-[40%]"></div>
								</div>
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</main>
</div>

<style>
	:root {
		--bg-color: #030303;
		--text-main: #d4d4d4;
		--accent-lime: #d9ff00;
		--accent-dim: #2a3300;
		--grid-line: rgba(255, 255, 255, 0.06);
		--card-bg: #0a0a0a;
	}

	:global(body) {
		background-color: var(--bg-color);
		color: var(--text-main);
		font-family: 'Space Grotesk', sans-serif;
		overflow: hidden;
	}

	:global(h1),
	:global(h2),
	:global(h3),
	.display-font {
		font-family: 'Unbounded', sans-serif;
	}

	/* Background Grid */
	.grid-bg {
		position: fixed;
		inset: 0;
		background-image: linear-gradient(var(--grid-line) 1px, transparent 1px),
			linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
		background-size: 40px 40px;
		z-index: -2;
		pointer-events: none;
		opacity: 0.5;
	}

	/* Custom Scrollbar */
	.custom-scroll::-webkit-scrollbar {
		width: 4px;
	}
	.custom-scroll::-webkit-scrollbar-track {
		background: transparent;
	}
	.custom-scroll::-webkit-scrollbar-thumb {
		background: #333;
		border-radius: 4px;
	}
	.custom-scroll:hover::-webkit-scrollbar-thumb {
		background: var(--accent-lime);
	}

	/* Input Glow */
	.search-container {
		transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
	}
	.search-container:focus-within {
		box-shadow: 0 0 40px -10px rgba(217, 255, 0, 0.15);
		border-color: var(--accent-lime);
	}

	/* Blinking Cursor */
	.cursor-blink {
		animation: blink 1s step-end infinite;
	}
	@keyframes blink {
		50% {
			opacity: 0;
		}
	}

	/* Loader */
	.loader-overlay {
		position: fixed;
		inset: 0;
		background: var(--bg-color);
		z-index: 100;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	/* Card Hover Effects */
	.tracker-card {
		transition: transform 0.2s, border-color 0.2s;
	}
	.tracker-card:hover {
		transform: translateY(-2px);
		border-color: var(--accent-lime);
	}

	/* Sidebar Item */
	.nav-item.active {
		background: rgba(217, 255, 0, 0.1);
		color: var(--accent-lime);
		border-right: 2px solid var(--accent-lime);
	}

	/* Sidebar Transitions */
	#sidebar {
		transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1),
			transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		width: 280px; /* Default width */
	}

	/* Desktop Collapsed State (Mini Sidebar) */
	@media (min-width: 768px) {
		#sidebar:global(.desktop-closed) {
			width: 80px; /* Collapsed width */
		}

		/* Hide text elements when closed */
		#sidebar:global(.desktop-closed) .nav-text,
		#sidebar:global(.desktop-closed) .sidebar-header-text,
		#sidebar:global(.desktop-closed) .sidebar-widget {
			opacity: 0;
			pointer-events: none;
			display: none;
		}

		/* Center icons when closed */
		#sidebar:global(.desktop-closed) .nav-item {
			justify-content: center;
			padding-left: 0;
			padding-right: 0;
		}

		/* Adjust toggle button position */
		#sidebar:global(.desktop-closed) button[title='Toggle Sidebar'] {
			transform: rotate(180deg);
			margin: 0 auto;
		}

		#sidebar:global(.desktop-closed) .sidebar-header {
			justify-content: center;
			padding: 1.5rem 0;
		}
	}

	/* Mobile Overlay */
	@media (max-width: 767px) {
		#sidebar {
			transition: transform 0.3s ease;
		}
	}
</style>
