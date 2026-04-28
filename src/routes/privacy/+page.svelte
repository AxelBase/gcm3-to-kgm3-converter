<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | g/cm³ to kg/m³ Converter</title>
	<meta name="description" content="This tool collects no personal data. Learn how we protect your privacy with a fully client-side, no-tracking approach." />
	<meta property="og:title" content="Privacy Policy | g/cm³ to kg/m³ Converter" />
	<meta property="og:description" content="This tool collects no personal data. Learn how we protect your privacy with a fully client-side, no-tracking approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 28, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>g/cm³ to kg/m³ Converter</strong>, a simple and accurate online density conversion tool. We are strongly committed to protecting your privacy. This tool operates entirely <strong>client-side</strong> in your web browser. As a result, <strong>we do not collect, store, or process any personal information</strong> from you.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>Because this converter runs completely in your browser, we do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong> such as names, email addresses, or contact details.</li>
			<li><strong>Usage Analytics</strong> including IP addresses, device information, or browsing behavior.</li>
			<li><strong>Input Data</strong> — any density values you enter are processed locally and never sent to our servers.</li>
			<li><strong>Cookies or Tracking Technologies</strong> — we do not use cookies, analytics tools, or tracking pixels.</li>
		</ul>
		<p>All calculations happen instantly on your device. Your data <strong>never leaves your browser</strong>.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you enter a value in either the g/cm³ or kg/m³ field, the conversion is performed using JavaScript directly in your browser. The result is displayed immediately with five decimal places. No information is transmitted over the internet, logged, or stored by us. Even temporary values exist only while you are using the page.</p>

		<h2>4. Third-Party Services</h2>
		<p>This tool uses Bootstrap via CDN for styling. These external resources do not collect personal data from our users. We do not integrate any advertising networks, analytics platforms, or external APIs that could track your activity.</p>

		<h2>5. Data Security</h2>
		<p>Since we do not collect any data, there is no risk of data breaches from our side. However, we recommend using a secure and up-to-date browser. Any data you enter remains under your control on your own device.</p>

		<h2>6. Children's Privacy</h2>
		<p>This tool is intended for general use and is suitable for students, professionals, and researchers. We do not knowingly target or collect information from children under the age of 13.</p>

		<h2>7. Changes to This Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with an updated effective date. Continued use of the tool after changes constitutes acceptance of the new policy.</p>

		<h2>8. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, feel free to reach out via GitHub.</p>

		<p class="italic-note">Your privacy is important to us. By using this <strong>privacy-first</strong> density converter, you can convert units with complete confidence that your data remains private and secure.</p>
	</article>
</div>

<style>
	.post-layout {
		max-width: 800px;
		padding-top: 2rem;
		padding-bottom: 4rem;
	}
	
	.breadcrumbs {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}
	.breadcrumbs a {
		color: var(--accent-secondary);
	}
	.breadcrumbs a:hover {
		text-decoration: underline;
	}
	.breadcrumbs p {
		margin: 0;
	}
	
	.prose {
		line-height: 1.8;
	}
	
	.prose .post-meta {
		color: var(--text-secondary);
		font-size: 0.9rem;
		margin-bottom: 2rem;
		border-bottom: 1px solid var(--border-color);
		padding-bottom: 1rem;
	}
	
	.prose h1, .prose h2 {
		color: var(--accent-secondary);
	}
	
	.prose h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
	}
	
	.prose h2 {
		margin-top: 2.5rem;
		border-bottom: 1px solid var(--secondary-bg);
		padding-bottom: 0.5rem;
	}
	
	.prose p {
		color: var(--text-primary);
	}
	
	.prose ul {
		list-style-type: '→ ';
		padding-left: 1.5rem;
		color: var(--text-primary);
	}
	.prose ul li::marker {
		color: var(--accent-primary);
	}
	.prose ul li {
		padding-left: 0.5rem;
		margin-bottom: 0.5rem;
	}
	
	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>