<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    let gcm3 = '';
    let kgm3 = '';
    let gcm3Invalid = false;
    let kgm3Invalid = false;

    function updateFromGcm3() {
        gcm3Invalid = false;
        if (gcm3 === '' || isNaN(Number(gcm3))) {
            kgm3 = '';
            if (gcm3 !== '') gcm3Invalid = true;
            return;
        }
        kgm3 = Number((Number(gcm3) * 1000).toFixed(5)).toString();
    }

    function updateFromKgm3() {
        kgm3Invalid = false;
        if (kgm3 === '' || isNaN(Number(kgm3))) {
            gcm3 = '';
            if (kgm3 !== '') kgm3Invalid = true;
            return;
        }
        gcm3 = Number((Number(kgm3) / 1000).toFixed(5)).toString();
    }

    function clearOtherField(changedField) {
        if (changedField === 'gcm3' && gcm3 === '') kgm3 = '';
        else if (changedField === 'kgm3' && kgm3 === '') gcm3 = '';
    }
</script>

<svelte:head>
	<title>g/cm³ to kg/m³ Converter - Accurate Live Density Conversion</title>
	<meta name="description" content="Free online tool for instant, high-precision conversion between g/cm³ and kg/m³ with 5 decimal places. Live bidirectional updates. No data collection." />
	<meta name="keywords" content="g/cm3 to kg/m3, density converter, grams per cubic centimeter to kilograms per cubic meter, density conversion tool, precise unit converter" />
	
	<!-- Open Graph / Social Meta Tags -->
	<meta property="og:title" content="g/cm³ to kg/m³ Converter - Accurate Live Density Conversion" />
	<meta property="og:description" content="Instant bidirectional conversion between g/cm³ and kg/m³ with five decimal places precision. Fully client-side and privacy-friendly." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- Add your image later if needed -->

	<!-- Twitter Card -->
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content="g/cm³ to kg/m³ Converter - Accurate Live Density Conversion" />
	<meta name="twitter:description" content="Instant bidirectional conversion between g/cm³ and kg/m³ with five decimal places precision." />
</svelte:head>

<section id="converter" class="py-5 mt-4" in:fly={{ y: 30, duration: 800 }}>
    <div class="container">
        <div class="text-center mb-5">
            <h1 class="display-5 fw-bold mb-3" style="color: var(--brand-green)">
                g/cm³ <i class="bi bi-arrow-left-right mx-2"></i> kg/m³
            </h1>
            <p class="text-muted mx-auto" style="max-width: 500px;">
                Professional-grade density conversion. Simple, bubbly, and incredibly precise.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-12 col-md-8 col-lg-5">
                <div class="card p-4 p-md-5">
                    <div class="mb-4">
                        <label for="gcm3" class="form-label fw-bold text-muted small uppercase">Grams per cm³</label>
                        <input
                            id="gcm3"
                            type="number"
                            class="form-control form-control-lg text-center {gcm3Invalid ? 'invalid-input' : ''}"
                            placeholder="0.00"
                            bind:value={gcm3}
                            on:input={() => { updateFromGcm3(); clearOtherField('gcm3'); }}
                        />
                    </div>

                    <div class="text-center my-2">
                        <div class="swap-icon">
                            <i class="bi bi-chevron-down"></i>
                        </div>
                    </div>

                    <div class="mb-4">
                        <label for="kgm3" class="form-label fw-bold text-muted small uppercase">Kilograms per m³</label>
                        <input
                            id="kgm3"
                            type="number"
                            class="form-control form-control-lg text-center {kgm3Invalid ? 'invalid-input' : ''}"
                            placeholder="0.00"
                            bind:value={kgm3}
                            on:input={() => { updateFromKgm3(); clearOtherField('kgm3'); }}
                        />
                    </div>

                    <div class="info-pill mt-2">
                        <i class="bi bi-info-circle-fill me-2"></i>
                        1 g/cm³ = 1000 kg/m³
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="about" class="py-5 bg-light">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-11">
                <div class="about-card p-4 p-md-5 shadow-sm border-0">
                    <div class="row g-4 align-items-center">
                        <div class="col-md-7">
                            <div class="d-flex align-items-center gap-2 mb-3">
                                <span class="bubbly-badge uppercase">Overview</span>
                                <div class="badge-line"></div>
                            </div>
                            <h2 class="fw-bold mb-4 brand-color">About This Tool</h2>
                            
                            <div class="prose text-secondary">
                                <p>The <strong>g/cm³ to kg/m³ Converter</strong> is a lightweight, high-precision web utility designed for students, scientists, engineers, and professionals who need fast and accurate density unit conversions.</p>
                                
                                <p>Built as a fully client-side application, this tool performs all calculations directly in your browser using the exact mathematical relationship: <strong>1 g/cm³ = 1000 kg/m³</strong>. It delivers results with <strong>five decimal places</strong> of precision and updates instantly as you type — no buttons, no delays.</p>
                                
                                <p>Unlike many online converters, this tool prioritizes privacy and simplicity. No data is collected, no tracking occurs, and nothing is sent to any server. Your density values remain private on your device at all times.</p>
                            </div>
                        </div>

                        <div class="col-md-5">
                            <div class="features-pill p-4 h-100">
                                <p class="mb-3 text-secondary">
                                    The converter supports bidirectional conversion, smart input validation, automatic clearing of fields, and responsive design that works smoothly on both desktop and mobile devices. 
                                </p>
                                <p class="mb-3 text-secondary">
                                    It was created to solve a common pain point: the need for quick, reliable, and mathematically accurate conversion between the two most widely used density units in science and engineering.
                                </p>
                                <p class="mb-0 text-secondary">
                                    Whether you are working in materials science, fluid mechanics, chemistry, civil engineering, or education, this tool provides a clean, distraction-free experience focused purely on delivering precise results.
                                </p>
                                
                                <div class="mt-4 pt-3 border-top border-white">
                                    <p class="italic-note m-0 fw-semibold">
                                        Precision, privacy, and simplicity — built for those who value accuracy in their daily technical work.
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="how-to-use" class="py-5">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <div class="d-flex align-items-center gap-2 mb-3 justify-content-center">
                    <span class="bubbly-badge uppercase">Guide</span>
                </div>
                <h2 class="fw-bold text-center mb-5 brand-color">How to Use</h2>
                
                <div class="prose mx-auto" style="max-width: 850px;">
                    <p class="text-center mb-5 lead text-secondary">
                        Using the <strong>g/cm³ to kg/m³ Converter</strong> is extremely simple and intuitive. The tool features live bidirectional conversion—type in either field and the other updates instantly.
                    </p>

                    <div class="row g-4 mb-5">
                        <div class="col-md-6">
                            <div class="step-card h-100 p-4">
                                <div class="step-number mb-3">1</div>
                                <h4 class="fw-bold">Enter a value</h4>
                                <p class="text-secondary small m-0">Type in the <strong>g/cm³</strong> field to update kg/m³, or vice versa. The results update immediately formatted to five decimal places.</p>
                            </div>
                        </div>
                        <div class="col-md-6">
                            <div class="step-card h-100 p-4">
                                <div class="step-number mb-3">2</div>
                                <h4 class="fw-bold">Smart Validation</h4>
                                <p class="text-secondary small m-0">The converter automatically validates your input and highlights any invalid entries with a clear visual indicator.</p>
                            </div>
                        </div>
                    </div>

                    <div class="p-4 rounded-4 bg-white border shadow-sm mb-5">
                        <p>The conversion is based on the exact factor <strong>1 g/cm³ = 1000 kg/m³</strong>. All calculations are performed with high precision. There is no need to click any "Convert" button — the tool reacts in real time to every keystroke.</p>
                        <p class="m-0">You can use decimal numbers, and the tool gracefully handles zero values. The interface is fully responsive and works well on tablets and smartphones.</p>
                    </div>

                    <div class="features-pill p-4 mb-5">
                        <h4 class="fw-bold mb-3 brand-color">Tips for Best Experience</h4>
                        <ul class="list-unstyled d-flex flex-column gap-3">
                            <li class="d-flex align-items-start gap-2">
                                <span class="text-success">✔</span>
                                <span>Use the <strong>tab key</strong> to quickly switch between input fields.</span>
                            </li>
                            <li class="d-flex align-items-start gap-2">
                                <span class="text-success">✔</span>
                                <span><strong>Copy results</strong> directly from the output field for use in reports or calculations.</span>
                            </li>
                            <li class="d-flex align-items-start gap-2">
                                <span class="text-success">✔</span>
                                <span>Experiment with known values (such as <strong>water ≈ 1.00000 g/cm³</strong> or <strong>iron ≈ 7.87400 g/cm³</strong>).</span>
                            </li>
                        </ul>
                    </div>
                    
                    <p class="text-center text-secondary">
                        This design eliminates manual calculation errors and saves valuable time when working across different unit systems in laboratory reports or engineering drawings.
                    </p>
                    
                    <p class="italic-note text-center mt-4 fw-bold">Fast, accurate, and effortless — just start typing.</p>
                </div>
            </div>
        </div>
    </div>
</section>

<section id="faq" class="py-5 bg-light mb-5">
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <div class="d-flex align-items-center gap-2 mb-3 justify-content-center">
                    <span class="bubbly-badge uppercase">FAQ</span>
                </div>
                <h2 class="fw-bold text-center mb-5 brand-color">Frequently Asked Questions</h2>
                
                <div class="faq-container mx-auto" style="max-width: 850px;">
                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">What is the exact conversion factor used?</h4>
                        <p class="text-secondary m-0">The tool uses the precise mathematical relationship: <strong>1 g/cm³ = 1000 kg/m³</strong>. This factor is exact and never approximated.</p>
                    </div>

                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">Does the tool store or send my data anywhere?</h4>
                        <p class="text-secondary m-0">No. The converter is completely <strong>client-side</strong>. All calculations happen in your browser. We do not collect, store, or transmit any data you enter.</p>
                    </div>

                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">Why does it show exactly five decimal places?</h4>
                        <p class="text-secondary m-0">Five decimal places provide a high level of precision suitable for scientific, engineering, and laboratory work while keeping the numbers readable and consistent.</p>
                    </div>

                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">Can I use negative values?</h4>
                        <p class="text-secondary m-0">Yes. The tool accepts negative numbers where physically meaningful, although most real-world density values are positive.</p>
                    </div>

                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">Is this tool accurate enough for professional use?</h4>
                        <p class="text-secondary m-0">Yes. The conversion is mathematically exact, and results are formatted with five-decimal precision. It is suitable for education, research, and most engineering applications.</p>
                    </div>

                    <div class="faq-item p-4 mb-3">
                        <h4 class="fw-bold h6 brand-color mb-2">Does it work offline?</h4>
                        <p class="text-secondary m-0">Yes. Once the page is loaded, the converter works completely offline because it runs entirely in your browser.</p>
                    </div>

                    <div class="faq-item p-4 mb-4">
                        <h4 class="fw-bold h6 brand-color mb-2">Why is there no "Convert" button?</h4>
                        <p class="text-secondary m-0">The tool uses live conversion. Results update instantly as you type, making the process faster and more fluid.</p>
                    </div>

                    <div class="text-center mt-5">
                        <div class="features-pill d-inline-block px-5 py-3">
                            <p class="italic-note m-0">
                                Still have questions? Feel free to explore our 
                                <a href="{base}/blog" class="text-decoration-none fw-bold">blog</a> 
                                or contact us through 
                                <a href="https://github.com/axelbase" class="text-decoration-none fw-bold">GitHub</a>.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<style>
    .brand-color {
        color: var(--brand-green);
    }

    .bubbly-badge {
        background: var(--brand-light-green);
        color: var(--brand-green);
        padding: 6px 16px;
        border-radius: 50px;
        font-size: 0.75rem;
        font-weight: 800;
    }

    .faq-item {
        background: white;
        border-radius: 24px;
        border: 1px solid rgba(49, 127, 67, 0.08);
        transition: var(--transition-smooth);
    }

    .faq-item:hover {
        transform: scale(1.01);
        border-color: var(--brand-green);
        box-shadow: 0 10px 20px var(--brand-shadow);
    }

    .features-pill {
        background: var(--brand-light-green);
        border-radius: 30px;
        border: 2px solid white;
    }

    .italic-note {
        font-style: italic;
        color: var(--brand-green);
    }

    .uppercase { 
        text-transform: uppercase; 
        letter-spacing: 1.5px; 
    }
</style>