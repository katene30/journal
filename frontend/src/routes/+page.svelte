<script lang="ts">
	import { onMount } from 'svelte';
	import { isAuthenticated } from '$lib/stores/auth';
	import { privacyPrefs } from '$lib/stores/privacy';
	import { entriesApi, type EntryListItem } from '$lib/api/entries';
	import EntryCard from '$lib/components/EntryCard.svelte';
	import HeiTiki from '$lib/components/HeiTiki.svelte';
	import Unaunahi from '$lib/components/Unaunahi.svelte';
	import StitchCorners from '$lib/components/StitchCorners.svelte';
	import ArrowRightIcon from '$lib/icons/ArrowRightIcon.svelte';

	let recentEntries = $state<EntryListItem[]>([]);
	let loadingEntries = $state(true);

	onMount(async () => {
		if ($isAuthenticated) {
			try {
				recentEntries = await entriesApi.recent($privacyPrefs.showPreviews);
			} catch (e) {
				console.error('Failed to load recent entries:', e);
			} finally {
				loadingEntries = false;
			}
		}
	});
</script>

<div class="home">
	<StitchCorners variant="home" />
	<!-- Hero Section -->
	<section class="hero reading-column">
		<!-- Grid: title and summary beside the hei-tiki, buttons below. On wider
		     screens the hei-tiki spans the buttons' row too -->
		<div class="hero__text">
			<h1>Hauora Journal</h1>
			<p class="hero__subtitle">Holistic wellbeing tracking, rooted in te ao Māori</p>
		</div>

		<div class="hero__actions">
			{#if $isAuthenticated}
				<a href="/app/new" class="btn btn--primary">
					New Entry <ArrowRightIcon />
				</a>
				<a href="/app/summary" class="btn btn--secondary">
					View Summary
				</a>
			{:else}
				<a href="/app/login" class="btn btn--primary">
					Login <ArrowRightIcon />
				</a>
				<a href="/app/register" class="btn btn--secondary">
					Sign Up
				</a>
			{/if}
		</div>

		<div class="hero__motif">
			<div class="hero__motif-art">
				<HeiTiki />
			</div>
		</div>
	</section>

	<!-- Stitched divider between the hero and the rest of Home -->
	<div class="divider reading-column">
		<Unaunahi />
	</div>

	<!-- Recent Entries (logged in only) -->
	{#if $isAuthenticated}
		<section class="section reading-column">
			<h2>Recent Entries</h2>
			{#if loadingEntries}
				<p class="loading">Loading...</p>
			{:else if recentEntries.length === 0}
				<p class="empty">No entries yet. Start journaling!</p>
			{:else}
				<div class="entries-grid">
					{#each recentEntries.slice(0, 3) as entry}
						<EntryCard {entry} showIndicators={$privacyPrefs.showIndicators} />
					{/each}
				</div>
				<a href="/app/entries" class="view-all">View all entries →</a>
			{/if}
		</section>
	{/if}

	<!-- Features Section -->
	<section class="section reading-column">
		<h2>Features</h2>
		<div class="features-grid">
			<div class="feature-card">
				<h3>Track Your Hauora</h3>
				<p>Monitor your wellbeing across all dimensions — mind, body, family, spirit, identity, and environment.</p>
			</div>
			<div class="feature-card">
				<h3>Māori Health Framework</h3>
				<p>Built on Te Whare Tapa Whā and Te Pae Mahutonga — holistic models developed by Sir Mason Durie.</p>
			</div>
			<div class="feature-card">
				<h3>Journal with Metrics</h3>
				<p>Combine freeform journaling with structured data. Reflect on your day while tracking patterns over time.</p>
			</div>
			<div class="feature-card">
				<h3>Private & Secure</h3>
				<p>Your journal is yours. All data is stored securely and only accessible by you.</p>
			</div>
		</div>
	</section>

	<!-- About Section -->
	<section class="section reading-column">
		<h2>About</h2>

		<div class="about-content">
			<div class="about-block">
				<h3>Te Whare Tapa Whā</h3>
				<p>A Māori health model representing wellbeing as a wharenui (meeting house) with four walls. All walls must be strong for the house to stand:</p>
				<ul>
					<li><strong>Hinengaro</strong> — Mind, thoughts, emotions</li>
					<li><strong>Tinana</strong> — Body, physical health</li>
					<li><strong>Whānau</strong> — Family, social connections</li>
					<li><strong>Wairua</strong> — Spirit, meaning, purpose</li>
				</ul>
			</div>

			<div class="about-block">
				<h3>Te Pae Mahutonga</h3>
				<p>Uses the Southern Cross constellation as a framework for health promotion:</p>
				<ul>
					<li><strong>Mauriora</strong> — Cultural identity, access to te ao Māori</li>
					<li><strong>Waiora</strong> — Physical environment, connection to land</li>
				</ul>
			</div>

			<div class="about-block">
				<h3>How It Works</h3>
				<p>Each day, reflect on different aspects of your wellbeing using simple scales and journal prompts. Over time, see patterns and insights about what affects your hauora.</p>
			</div>
		</div>
	</section>

	<!-- Footer -->
	<footer class="footer reading-column">
		<p>Built with aroha in Aotearoa</p>
	</footer>
</div>

<style lang="scss">
	.home {
		position: relative;
		isolation: isolate;
		min-height: 100vh;
	}

	/* Content sits above the decorative stitches */
	.home > section {
		position: relative;
		z-index: 1;
	}

	.hero {
		--reading-max: 1000px;
		display: grid;
		grid-template-columns: 1fr clamp(104px, 36vw, 150px);
		grid-template-areas:
			'text motif'
			'actions actions';
		column-gap: var(--space-md);
		row-gap: var(--space-lg);
		padding-block: var(--space-xl) var(--space-lg);
		color: var(--color-text);

		/* Text block sizes to its content and the hei-tiki takes the rest,
		   spanning the buttons too */
		@media (min-width: 768px) {
			grid-template-columns: auto 1fr;
			grid-template-areas:
				'text motif'
				'actions motif';
			column-gap: var(--space-xl);
			row-gap: var(--space-xl);
			padding-block: var(--space-xxl) var(--space-lg);
		}
	}

	/* Home handles its own spacing. Scoped with :has so it doesn't leak to other pages */
	:global(.main:has(> .home)) {
		padding: 0;
	}

	.hero__text {
		grid-area: text;
		min-width: 0;
	}

	.hero h1 {
		font-size: clamp(2.25rem, 5vw, 3rem);
		margin: 0 0 var(--space-sm);
	}

	.hero__subtitle {
		font-size: var(--font-size-lg);
		color: var(--color-text-muted);
		margin: 0;
	}

	/* Stretches to the height of its grid area */
	.hero__motif {
		grid-area: motif;
		position: relative;
		min-width: 0;
		opacity: 0.6;
	}

	/* Pinned to the area's top and bottom, centred, width following the
	   artwork; the SVG keeps its proportions if the column is narrower */
	/* Phones: as wide as its column, centred beside the title and summary */
	.hero__motif-art {
		position: absolute;
		top: 50%;
		left: 0;
		width: 100%;
		transform: translateY(-50%);
		aspect-ratio: 33 / 32;

		@media (min-width: 768px) {
			top: var(--space-sm);
			bottom: var(--space-sm);
			left: 50%;
			width: auto;
			max-width: 100%;
			transform: translateX(-50%);
		}
	}

	.hero__actions {
		grid-area: actions;
		display: flex;
		justify-content: flex-start;
		gap: var(--space-sm);
		flex-wrap: wrap;
	}

	/* Same column as the sections below so it lines up with their content */
	.divider {
		--reading-max: 900px;
		padding-block: var(--space-sm);
		/* The hei-tiki blob's lighter tint, with the same fade, so the band
		   matches the blob rather than the darker figure lines */
		color: color-mix(in srgb, var(--color-stitch) 40%, var(--color-bg));
		opacity: 0.6;
	}

	.section {
		--reading-max: 900px;
		padding-block: var(--space-xl);

		h2 {
			font-size: var(--font-size-heading);
			color: var(--color-text);
			margin-bottom: var(--space-lg);
		}
	}

	.entries-grid {
		display: grid;
		gap: var(--space-md);
		/* As many columns as fit with the six pillar names readable */
		grid-template-columns: repeat(auto-fill, minmax(min(100%, 270px), 1fr));
	}

	.loading,
	.empty {
		text-align: center;
		color: var(--color-text-muted);
		padding: var(--space-lg);
	}

	.view-all {
		display: inline-block;
		margin-top: var(--space-md);
		color: var(--color-link);
	}

	.features-grid {
		display: grid;
		gap: var(--space-md);
		grid-template-columns: 1fr;

		@media (min-width: 500px) {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	.feature-card {
		background: var(--color-surface);
		padding: var(--space-lg);
		border-radius: var(--radius-lg);
		box-shadow: var(--shadow-sm);

		h3 {
			font-size: var(--font-size-base);
			color: var(--color-text);
			margin-bottom: var(--space-sm);
		}

		p {
			font-size: var(--font-size-sm);
			color: var(--color-text-muted);
			line-height: 1.6;
		}
	}

	.about-content {
		display: grid;
		gap: var(--space-lg);
	}

	.about-block {
		h3 {
			font-size: var(--font-size-lg);
			color: var(--color-text);
			margin-bottom: var(--space-sm);
		}

		p {
			color: var(--color-text-muted);
			line-height: 1.6;
			margin-bottom: var(--space-sm);
		}

		ul {
			list-style: none;
			padding: 0;
			margin: 0;
		}

		li {
			padding: var(--space-xs) 0;
			color: var(--color-text);

			strong {
				color: var(--color-text);
			}
		}
	}

	.footer {
		--reading-max: 900px;
		padding-block: var(--space-xl);
		color: var(--color-text-muted);
		font-size: var(--font-size-sm);
	}
</style>
