<script lang="ts">
	import { bookingHref, type Language } from '#lib/site.js';
	import { words } from '#lib/text.js';

	let { language, href, label }: { language: Language; href: string; label: string } = $props();
</script>

{#if bookingHref}
	<p><a class="action" href={bookingHref}>{words[language].book}</a></p>
{/if}
<p><a class={{ action: !bookingHref }} {href}>{label}</a></p>
