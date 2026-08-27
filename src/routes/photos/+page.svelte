<svelte:head>
	<title>Photos - Gabriel & Elyse Timotei</title>
</svelte:head>

<!-- Hero Section -->
<section class="bg-white pb-20">
	<div
		class="w-full bg-cover bg-center py-24 mb-12"
		style="background-image: linear-gradient(rgba(0,0,0,0.35), rgba(0,0,0,0.35)), url('/timeline/wedding-arch.jpg');"
	>
		<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
			<h1 class="text-4xl sm:text-5xl lg:text-6xl font-light text-white tracking-wider mb-6">
				Photos
			</h1>
			<div class="w-24 h-px bg-white mx-auto mb-8"></div>
			<p class="text-lg sm:text-xl text-gray-200 max-w-2xl mx-auto">
				Thank you for celebrating with us! Here's where to find every photo from the day —
				from our photographer's beautiful shots to the candid moments our guests captured.
			</p>
		</div>
	</div>
</section>

<!-- Photo Links Section -->
<section class="bg-gray-50 py-20">
	<div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="grid md:grid-cols-2 gap-8">
			<!-- Professional Photos -->
			<div
				class="relative min-h-[28rem] rounded-lg overflow-hidden bg-cover bg-center flex flex-col"
				style="background-image: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.55)), url('/photos/professional-photo.jpg');"
			>
				<div class="relative flex flex-col flex-1 p-8 sm:p-10 text-center items-center justify-center">
					<div class="w-16 h-16 bg-white/10 border border-white/40 rounded-full flex items-center justify-center mb-6">
						<svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"
							/>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"
							/>
						</svg>
					</div>
					<h2 class="text-2xl font-light text-white mb-4">Professional Photos</h2>
					<p class="text-gray-200 mb-8 leading-relaxed max-w-sm">
						The full gallery from our photographer — every ceremony, portrait, and
						reception moment, ready to view and download.
					</p>
					<a
						href="https://galleries.vidflow.co/reuug9a1"
						target="_blank"
						rel="noopener noreferrer"
						class="mt-2 block w-full px-6 py-3 bg-white text-black hover:bg-gray-200 transition-colors duration-200 font-light tracking-widest uppercase text-sm cursor-pointer text-center"
					>
						View Gallery
					</a>
				</div>
			</div>

			<!-- GuestPix -->
			<div
				class="relative min-h-[28rem] rounded-lg overflow-hidden bg-cover bg-center flex flex-col"
				style="background-image: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.55)), url('/photos/group-photo.jpg');"
			>
				<div class="relative flex flex-col flex-1 p-8 sm:p-10 text-center items-center justify-center">
					<div class="w-16 h-16 bg-white/10 border border-white/40 rounded-full flex items-center justify-center mb-6">
						<svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14M6 4h12a2 2 0 012 2v12a2 2 0 01-2 2H6a2 2 0 01-2-2V6a2 2 0 012-2z"
							/>
							<circle cx="9" cy="9" r="1.5" fill="currentColor" stroke="none" />
						</svg>
					</div>
					<h2 class="text-2xl font-light text-white mb-4">Guest Photos</h2>
					<p class="text-gray-200 mb-8 leading-relaxed max-w-sm">
						All the candid, behind-the-scenes moments our guests captured on their own
						phones — browse them all, and add yours if you haven't already!
					</p>
					<a
						href="https://my.guestpix.com/guest/181465/access/3eWyEMXC"
						target="_blank"
						rel="noopener noreferrer"
						class="mt-2 block w-full px-6 py-3 bg-white text-black hover:bg-gray-200 transition-colors duration-200 font-light tracking-widest uppercase text-sm cursor-pointer text-center"
					>
						View & Upload
					</a>
				</div>
			</div>
		</div>
	</div>
</section>
