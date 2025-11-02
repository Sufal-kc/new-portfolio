<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Navbar from '$lib/Navbar.svelte';
</script>
<Navbar />
<main>
	<slot />
</main>
<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>
