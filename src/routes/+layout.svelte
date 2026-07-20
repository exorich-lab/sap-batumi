<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { brand } from '$lib/data';

	let { children } = $props();

	const jsonLd = {
		'@context': 'https://schema.org',
		'@type': 'SportsActivityLocation',
		name: brand.name,
		description: brand.tagline,
		url: 'https://sap-batumi.vercel.app',
		telephone: brand.phone,
		email: brand.email,
		address: {
			'@type': 'PostalAddress',
			addressLocality: 'Batumi',
			addressCountry: 'GE',
			streetAddress: brand.address
		},
		geo: {
			'@type': 'GeoCoordinates',
			latitude: 41.6168,
			longitude: 41.6367
		},
		openingHours: 'Mo-Su 09:00-20:00',
		image: 'https://sap-batumi.vercel.app/images/hero.jpg',
		priceRange: '₾₾'
	};
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<meta name="theme-color" content="#020617" />
	{@html `<script type="application/ld+json">${JSON.stringify(jsonLd)}</script>`}
</svelte:head>

<div class="flex min-h-screen flex-col">
	<Header />
	<main class="flex-1 pt-16">
		{@render children()}
	</main>
	<Footer />
</div>
