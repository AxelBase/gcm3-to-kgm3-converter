<script lang="ts">
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    const posts = [
        {
            href: '/blog/posts/post1', 
            title: 'Understanding the Exact Conversion Factor', 
            description: 'Learn why 1 g/cm³ equals exactly 1000 kg/m³ and how the cubic volume relationship drives this precise factor.' 
        },
        {
            href: '/blog/posts/post2', 
            title: 'Why Density Units Matter in Science and Engineering', 
            description: 'Explore practical scenarios where converting between g/cm³ and kg/m³ ensures accurate calculations in materials, fluids, and construction.' 
        },
        {
            href: '/blog/posts/post3', 
            title: 'How Live Conversion Works in This Tool', 
            description: 'Discover the real-time updating mechanism that instantly reflects changes as you type in either density field.' 
        },
        {
            href: '/blog/posts/post4', 
            title: 'Achieving Five-Decimal-Place Precision', 
            description: 'Understand the importance of high-precision output and how the tool consistently formats results to exactly five decimal places.' 
        },
        {
            href: '/blog/posts/post5', 
            title: 'Input Validation and Error Prevention', 
            description: 'See how the converter gracefully handles invalid entries and provides clear visual feedback to maintain reliable conversions.' 
        },
        {
            href: '/blog/posts/post6', 
            title: 'Common Pitfalls in Density Unit Conversion', 
            description: 'Avoid mistakes when switching between small-volume (g/cm³) and large-volume (kg/m³) units in laboratory and industrial work.' 
        },
        {
            href: '/blog/posts/post7', 
            title: 'Practical Applications of Accurate Density Conversion', 
            description: 'Real-world examples from chemistry, physics, and engineering where precise g/cm³ to kg/m³ conversion is essential.' 
        }
    ];
</script>

<svelte:head>
    <title>Blog | Density Converter Insights</title>
    <meta name="description" content="Practical guides and explanations about density units, conversion accuracy, and using the g/cm³ to kg/m³ live converter tool." />
</svelte:head>

<div class="container py-5 blog-index" in:fly={{ y: 20, duration: 600 }}>
    <header class="blog-header text-center mb-5">
        <span class="badge rounded-pill mb-3">AxelBase Insights</span>
        <h1 class="fw-bold"><i class="bi bi-journal-bookmark-fill me-2"></i>Blog</h1>
        <p class="subtitle">
            Expert articles on density principles, unit precision, and engineering workflows.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <a href="{base}{post.href}" 
               class="card post-card h-100 text-decoration-none"
               in:fly={{ y: 20, duration: 400, delay: i * 50 }}>
                <div class="card-body d-flex flex-column p-4">
                    <div class="post-icon mb-3">
                        <i class="bi bi-file-earmark-text"></i>
                    </div>
                    <h2 class="post-title">{post.title}</h2>
                    <p class="post-description flex-grow-1">{post.description}</p>
                    <div class="read-more-wrapper mt-3">
                        <span class="read-more">Read Article <i class="bi bi-arrow-right ms-1"></i></span>
                    </div>
                </div>
            </a>
        {/each}
    </div>
</div>

<style>
    .blog-index {
        max-width: 1100px;
    }

    .badge {
        background: var(--brand-light-green);
        color: var(--brand-green);
        padding: 8px 16px;
        font-weight: 700;
        letter-spacing: 0.5px;
        font-size: 0.8rem;
    }

    .blog-header h1 {
        font-size: 3rem;
        color: #222;
        margin-bottom: 1.5rem;
    }

    .subtitle {
        font-size: 1.2rem;
        color: #6c757d;
        max-width: 600px;
        margin: 0 auto;
        line-height: 1.6;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        gap: 2rem;
    }

    .post-card {
        border-radius: 24px;
        border: 1px solid rgba(0,0,0,0.03);
        background: white;
        transition: var(--transition-smooth);
    }

    .post-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 20px 40px var(--brand-shadow);
        border-color: var(--brand-light-green);
    }

    .post-icon {
        width: 45px;
        height: 45px;
        background: var(--brand-light-green);
        color: var(--brand-green);
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 12px;
        font-size: 1.4rem;
    }

    .post-title {
        font-size: 1.4rem;
        font-weight: 700;
        color: #222;
        line-height: 1.3;
        margin-bottom: 1rem;
        transition: color 0.3s ease;
    }

    .post-card:hover .post-title {
        color: var(--brand-green);
    }

    .post-description {
        color: #666;
        font-size: 0.95rem;
        line-height: 1.6;
    }

    .read-more {
        color: var(--brand-green);
        font-weight: 700;
        font-size: 0.9rem;
        transition: all 0.3s ease;
    }

    .post-card:hover .read-more {
        padding-left: 8px;
    }
</style>