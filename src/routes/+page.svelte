<script lang="ts">
	let currentSlide = $state(0);
	const testimonials = [
		{
			image: '/images/person-1.png',
			quote: 'I used to spend hours pulling reports from SAP. Now I just ask.',
			name: 'Sarah Chen',
			role: 'Operations Director'
		},
		{
			image: '/images/person-2.png',
			quote: 'Finally, our ERP data works for us — not the other way around.',
			name: 'Marcus Weber',
			role: 'Finance Manager'
		},
		{
			image: '/images/person-3.png',
			quote: 'The insights were always there. We just needed a smarter way to reach them.',
			name: 'David Park',
			role: 'Supply Chain Lead'
		}
	];

	let interval: ReturnType<typeof setInterval>;
	let paused = $state(false);

	$effect(() => {
		interval = setInterval(() => {
			if (!paused) {
				currentSlide = (currentSlide + 1) % testimonials.length;
			}
		}, 5000);
		return () => clearInterval(interval);
	});

	function goTo(index: number) {
		currentSlide = index;
	}

	function next() {
		currentSlide = (currentSlide + 1) % testimonials.length;
	}

	function prev() {
		currentSlide = (currentSlide - 1 + testimonials.length) % testimonials.length;
	}
</script>

<div class="bg-violet-950 text-white font-sans">
	<!-- Nav -->
	<nav class="flex items-center justify-between px-8 py-6 max-w-7xl mx-auto">
		<span class="text-xl font-semibold tracking-tight text-violet-200">evario.ai</span>
		<a href="mailto:hello@evario.ai" class="text-sm text-violet-400 hover:text-violet-200 transition-colors">
			Contact Us
		</a>
	</nav>

	<!-- Hero -->
	<header class="relative max-w-7xl mx-auto px-8 pt-24 pb-40 overflow-hidden">
		<div class="relative z-10 max-w-3xl">
			<p class="text-sm uppercase tracking-widest text-violet-400 mb-4">Enterprise AI Agents</p>
			<h1 class="text-5xl md:text-7xl font-light leading-[1.1] text-white mb-8">
				Your data has answers.<br />
				<span class="text-violet-400">Let it speak.</span>
			</h1>
			<p class="text-xl text-violet-300 font-light leading-relaxed max-w-xl">
				Evario builds intelligent agents that live inside your enterprise systems — understanding context,
				connecting data, and delivering insights through natural conversation.
			</p>
		</div>
		<div class="absolute inset-0 opacity-40">
			<img src="/images/hero-banner.png" alt="" class="w-full h-full object-cover" />
		</div>
		<div class="absolute bottom-8 left-1/2 -translate-x-1/2 z-10 animate-bounce">
			<svg class="w-6 h-6 text-violet-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
			</svg>
		</div>
	</header>

	<!-- Problem Statement -->
	<section class="py-24 border-t border-violet-900/50">
		<div class="max-w-7xl mx-auto px-8 grid md:grid-cols-2 gap-16 items-center">
			<div>
				<p class="text-sm uppercase tracking-widest text-violet-500 mb-4">The Problem</p>
				<h2 class="text-3xl md:text-4xl font-light text-white mb-6">
					Enterprise data is powerful.<br />
					Accessing it shouldn't be painful.
				</h2>
				<p class="text-violet-300 font-light leading-relaxed mb-4">
					Your ERP holds decades of business intelligence — purchase patterns, financial trends,
					operational insights. Yet most of it remains locked behind complex queries, rigid reports,
					and technical barriers.
				</p>
				<p class="text-violet-300 font-light leading-relaxed">
					Teams wait hours or days for answers that should take seconds. Decision-makers rely on
					outdated snapshots instead of real-time understanding. The gap between data and action
					keeps growing.
				</p>
			</div>
			<div class="grid grid-cols-2 gap-6">
				<div class="bg-violet-900/30 rounded-2xl p-6 border border-violet-800/30">
					<p class="text-4xl font-light text-violet-300 mb-2">80%</p>
					<p class="text-sm text-violet-500">of enterprise data goes unused in daily decisions</p>
				</div>
				<div class="bg-violet-900/30 rounded-2xl p-6 border border-violet-800/30">
					<p class="text-4xl font-light text-violet-300 mb-2">3.2h</p>
					<p class="text-sm text-violet-500">average time to produce a cross-system report</p>
				</div>
				<div class="bg-violet-900/30 rounded-2xl p-6 border border-violet-800/30">
					<p class="text-4xl font-light text-violet-300 mb-2">47%</p>
					<p class="text-sm text-violet-500">of queries require IT department involvement</p>
				</div>
				<div class="bg-violet-900/30 rounded-2xl p-6 border border-violet-800/30">
					<p class="text-4xl font-light text-violet-300 mb-2">5+</p>
					<p class="text-sm text-violet-500">tools needed to get a complete business picture</p>
				</div>
			</div>
		</div>
	</section>

	<!-- How It Works -->
	<section class="py-24 bg-violet-900/20">
		<div class="max-w-7xl mx-auto px-8">
			<div class="text-center mb-16">
				<p class="text-sm uppercase tracking-widest text-violet-500 mb-4">How Evario Works</p>
				<h2 class="text-3xl md:text-4xl font-light text-white">
					Intelligence that understands your business
				</h2>
			</div>
			<div class="grid md:grid-cols-3 gap-10">
				<div class="bg-violet-950/60 rounded-2xl p-8 border border-violet-800/20">
					<div class="w-12 h-12 rounded-xl bg-violet-800/50 flex items-center justify-center mb-6">
						<svg class="w-6 h-6 text-violet-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
						</svg>
					</div>
					<h3 class="text-xl font-medium text-white mb-3">Observe</h3>
					<p class="text-violet-300 font-light leading-relaxed">
						Evario agents connect directly to your SAP systems, learning your data structures,
						business processes, and organizational context. They understand not just tables and fields,
						but the meaning behind your data.
					</p>
				</div>
				<div class="bg-violet-950/60 rounded-2xl p-8 border border-violet-800/20">
					<div class="w-12 h-12 rounded-xl bg-violet-800/50 flex items-center justify-center mb-6">
						<svg class="w-6 h-6 text-violet-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.75 3.104v5.714a2.25 2.25 0 01-.659 1.591L5 14.5M9.75 3.104c-.251.023-.501.05-.75.082m.75-.082a24.301 24.301 0 014.5 0m0 0v5.714a2.25 2.25 0 00.659 1.591L19 14.5M14.25 3.104c.251.023.501.05.75.082M19 14.5l-2.47 2.47a2.25 2.25 0 00-.659 1.591V22.5M5 14.5l2.47 2.47a2.25 2.25 0 01.659 1.591V22.5" />
						</svg>
					</div>
					<h3 class="text-xl font-medium text-white mb-3">Reason</h3>
					<p class="text-violet-300 font-light leading-relaxed">
						When you ask a question, our agents don't just search — they reason. They understand
						intent, context, and nuance. "How are we doing this quarter?" becomes a multi-dimensional
						analysis tailored to your role.
					</p>
				</div>
				<div class="bg-violet-950/60 rounded-2xl p-8 border border-violet-800/20">
					<div class="w-12 h-12 rounded-xl bg-violet-800/50 flex items-center justify-center mb-6">
						<svg class="w-6 h-6 text-violet-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3.75 13.5l10.5-11.25L12 10.5h8.25L9.75 21.75 12 13.5H3.75z" />
						</svg>
					</div>
					<h3 class="text-xl font-medium text-white mb-3">Act</h3>
					<p class="text-violet-300 font-light leading-relaxed">
						From generating reports to triggering workflows, Evario agents deliver answers in the format
						you need — tables, charts, summaries, or direct actions. Insights at the speed of thought,
						not the speed of your IT queue.
					</p>
				</div>
			</div>
		</div>
	</section>

	<!-- SAP Integration -->
	<section class="py-24 border-t border-violet-900/50">
		<div class="max-w-7xl mx-auto px-8 grid md:grid-cols-2 gap-16 items-center">
			<div>
				<p class="text-sm uppercase tracking-widest text-violet-500 mb-4">Deep Integration</p>
				<h2 class="text-3xl md:text-4xl font-light text-white mb-6">
					Native to your SAP ecosystem
				</h2>
				<p class="text-violet-300 font-light leading-relaxed mb-4">
					Evario is purpose-built for SAP environments. Whether you're running SAP Business One for
					mid-market operations or SAP S/4HANA Cloud for enterprise-scale processes, our agents
					understand your system's language natively.
				</p>
				<p class="text-violet-300 font-light leading-relaxed">
					No middleware. No data warehouses. No ETL pipelines to maintain. Direct, secure,
					real-time access to the intelligence already living in your ERP.
				</p>
			</div>
			<!-- Integration Diagram -->
			<div class="flex flex-col items-center gap-4">
				<div class="flex items-center gap-4 w-full max-w-sm">
					<div class="flex-1 bg-violet-900/40 rounded-xl p-4 border border-violet-700/30 text-center">
						<p class="text-xs text-violet-500 mb-1">SAP</p>
						<p class="text-sm text-violet-200">Business One</p>
					</div>
					<div class="flex-1 bg-violet-900/40 rounded-xl p-4 border border-violet-700/30 text-center">
						<p class="text-xs text-violet-500 mb-1">SAP</p>
						<p class="text-sm text-violet-200">S/4HANA Cloud</p>
					</div>
				</div>
				<svg class="w-8 h-12 text-violet-600" viewBox="0 0 32 48" fill="none">
					<path d="M16 0v48M8 40l8 8 8-8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
				</svg>
				<div class="bg-gradient-to-r from-violet-700 to-violet-600 rounded-xl px-8 py-5 border border-violet-500/30 text-center shadow-lg shadow-violet-900/50">
					<p class="text-white font-medium">Evario Agent</p>
					<p class="text-xs text-violet-200 mt-1">Observe · Reason · Act</p>
				</div>
				<svg class="w-8 h-12 text-violet-600" viewBox="0 0 32 48" fill="none">
					<path d="M16 0v48M8 40l8 8 8-8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
				</svg>
				<div class="bg-violet-900/40 rounded-xl px-8 py-5 border border-violet-700/30 text-center w-full max-w-sm">
					<p class="text-sm text-violet-200">Your Team</p>
					<p class="text-xs text-violet-500 mt-1">Natural language · Real-time answers</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Metrics -->
	<section class="py-20 bg-gradient-to-r from-violet-900/40 via-violet-800/20 to-violet-900/40">
		<div class="max-w-7xl mx-auto px-8">
			<div class="grid md:grid-cols-3 gap-8 text-center">
				<div>
					<p class="text-5xl font-light text-white mb-2">10x</p>
					<p class="text-violet-400 font-light">Faster insights from your ERP data</p>
				</div>
				<div>
					<p class="text-5xl font-light text-white mb-2">Zero</p>
					<p class="text-violet-400 font-light">Context switching between tools</p>
				</div>
				<div>
					<p class="text-5xl font-light text-white mb-2">24/7</p>
					<p class="text-violet-400 font-light">Always-on enterprise intelligence</p>
				</div>
			</div>
		</div>
	</section>

	<!-- Testimonials Carousel -->
	<section class="py-24 border-t border-violet-900/50">
		<div class="max-w-7xl mx-auto px-8">
			<p class="text-sm uppercase tracking-widest text-violet-500 mb-4 text-center">Stories</p>
			<h2 class="text-3xl md:text-4xl font-light text-white mb-16 text-center">
				Built for the people who run your business
			</h2>

			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				class="relative max-w-4xl mx-auto"
				onmouseenter={() => paused = true}
				onmouseleave={() => paused = false}
			>
				<div class="overflow-hidden rounded-2xl">
					<div
						class="flex transition-transform duration-500 ease-in-out"
						style="transform: translateX(-{currentSlide * 100}%)"
					>
						{#each testimonials as t}
							<div class="min-w-full grid md:grid-cols-2 gap-8 items-center p-8 md:p-12 bg-violet-900/20 border border-violet-800/20 rounded-2xl">
								<div class="flex justify-center">
									<img
										src={t.image}
										alt={t.name}
										class="w-48 h-60 object-cover rounded-2xl shadow-xl shadow-violet-950/50"
									/>
								</div>
								<div>
									<svg class="w-8 h-8 text-violet-700 mb-4" fill="currentColor" viewBox="0 0 24 24">
										<path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z" />
									</svg>
									<p class="text-xl md:text-2xl text-violet-200 font-light leading-relaxed mb-6">
										{t.quote}
									</p>
									<p class="text-white font-medium">{t.name}</p>
									<p class="text-sm text-violet-500">{t.role}</p>
								</div>
							</div>
						{/each}
					</div>
				</div>

				<!-- Controls -->
				<button
					onclick={prev}
					class="absolute left-2 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-violet-900/60 border border-violet-700/30 flex items-center justify-center hover:bg-violet-800/60 transition-colors"
					aria-label="Previous"
				>
					<svg class="w-5 h-5 text-violet-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
					</svg>
				</button>
				<button
					onclick={next}
					class="absolute right-2 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-violet-900/60 border border-violet-700/30 flex items-center justify-center hover:bg-violet-800/60 transition-colors"
					aria-label="Next"
				>
					<svg class="w-5 h-5 text-violet-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
					</svg>
				</button>

				<!-- Dots -->
				<div class="flex justify-center gap-2 mt-8">
					{#each testimonials as _, i}
						<button
							onclick={() => goTo(i)}
							class="w-2 h-2 rounded-full transition-all {currentSlide === i ? 'bg-violet-400 w-6' : 'bg-violet-700'}"
							aria-label="Go to slide {i + 1}"
						></button>
					{/each}
				</div>
			</div>
		</div>
	</section>

	<!-- Vision -->
	<section class="py-24 bg-violet-900/20">
		<div class="max-w-7xl mx-auto px-8 text-center max-w-3xl">
			<p class="text-sm uppercase tracking-widest text-violet-500 mb-4">Looking Ahead</p>
			<h2 class="text-3xl md:text-4xl font-light text-white mb-8">
				The future of enterprise intelligence
			</h2>
			<p class="text-lg text-violet-300 font-light leading-relaxed mb-6">
				We believe every organization deserves an intelligent layer between their data and their decisions.
				Not dashboards that require interpretation. Not reports that arrive too late.
				Living, breathing intelligence that evolves with your business.
			</p>
			<p class="text-lg text-violet-300 font-light leading-relaxed">
				Evario is building toward a world where asking your business a question is as natural as asking a
				colleague — and the answer is always grounded in real-time truth from your systems.
			</p>
		</div>
	</section>

	<!-- Footer -->
	<footer class="border-t border-violet-900/50 py-12">
		<div class="max-w-7xl mx-auto px-8 flex flex-col md:flex-row items-center justify-between gap-4">
			<span class="text-violet-400 text-sm">&copy; 2025&ndash;2026 Evario AI&reg;</span>
			<span class="text-violet-600 text-sm">Intelligent Data Agents for Enterprise</span>
			<a href="mailto:hello@evario.ai" class="text-violet-400 text-sm hover:text-violet-200 transition-colors">
				hello@evario.ai
			</a>
		</div>
	</footer>
</div>
