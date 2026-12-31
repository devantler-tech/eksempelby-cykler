<script lang="ts">
	// A laced wheel: 32 spokes, and every other one leaves the hub the other way, as on a real bicycle.
	const spokes = Array.from({ length: 32 }, (_, index) => {
		const rim = (index / 32) * 2 * Math.PI;
		const hub = rim + (index % 2 ? 1 : -1) * 1.15;
		const at = (angle: number, radius: number) => [Math.cos(angle) * radius, Math.sin(angle) * radius].map((place) => place.toFixed(1)).join(' ');
		return `M${at(hub, 15)}L${at(rim, 139)}`;
	}).join('');
</script>

<svg viewBox="-160 -160 320 320" aria-hidden="true" focusable="false">
	<circle class="tyre" r="152" />
	<circle class="rim" r="141" />
	<path class="spokes" d={spokes} />
	<circle class="hub" r="15" />
	<circle class="axle" r="5" />
	<rect class="reflector" x="-19" y="-104" width="38" height="13" rx="4" transform="rotate(-39)" />
</svg>

<style>
	svg {
		display: block;
		fill: none;
	}

	.tyre {
		stroke: #0a2c3c;
		stroke-width: 15;
	}

	.rim {
		stroke: #dfe7ea;
		stroke-width: 6;
	}

	.spokes {
		stroke: #dfe7ea;
		stroke-width: 1.1;
	}

	.hub { fill: #dfe7ea; }
	.axle { fill: #0a2c3c; }
	.reflector { fill: var(--notice); }
</style>
