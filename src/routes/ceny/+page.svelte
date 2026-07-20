<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { boards, brand, prices } from '$lib/data';
</script>

<Seo
	title="Цены на аренду сапа в Батуми"
	description="Сколько стоит сап в Батуми: от 25 ₾/час. Аренда сап-борда 2 часа, день, жилет, урок с инструктором. Актуальные цены."
	path="/ceny"
	image="/images/board.jpg"
/>

<section class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
	<span class="badge">Сколько сап · прайс</span>
	<h1 class="section-title mt-3">Цены на аренду сап-бордов</h1>
	<p class="section-lead">
		Все цены в грузинских лари (₾). Весло входит. Жилет — в пакетах Cruise+ или отдельно.
	</p>

	<div class="mt-10 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
		{#each prices as p (p.title)}
			<div class="card p-6 transition hover:border-cyan-400/30">
				<p class="text-sm font-medium text-slate-400">{p.title}</p>
				<p class="mt-3 text-3xl font-bold text-white">{p.price}</p>
				<p class="mt-2 text-sm text-slate-400">{p.note}</p>
			</div>
		{/each}
	</div>

	<h2 class="mt-16 text-xl font-bold text-white">По моделям сап-бордов</h2>
	<div class="mt-6 overflow-x-auto rounded-2xl border border-white/10">
		<table class="w-full min-w-[480px] text-left text-sm">
			<thead class="bg-slate-900 text-slate-400">
				<tr>
					<th class="px-4 py-3 font-medium">Модель</th>
					<th class="px-4 py-3 font-medium">Уровень</th>
					<th class="px-4 py-3 font-medium">Час</th>
					<th class="px-4 py-3 font-medium">День</th>
				</tr>
			</thead>
			<tbody>
				{#each boards as b (b.id)}
					<tr class="border-t border-white/5">
						<td class="px-4 py-3 text-white">{b.name}</td>
						<td class="px-4 py-3 text-slate-400">{b.level}</td>
						<td class="px-4 py-3 text-cyan-300">{b.priceHour} ₾</td>
						<td class="px-4 py-3 text-white">{b.priceDay} ₾</td>
					</tr>
				{/each}
			</tbody>
		</table>
	</div>

	<div class="mt-10 flex flex-wrap gap-3">
		<a href="/bron" class="btn-primary">Забронировать</a>
		<a
			href="https://wa.me/{brand.whatsapp}?text=Уточните%20цены%20на%20сап"
			class="btn-ghost"
			target="_blank"
			rel="noopener noreferrer">Уточнить в WhatsApp</a
		>
	</div>
</section>
