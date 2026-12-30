<script lang="ts">
	import Action from '#lib/pages/Action.svelte';
	import { company, pages, phoneHref, type Language } from '#lib/site.js';
	import { words } from '#lib/text.js';

	let { language }: { language: Language } = $props();
	let text = $derived(pages.contact[language]);
</script>

<h1>{text.menu}</h1>
<p>{text.intro}</p>
<Action {language} href="mailto:{company.email}?subject={encodeURIComponent(text.subject)}" label={text.button} />
<p>{text.write} <a href="mailto:{company.email}">{company.email}</a>.</p>
{#if phoneHref}
	<p><a href={phoneHref}>{words[language].call} {company.phone}</a></p>
{/if}
<p>{text.before} <a href={pages.privacy[language].path}>{text.privacy}</a> {text.after}</p>
