<script lang="ts">
	import { page } from '$app/state';
	import { brand, nav } from '$lib/data';

	let open = $state(false);
	const path = $derived(page.url.pathname);

	function close() {
		open = false;
	}
</script>

<header
	class="fixed inset-x-0 top-0 z-50 border-b border-white/10 bg-slate-950/70 backdrop-blur-xl"
>
	<div class="mx-auto flex max-w-6xl items-center justify-between gap-4 px-4 py-3 sm:px-6">
		<a href="/" class="group flex items-center gap-2" onclick={close}>
			<span
				class="flex h-9 w-9 items-center justify-center rounded-xl bg-gradient-to-br from-cyan-400 to-teal-600 text-sm font-bold text-slate-950 shadow-lg shadow-cyan-500/30"
			>
				S
			</span>
			<span class="leading-tight">
				<span class="block text-sm font-semibold tracking-wide text-white">{brand.name}</span>
				<span class="block text-[11px] text-cyan-200/80">SUP · {brand.city}</span>
			</span>
		</a>

		<nav class="hidden items-center gap-1 lg:flex">
			{#each nav as item (item.href)}
				<a
					href={item.href}
					class="rounded-full px-3 py-1.5 text-sm transition {path === item.href
						? 'bg-white/10 text-white'
						: 'text-slate-300 hover:bg-white/5 hover:text-white'}"
				>
					{item.label}
				</a>
			{/each}
		</nav>

		<div class="flex items-center gap-2">
			<a
				href="/bron"
				class="hidden rounded-full bg-cyan-400 px-4 py-2 text-sm font-semibold text-slate-950 shadow-lg shadow-cyan-400/25 transition hover:bg-cyan-300 sm:inline-flex"
			>
				Забронировать
			</a>
			<button
				type="button"
				class="inline-flex h-10 w-10 items-center justify-center rounded-xl border border-white/15 text-white lg:hidden"
				aria-label="Меню"
				aria-expanded={open}
				onclick={() => (open = !open)}
			>
				{#if open}
					<span class="text-lg">✕</span>
				{:else}
					<span class="text-lg">☰</span>
				{/if}
			</button>
		</div>
	</div>

	{#if open}
		<div class="border-t border-white/10 bg-slate-950/95 px-4 py-4 lg:hidden">
			<nav class="flex flex-col gap-1">
				{#each nav as item (item.href)}
					<a
						href={item.href}
						class="rounded-xl px-3 py-3 text-base {path === item.href
							? 'bg-white/10 text-white'
							: 'text-slate-200'}"
						onclick={close}
					>
						{item.label}
					</a>
				{/each}
				<a
					href="https://wa.me/{brand.whatsapp}"
					class="mt-2 rounded-xl bg-emerald-500 px-3 py-3 text-center font-semibold text-white"
					target="_blank"
					rel="noopener noreferrer"
					onclick={close}
				>
					WhatsApp
				</a>
			</nav>
		</div>
	{/if}
</header>
