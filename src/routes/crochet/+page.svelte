<script>
	import ArticleLayout from "$components/content/ArticleLayout.svelte";
	import filenames from "./images.json";

	const metadata = {
		title: "Crochet",
		description:
			"Small stuffed toys, things for the home, and clothes — made one stitch at a time.",
		href: "/crochet/",
		image: "/images/crochet/1.png",
		imageAlt: "A crochet project by Elham Y. Ali"
	};
	let dialog;
	let current = $state(0);
	let open = $state(false);

	function show(index) {
		current = index;
		dialog.showModal();
		open = true;
	}

	function move(direction) {
		current = (current + direction + filenames.length) % filenames.length;
	}

	function handleKey(event) {
		if (event.key === "ArrowLeft" || event.key === "ArrowRight") {
			event.preventDefault();
			move(event.key === "ArrowLeft" ? -1 : 1);
		}
	}

	function closeOnBackdrop(event) {
		if (event.target !== dialog) return;
		const bounds = dialog.getBoundingClientRect();
		if (
			event.clientX < bounds.left ||
			event.clientX > bounds.right ||
			event.clientY < bounds.top ||
			event.clientY > bounds.bottom
		)
			dialog.close();
	}

	$effect(() => {
		if (!open) return;
		const previous = document.body.style.overflow;
		document.body.style.overflow = "hidden";
		return () => {
			document.body.style.overflow = previous;
		};
	});
</script>

<ArticleLayout {metadata}>
	<p>
		I’ve been crocheting for 15 years. I make amigurumi (small stuffed toys), things for
		the home, and clothes. I like making things that make me smile, like a rainbow
		dinosaur or a frog with big googly eyes. It can be calming to settle into the rhythm
		of a stitch, and it’s fun to see what a ball of yarn can become. My favorite part of
		teaching is hearing someone look down at their first project and say, “I made that!”
	</p>
	<p>
		Reading a crochet pattern can feel like learning a new language. We take it one
		stitch at a time, with room to practice, make mistakes, and try again. Once you know
		how to count stitches, read a pattern, and shape a piece, you can use those skills
		for years. I love seeing someone go from practicing their first stitch to picking
		out a project they’re excited to make on their own. If you’re looking for a crochet
		instructor or want to plan a workshop together, I’d love to hear from you.
	</p>
	<a class="study-btn" href="mailto:elham.yusufali@gmail.com">Get in touch</a>

	<section aria-labelledby="gallery-title">
		<h2 id="gallery-title">What I’ve made</h2>
		<p>
			Here are some of my favorite crochet projects, from tiny animals to characters
			inspired by cartoons.
		</p>
		<div class="gallery">
			{#each filenames as filename, index}
				<button
					type="button"
					class="thumbnail"
					onclick={() => show(index)}
					aria-label={`Enlarge crochet project ${filename.replace(".png", "")}`}
					aria-haspopup="dialog"
				>
					<img
						src={`/images/crochet/${filename}`}
						alt={`Crochet project ${filename.replace(".png", "")} by Elham Y. Ali`}
						loading="lazy"
						decoding="async"
					/>
				</button>
			{/each}
		</div>
	</section>
</ArticleLayout>

<dialog
	bind:this={dialog}
	aria-label="Crochet photo gallery"
	onclose={() => (open = false)}
	onkeydown={handleKey}
	onclick={closeOnBackdrop}
>
	<div class="viewer">
		<button
			type="button"
			class="close"
			onclick={() => dialog.close()}
			aria-label="Close photo gallery">✕</button
		>
		<img
			class="enlarged"
			src={`/images/crochet/${filenames[current]}`}
			alt={`Crochet project ${filenames[current].replace(".png", "")} by Elham Y. Ali`}
		/>
		<div class="controls">
			<button type="button" onclick={() => move(-1)} aria-label="Previous photo"
				>←</button
			>
			<span aria-live="polite" aria-atomic="true"
				>{current + 1} / {filenames.length}</span
			>
			<button type="button" onclick={() => move(1)} aria-label="Next photo">→</button>
		</div>
	</div>
</dialog>

<style>
	.gallery {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1rem;
	}
	.thumbnail {
		display: block;
		padding: 0;
		border: 0;
		background: #fdf4f8;
		cursor: zoom-in;
		overflow: hidden;
		aspect-ratio: 1;
	}
	.gallery .thumbnail img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}
	button:focus-visible {
		outline: 3px solid var(--color-link);
		outline-offset: 4px;
	}
	dialog {
		width: min(62rem, calc(100% - 2rem));
		height: min(54rem, calc(100dvh - 2rem));
		max-width: none;
		max-height: calc(100dvh - 2rem);
		padding: 0;
		border: 1px solid var(--color-hairline);
		color: var(--color-fg);
		background: var(--color-bg);
	}
	dialog::backdrop {
		background: rgb(0 0 0 / 85%);
	}
	.viewer {
		position: relative;
		display: grid;
		grid-template-rows: minmax(0, 1fr) auto;
		height: 100%;
		box-sizing: border-box;
		padding: 3.5rem 1rem 1rem;
	}
	.enlarged {
		display: block;
		width: 100%;
		height: 100%;
		min-height: 0;
		object-fit: contain;
	}
	.controls {
		display: flex;
		justify-content: center;
		align-items: center;
		gap: 2rem;
		padding-top: 1rem;
	}
	.controls button,
	.close {
		width: 2.75rem;
		height: 2.75rem;
		border: 1px solid var(--color-hairline);
		color: var(--color-fg);
		background: var(--color-bg);
		font-size: 1.5rem;
		cursor: pointer;
	}
	.close {
		position: absolute;
		top: 0.5rem;
		right: 0.5rem;
	}
	@media (max-width: 42rem) {
		.gallery {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			gap: 0.65rem;
		}
	}
</style>
