<script lang="ts">
	import '../app.css';
	const favicon = '/favicon.svg';
	import { onMount } from 'svelte';
	import { page } from '$app/stores';

	let { children } = $props();

	let scrollProgress = $state(false); // 0 = fully expanded, 1 = fully collapsed
	let isMobileMenuOpen = $state(false);
	const isNavCollapsed = $derived(scrollProgress);
	let mobileNavHeight = $state(0);
	let desktopNavHeight = $state(0);
	let desktopNavEl: HTMLElement | null = null;
	let mobileNavEl: HTMLElement | null = null;

	const navItems = [
		{ name: 'Home', href: '/' },
		{ name: 'Our Story', href: '/our-story' },
		{ name: 'Photos', href: '/photos' },
		{ name: 'Registry', href: 'https://withjoy.com/gabriel-and-elyse/registry' },
	];

	onMount(() => {
		const maxScroll = 20;
		scrollProgress = document.body.scrollTop >= maxScroll || document.documentElement.scrollTop >= maxScroll ? true : false;

		const handleScroll = () => {
			scrollProgress = document.body.scrollTop >= maxScroll || document.documentElement.scrollTop >= maxScroll ? true : false;
		};

		const mobileNavObserver = new ResizeObserver(() => {
			if (mobileNavEl) mobileNavHeight = mobileNavEl.offsetHeight;
		});
		if (mobileNavEl) {
			mobileNavObserver.observe(mobileNavEl);
			mobileNavHeight = mobileNavEl.offsetHeight;
		}

		const desktopNavObserver = new ResizeObserver(() => {
			if (desktopNavEl) desktopNavHeight = desktopNavEl.offsetHeight;
		});
		if (desktopNavEl) {
			desktopNavObserver.observe(desktopNavEl);
			desktopNavHeight = desktopNavEl.offsetHeight;
		}

		window.addEventListener('scroll', handleScroll);

		return () => {
			window.removeEventListener('scroll', handleScroll);
			mobileNavObserver.disconnect();
			desktopNavObserver.disconnect();
		};
	});

	function toggleMobileMenu() {
		isMobileMenuOpen = !isMobileMenuOpen;
	}

	function closeMobileMenu() {
		isMobileMenuOpen = false;
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;500;600;700&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="px-6 pb-6 lg:pt-6 bg-black">
	<div class="bg-white">
		<!-- Desktop Navigation -->
		<nav
			bind:this={desktopNavEl}
			class="fixed transition-all duration-500 ease-out {isNavCollapsed ? 'py-3 top-0' : 'py-8 top-6'} left-6 right-6 z-50 hidden lg:block"
			style="
				background-color: rgba(255, 255, 255, 0.95);
				backdrop-filter: blur(4px);
				box-shadow: 0 1px 3px rgba(0, 0, 0, {isNavCollapsed ? 0.1 : 0});
			"
		>
			<div class="mx-auto max-w-7xl transition-all duration-500 ease-out px-8 xl:px-12">
				<div class="flex items-center justify-between">
					<!-- Names -->
					<h1
						class="tracking-wider text-black transition-all duration-500 ease-out {isNavCollapsed ? 'text-3xl' : 'text-5xl'}"
						style="font-family: 'Dancing Script', cursive; font-weight: 600;"
					>
						<a href="/" class="transition-colors duration-200 hover:text-gray-600">
							Gabriel & Elyse
						</a>
					</h1>

					<!-- Navigation Links -->
					<div class="flex space-x-8">
						{#each navItems as item}
							<a
								href={item.href}
								class="font-light tracking-wide text-black transition-colors duration-200 hover:text-gray-600 {$page
									.url.pathname === item.href
									? 'border-b border-black'
									: ''}"
							>
								{item.name}
							</a>
						{/each}
					</div>
				</div>
			</div>
		</nav>

		<!-- Mobile Navigation -->
		<div class="lg:hidden" style="height: {mobileNavHeight}px"></div>
		<div class="fixed top-0 left-0 right-0 z-50 lg:hidden bg-black px-6">
			<nav bind:this={mobileNavEl} class="bg-white/95 backdrop-blur-sm shadow-sm">
			<div class="mx-auto max-w-7xl px-4 py-3">
				<div class="flex items-center justify-between">
					<!-- Names -->
					<div class="flex-shrink-0">
						<h1 class="text-3xl tracking-wider text-black" style="font-family: 'Dancing Script', cursive; font-weight: 600;">
							<a href="/" class="transition-colors duration-200 hover:text-gray-600">
								Gabriel & Elyse
							</a>
						</h1>
					</div>

					<!-- Menu Button -->
					<div class="flex-shrink-0">
						<button
							onclick={toggleMobileMenu}
							class="text-black transition-colors duration-200 hover:text-gray-600 p-2"
							aria-label="Toggle menu"
						>
							<svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								{#if isMobileMenuOpen}
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M6 18L18 6M6 6l12 12"
									/>
								{:else}
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M4 6h16M4 12h16M4 18h16"
									/>
								{/if}
							</svg>
						</button>
					</div>
				</div>
			</div>

			<!-- Mobile Navigation Menu -->
			<div
				class="overflow-hidden transition-all duration-300 ease-in-out {isMobileMenuOpen
					? 'max-h-[min(85vh,32rem)] opacity-100'
					: 'max-h-0 opacity-0'}"
			>
				<div
					class="transform border-t border-gray-100 backdrop-blur-sm transition-transform duration-300 ease-in-out {isMobileMenuOpen
						? 'translate-y-0'
						: '-translate-y-4'}"
					style="background-color: rgba(255,255,255,0.95);"
				>
					<div class="px-4 pt-4 pb-8">
						{#each navItems as item}
							<a
								href={item.href}
								onclick={closeMobileMenu}
								class="block transform py-3.5 font-light tracking-wide text-black transition-all duration-200 hover:text-gray-600 {isMobileMenuOpen
									? 'translate-x-0 opacity-100'
									: 'translate-x-4 opacity-0'} {$page.url.pathname === item.href
									? 'border-l-2 border-black pl-4'
									: 'pl-2'}"
							>
								{item.name}
							</a>
						{/each}
					</div>
				</div>
			</div>
		</nav>
		</div>

		<!-- Desktop nav spacer: reserves the space behind the fixed desktop nav -->
		<div
			class="hidden lg:block transition-all duration-500 ease-out"
			style="height: {desktopNavHeight + (isNavCollapsed ? 0 : 24)}px"
		></div>

		<!-- Main Content -->
		<main class="box-border">
			{@render children?.()}
		</main>

		<!-- Footer -->
		<footer class="border-t border-gray-100 bg-gray-50">
			<div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
				<div class="text-center">
					<h3
						class="mb-2 text-2xl text-black"
						style="font-family: 'Dancing Script', cursive; font-weight: 600;"
					>
						Gabriel & Elyse Timotei
					</h3>
					<p class="mb-4 text-gray-600">August 1, 2026 • Glenville, NC, USA</p>
					<p class="text-sm text-gray-500">Thank you for celebrating with us!</p>
					<p class="mt-3 text-sm text-gray-500">Questions? Reach us at <a href="mailto:info@timotei.wedding" class="text-black hover:underline">info@timotei.wedding</a></p>
				</div>
			</div>
		</footer>
	</div>
</div>
