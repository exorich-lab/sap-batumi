<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { boards, brand } from '$lib/data';
</script>

<Seo
	title="Аренда сап-бордов — каталог"
	description="Аренда сапов в Батуми: Start, Cruise, Tour, Family+. Сап-борд с веслом и жилетом. Цены за час и день."
	path="/arenda"
	image="/images/board.jpg"
/>

<section class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
	<span class="badge">Аренда сапов · Батуми</span>
	<h1 class="section-title mt-3">Сап-борды в аренду</h1>
	<p class="section-lead">
		Все доски — надувные SUP с веслом и лищем. Подскажем, какой сап взять: для первого раза, вдвоём
		или для маршрута вдоль набережной.
	</p>

	<div class="mt-12 space-y-10">
		{#each boards as board (board.id)}
			<article id={board.slug} class="card scroll-mt-24 lg:grid lg:grid-cols-2">
				<div class="aspect-[4/3] lg:aspect-auto lg:min-h-[320px]">
					<img
						src={board.image}
						alt="{board.name} — аренда сап-борда в Батуми"
						class="h-full w-full object-cover"
						loading={board.id === '1' ? 'eager' : 'lazy'}
					/>
				</div>
				<div class="flex flex-col justify-center p-6 sm:p-8">
					<span class="badge w-fit">{board.level}</span>
					<h2 class="mt-3 text-2xl font-bold text-white">{board.name}</h2>
					<p class="mt-1 text-sm text-cyan-200/80">{board.size}</p>
					<p class="mt-4 text-sm leading-relaxed text-slate-400">{board.description}</p>
					<ul class="mt-4 flex flex-wrap gap-2">
						{#each board.includes as inc (inc)}
							<li class="rounded-full bg-white/5 px-3 py-1 text-xs text-slate-300">{inc}</li>
						{/each}
					</ul>
					<div class="mt-6 flex flex-wrap items-end gap-6">
						<div>
							<p class="text-xs text-slate-500">час</p>
							<p class="text-2xl font-bold text-cyan-300">{board.priceHour} ₾</p>
						</div>
						<div>
							<p class="text-xs text-slate-500">день</p>
							<p class="text-2xl font-bold text-white">{board.priceDay} ₾</p>
						</div>
						<a
							href="/bron?board={board.slug}"
							class="btn-primary ml-auto"
						>
							Забронировать
						</a>
					</div>
				</div>
			</article>
		{/each}
	</div>

	<div class="mt-14 rounded-2xl border border-white/10 bg-slate-900/60 p-6 text-sm text-slate-400">
		<p>
			<strong class="text-white">Сап борд купить?</strong> Если после аренды захотите свой — подскажем
			размер, насос и весло для сапа. Основной сервис: аренда сапов в Батуми и сапы в Грузии для туристов.
		</p>
		<a
			href="https://wa.me/{brand.whatsapp}"
			class="mt-3 inline-block font-semibold text-cyan-300"
			target="_blank"
			rel="noopener noreferrer">Спросить в WhatsApp →</a
		>
	</div>
</section>
