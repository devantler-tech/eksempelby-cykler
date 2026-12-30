<script lang="ts">
	import { bookingHref, company, pages, phoneHref, type Language } from '#lib/site.js';
	import { words } from '#lib/text.js';

	let { language }: { language: Language } = $props();
	let text = $derived(pages.contact[language]);
</script>

<h1>{text.menu}</h1>
<p>{text.intro}</p>
{#if bookingHref}
	<p><a class="action" href={bookingHref}>{words[language].book}</a></p>
{/if}
<p><a class:action={!bookingHref} href="mailto:{company.email}?subject={encodeURIComponent(text.subject)}">{text.button}</a></p>
<p>{text.write} <a href="mailto:{company.email}">{company.email}</a>.</p>
{#if phoneHref}
	<p><a href={phoneHref}>{words[language].call} {company.phone}</a></p>
{/if}
<p>{text.before} <a href={pages.privacy[language].path}>{text.privacy}</a> {text.after}</p>
