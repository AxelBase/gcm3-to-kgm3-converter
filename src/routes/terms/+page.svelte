<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | g/cm³ to kg/m³ Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the g/cm³ to kg/m³ Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | g/cm³ to kg/m³ Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the g/cm³ to kg/m³ Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 28, 2026</p>

		<h2>1. Introduction</h2>
		<p>These Terms and Conditions govern your use of the <strong>g/cm³ to kg/m³ Converter</strong>, a free, client-side web utility designed to provide accurate and instant density conversions. By accessing or using this tool, you agree to be bound by these terms.</p>

		<h2>2. Use of the Tool</h2>
		<p>This converter is provided <strong>free of charge</strong> for personal, educational, and professional use. You may use it to convert density values between grams per cubic centimeter and kilograms per cubic meter. The tool aims to deliver high-precision results with five decimal places.</p>

		<h2>3. Accuracy and Limitations</h2>
		<p>While we strive for mathematical accuracy using the exact conversion factor of 1 g/cm³ = 1000 kg/m³, the tool is provided <strong>as is</strong>. We do not guarantee that the results will meet your specific requirements or that the service will be uninterrupted or error-free. You are responsible for verifying critical calculations independently.</p>

		<h2>4. User Conduct</h2>
		<p>You agree not to misuse the tool, attempt to reverse engineer it, or use it for any unlawful purpose. You must not overload the service or interfere with its proper functioning.</p>

		<h2>5. Intellectual Property</h2>
		<p>All content, design, and code related to this converter remain the intellectual property of the developer. You may use the tool freely, but you are not permitted to copy, modify, or redistribute the underlying code without prior permission, except where permitted by open-source licensing (if applicable).</p>

		<h2>6. No Data Collection</h2>
		<p>As detailed in our <strong>Privacy Policy</strong>, this tool operates entirely client-side. We do not collect, store, or share any user data. Your inputs remain private on your device.</p>

		<h2>7. Disclaimer of Warranty</h2>
		<p>The tool is provided without any warranties, express or implied. We are not liable for any damages, loss of data, or inaccuracies that may arise from using this converter.</p>

		<h2>8. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, or consequential damages arising from your use of the tool.</p>

		<h2>9. Changes to Terms</h2>
		<p>We reserve the right to update these Terms and Conditions at any time. Continued use of the tool after changes are posted constitutes your acceptance of the revised terms.</p>

		<h2>10. Governing Law</h2>
		<p>These terms are governed by the laws of Norway. Any disputes shall be resolved under the jurisdiction of the Norwegian courts.</p>

		<p class="italic-note">By using this <strong>g/cm³ to kg/m³ Converter</strong>, you acknowledge that you have read, understood, and agreed to these Terms and Conditions.</p>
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

	.prose .italic-note {
		font-style: italic;
		color: var(--text-secondary);
		text-align: center;
		margin-top: 3rem;
	}
</style>