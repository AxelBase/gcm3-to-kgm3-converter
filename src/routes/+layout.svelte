<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;

    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }

    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top pt-3 pb-2">
    <nav class="container navbar-bubble d-flex justify-content-between align-items-center py-2 px-4 shadow-sm border">
        <div class="d-flex align-items-center gap-4">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 40px;" class="me-3 logo-img" />
                <span class="fw-bold fs-3 brand-name">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2 rounded-pill shadow-sm"
                    on:click={toggleDropdown}
                    aria-label="Support options"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
                    </svg>
                    <span class="d-none d-sm-inline fw-semibold">Buy me a Coffee</span>
                    <span class="d-sm-none fw-semibold">Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 250 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$3</span> One Coffee
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$5</span> Two Coffees
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
                            <span class="amount">$10</span> Three Coffees
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
                            Custom Amount
                        </a>
                        <a
                            href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
                            on:click={closeDropdown}
                            class="custom-amount"
                        >
                            Buy via Crypto (Bitcoin)
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="d-none d-lg-flex align-items-center gap-2 m-0 list-unstyled">
            <li><a class="nav-link-custom rounded-pill px-3 py-2" href="{base}/">Home</a></li>
            <li><a class="nav-link-custom rounded-pill px-3 py-2" href="{base}/#about">About</a></li>
            <li><a class="nav-link-custom rounded-pill px-3 py-2" href="{base}/#how-to-use">How to Use</a></li>
            <li><a class="nav-link-custom rounded-pill px-3 py-2" href="{base}/#faq">FAQ</a></li>
            <li><a class="nav-link-custom rounded-pill px-3 py-2" href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="relative pb-3">
    <div class="container">
        <div class="footer-bubble d-flex flex-column flex-md-row justify-content-between align-items-center py-3 px-4 shadow-sm border">
            <p class="m-0 text-muted small fw-medium">
                © {currentYear} AxelBase <span class="d-none d-sm-inline">|</span> g/cm³ to kg/m³ Converter
            </p>
            <div class="d-flex gap-4 mt-2 mt-md-0">
                <a href="{base}/privacy" class="text-decoration-none footer-link">Privacy Policy</a>
                <a href="{base}/terms" class="text-decoration-none footer-link">Terms & Conditions</a>
            </div>
        </div>
    </div>
</footer>

<style>
    /* Bubbly Header Specifics */
    .navbar-bubble {
        background: rgba(255, 255, 255, 0.9);
        backdrop-filter: blur(10px);
        border-radius: 50px; 
        border: 1px solid rgba(49, 127, 67, 0.1) !important;
        transition: var(--transition-smooth);
    }

    /* Bubbly Footer Specifics */
    .footer-bubble {
        background: rgba(255, 255, 255, 0.9);
        backdrop-filter: blur(10px);
        border-radius: 40px; /* Bubbly rounded corners */
        border: 1px solid rgba(49, 127, 67, 0.1) !important;
    }

    .footer-link {
        color: #6c757d;
        font-size: 0.85rem;
        font-weight: 600;
        transition: var(--transition-smooth);
    }

    .footer-link:hover {
        color: var(--brand-green);
        transform: translateY(-1px);
    }

    .logo-img {
        transition: transform 0.3s ease;
    }

    .brand-group:hover .logo-img {
        transform: scale(1.1) rotate(-5deg);
    }

    .brand-name {
        color: var(--brand-green);
        font-family: 'Poppins', sans-serif;
    }

    .nav-link-custom {
        color: #444;
        font-weight: 600;
        font-size: 0.95rem;
        text-decoration: none;
        transition: var(--transition-smooth);
    }

    .nav-link-custom:hover {
        color: var(--brand-green);
        background-color: var(--brand-light-green);
        transform: translateY(-2px);
    }

    .bmac-button {
        background: var(--brand-green);
        font-size: 0.95rem;
        transition: var(--transition-smooth);
    }

    .bmac-button:hover {
        background: var(--brand-green-hover);
        transform: scale(1.05);
        box-shadow: 0 8px 25px var(--brand-shadow) !important;
    }

    .bmac-dropdown {
        position: absolute;
        top: 100%;
        left: 50%;
        transform: translateX(-50%);
        width: 240px;
        background: white;
        border-radius: 24px; 
        box-shadow: 0 12px 32px rgba(49, 127, 67, 0.15);
        overflow: hidden;
        border: 1px solid rgba(49, 127, 67, 0.1);
        z-index: 1000;
    }

    .bmac-dropdown a {
        display: flex;
        align-items: center;
        justify-content: space-between;
        padding: 12px 20px;
        color: #333;
        text-decoration: none;
        font-size: 0.98rem;
        transition: all 0.2s ease;
    }

    .bmac-dropdown a:hover {
        background: var(--brand-light-green);
        color: var(--brand-green);
        padding-left: 28px;
    }

    .bmac-dropdown .amount {
        font-weight: 700;
        color: var(--brand-green);
        font-size: 1.1rem;
    }

    .bmac-dropdown .custom-amount {
        font-weight: 600;
        color: var(--brand-green);
        border-top: 1px solid #eee;
        justify-content: center !important;
    }

</style>