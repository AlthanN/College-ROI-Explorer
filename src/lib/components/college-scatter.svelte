<script lang="ts">
	import { untrack } from 'svelte';
	import { Tween, prefersReducedMotion } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';
	import { Delaunay, max, median, scaleLinear } from 'd3';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as ToggleGroup from '#lib/components/ui/toggle-group/index.js';
	import RotateCcwIcon from '@lucide/svelte/icons/rotate-ccw';
	import ZoomInIcon from '@lucide/svelte/icons/zoom-in';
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
		percentExact,
		type Metric
	} from '#lib/format.js';
	import type { College } from '#lib/types.js';

	let {
		colleges,
		isShown,
		priceMax,
		metric = $bindable(),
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
	// Colleges with no data for the y axis sit in a strip under the x axis instead of being dropped.
	const stripY = plotHeight + 50;
	const innerWidth = $derived(Math.max(0, width - margin.left - margin.right));

	const earningsMax = $derived(Math.ceil((max(colleges, (c) => c.earnings) ?? 1) / 10000) * 10000);
	const fullX = () => [0, priceMax];
	const fullY = (m: Metric) => (m === 'earnings' ? [0, earningsMax] : [0, 1]);

	// Zooming and switching the y axis are animated so the eye can follow each dot.
	const motion = { duration: () => (prefersReducedMotion.current ? 0 : 500), easing: cubicOut };
	const xDomain = new Tween(untrack(fullX), motion);
	const yDomain = new Tween(untrack(() => fullY(metric)), motion);
	const switchProgress = new Tween(1, motion);
	let previous = $state<{ metric: Metric; yDomain: number[] }>({ metric: 'admitRate', yDomain: [0, 1] });

	let zoomed = $state(false);

	const x = $derived(scaleLinear().domain(xDomain.current).range([0, innerWidth]));
	const y = $derived(scaleLinear().domain(yDomain.current).range([plotHeight, 0]));
	const yBefore = $derived(scaleLinear().domain(previous.yDomain).range([plotHeight, 0]));
	// Colleges missing the y value (acceptance rate or earnings) go in a strip under the x axis.
	const showStrip = $derived(metric !== 'gradRate' && !zoomed);

	function setMetric(next: Metric) {
		if (!next || next === metric) return;
		previous = { metric, yDomain: yDomain.current };
		metric = next;
		zoomed = false;
		xDomain.set(fullX());
		yDomain.set(fullY(next), { duration: 0 });
		switchProgress.set(0, { duration: 0 });
		switchProgress.set(1);
	}

	function resetZoom() {
		zoomed = false;
		xDomain.set(fullX());
		yDomain.set(fullY(metric));
	}

	// Small fixed vertical offset per college so the no-data strip doesn't collapse into one line.
	const jitter = (id: number) => (((id * 2654435761) % 997) / 997 - 0.5) * 14;

	function yPosition(value: number | null, scale: (v: number) => number, id: number) {
		return value === null ? stripY + jitter(id) : scale(value);
	}

	const points = $derived.by(() => {
		const t = switchProgress.current;
		return colleges.map((college) => {
			const to = yPosition(college[metric], y, college.id);
			const from = yPosition(college[previous.metric], yBefore, college.id);
			return {
				college,
				px: x(college.netPrice),
				py: t < 1 ? from + (to - from) * t : to,
				shown: isShown(college)
			};
		});
	});
	const active = $derived(points.filter((p) => p.shown));
	const faint = $derived(points.filter((p) => !p.shown));

	const inView = (p: { px: number; py: number; college: College }) =>
		p.college[metric] === null
			? showStrip
			: p.px >= 0 && p.px <= innerWidth && p.py >= 0 && p.py <= plotHeight;
	const hoverable = $derived(active.filter(inView));
	const delaunay = $derived(Delaunay.from(hoverable, (p) => p.px, (p) => p.py));
	const medianPrice = $derived(median(colleges.filter(isShown), (c) => c.netPrice));

	const hovered = $derived(hoverable.find((p) => p.college.id === hoveredId));
	const selected = $derived(points.find((p) => p.college.id === selectedId && inView(p)));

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
				top: Math.max(0, y(band.to)),
				bottom: Math.min(plotHeight, y(band.from))
			}))
			.filter((band) => band.bottom - band.top > 1)
	);

	// Drag a box to zoom in. A click without dragging selects the nearest college.
	let drag = $state<{ x0: number; y0: number; x1: number; y1: number } | null>(null);

	function pointerPosition(event: PointerEvent) {
		const rect = (event.currentTarget as SVGRectElement).getBoundingClientRect();
		return [event.clientX - rect.left, event.clientY - rect.top];
	}

	function nearest(mx: number, my: number) {
		const point = hoverable[delaunay.find(mx, my)];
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
		if (Math.abs(x1 - x0) < 8 || Math.abs(y1 - y0) < 8) {
			const [mx, my] = pointerPosition(event);
			const point = nearest(mx, my);
			if (point) onselect(point.college.id);
			return;
		}
		// scale.invert turns the box's pixel corners back into data values
		const xRange = [x.invert(Math.min(x0, x1)), x.invert(Math.max(x0, x1))];
		const yRange = [y.invert(Math.max(y0, y1)), y.invert(Math.min(y0, y1))];
		// Don't zoom in so far that the box is basically empty
		zoomed = true;
		xDomain.set(atLeast(xRange, 2000));
		yDomain.set(atLeast(yRange, fullY(metric)[1] * 0.05));
	}

	function atLeast([lo, hi]: number[], span: number) {
		if (hi - lo >= span) return [lo, hi];
		const mid = (lo + hi) / 2;
		return [mid - span / 2, mid + span / 2];
	}

	const yTicks = $derived(y.ticks(5));
	const xTicks = $derived(x.ticks(width < 520 ? 4 : 7));

	// Small overview of every college with a box for the zoomed area, so it's clear where you are.
	const overview = { width: 120, height: 64 };
	const ox = $derived(scaleLinear().domain(fullX()).range([0, overview.width]));
	const oy = $derived(scaleLinear().domain(fullY(metric)).range([overview.height, 0]));
</script>

<svelte:window onkeydown={(event) => event.key === 'Escape' && zoomed && resetZoom()} />

<div class="flex min-h-9 flex-wrap items-center justify-between gap-x-4 gap-y-2 pt-3 pb-1">
	<div class="flex flex-wrap items-center gap-2">
		<span class="text-muted-foreground text-xs font-medium" id="metric-label">Compare net price with</span>
		<ToggleGroup.Root
			type="single"
			variant="outline"
			size="sm"
			aria-labelledby="metric-label"
			bind:value={() => metric, (value) => setMetric(value as Metric)}
		>
			{#each Object.keys(METRICS) as Metric[] as key (key)}
				<ToggleGroup.Item value={key} class="px-3">{METRICS[key].short}</ToggleGroup.Item>
			{/each}
		</ToggleGroup.Root>
	</div>

	{#if zoomed}
		<div class="flex items-center gap-3">
			<svg width={overview.width} height={overview.height} class="bg-muted/40 rounded-sm border" role="img" aria-label="Overview showing the zoomed area">
				{#each active as p (p.college.id)}
					{@const value = p.college[metric]}
					{#if value !== null}
						<circle cx={ox(p.college.netPrice)} cy={oy(value)} r={1} class="fill-muted-foreground/60" />
					{/if}
				{/each}
				<rect
					x={ox(xDomain.target[0])}
					y={oy(yDomain.target[1])}
					width={ox(xDomain.target[1]) - ox(xDomain.target[0])}
					height={oy(yDomain.target[0]) - oy(yDomain.target[1])}
					class="fill-foreground/10 stroke-foreground"
					stroke-width="1.5"
				/>
			</svg>
			<Button variant="outline" size="sm" onclick={resetZoom}>
				<RotateCcwIcon data-icon="inline-start" />
				Reset zoom
			</Button>
		</div>
	{:else}
		<p class="text-muted-foreground flex items-center gap-1.5 text-xs">
			<ZoomInIcon class="size-3.5" />
			Drag a box on the chart to zoom in
		</p>
	{/if}
</div>

<div class="relative min-w-0 overflow-hidden" bind:clientWidth={width}>
	<svg {width} {height} role="img" aria-label="Scatterplot of net price against {METRICS[metric].label.toLowerCase()} for each college">
		<defs>
			<clipPath id="plot-area">
				<rect x={-6} y={-6} width={innerWidth + 12} height={(showStrip ? stripY + 10 : plotHeight) + 6} />
			</clipPath>
		</defs>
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

			<!-- Dots are clipped to the chart, so zooming slides them out of view instead of popping -->
			<g clip-path="url(#plot-area)">
				<!-- Filtered-out colleges stay as faint context -->
				{#each faint as p (p.college.id)}
					<circle cx={p.px} cy={p.py} r={2.5} class="fill-chart-faint" />
				{/each}
				{#each active as p (p.college.id)}
					<circle
						cx={p.px}
						cy={p.py}
						r={3.5}
						fill={CONTROL_COLORS[p.college.control]}
						fill-opacity={0.8}
						class="stroke-background"
						stroke-width={0.75}
					/>
				{/each}

				{#if hovered && hovered !== selected}
					<circle cx={hovered.px} cy={hovered.py} r={6} fill={CONTROL_COLORS[hovered.college.control]} class="stroke-background" stroke-width={2} />
				{/if}
				{#if selected}
					<circle cx={selected.px} cy={selected.py} r={7} fill={CONTROL_COLORS[selected.college.control]} class="stroke-foreground" stroke-width={2} />
				{/if}
			</g>
			{#if selected}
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
					class="fill-foreground/5 stroke-foreground/60"
				/>
			{/if}

			<!-- One hit layer finds the nearest college, so small dots are easy to hover and click -->
			<rect
				role="presentation"
				x={0}
				y={0}
				width={innerWidth}
				height={showStrip ? stripY + 12 : plotHeight}
				fill="transparent"
				class={hoveredId && !drag ? 'cursor-pointer' : 'cursor-crosshair'}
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
					{c.admitRate === null ? 'No data' : `${percentExact(c.admitRate)} · ${CATEGORY_LABELS[category(c.admitRate)]}`}
				</dd>
				<dt class="text-muted-foreground">Graduation rate</dt>
				<dd class="text-right font-medium">{percent(c.gradRate)}</dd>
				<dt class="text-muted-foreground">Earnings 5 yrs after graduating</dt>
				<dd class="text-right font-medium">{c.earnings === null ? 'No data' : money(c.earnings)}</dd>
			</dl>
		</div>
	{/if}
</div>
