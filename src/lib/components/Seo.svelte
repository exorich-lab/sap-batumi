<script lang="ts">
	import { brand } from '$lib/data';

	let {
		title,
		description,
		path = '/',
		image = '/images/hero.jpg'
	}: {
		title: string;
		description: string;
		path?: string;
		image?: string;
	} = $props();

	const site = 'https://sap-batumi.vercel.app';
	const fullTitle = $derived(`${title} | ${brand.name}`);
	const url = $derived(`${site}${path}`);
	const ogImage = $derived(image.startsWith('http') ? image : `${site}${image}`);
</script>

<svelte:head>
	<title>{fullTitle}</title>
	<meta name="description" content={description} />
	<meta
		name="keywords"
		content="сап, сап борд, аренда сапов, сапы батуми, сапы в грузии, катание на сапах, где сап, сколько сап, жилет на сапах, весло для сапа, покататься на сапах, батуми"
	/>
	<link rel="canonical" href={url} />
	<meta property="og:type" content="website" />
	<meta property="og:locale" content="ru_RU" />
	<meta property="og:title" content={fullTitle} />
	<meta property="og:description" content={description} />
	<meta property="og:url" content={url} />
	<meta property="og:image" content={ogImage} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={fullTitle} />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content={ogImage} />
</svelte:head>
