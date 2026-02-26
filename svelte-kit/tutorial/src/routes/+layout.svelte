<script>
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav>
	<a href="/">home</a>
	<a href="/blog">blog</a>
	<a href="/a/deeply/nested/route">a deeply nested route</a>
</nav>

{@render children()}
