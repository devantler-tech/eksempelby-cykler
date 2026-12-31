<script lang="ts">
	import Action from '#lib/pages/Action.svelte';
	import Hours from '#lib/pages/Hours.svelte';
	import Wheel from '#lib/pages/Wheel.svelte';
	import { hours } from '#lib/hours.js';
	import { pages, type Language } from '#lib/site.js';

	let { language }: { language: Language } = $props();
	let text = $derived(pages.front[language]);
</script>

<section class="opening">
	<div>
		<h1>{text.heading}</h1>
		<p>{text.intro}</p>
		<Action {language} href={pages.prices[language].path} label={text.action} />
	</div>
	<div class="wheel"><Wheel /></div>
</section>
<div class="visit">
	<section>
		<h2>{text.steps}</h2>
		<ol>
			<li>{text.first}</li>
			<li>{text.next}</li>
			<li>{text.last}</li>
		</ol>
		<p><a href={pages.contact[language].path}>{text.opening}</a></p>
	</section>
	{#if hours.week.length > 0}<section><Hours {language} /></section>{/if}
</div>

<style>
	.opening {
		position: relative;
		max-width: none;
		/* From one side of the window to the other. */
		margin: -1rem calc(50% - 50vw) 0;
		padding: 2rem calc(50vw - 50%) 0;
		overflow: hidden;
		background: var(--accent);
		color: #fff;
		font-size: 1.2rem;
	}

	.opening h1 {
		margin-top: 0;
		font-size: clamp(2.6rem, 8.5vw, 5rem);
		font-weight: 800;
		line-height: 1.02;
		letter-spacing: -0.035em;
	}

	.opening div:first-child { max-width: 34rem; }

	.opening :global(a:not(.action)) { color: inherit; }
	.opening :global(:focus-visible) { outline-color: #fff; }

	.opening :global(.action) {
		background: var(--notice);
		color: var(--text);
	}

	/* On a phone, half the wheel rolls along the bottom of the band. */
	.wheel {
		width: 17rem;
		height: 8.5rem;
		margin: 1.5rem -2rem 0 auto;
	}

	.visit {
		display: grid;
		gap: 0 4rem;
		max-width: none;
	}

	ol {
		padding: 0;
		list-style: none;
		counter-reset: step;
	}

	li {
		position: relative;
		padding: 0.5rem 0 0.75rem 3.25rem;
		counter-increment: step;
	}

	li::before {
		content: counter(step);
		position: absolute;
		top: 0.35rem;
		left: 0;
		width: 2.1rem;
		border: 2px solid var(--accent);
		border-radius: 50%;
		color: var(--accent);
		font-weight: 750;
		line-height: 1.9rem;
		text-align: center;
	}

	@media (min-width: 48rem) {
		.opening { padding-block: 5rem; }

		.wheel {
			position: absolute;
			top: 2.5rem;
			right: calc(var(--edge) - 5rem);
			width: 32rem;
			height: auto;
			margin: 0;
		}

		.opening div:first-child {
			position: relative;
			z-index: 1;
			max-width: min(27rem, 52%);
		}

		.visit {
			grid-template-columns: 1fr 1fr;
			margin-top: 1.5rem;
		}
	}
</style>
