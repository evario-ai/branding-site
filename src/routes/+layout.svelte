<script>
	import '../app.css';
	let { children } = $props();
</script>

<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
	<title>evario.ai — Intelligent Data Agents for Enterprise</title>
	<meta name="description" content="Enterprise data agents that connect insights across your business systems. SAP Business One and S/4HANA Cloud integration." />
</svelte:head>

{@render children()}
