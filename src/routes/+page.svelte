<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { boards, brand, faq, prices, spots } from '$lib/data';
</script>

<Seo
	title="Аренда сап-бордов в Батуми"
	description="Аренда сапов в Батуми: сап-борды, вёсла, жилеты. Катание на сапах у набережной. Цены от 25 ₾/час. Сапы в Грузии — бронь онлайн и WhatsApp."
	path="/"
	image="/images/hero.jpg"
/>

<!-- Hero -->
<section class="relative min-h-[88vh] overflow-hidden">
	<img
		src="/images/hero.jpg"
		alt="Катание на сап-борде в Батуми на бирюзовом море"
		class="absolute inset-0 h-full w-full object-cover"
		fetchpriority="high"
	/>
	<div
		class="absolute inset-0 bg-gradient-to-b from-slate-950/70 via-slate-950/50 to-slate-950"
	></div>
	<div class="relative mx-auto flex min-h-[88vh] max-w-6xl flex-col justify-end px-4 pb-16 pt-28 sm:px-6">
		<span class="badge w-fit">Батуми · Чёрное море · сезон открыт</span>
		<h1 class="mt-4 max-w-3xl text-4xl font-bold tracking-tight text-white sm:text-5xl lg:text-6xl">
			Аренда <span class="text-cyan-300">сап-бордов</span> в Батуми
		</h1>
		<p class="mt-4 max-w-xl text-lg leading-relaxed text-slate-200/90">
			Сап, весло, жилет и 5 минут инструктажа. Покататься на сапах у бульвара — без покупки борда и
			с пониманием, как правильно встать и грести.
		</p>
		<div class="mt-8 flex flex-wrap gap-3">
			<a href="/bron" class="btn-primary">Забронировать сап</a>
			<a href="/arenda" class="btn-ghost">Смотреть сап-борды</a>
			<a
				href="https://wa.me/{brand.whatsapp}?text=Хочу%20арендовать%20сап%20в%20Батуми"
				class="btn-ghost"
				target="_blank"
				rel="noopener noreferrer"
			>
				WhatsApp
			</a>
		</div>
		<div class="mt-10 grid max-w-2xl grid-cols-3 gap-4 text-center sm:text-left">
			<div class="glass rounded-2xl p-4">
				<p class="text-2xl font-bold text-white">от 25 ₾</p>
				<p class="text-xs text-slate-300">час аренды</p>
			</div>
			<div class="glass rounded-2xl p-4">
				<p class="text-2xl font-bold text-white">4 модели</p>
				<p class="text-xs text-slate-300">сап-бордов</p>
			</div>
			<div class="glass rounded-2xl p-4">
				<p class="text-2xl font-bold text-white">09–20</p>
				<p class="text-xs text-slate-300">каждый день</p>
			</div>
		</div>
	</div>
</section>

<!-- Search intents strip -->
<section class="border-y border-white/5 bg-slate-900/80">
	<div class="mx-auto flex max-w-6xl flex-wrap gap-2 px-4 py-4 sm:px-6">
		{#each ['сап батуми', 'аренда сапов', 'сап борд', 'где сап', 'сколько сап', 'жилет на сапах', 'весло для сапа'] as tag (tag)}
			<span class="rounded-full border border-white/10 bg-white/5 px-3 py-1 text-xs text-slate-300"
				>{tag}</span
			>
		{/each}
	</div>
</section>

<!-- Boards preview -->
<section class="mx-auto max-w-6xl px-4 py-20 sm:px-6">
	<div class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h2 class="section-title">Какой сап взять</h2>
			<p class="section-lead">
				От устойчивого «старта» до family+. Весло для сапа, лищ и инструктаж — в комплекте.
			</p>
		</div>
		<a href="/arenda" class="text-sm font-semibold text-cyan-300 hover:text-cyan-200"
			>Все сап-борды →</a
		>
	</div>
	<div class="mt-10 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
		{#each boards as board (board.id)}
			<a href="/arenda#{board.slug}" class="card group transition hover:-translate-y-1">
				<div class="aspect-[4/3] overflow-hidden">
					<img
						src={board.image}
						alt={board.name}
						class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
						loading="lazy"
					/>
				</div>
				<div class="p-4">
					<span class="badge">{board.level}</span>
					<h3 class="mt-2 font-semibold text-white">{board.name}</h3>
					<p class="mt-1 text-sm text-slate-400">{board.size}</p>
					<p class="mt-3 text-cyan-300">
						<span class="text-lg font-bold">{board.priceHour} ₾</span>
						<span class="text-sm text-slate-400">/час</span>
					</p>
				</div>
			</a>
		{/each}
	</div>
</section>

<!-- Why us + image -->
<section class="bg-gradient-to-b from-slate-900 to-slate-950">
	<div class="mx-auto grid max-w-6xl items-center gap-10 px-4 py-20 sm:px-6 lg:grid-cols-2">
		<div>
			<img
				src="/images/couple.jpg"
				alt="Пара на сап-бордах у побережья Батуми"
				class="aspect-[4/3] w-full rounded-3xl object-cover shadow-2xl shadow-cyan-900/20"
				loading="lazy"
			/>
		</div>
		<div>
			<h2 class="section-title">Сапы в Грузии — удобнее из Батуми</h2>
			<p class="section-lead">
				Не нужно «сап борд купить» ради отпуска: берёте в аренду, катаетесь и возвращаете. Мы
				объясним, сап — это как, и куда безопаснее выйти сегодня.
			</p>
			<ul class="mt-8 space-y-4">
				{#each [
					{ t: 'Инструктаж «как правильно»', d: '5 минут: стойка, весло, падение без паники' },
					{ t: 'Жилет на сапах', d: 'Можно взять отдельно или в пакете Cruise+' },
					{ t: 'Бронь в WhatsApp', d: 'Ответим за минуты, подскажем свободное окно' },
					{ t: 'Точка у воды', d: brand.address }
				] as item (item.t)}
					<li class="flex gap-3">
						<span
							class="mt-1 flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-cyan-400/20 text-xs text-cyan-300"
							>✓</span
						>
						<div>
							<p class="font-semibold text-white">{item.t}</p>
							<p class="text-sm text-slate-400">{item.d}</p>
						</div>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</section>

<!-- Prices teaser -->
<section class="mx-auto max-w-6xl px-4 py-20 sm:px-6">
	<div class="flex flex-wrap items-end justify-between gap-4">
		<div>
			<h2 class="section-title">Сколько стоит сап</h2>
			<p class="section-lead">Прозрачные цены в лари. Без скрытых доплат за весло.</p>
		</div>
		<a href="/ceny" class="text-sm font-semibold text-cyan-300 hover:text-cyan-200">Все цены →</a>
	</div>
	<div class="mt-10 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
		{#each prices.slice(0, 3) as p (p.title)}
			<div class="card p-6">
				<p class="text-sm text-slate-400">{p.title}</p>
				<p class="mt-2 text-3xl font-bold text-white">{p.price}</p>
				<p class="mt-2 text-sm text-slate-400">{p.note}</p>
			</div>
		{/each}
	</div>
</section>

<!-- Spots -->
<section class="border-y border-white/5 bg-slate-900/50">
	<div class="mx-auto max-w-6xl px-4 py-20 sm:px-6">
		<div class="flex flex-wrap items-end justify-between gap-4">
			<div>
				<h2 class="section-title">Где сап в Батуми</h2>
				<p class="section-lead">Места для спокойного и красивого катания на сапах.</p>
			</div>
			<a href="/gde" class="text-sm font-semibold text-cyan-300 hover:text-cyan-200"
				>Все локации →</a
			>
		</div>
		<div class="mt-10 grid gap-6 md:grid-cols-3">
			{#each spots as spot (spot.id)}
				<article class="card">
					<img
						src={spot.image}
						alt={spot.name}
						class="aspect-[16/10] w-full object-cover"
						loading="lazy"
					/>
					<div class="p-5">
						<span class="badge">{spot.level}</span>
						<h3 class="mt-2 text-lg font-semibold text-white">{spot.name}</h3>
						<p class="text-sm text-cyan-200/80">{spot.area}</p>
						<p class="mt-2 text-sm leading-relaxed text-slate-400">{spot.description}</p>
					</div>
				</article>
			{/each}
		</div>
	</div>
</section>

<!-- Lifestyle image band -->
<section class="relative overflow-hidden py-24">
	<img
		src="/images/aerial.jpg"
		alt="Вид на побережье Батуми с сап-бордами у берега"
		class="absolute inset-0 h-full w-full object-cover"
		loading="lazy"
	/>
	<div class="absolute inset-0 bg-slate-950/75"></div>
	<div class="relative mx-auto max-w-3xl px-4 text-center sm:px-6">
		<h2 class="section-title text-white">Покататься на сапах — за 15 минут от отеля</h2>
		<p class="mx-auto mt-4 text-slate-200">
			Приходите без опыта. Покажем, сап — это просто, подберём борд и жилет, выйдем вместе к воде.
		</p>
		<a href="/bron" class="btn-primary mt-8">Забронировать сейчас</a>
	</div>
</section>

<!-- FAQ SEO -->
<section class="mx-auto max-w-3xl px-4 py-20 sm:px-6">
	<h2 class="section-title text-center">Частые вопросы</h2>
	<p class="section-lead mx-auto text-center">
		Сапой это, сколько сап, где кататься — коротко и по делу.
	</p>
	<div class="mt-10 space-y-3">
		{#each faq as item (item.q)}
			<details class="card group open:border-cyan-400/30">
				<summary
					class="cursor-pointer list-none px-5 py-4 font-medium text-white marker:content-none [&::-webkit-details-marker]:hidden"
				>
					<span class="flex items-center justify-between gap-3">
						{item.q}
						<span class="text-cyan-300 transition group-open:rotate-45">+</span>
					</span>
				</summary>
				<p class="border-t border-white/5 px-5 py-4 text-sm leading-relaxed text-slate-400">
					{item.a}
				</p>
			</details>
		{/each}
	</div>
</section>

<!-- CTA -->
<section class="mx-auto max-w-6xl px-4 pb-24 sm:px-6">
	<div
		class="relative overflow-hidden rounded-3xl border border-cyan-400/20 bg-gradient-to-br from-cyan-950 to-slate-900 p-8 sm:p-12"
	>
		<img
			src="/images/group.jpg"
			alt=""
			class="pointer-events-none absolute right-0 top-0 h-full w-1/2 object-cover opacity-20"
			loading="lazy"
		/>
		<div class="relative max-w-lg">
			<h2 class="text-3xl font-bold text-white">Готовы на воду?</h2>
			<p class="mt-3 text-slate-300">
				Напишите в WhatsApp время и сколько человек — закрепим сап-борды под вас.
			</p>
			<div class="mt-6 flex flex-wrap gap-3">
				<a href="/bron" class="btn-primary">Форма брони</a>
				<a
					href="https://wa.me/{brand.whatsapp}"
					class="btn-ghost"
					target="_blank"
					rel="noopener noreferrer">WhatsApp {brand.phone}</a
				>
			</div>
		</div>
	</div>
</section>
