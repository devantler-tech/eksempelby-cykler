<script lang="ts">
	import { pages, type Language } from '#lib/site.js';
	import { words } from '#lib/text.js';

	let { language }: { language: Language } = $props();
	let text = $derived(pages.prices[language]);

	// In kroner, with VAT.
	const repairs = [
		['small', 350],
		['full', 750],
		['puncture', 150],
		['brakes', 200],
		['gears', 175]
	] as const;
	const kroner = (amount: number) =>
		amount.toLocaleString(words[language].locale, { style: 'currency', currency: 'DKK', maximumFractionDigits: 0 });
</script>

<h1>{text.menu}</h1>
<table>
	<thead>
		<tr>
			<th scope="col">{text.repair}</th>
			<th scope="col">{text.price}</th>
		</tr>
	</thead>
	<tbody>
		{#each repairs as [name, amount] (name)}
			<tr>
				<th scope="row">{text[name]}</th>
				<td>{kroner(amount)}</td>
			</tr>
		{/each}
	</tbody>
</table>
<p>{text.note}</p>

<style>
	table {
		width: 100%;
		border-collapse: collapse;
	}

	th,
	td {
		padding: 0.6rem 1rem 0.6rem 0;
		border-bottom: 1px solid var(--line);
		text-align: start;
		vertical-align: baseline;
	}

	th:last-child,
	td {
		padding-right: 0;
		text-align: end;
		white-space: nowrap;
	}

	tbody th { font-weight: inherit; }
	td { font-variant-numeric: tabular-nums; }
</style>
