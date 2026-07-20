<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';
	import { brand } from '$lib/data';

	const steps = [
		{
			t: 'Сап — это что?',
			d: 'Stand Up Paddle: доска + весло. Гребете стоя (или с колен), как на каноэ, но лицом вперёд. Сапы для плавания у берега — самый простой формат в Батуми.'
		},
		{
			t: 'Как правильно встать',
			d: 'Сядьте по центру → встаньте на колени → одной ногой, потом второй. Ноги на ширине плеч, колени мягкие, взгляд вперёд — не в нос доски.'
		},
		{
			t: 'Весло для сапа',
			d: 'Ручка сверху, лопасть в воде у носа. Тяните воду к себе вдоль борта. Меняйте сторону каждые 3–5 гребков, чтобы не крутило.'
		},
		{
			t: 'Жилет и безопасность',
			d: 'Жилет на сапах — must для новичков. Лищ (страховочный шнур) крепится к лодыжке. Не уходите далеко при ветре с берега.'
		},
		{
			t: 'Падение — нормально',
			d: 'Падайте от доски, не на неё. Всплыли → подтянули борд за лищ → забрались с хвоста на колени. Мы покажем на берегу.'
		}
	];
</script>

<Seo
	title="Как правильно кататься на сапе"
	description="Сап как правильно: стойка, весло, жилет, падение. Короткий гайд для новичков в Батуми. Инструктаж при аренде бесплатно."
	path="/kak-katatsya"
	image="/images/group.jpg"
/>

<section class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
	<span class="badge">Сап как правильно</span>
	<h1 class="section-title mt-3">Как кататься на сапе</h1>
	<p class="section-lead">
		Коротко для тех, кто гуглит «сапой это», «сап как правильно» и «покататься на сапах» без опыта.
	</p>

	<div class="mt-10 grid gap-8 lg:grid-cols-2">
		<img
			src="/images/group.jpg"
			alt="Друзья на сап-бордах — как правильно кататься"
			class="aspect-[4/3] w-full rounded-3xl object-cover"
			loading="eager"
		/>
		<ol class="space-y-4">
			{#each steps as step, i (step.t)}
				<li class="card p-5">
					<p class="text-xs font-bold text-cyan-300">Шаг {i + 1}</p>
					<h2 class="mt-1 font-semibold text-white">{step.t}</h2>
					<p class="mt-2 text-sm leading-relaxed text-slate-400">{step.d}</p>
				</li>
			{/each}
		</ol>
	</div>

	<div
		class="mt-12 rounded-3xl border border-cyan-400/20 bg-gradient-to-br from-cyan-950/50 to-slate-900 p-8"
	>
		<h2 class="text-xl font-bold text-white">Бесплатный инструктаж при аренде</h2>
		<p class="mt-2 max-w-xl text-sm text-slate-300">
			5 минут на берегу: стойка, весло, разворот. Урок с инструктором на воде — от 50 ₾.
		</p>
		<div class="mt-6 flex flex-wrap gap-3">
			<a href="/bron" class="btn-primary">Забронировать с инструктажем</a>
			<a
				href="https://wa.me/{brand.whatsapp}"
				class="btn-ghost"
				target="_blank"
				rel="noopener noreferrer">Вопрос в WhatsApp</a
			>
		</div>
	</div>
</section>
