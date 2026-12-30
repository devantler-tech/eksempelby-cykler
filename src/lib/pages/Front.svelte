<script lang="ts">
	import Action from '#lib/pages/Action.svelte';
	import { pages, type Language } from '#lib/site.js';

	let { language }: { language: Language } = $props();
	let text = $derived(pages.front[language]);
</script>

<h1>{text.heading}</h1>
<p>{text.intro}</p>
<Action {language} href={pages.prices[language].path} label={text.action} />
<h2>{text.steps}</h2>
<ol>
	<li>{text.first}</li>
	<li>{text.next}</li>
	<li>{text.last}</li>
</ol>
<p><a href={pages.contact[language].path}>{text.opening}</a></p>
