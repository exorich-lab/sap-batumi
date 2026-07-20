<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { brand, spots } from '$lib/data';
</script>

<Seo
	title="Где кататься на сапах в Батуми"
	description="Где сап в Батуми: бульвар, пляж у порта, Кобулети. Сапы в Грузии — безопасные места для катания на сапах."
	path="/gde"
	image="/images/aerial.jpg"
/>

<section class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
	<span class="badge">Где сап · локации</span>
	<h1 class="section-title mt-3">Где кататься на сапах в Батуми</h1>
	<p class="section-lead">
		Точки выдачи и рекомендованные зоны. В день аренды смотрим ветер и волну — подскажем, куда
		лучше выйти.
	</p>

	<div class="mt-10 grid gap-8">
		{#each spots as spot, i (spot.id)}
			<article
				class="card overflow-hidden md:grid md:grid-cols-2 {i % 2 === 1
					? 'md:[&>img]:order-2'
					: ''}"
			>
				<img
					src={spot.image}
					alt="{spot.name} — место для сапа в Батуми"
					class="aspect-[16/10] h-full w-full object-cover md:aspect-auto md:min-h-[280px]"
					loading="lazy"
				/>
				<div class="flex flex-col justify-center p-6 sm:p-8">
					<span class="badge w-fit">{spot.level}</span>
					<h2 class="mt-3 text-2xl font-bold text-white">{spot.name}</h2>
					<p class="mt-1 text-sm text-cyan-200/80">{spot.area}</p>
					<p class="mt-4 text-sm leading-relaxed text-slate-400">{spot.description}</p>
				</div>
			</article>
		{/each}
	</div>

	<div class="mt-12 grid gap-6 md:grid-cols-2">
		<div class="card p-6">
			<h3 class="font-semibold text-white">Пункт выдачи</h3>
			<p class="mt-2 text-sm text-slate-400">{brand.address}</p>
			<p class="mt-1 text-sm text-slate-400">{brand.hours}</p>
		</div>
		<div class="card p-6">
			<img
				src="/images/vest.jpg"
				alt="Жилет для сапа"
				class="mb-4 h-32 w-full rounded-xl object-cover"
				loading="lazy"
			/>
			<h3 class="font-semibold text-white">Жилет на сапах</h3>
			<p class="mt-2 text-sm text-slate-400">
				Особенно важен новичкам и детям. Берём с собой на любую локацию.
			</p>
		</div>
	</div>

	<a href="/bron" class="btn-primary mt-10">Забронировать выход</a>
</section>
