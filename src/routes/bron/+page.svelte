<script lang="ts">
	import { page } from '$app/state';
	import Seo from '$lib/components/Seo.svelte';
	import { boards, brand } from '$lib/data';

	const preselect = $derived(page.url.searchParams.get('board') ?? '');

	let name = $state('');
	let phone = $state('');
	let date = $state('');
	let duration = $state('2 часа');
	let board = $state('');
	let people = $state('1');
	let comment = $state('');
	let sent = $state(false);

	$effect(() => {
		if (preselect && !board) board = preselect;
	});

	function submit(e: Event) {
		e.preventDefault();
		const boardName = boards.find((b) => b.slug === board)?.name ?? (board || 'любой');
		const text = encodeURIComponent(
			`Бронь сапа в Батуми\nИмя: ${name}\nТел: ${phone}\nДата: ${date}\nДлительность: ${duration}\nБорд: ${boardName}\nЧеловек: ${people}\nКомментарий: ${comment || '—'}`
		);
		sent = true;
		window.open(`https://wa.me/${brand.whatsapp}?text=${text}`, '_blank', 'noopener,noreferrer');
	}
</script>

<Seo
	title="Бронь аренды сапа в Батуми"
	description="Забронировать сап-борд в Батуми онлайн. Аренда сапов: дата, время, количество человек. WhatsApp-подтверждение."
	path="/bron"
	image="/images/hero.jpg"
/>

<section class="mx-auto max-w-6xl px-4 py-14 sm:px-6">
	<div class="grid gap-10 lg:grid-cols-2">
		<div>
			<span class="badge">Бронь · без предоплаты на сайте</span>
			<h1 class="section-title mt-3">Забронировать сап</h1>
			<p class="section-lead">
				Заполните форму — откроется WhatsApp с готовым сообщением. Мы подтвердим время и закрепим
				борды.
			</p>
			<img
				src="/images/hero.jpg"
				alt="Сап-борд в Батуми"
				class="mt-8 hidden aspect-[16/10] w-full rounded-3xl object-cover lg:block"
				loading="lazy"
			/>
			<ul class="mt-8 space-y-2 text-sm text-slate-400">
				<li>✓ Ответ обычно в течение 15 минут в рабочее время</li>
				<li>✓ {brand.hours}</li>
				<li>✓ {brand.address}</li>
			</ul>
		</div>

		<form class="card p-6 sm:p-8" onsubmit={submit}>
			<div class="grid gap-4 sm:grid-cols-2">
				<label class="block sm:col-span-1">
					<span class="text-xs font-medium text-slate-400">Имя</span>
					<input
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={name}
						required
						placeholder="Как к вам обращаться"
					/>
				</label>
				<label class="block sm:col-span-1">
					<span class="text-xs font-medium text-slate-400">Телефон / WhatsApp</span>
					<input
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={phone}
						required
						type="tel"
						placeholder="+995 ..."
					/>
				</label>
				<label class="block">
					<span class="text-xs font-medium text-slate-400">Дата</span>
					<input
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={date}
						required
						type="date"
					/>
				</label>
				<label class="block">
					<span class="text-xs font-medium text-slate-400">Длительность</span>
					<select
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={duration}
					>
						<option>1 час</option>
						<option>2 часа</option>
						<option>4 часа</option>
						<option>Целый день</option>
					</select>
				</label>
				<label class="block">
					<span class="text-xs font-medium text-slate-400">Сап-борд</span>
					<select
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={board}
					>
						<option value="">Подскажите сами</option>
						{#each boards as b (b.id)}
							<option value={b.slug}>{b.name} — {b.priceHour} ₾/ч</option>
						{/each}
					</select>
				</label>
				<label class="block">
					<span class="text-xs font-medium text-slate-400">Человек</span>
					<select
						class="mt-1 w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={people}
					>
						<option>1</option>
						<option>2</option>
						<option>3</option>
						<option>4+</option>
					</select>
				</label>
				<label class="block sm:col-span-2">
					<span class="text-xs font-medium text-slate-400">Комментарий</span>
					<textarea
						class="mt-1 min-h-[88px] w-full rounded-xl border border-white/10 bg-slate-950/50 px-3 py-2.5 text-white outline-none ring-cyan-400/40 focus:ring-2"
						bind:value={comment}
						placeholder="Нужен жилет, урок, время…"
					></textarea>
				</label>
			</div>
			<button type="submit" class="btn-primary mt-6 w-full">Отправить в WhatsApp</button>
			{#if sent}
				<p class="mt-3 text-center text-sm text-emerald-400">
					Сообщение подготовлено — подтвердите отправку в WhatsApp.
				</p>
			{/if}
			<p class="mt-4 text-center text-xs text-slate-500">
				Или сразу:
				<a
					href="https://wa.me/{brand.whatsapp}"
					class="text-cyan-300"
					target="_blank"
					rel="noopener noreferrer">{brand.phone}</a
				>
			</p>
		</form>
	</div>
</section>
