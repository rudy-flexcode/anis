<script lang="ts">
	import anisLogo from '$lib/assets/ANIS.jpg';
</script>

<svelte:head>
	<title>ANIS Saint-Martin - Inclusion Numérique et Innovation Sociale</title>
	<meta
		name="description"
		content="Association Numérique et Innovation Sociale Saint-Martin (ANIS) - inclusion numérique, formations, tiers-lieux et projets sociaux."
	/>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
	<link
		href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Crimson+Pro:ital,wght@0,400;0,500;0,600;1,400&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<main class="page">
	<header class="hero">
		<div class="hero-content">
			<p class="eyebrow">Association Loi 1901 - Éligible ESS</p>
			<h1>Association Numérique et Innovation Sociale Saint-Martin</h1>
			<p class="lead">
				ANIS accompagne les citoyens de Saint-Martin pour faire du numérique un levier
				d'émancipation, de compétitivité et de cohésion sociale.
			</p>
			<div class="hero-actions">
				<a class="btn primary" href="#contact">Nous contacter</a>
				<a class="btn ghost" href="#actions">Découvrir nos actions</a>
			</div>
			<div class="hero-badges">
				<span>Référent territorial de l'inclusion numérique</span>
				<span>Label "Fabrique de Territoire" - Soualiga Creative Lab</span>
			</div>
		</div>
		<div class="hero-visual">
			<img src={anisLogo} alt="Logo ANIS Saint-Martin" />
			<div class="hero-card">
				<p class="card-title">Soualiga Creative Hub</p>
				<p class="card-text">
					Réseau de tiers-lieux solidaires pour le coworking, les ressources et la création
					de liens.
				</p>
			</div>
		</div>
	</header>

	<section class="section about" id="presentation">
		<div class="section-header">
			<p class="eyebrow">Présentation générale</p>
			<h2>Une association ancrée, humaine et innovante</h2>
		</div>
		<div class="about-grid">
			<article class="panel">
				<h3>Mission</h3>
				<p>
					Sensibiliser, former et accompagner les citoyens (jeunes, seniors, publics
					précaires) dans l'appropriation des outils numériques.
				</p>
			</article>
			<article class="panel">
				<h3>Vision</h3>
				<p>
					Faire de Saint-Martin un territoire où le numérique est un levier
					d'émancipation, de compétitivité et de cohésion sociale.
				</p>
			</article>
			<article class="panel">
				<h3>Positionnement</h3>
				<p>
					Référent territorial officiel de l'inclusion numérique et labellisé "Fabrique de
					Territoire" pour le tiers-lieu Soualiga Creative Lab.
				</p>
			</article>
		</div>
	</section>

	<section class="section actions" id="actions">
		<div class="section-header">
			<p class="eyebrow">Actions et projets phares</p>
			<h2>Des programmes concrets pour des impacts mesurables</h2>
		</div>
		<div class="cards">
			<article class="card reveal">
				<h3>Give Sens(e)</h3>
				<p>
					Ateliers eSport et culture numérique pour lutter contre le décrochage scolaire au
					Collège Mont des Accords.
				</p>
				<span class="tag">Jeunesse - eSport</span>
			</article>
			<article class="card reveal">
				<h3>FABNUM Saint-Martin</h3>
				<p>
					Programme intensif de création de contenus numériques (vidéo, 3D) pour la
					prévention de la violence.
				</p>
				<span class="tag">Création - Prévention</span>
			</article>
			<article class="card reveal">
				<h3>SXM Seniors Connect</h3>
				<p>
					Ateliers d'initiation numérique et d'aide aux démarches administratives pour les
					60 ans et plus.
				</p>
				<span class="tag">Seniors - Inclusion</span>
			</article>
			<article class="card reveal">
				<h3>Formations professionnelles</h3>
				<p>
					Partenariat avec 3W Academy pour des cursus certifiants (Développeur Web,
					Cybersécurité).
				</p>
				<span class="tag">Certifiant - Emploi</span>
			</article>
			<article class="card reveal">
				<h3>Soualiga Creative Hub</h3>
				<p>
					Un réseau de tiers-lieux solidaires offrant coworking et ressources
					méthodologiques.
				</p>
				<span class="tag">Tiers-lieux - Communauté</span>
			</article>
		</div>
	</section>

	<section class="section gallery" id="galerie">
		<div class="section-header">
			<p class="eyebrow">Galerie</p>
			<h2>Les visages et les lieux d'ANIS</h2>
		</div>
		<div class="gallery-grid">
			<figure class="gallery-item">
				<div class="gallery-placeholder">Logo ANIS</div>
				<figcaption>Identité visuelle officielle</figcaption>
			</figure>
			<figure class="gallery-item">
				<div class="gallery-placeholder">Tiers-lieu</div>
				<figcaption>Quartier d'Orléans - espaces et ambiance</figcaption>
			</figure>
			<figure class="gallery-item">
				<div class="gallery-placeholder">Ateliers eSport</div>
				<figcaption>Moments clés des ateliers et de la jeunesse</figcaption>
			</figure>
		</div>
	</section>

	<section class="section videos" id="videos">
		<div class="section-header">
			<p class="eyebrow">Vidéos</p>
			<h2>Campagnes et projets en images</h2>
		</div>
		<div class="video-grid">
			<div class="video-card">
				<div class="video-placeholder">YouTube</div>
				<h3>Badness Out of Style</h3>
				<p>Ajouter ici le lien principal de la campagne.</p>
			</div>
			<div class="video-card">
				<div class="video-placeholder">YouTube</div>
				<h3>Give Sens(e)</h3>
				<p>Clips eSport et culture numérique.</p>
			</div>
			<div class="video-card">
				<div class="video-placeholder">YouTube</div>
				<h3>FABNUM Saint-Martin</h3>
				<p>Réalisations 3D et créations vidéo.</p>
			</div>
		</div>
	</section>

	<section class="section media" id="media">
		<div class="section-header">
			<p class="eyebrow">Médias et réseaux sociaux</p>
			<h2>Suivre ANIS au quotidien</h2>
		</div>
		<div class="media-grid">
			<div class="media-card">
				<h3>Réseaux sociaux</h3>
				<ul>
					<li>Instagram : @ANIS Saint-Martin</li>
					<li>TikTok : @ANIS Saint-Martin</li>
					<li>YouTube : @ANIS Saint-Martin</li>
				</ul>
			</div>
		</div>
	</section>

	<section class="section contact" id="contact">
		<div class="section-header">
			<p class="eyebrow">Coordonnées</p>
			<h2>Rencontrons-nous</h2>
		</div>
		<div class="contact-grid">
			<div class="contact-card">
				<h3>Siège social</h3>
				<p>Appartement 531, Résidence Les Surettes, Concordia, 97150 Saint-Martin</p>
				<p><strong>Tél.</strong> +590 690 66 58 93</p>
				<p><strong>E-mails.</strong> anis.sxm@gmail.com - contact@anis-sxm.com</p>
			</div>
			<div class="contact-card">
				<h3>Horaires</h3>
				<p>Lundi au vendredi : 9h30 - 12h</p>
				<p>Mardi et jeudi : 14h - 16h</p>
				<p class="note">Rendez-vous possible sur demande.</p>
			</div>
			<div class="contact-card accent">
				<h3>Participer</h3>
				<p>Partenaires, bénévoles, collectivités : construisons ensemble.</p>
				<a class="btn primary" href="mailto:contact@anis-sxm.com">Écrire à ANIS</a>
			</div>
		</div>
	</section>

	<footer class="footer">
		<p>Association Numérique et Innovation Sociale Saint-Martin (ANIS) - 2026</p>
	</footer>
</main>

<style>
	:global(:root) {
		color-scheme: light;
		--bg: #f5f1ea;
		--bg-soft: #fdfaf6;
		--ink: #1b1a17;
		--ink-soft: #3a342c;
		--accent: #f0642b;
		--accent-dark: #c24617;
		--teal: #1f7a6e;
		--sand: #e9dccb;
		--shadow: 0 24px 60px rgba(25, 22, 18, 0.12);
		font-family: 'Space Grotesk', system-ui, sans-serif;
	}

	:global(body) {
		margin: 0;
		background: radial-gradient(circle at top, #fdfaf6 0%, #f3ede5 45%, #efe4d6 100%);
		color: var(--ink);
	}

	:global(*) {
		box-sizing: border-box;
	}

	.page {
		display: flex;
		flex-direction: column;
		gap: 72px;
		padding: 32px 6vw 64px;
	}

	.hero {
		display: grid;
		grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.8fr);
		gap: 48px;
		align-items: center;
		padding: 48px;
		border-radius: 32px;
		background: linear-gradient(130deg, #fff5ea 0%, #f9e8d1 50%, #f2d7c4 100%);
		box-shadow: var(--shadow);
		position: relative;
		overflow: hidden;
	}

	.hero::before {
		content: '';
		position: absolute;
		width: 340px;
		height: 340px;
		border-radius: 50%;
		background: rgba(31, 122, 110, 0.12);
		top: -120px;
		right: -120px;
	}

	.hero-content {
		display: flex;
		flex-direction: column;
		gap: 20px;
		z-index: 1;
		animation: fadeUp 0.8s ease-out both;
	}

	.eyebrow {
		font-size: 0.85rem;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--teal);
		margin: 0;
		font-weight: 600;
	}

	h1 {
		font-size: clamp(2.4rem, 4vw, 3.6rem);
		margin: 0;
		line-height: 1.05;
	}

	.lead {
		font-size: 1.1rem;
		color: var(--ink-soft);
		max-width: 520px;
		margin: 0;
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 16px;
	}

	.btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 12px 20px;
		border-radius: 999px;
		text-decoration: none;
		font-weight: 600;
		border: 1px solid transparent;
		transition: transform 0.2s ease, box-shadow 0.2s ease;
	}

	.btn.primary {
		background: var(--accent);
		color: white;
		box-shadow: 0 12px 30px rgba(240, 100, 43, 0.25);
	}

	.btn.primary:hover {
		transform: translateY(-2px);
		box-shadow: 0 18px 36px rgba(240, 100, 43, 0.3);
	}

	.btn.ghost {
		border-color: rgba(27, 26, 23, 0.2);
		color: var(--ink);
		background: rgba(255, 255, 255, 0.6);
	}

	.hero-badges {
		display: flex;
		flex-direction: column;
		gap: 8px;
		font-size: 0.95rem;
		color: var(--ink-soft);
	}

	.hero-visual {
		display: grid;
		gap: 24px;
		justify-items: end;
		z-index: 1;
	}

	.hero-visual img {
		width: min(320px, 100%);
		border-radius: 24px;
		box-shadow: var(--shadow);
	}

	.hero-card {
		background: rgba(255, 255, 255, 0.8);
		padding: 20px;
		border-radius: 18px;
		box-shadow: var(--shadow);
		max-width: 280px;
		font-family: 'Crimson Pro', serif;
	}

	.card-title {
		font-weight: 600;
		margin: 0 0 8px;
	}

	.card-text {
		margin: 0;
		color: var(--ink-soft);
	}

	.section {
		display: flex;
		flex-direction: column;
		gap: 32px;
	}

	.section-header h2 {
		margin: 0;
		font-size: clamp(1.8rem, 3vw, 2.6rem);
	}

	.about-grid {
		display: grid;
		gap: 20px;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
	}

	.panel {
		background: var(--bg-soft);
		border-radius: 20px;
		padding: 24px;
		box-shadow: var(--shadow);
	}

	.actions {
		background: linear-gradient(110deg, #fef7ef 0%, #f6eadc 60%, #f2e1d4 100%);
		border-radius: 28px;
		padding: 40px;
		box-shadow: var(--shadow);
	}

	.cards {
		display: grid;
		gap: 20px;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
	}

	.card {
		background: white;
		padding: 22px;
		border-radius: 18px;
		border: 1px solid rgba(27, 26, 23, 0.08);
		box-shadow: 0 12px 28px rgba(25, 22, 18, 0.08);
		display: flex;
		flex-direction: column;
		gap: 12px;
	}

	.tag {
		align-self: flex-start;
		background: rgba(31, 122, 110, 0.12);
		color: var(--teal);
		font-size: 0.8rem;
		padding: 4px 10px;
		border-radius: 999px;
		font-weight: 600;
	}

	.gallery-grid {
		display: grid;
		gap: 20px;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
	}

	.gallery-item {
		margin: 0;
		background: white;
		border-radius: 18px;
		box-shadow: 0 12px 28px rgba(25, 22, 18, 0.08);
		overflow: hidden;
		display: grid;
		gap: 12px;
		padding: 18px;
	}

	.gallery-placeholder {
		height: 180px;
		border-radius: 14px;
		display: grid;
		place-items: center;
		background: linear-gradient(135deg, rgba(31, 122, 110, 0.15), rgba(240, 100, 43, 0.2));
		color: var(--ink-soft);
		font-weight: 600;
		letter-spacing: 0.04em;
	}

	.gallery-item figcaption {
		color: var(--ink-soft);
		font-size: 0.95rem;
	}

	.video-grid {
		display: grid;
		gap: 20px;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
	}

	.video-card {
		background: white;
		padding: 22px;
		border-radius: 18px;
		box-shadow: 0 12px 28px rgba(25, 22, 18, 0.08);
		display: grid;
		gap: 12px;
	}

	.video-placeholder {
		aspect-ratio: 16 / 9;
		border-radius: 14px;
		display: grid;
		place-items: center;
		background: linear-gradient(135deg, rgba(240, 100, 43, 0.22), rgba(31, 122, 110, 0.18));
		color: var(--ink-soft);
		font-weight: 600;
		letter-spacing: 0.08em;
	}

	.media-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		gap: 20px;
	}

	.media-card {
		background: white;
		padding: 22px;
		border-radius: 18px;
		box-shadow: 0 12px 28px rgba(25, 22, 18, 0.08);
	}

	.media-card ul {
		padding-left: 18px;
		margin: 12px 0 0;
		display: flex;
		flex-direction: column;
		gap: 6px;
	}

	.contact-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		gap: 20px;
	}

	.contact-card {
		background: white;
		padding: 24px;
		border-radius: 20px;
		box-shadow: var(--shadow);
		display: flex;
		flex-direction: column;
		gap: 10px;
	}

	.contact-card.accent {
		background: linear-gradient(120deg, #f0642b, #f6b289);
		color: white;
	}

	.contact-card.accent .btn {
		background: white;
		color: var(--accent-dark);
	}

	.note {
		font-size: 0.9rem;
		color: rgba(27, 26, 23, 0.6);
	}

	.footer {
		text-align: center;
		font-size: 0.9rem;
		color: rgba(27, 26, 23, 0.6);
	}

	.reveal {
		animation: fadeUp 0.9s ease-out both;
	}

	.reveal:nth-child(2) {
		animation-delay: 0.1s;
	}

	.reveal:nth-child(3) {
		animation-delay: 0.2s;
	}

	.reveal:nth-child(4) {
		animation-delay: 0.3s;
	}

	.reveal:nth-child(5) {
		animation-delay: 0.4s;
	}

	@keyframes fadeUp {
		from {
			opacity: 0;
			transform: translateY(16px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (max-width: 900px) {
		.hero {
			grid-template-columns: 1fr;
		}

		.hero-visual {
			justify-items: start;
		}
	}

	@media (max-width: 600px) {
		.page {
			padding: 24px 5vw 48px;
		}

		.hero {
			padding: 32px;
		}
	}
</style>
