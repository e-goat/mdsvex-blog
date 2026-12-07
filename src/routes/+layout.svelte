<script lang="ts">
    import './layout.css';
    import favicon from '$lib/assets/favicon.ico';
    import ThemeProvider from '$lib/layouts/ThemeProvider.svelte';
    import Header from '$lib/components/Header.svelte';
    import Footer from '$lib/components/Footer.svelte';

    let { children } = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
    <link rel="stylesheet" type='text/css' href="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css" />
</svelte:head>

<Header />
<ThemeProvider>
    {@render children()}
</ThemeProvider>
<Footer />
