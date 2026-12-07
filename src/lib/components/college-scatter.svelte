<script lang="ts">
	import { Delaunay, max, median, scaleLinear } from 'd3';
	import { Button } from '#lib/components/ui/button/index.js';
	import RotateCcwIcon from '@lucide/svelte/icons/rotate-ccw';
	import {
		CATEGORY_LABELS,
		CONTROL_COLORS,
		CONTROL_LABELS,
		METRICS,
		REACH_BELOW,
		SAFETY_FROM,
		category,
		money,
		moneyShort,
		percent,
		type Metric
	} from '#lib/format.js';
	import type { College } from '#lib/types.js';

	let {
		colleges,
		isShown,
		priceMax,
		metric,
		selectedId,
		hoveredId = $bindable(),
		onselect
	}: {
		colleges: College[];
		isShown: (college: College) => boolean;
		priceMax: number;
		metric: Metric;
		selectedId: number | null;
		hoveredId: number | null;
		onselect: (id: number) => void;
	} = $props();

	let width = $state(760);
	const height = 472;
	const margin = { top: 28, right: 64, bottom: 84, left: 64 };
	const plotHeight = height - margin.top - margin.bottom;
	// Colleges without an acceptance rate sit in a strip under the x axis instead of being dropped.
	const stripY = plotHeight + 50;

	const earningsMax = $derived(Math.ceil((max(colleges, (c) => c.earnings) ?? 1) / 10000) * 10000);
	const fullYDomain = $derived(metric === 'earnings' ? [0, earningsMax] : [0, 1]);

	// Zoom is stored with the metric it was made for, so switching the y axis resets it.
	let zoom = $state<{ metric: Metric; x: number[]; y: number[] } | null>(null);
	const zoomed = $derived(zoom !== null && zoom.metric === metric);

	const innerWidth = $derived(Math.max(0, width - margin.left - margin.right));
	const x = $derived(
		scaleLinear()
			.domain(zoomed ? zoom!.x : [0, priceMax])
			.range([0, innerWidth])
	);
	const y = $derived(
		scaleLinear()
			.domain(zoomed ? zoom!.y : fullYDomain)
			.range([plotHeight, 0])
	);
	const showStrip = $derived(metric === 'admitRate' && !zoomed);

	// Small fixed vertical offset per college so the no-data strip doesn't collapse into one line.
	const jitter = (id: number) => (((id * 2654435761) % 997) / 997 - 0.5) * 14;

	const points = $derived.by(() => {
		const result = [];
		for (const college of colleges) {
			const value = college[metric];
			const px = x(college.netPrice);
			const py = value === null ? stripY + jitter(college.id) : y(value);
			const inView =
				value === null ? showStrip : px >= 0 && px <= innerWidth && py >= 0 && py <= plotHeight;
			if (inView) result.push({ college, px, py, shown: isShown(college) });
		}
		return result;
	});
	const active = $derived(points.filter((p) => p.shown));
	const faint = $derived(points.filter((p) => !p.shown));
	const delaunay = $derived(Delaunay.from(active, (p) => p.px, (p) => p.py));
	const medianPrice = $derived(median(colleges.filter(isShown), (c) => c.netPrice));

	const hovered = $derived(active.find((p) => p.college.id === hoveredId));
	const selected = $derived(points.find((p) => p.college.id === selectedId));

	const bands = [
		{ label: 'Safety', from: SAFETY_FROM, to: 1 },
		{ label: 'Target', from: REACH_BELOW, to: SAFETY_FROM },
		{ label: 'Reach', from: 0, to: REACH_BELOW }
	];
	// Only draw the part of each band that is inside the current y range.
	const visibleBands = $derived(
		bands
			.map((band) => ({
				...band,
				top: y(Math.min(band.to, y.domain()[1])),
				bottom: y(Math.max(band.from, y.domain()[0]))
			}))
			.filter((band) => band.bottom > band.top)
	);

	// Drag a box to zoom in. A click without dragging selects the nearest college.
	let drag = $state<{ x0: number; y0: number; x1: number; y1: number } | null>(null);

	function pointerPosition(event: PointerEvent) {
		const rect = (event.currentTarget as SVGRectElement).getBoundingClientRect();
		return [event.clientX - rect.left, event.clientY - rect.top];
	}

	function nearest(mx: number, my: number) {
		const point = active[delaunay.find(mx, my)];
		if (!point) return null;
		return Math.hypot(point.px - mx, point.py - my) < 24 ? point : null;
	}

	function onpointerdown(event: PointerEvent) {
		const [mx, my] = pointerPosition(event);
		drag = { x0: mx, y0: my, x1: mx, y1: my };
		(event.currentTarget as SVGRectElement).setPointerCapture(event.pointerId);
	}

	function onpointermove(event: PointerEvent) {
		const [mx, my] = pointerPosition(event);
		if (drag) {
			drag.x1 = Math.max(0, Math.min(innerWidth, mx));
			drag.y1 = Math.max(0, Math.min(plotHeight, my));
			hoveredId = null;
		} else {
			hoveredId = nearest(mx, my)?.college.id ?? null;
		}
	}

	function onpointerup(event: PointerEvent) {
		if (!drag) return;
		const { x0, y0, x1, y1 } = drag;
		drag = null;
		if (Math.abs(x1 - x0) > 8 && Math.abs(y1 - y0) > 8) {
			// scale.invert turns the box's pixel corners back into data values
			zoom = {
				metric,
				x: [x.invert(Math.min(x0, x1)), x.invert(Math.max(x0, x1))],
				y: [y.invert(Math.max(y0, y1)), y.invert(Math.min(y0, y1))]
			};
		} else {
			const [mx, my] = pointerPosition(event);
			const point = nearest(mx, my);
			if (point) onselect(point.college.id);
		}
	}

	const yTicks = $derived(y.ticks(5));
	const xTicks = $derived(x.ticks(width < 520 ? 4 : 7));
</script>

<div class="relative min-w-0 overflow-hidden" bind:clientWidth={width}>
	{#if zoomed}
		<Button variant="outline" size="sm" class="absolute top-0 right-0 z-10" onclick={() => (zoom = null)}>
			<RotateCcwIcon data-icon="inline-start" />
			Reset zoom
		</Button>
	{/if}

	<svg {width} {height} role="img" aria-label="Scatterplot of net price against {METRICS[metric].label.toLowerCase()} for each college">
		<g transform="translate({margin.left},{margin.top})">
			<!-- Safety / target / reach bands, only for acceptance rate -->
			{#if metric === 'admitRate'}
				{#each visibleBands as band (band.label)}
					<rect
						x={0}
						y={band.top}
						width={innerWidth}
						height={band.bottom - band.top}
						class={band.label === 'Target' ? 'fill-chart-band' : 'fill-transparent'}
					/>
					<text x={innerWidth + 10} y={(band.top + band.bottom) / 2} dy="0.35em" class="fill-foreground text-xs font-medium">
						{band.label}
					</text>
				{/each}
				{#each [REACH_BELOW, SAFETY_FROM] as cut (cut)}
					{#if y(cut) > 0 && y(cut) < plotHeight}
						<line x1={0} x2={innerWidth} y1={y(cut)} y2={y(cut)} class="stroke-muted-foreground/60" />
					{/if}
				{/each}
			{/if}
			{#if showStrip}
				<text x={innerWidth + 10} y={stripY} dy="0.35em" class="fill-muted-foreground text-[11px]">No data</text>
			{/if}

			<!-- Gridlines and axes -->
			{#each yTicks as tick (tick)}
				<line x1={0} x2={innerWidth} y1={y(tick)} y2={y(tick)} class="stroke-chart-grid" />
				<text x={-8} y={y(tick)} dy="0.35em" text-anchor="end" class="fill-muted-foreground text-[11px] tabular-nums">
					{METRICS[metric].format(tick)}
				</text>
			{/each}
			{#each xTicks as tick (tick)}
				<text x={x(tick)} y={plotHeight + 18} text-anchor="middle" class="fill-muted-foreground text-[11px] tabular-nums">
					{moneyShort(tick)}
				</text>
			{/each}
			<line x1={0} x2={innerWidth} y1={plotHeight} y2={plotHeight} class="stroke-border" />
			<text x={innerWidth / 2} y={height - margin.top - 4} text-anchor="middle" class="fill-muted-foreground text-xs">
				Net price per year
			</text>
			<text transform="rotate(-90)" x={-plotHeight / 2} y={-54} text-anchor="middle" class="fill-muted-foreground text-xs">
				{METRICS[metric].label}
			</text>

			<!-- Median net price of the colleges that pass the filters -->
			{#if medianPrice !== undefined && x(medianPrice) >= 0 && x(medianPrice) <= innerWidth}
				<line x1={x(medianPrice)} x2={x(medianPrice)} y1={-4} y2={plotHeight} class="stroke-chart-ink" stroke-width="1" />
				<text x={x(medianPrice)} y={-10} text-anchor="middle" class="fill-foreground text-[11px] font-medium tabular-nums">
					Median {moneyShort(medianPrice)}
				</text>
			{/if}

			<!-- Filtered-out colleges stay as faint context. Dots slide to their new spot when the axis or zoom changes. -->
			{#each faint as p (p.college.id)}
				<circle r={2.5} class="fill-chart-faint transition-transform duration-500 ease-out" style:transform="translate({p.px}px, {p.py}px)" />
			{/each}
			{#each active as p (p.college.id)}
				<circle
					r={3.5}
					fill={CONTROL_COLORS[p.college.control]}
					fill-opacity={0.8}
					class="stroke-background transition-transform duration-500 ease-out"
					stroke-width={0.75}
					style:transform="translate({p.px}px, {p.py}px)"
				/>
			{/each}

			{#if hovered && hovered !== selected}
				<circle cx={hovered.px} cy={hovered.py} r={6} fill={CONTROL_COLORS[hovered.college.control]} class="stroke-background" stroke-width={2} />
			{/if}
			{#if selected}
				<circle cx={selected.px} cy={selected.py} r={7} fill={CONTROL_COLORS[selected.college.control]} class="stroke-foreground" stroke-width={2} />
				<text
					x={selected.px + (selected.px > innerWidth * 0.7 ? -11 : 11)}
					y={selected.py}
					dy="0.35em"
					text-anchor={selected.px > innerWidth * 0.7 ? 'end' : 'start'}
					class="fill-foreground stroke-background text-xs font-semibold [paint-order:stroke]"
					stroke-width={4}
				>
					{selected.college.name}
				</text>
			{/if}

			{#if drag}
				<rect
					x={Math.min(drag.x0, drag.x1)}
					y={Math.min(drag.y0, drag.y1)}
					width={Math.abs(drag.x1 - drag.x0)}
					height={Math.abs(drag.y1 - drag.y0)}
					class="fill-foreground/5 stroke-foreground/50"
				/>
			{/if}

			<!-- One hit layer finds the nearest college, so small dots are easy to hover and click -->
			<rect
				role="presentation"
				x={0}
				y={0}
				width={innerWidth}
				height={stripY + 12}
				fill="transparent"
				class={drag ? 'cursor-crosshair' : hoveredId ? 'cursor-pointer' : 'cursor-crosshair'}
				{onpointerdown}
				{onpointermove}
				{onpointerup}
				onpointerleave={() => (hoveredId = null)}
			/>
		</g>
	</svg>

	{#if hovered}
		{@const c = hovered.college}
		<div
			class="bg-popover text-popover-foreground pointer-events-none absolute z-10 w-64 rounded-lg border p-3 text-xs shadow-[0_4px_16px_-4px_rgb(0_0_0/0.18)]"
			style:left="{Math.min(hovered.px + margin.left + 14, width - 266)}px"
			style:top="{Math.min(hovered.py + margin.top + 14, height - 150)}px"
		>
			<p class="text-sm font-semibold leading-snug">{c.name}</p>
			<p class="text-muted-foreground">{c.city}, {c.state} · {CONTROL_LABELS[c.control]}</p>
			<dl class="mt-2 grid grid-cols-[1fr_auto] gap-x-3 gap-y-0.5 tabular-nums">
				<dt class="text-muted-foreground">Net price per year</dt>
				<dd class="text-right font-medium">{money(c.netPrice)}</dd>
				<dt class="text-muted-foreground">Acceptance rate</dt>
				<dd class="text-right font-medium">
					{c.admitRate === null ? 'No data' : `${percent(c.admitRate)} · ${CATEGORY_LABELS[category(c.admitRate)]}`}
				</dd>
				<dt class="text-muted-foreground">Graduation rate</dt>
				<dd class="text-right font-medium">{percent(c.gradRate)}</dd>
				<dt class="text-muted-foreground">Median earnings</dt>
				<dd class="text-right font-medium">{money(c.earnings)}</dd>
			</dl>
		</div>
	{/if}
</div>
