<script>
	import '$lib/styles/styles.scss';
</script>

<div class="app">
	<slot />
</div>

<style>
	.app {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		padding: 40px 0;
	}
</style>
