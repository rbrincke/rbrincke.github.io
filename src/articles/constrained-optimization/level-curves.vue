<template>
    <figure class="level-curve-widget">
        <svg
            ref="plot"
            class="level-curve-plot"
            viewBox="40 10 520 500"
            role="img"
            aria-label="Interactive contour plot of f of x comma y equals three x plus four y, constrained to the circle with radius five."
            @click="selectFromPlot"
        >
            <defs>
                <marker id="gradient-arrow-f" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto">
                    <path d="M 0 0 L 8 4 L 0 8 z" fill="#ef3982" />
                </marker>
                <marker id="gradient-arrow-g" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto">
                    <path d="M 0 0 L 8 4 L 0 8 z" fill="#2d96bd" />
                </marker>
                <marker
                    id="tangent-arrow-f"
                    markerWidth="10"
                    markerHeight="10"
                    refX="9"
                    refY="5"
                    orient="auto-start-reverse"
                    markerUnits="userSpaceOnUse"
                >
                    <path d="M 0 0 L 9 5 L 0 10" fill="none" stroke="#ef3982" stroke-width="1.7" />
                </marker>
                <marker
                    id="tangent-arrow-g"
                    markerWidth="10"
                    markerHeight="10"
                    refX="9"
                    refY="5"
                    orient="auto-start-reverse"
                    markerUnits="userSpaceOnUse"
                >
                    <path d="M 0 0 L 9 5 L 0 10" fill="none" stroke="#2d96bd" stroke-width="1.7" />
                </marker>
                <marker
                    id="tangent-arrow-shared"
                    markerWidth="10"
                    markerHeight="10"
                    refX="9"
                    refY="5"
                    orient="auto-start-reverse"
                    markerUnits="userSpaceOnUse"
                >
                    <path d="M 0 0 L 9 5 L 0 10" fill="none" stroke="#675363" stroke-width="1.7" />
                </marker>
            </defs>

            <g class="grid">
                <line
                    v-for="tick in gridTicks"
                    :key="`vertical-${tick}`"
                    :x1="toX(tick)"
                    :x2="toX(tick)"
                    :y1="PLOT_TOP"
                    :y2="PLOT_BOTTOM"
                />
                <line
                    v-for="tick in gridTicks"
                    :key="`horizontal-${tick}`"
                    :x1="PLOT_LEFT"
                    :x2="PLOT_RIGHT"
                    :y1="toY(tick)"
                    :y2="toY(tick)"
                />
            </g>

            <g class="axes">
                <line :x1="PLOT_LEFT" :x2="PLOT_RIGHT" :y1="CENTER_Y" :y2="CENTER_Y" />
                <line :x1="CENTER_X" :x2="CENTER_X" :y1="PLOT_TOP" :y2="PLOT_BOTTOM" />
                <text :x="PLOT_RIGHT + 12" :y="CENTER_Y + 5">x</text>
                <text :x="CENTER_X + 8" :y="PLOT_TOP + 2">y</text>
            </g>

            <g
                v-for="contour in contours"
                :key="contour.value"
                class="contour"
                :class="{ active: activeContour === contour.value }"
                :tabindex="0"
                role="img"
                :aria-label="`Objective level curve f of x comma y equals ${formatValue(contour.value)}`"
                @mouseenter="activeContour = contour.value"
                @mouseleave="activeContour = null"
                @focus="activeContour = contour.value"
                @blur="activeContour = null"
            >
                <title>f(x, y) = {{ formatValue(contour.value) }}</title>
                <line
                    :x1="toX(contour.x1)"
                    :y1="toY(contour.y1)"
                    :x2="toX(contour.x2)"
                    :y2="toY(contour.y2)"
                    class="contour-hit-area"
                />
                <line
                    :x1="toX(contour.x1)"
                    :y1="toY(contour.y1)"
                    :x2="toX(contour.x2)"
                    :y2="toY(contour.y2)"
                    class="contour-line"
                />
            </g>

            <circle
                :cx="CENTER_X"
                :cy="CENTER_Y"
                :r="SCALE * 5"
                class="constraint"
            />

            <g
                v-for="(sample, index) in curvePoints"
                :key="index"
                class="curve-point"
                :class="{ selected: Math.abs(sample.angle - angle) < 0.01 }"
                :tabindex="0"
                role="button"
                :aria-label="`Select point on the constraint at ${formatValue(sample.angle)} degrees`"
                :aria-pressed="Math.abs(sample.angle - angle) < 0.01"
                @click.stop="angle = sample.angle"
                @keydown.enter.prevent="angle = sample.angle"
                @keydown.space.prevent="angle = sample.angle"
            >
                <circle :cx="toX(sample.x)" :cy="toY(sample.y)" r="4" />
            </g>

            <g v-if="tangentsParallel">
                <line
                    :x1="toX(tangentF.x1)"
                    :y1="toY(tangentF.y1)"
                    :x2="toX(tangentF.x2)"
                    :y2="toY(tangentF.y2)"
                    class="tangent tangent-shared"
                    marker-start="url(#tangent-arrow-shared)"
                    marker-end="url(#tangent-arrow-shared)"
                />
                <text
                    class="tangent-label tangent-label-shared"
                    :transform="tangentLabelTransform(tangentF)"
                    dominant-baseline="middle"
                >tangent<tspan dx="4">t</tspan><tspan baseline-shift="sub" font-size="8">f</tspan><tspan baseline-shift="baseline">, </tspan><tspan>t</tspan><tspan baseline-shift="sub" font-size="8">g</tspan></text>
            </g>
            <g v-else>
                <line
                    :x1="toX(tangentF.x1)"
                    :y1="toY(tangentF.y1)"
                    :x2="toX(tangentF.x2)"
                    :y2="toY(tangentF.y2)"
                    class="tangent tangent-f"
                    marker-start="url(#tangent-arrow-f)"
                    marker-end="url(#tangent-arrow-f)"
                />
                <text
                    class="tangent-label tangent-label-f"
                    :transform="tangentLabelTransform(tangentF)"
                    dominant-baseline="middle"
                >tangent<tspan dx="4">t</tspan><tspan baseline-shift="sub" font-size="8">f</tspan></text>
                <line
                    :x1="toX(tangentG.x1)"
                    :y1="toY(tangentG.y1)"
                    :x2="toX(tangentG.x2)"
                    :y2="toY(tangentG.y2)"
                    class="tangent tangent-g"
                    marker-start="url(#tangent-arrow-g)"
                    marker-end="url(#tangent-arrow-g)"
                />
                <text
                    class="tangent-label tangent-label-g"
                    :transform="tangentLabelTransform(tangentG)"
                    dominant-baseline="middle"
                >tangent<tspan dx="4">t</tspan><tspan baseline-shift="sub" font-size="8">g</tspan></text>
            </g>

            <line
                :x1="toX(point.x)"
                :y1="toY(point.y)"
                :x2="gradientGEnd.x"
                :y2="gradientGEnd.y"
                class="gradient gradient-g"
                marker-end="url(#gradient-arrow-g)"
            />
            <line
                :x1="toX(point.x)"
                :y1="toY(point.y)"
                :x2="gradientFEnd.x"
                :y2="gradientFEnd.y"
                class="gradient gradient-f"
                marker-end="url(#gradient-arrow-f)"
            />
            <circle :cx="toX(point.x)" :cy="toY(point.y)" r="7" class="selected-point" />

            <g class="vector-label gradient-value-f" :transform="`translate(${gradientFLabel.x} ${gradientFLabel.y})`">
                <text class="vector-name" x="0" y="-14">∇<tspan dx="1">f</tspan></text>
                <path :d="vectorBracketPath(gradientF.x, gradientF.y)" />
                <text class="vector-component" x="0" y="1">{{ formatValue(gradientF.x) }}</text>
                <text class="vector-component" x="0" y="14">{{ formatValue(gradientF.y) }}</text>
            </g>
            <g class="vector-label gradient-value-g" :transform="`translate(${gradientGLabel.x} ${gradientGLabel.y})`">
                <text class="vector-name" x="0" y="-14">∇<tspan dx="1">g</tspan></text>
                <path :d="vectorBracketPath(gradientG.x, gradientG.y)" />
                <text class="vector-component" x="0" y="1">{{ formatValue(gradientG.x) }}</text>
                <text class="vector-component" x="0" y="14">{{ formatValue(gradientG.y) }}</text>
            </g>

            <g v-if="activeContour !== null" class="contour-label">
                <rect
                    :x="toX(activeContourMidpoint.x) - 48"
                    :y="toY(activeContourMidpoint.y) - 22"
                    width="96"
                    height="21"
                    rx="4"
                />
                <text :x="toX(activeContourMidpoint.x)" :y="toY(activeContourMidpoint.y) - 8">
                    f(x, y) = {{ formatValue(activeContour) }}
                </text>
            </g>
            <text
                class="coordinate-readout"
                :x="CENTER_X"
                :y="PLOT_BOTTOM + 24"
                role="status"
                aria-live="polite"
            >
                x = {{ alignedCoordinates[0] }}, y = {{ alignedCoordinates[1] }}
            </text>
        </svg>

        <div class="selected-objective">
            <div class="equation-box-stack">
                <div class="equation-box">
                    <p class="equation-caption">The objective value at this point is:</p>
                    <Equation :expression="objectiveEquation" />
                </div>
                <div class="equation-box">
                    <p class="equation-caption">The decomposition of a move along the constraint:</p>
                    <Equation :expression="tangentDecompositionEquation" :display-mode="true" />
                </div>
            </div>
        </div>
    </figure>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import Equation from '@/components/Equation.vue';

const CENTER_X = 300;
const CENTER_Y = 260;
const SCALE = 20;
const VECTOR_SCALE = 0.5;
const LABEL_OFFSET = 28;
const PLOT_BOUND = 10;
const PLOT_LEFT = CENTER_X - SCALE * PLOT_BOUND;
const PLOT_RIGHT = CENTER_X + SCALE * PLOT_BOUND;
const PLOT_TOP = CENTER_Y - SCALE * PLOT_BOUND;
const PLOT_BOTTOM = CENTER_Y + SCALE * PLOT_BOUND;
const OPTIMUM_ANGLE = Math.atan2(4, 3) * 180 / Math.PI;

const plot = ref<SVGSVGElement | null>(null);
const angle = ref(90);
const activeContour = ref<number | null>(null);

const gridTicks = Array.from({ length: 11 }, (_, index) => (index - 5) * 2);
const contourValues = Array.from({ length: 27 }, (_, index) => (index - 13) * 5);

const contours = contourValues.map(value => ({
    value,
    ...lineSegment({ x: 3 * value / 25, y: 4 * value / 25 }, { x: 4, y: -3 })
}));

const curvePoints = [
    { angle: 0, x: 5, y: 0 },
    { angle: OPTIMUM_ANGLE, x: 3, y: 4 },
    { angle: 90, x: 0, y: 5 },
    { angle: 90 + OPTIMUM_ANGLE, x: -4, y: 3 },
    { angle: 180, x: -5, y: 0 },
    { angle: OPTIMUM_ANGLE + 180, x: -3, y: -4 },
    { angle: 270, x: 0, y: -5 },
    { angle: 270 + OPTIMUM_ANGLE, x: 4, y: -3 }
];

const point = computed(() => {
    const radians = angle.value * Math.PI / 180;
    return { x: 5 * Math.cos(radians), y: 5 * Math.sin(radians) };
});

const gradientF = { x: 3, y: 4 };
const gradientG = computed(() => ({ x: 2 * point.value.x, y: 2 * point.value.y }));
const alignedCoordinates = computed<[string, string]>(() =>
    formatCoordinates(point.value.x, point.value.y)
);
const objectiveValue = computed(() => gradientF.x * point.value.x + gradientF.y * point.value.y);
const objectiveEquation = computed(() =>
    `f(x,y) = ${formatValue(objectiveValue.value)}`
);
const tangentGradientAlignment = computed(() => 4 * point.value.x - 3 * point.value.y);
const tangentOrientation = computed(() =>
    Math.abs(tangentGradientAlignment.value) < 1e-6 || tangentGradientAlignment.value > 0 ? 1 : -1
);
const gradientCoefficient = computed(() => Math.abs(tangentGradientAlignment.value) / 125);
const contourCoefficient = computed(() =>
    tangentOrientation.value * (3 * point.value.x + 4 * point.value.y) / 25
);
const tangentDecompositionEquation = computed(() => {
    return `\\textcolor{#2d96bd}{\\mathbf{t}_g} = \\underbrace{${formatCoefficient(gradientCoefficient.value)}}_{\\textcolor{#b51e5d}{\\alpha_1}}\\textcolor{#ef3982}{\\nabla f} + \\underbrace{${formatCoefficient(contourCoefficient.value)}}_{\\textcolor{#b51e5d}{\\alpha_2}}\\textcolor{#b51e5d}{\\mathbf{t}_f}`;
});

const gradientFEnd = computed(() => arrowEnd(gradientF));
const gradientGEnd = computed(() => arrowEnd(gradientG.value));
const gradientFLabel = computed(() => labelPosition(gradientF));
const gradientGLabel = computed(() => labelPosition(gradientG.value));
const tangentF = computed(() => lineSegment(point.value, { x: 4, y: -3 }));
const constraintTangentDirection = computed(() => ({ x: -point.value.y, y: point.value.x }));
const tangentG = computed(() => lineSegment(point.value, constraintTangentDirection.value));
const tangentsParallel = computed(() => Math.abs(4 * point.value.x - 3 * point.value.y) < 1e-6);

const activeContourMidpoint = computed(() => {
    const contour = contours.find(candidate => candidate.value === activeContour.value);
    if (!contour) return { x: 0, y: 0 };
    return { x: contour.x1, y: contour.y1 };
});

function toX(x: number) {
    return CENTER_X + x * SCALE;
}

function toY(y: number) {
    return CENTER_Y - y * SCALE;
}

function lineSegment(origin: { x: number, y: number }, direction: { x: number, y: number }) {
    const intersections: Array<{ x: number, y: number, t: number }> = [];
    const addIntersection = (t: number, x: number, y: number) => {
        if (x >= -PLOT_BOUND - 1e-8 && x <= PLOT_BOUND + 1e-8 &&
            y >= -PLOT_BOUND - 1e-8 && y <= PLOT_BOUND + 1e-8) {
            intersections.push({
                x: Math.max(-PLOT_BOUND, Math.min(PLOT_BOUND, x)),
                y: Math.max(-PLOT_BOUND, Math.min(PLOT_BOUND, y)),
                t
            });
        }
    };

    if (Math.abs(direction.x) > 1e-10) {
        for (const x of [-PLOT_BOUND, PLOT_BOUND]) {
            const t = (x - origin.x) / direction.x;
            addIntersection(t, x, origin.y + t * direction.y);
        }
    }

    if (Math.abs(direction.y) > 1e-10) {
        for (const y of [-PLOT_BOUND, PLOT_BOUND]) {
            const t = (y - origin.y) / direction.y;
            addIntersection(t, origin.x + t * direction.x, y);
        }
    }

    const distinct = intersections.filter((candidate, index) =>
        intersections.findIndex(other =>
            Math.abs(candidate.x - other.x) < 1e-8 && Math.abs(candidate.y - other.y) < 1e-8
        ) === index
    ).sort((a, b) => a.t - b.t);
    const first = distinct[0];
    const last = distinct[distinct.length - 1];
    if (!first || !last) throw new Error('Could not clip tangent or contour line to plot bounds.');

    return { x1: first.x, y1: first.y, x2: last.x, y2: last.y };
}

function arrowEnd(gradient: { x: number, y: number }) {
    return {
        x: toX(point.value.x + gradient.x * VECTOR_SCALE),
        y: toY(point.value.y + gradient.y * VECTOR_SCALE)
    };
}

function labelPosition(gradient: { x: number, y: number }) {
    const end = arrowEnd(gradient);
    const length = Math.hypot(gradient.x, gradient.y);
    return {
        x: end.x + gradient.x / length * LABEL_OFFSET,
        y: end.y - gradient.y / length * LABEL_OFFSET
    };
}

function tangentLabelTransform(line: { x1: number, y1: number, x2: number, y2: number }) {
    const start = { x: toX(line.x1), y: toY(line.y1) };
    const end = { x: toX(line.x2), y: toY(line.y2) };
    const dx = end.x - start.x;
    const dy = end.y - start.y;
    const length = Math.hypot(dx, dy);
    let angle = Math.atan2(dy, dx) * 180 / Math.PI;
    let anchor = end;
    let direction = 1;

    if (angle > 90 || angle < -90) {
        angle += angle > 90 ? -180 : 180;
        anchor = start;
        direction = -1;
    }

    const offset = 6;
    const x = anchor.x + dx / length * direction * offset;
    const y = anchor.y + dy / length * direction * offset;
    return `translate(${x} ${y}) rotate(${angle})`;
}

function formatValue(value: number) {
    const rounded = Math.round(value * 100) / 100;
    return Object.is(rounded, -0) ? '0' : String(rounded);
}

function formatCoefficient(value: number) {
    const rounded = Math.round(value * 10000) / 10000;
    return Object.is(rounded, -0) ? '0' : String(rounded);
}

function vectorBracketPath(x: number, y: number) {
    const widestComponent = Math.max(formatValue(x).length, formatValue(y).length);
    const halfWidth = widestComponent * 3.25 + 4;
    return `M ${-halfWidth + 4} -8 h-4 v26 h4 M ${halfWidth - 4} -8 h4 v26 h-4`;
}

function formatCoordinates(x: number, y: number): [string, string] {
    const roundToHundredth = (value: number) => {
        const rounded = Math.round(value * 100) / 100;
        return Object.is(rounded, -0) ? 0 : rounded;
    };
    const values: [number, number] = [roundToHundredth(x), roundToHundredth(y)];
    const decimalPlaces = Math.max(...values.map(value => {
        const text = String(value);
        const decimalIndex = text.indexOf('.');
        return decimalIndex === -1 ? 0 : text.length - decimalIndex - 1;
    }));

    return [values[0].toFixed(decimalPlaces), values[1].toFixed(decimalPlaces)];
}

function selectFromPlot(event: MouseEvent) {
    if (!plot.value) return;
    const matrix = plot.value.getScreenCTM();
    if (!matrix) return;

    const cursor = plot.value.createSVGPoint();
    cursor.x = event.clientX;
    cursor.y = event.clientY;
    const position = cursor.matrixTransform(matrix.inverse());
    const x = (position.x - CENTER_X) / SCALE;
    const y = (CENTER_Y - position.y) / SCALE;

    if (Math.hypot(x, y) < 0.08) return;
    angle.value = (Math.atan2(y, x) * 180 / Math.PI + 360) % 360;
}
</script>

<style lang="scss" scoped>
.level-curve-widget {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    grid-template-areas: "plot objective";
    align-items: center;
    gap: 0.5rem;
    margin: 0.75rem 0;
}

.level-curve-plot {
    grid-area: plot;
    display: block;
    width: 100%;
    max-width: 600px;
    margin: 0;
    overflow: visible;
    cursor: crosshair;
    touch-action: manipulation;
}

.selected-objective {
    grid-area: objective;
    align-self: stretch;
    position: relative;
    margin: 0;
    width: 15rem;
    min-width: 0;
}

.equation-box-stack {
    position: absolute;
    inset: 10% 0;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 0.5rem;
}

.equation-box {
    padding: 0.5rem 0.6rem;
    overflow-x: auto;
    border: 1px solid #e8e8ec;
    border-radius: 0.35rem;
    background: #fafafa;
}

.equation-caption {
    margin: 0 0 0.4rem;
    color: #55555e;
    font-size: 0.8rem;
    line-height: 1.35;
}

.equation-box :deep(.katex-display) {
    margin: 0;
    text-align: left;
}

.equation-box :deep(.katex) {
    font-size: 0.82em;
}

.grid line {
    stroke: #ececf0;
    stroke-width: 1;
}

.axes line {
    stroke: #a9a9b3;
    stroke-width: 1.2;
}

.axes text {
    fill: #777781;
    font-family: 'Inter', sans-serif;
    font-size: 13px;
}

.contour {
    cursor: help;
    outline: none;
}

.contour-hit-area {
    stroke: transparent;
    stroke-width: 12;
}

.contour-line {
    stroke: #f3dfe6;
    stroke-width: 1.2;
    transition: stroke 120ms ease, stroke-width 120ms ease;
}

.contour.active .contour-line,
.contour:focus .contour-line {
    stroke: #d98aa8;
    stroke-width: 2.5;
}

.constraint {
    fill: rgb(45 150 189 / 5%);
    stroke: #2d96bd;
    stroke-width: 2.5;
    pointer-events: none;
}

.tangent {
    fill: none;
    stroke-width: 1.8;
    pointer-events: none;
}

.tangent-f {
    stroke: #ef3982;
    stroke-dasharray: 6 4;
}

.tangent-g {
    stroke: #2d96bd;
    stroke-width: 2.2;
    stroke-dasharray: 6 4;
}

.tangent-shared {
    stroke: #675363;
    stroke-width: 2.4;
    stroke-dasharray: 6 4;
}

.tangent-label {
    font-family: 'Inter', sans-serif;
    font-size: 11px;
    font-weight: 600;
    pointer-events: none;
    paint-order: stroke;
    stroke: white;
    stroke-linejoin: round;
    stroke-width: 3px;
}

.tangent-label-f {
    fill: #ef3982;
}

.tangent-label-g {
    fill: #2d96bd;
}

.tangent-label-shared {
    fill: #675363;
}

.curve-point {
    cursor: pointer;
    outline: none;
}

.curve-point circle {
    fill: white;
    stroke: #2d96bd;
    stroke-width: 1.5;
    transition: r 120ms ease, fill 120ms ease;
}

.curve-point:hover circle,
.curve-point:focus circle,
.curve-point.selected circle {
    r: 6;
    fill: #d7eff7;
    stroke-width: 2.5;
}

.gradient {
    fill: none;
    stroke-width: 2.5;
    pointer-events: none;
}

.gradient-f {
    stroke: #ef3982;
}

.gradient-g {
    stroke: #2d96bd;
}

.selected-point {
    fill: #1d1d1f;
    stroke: white;
    stroke-width: 2;
    pointer-events: none;
}

.vector-label {
    pointer-events: none;
}

.gradient-value-f path {
    stroke: #ef3982;
}

.gradient-value-g path {
    stroke: #2d96bd;
}

.vector-label path {
    fill: none;
    stroke-width: 1.3;
    stroke-linecap: square;
}

.vector-name,
.vector-component {
    font-family: 'Inter', sans-serif;
    text-anchor: middle;
}

.vector-name {
    font-size: 10px;
    font-weight: 700;
}

.gradient-value-f .vector-name,
.gradient-value-f .vector-component {
    fill: #b51e5d;
}

.gradient-value-g .vector-name,
.gradient-value-g .vector-component {
    fill: #1d7695;
}

.vector-component {
    font-size: 11px;
    font-variant-numeric: tabular-nums;
}

.contour-label rect {
    fill: white;
    stroke: #d9e3e7;
    stroke-width: 1;
}

.contour-label text {
    fill: #526a73;
    font-family: 'Inter', sans-serif;
    font-size: 12px;
    text-anchor: middle;
}

.coordinate-readout {
    fill: #55555e;
    font-family: 'Inter', sans-serif;
    font-size: 14px;
    font-variant-numeric: tabular-nums;
    text-anchor: middle;
}

@media (max-width: 575px) {
    .level-curve-widget {
        grid-template-columns: minmax(0, 1fr);
        grid-template-areas:
            "plot"
            "objective";
    }

    .selected-objective {
        width: 100%;
    }

    .equation-box-stack {
        position: static;
    }
}

</style>
