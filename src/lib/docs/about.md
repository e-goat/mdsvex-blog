---
layout: article
---

<script lang="ts">
    import Portrait from '$lib/assets/github-profile.jpeg';
    import Social from '$lib/components/Social.svelte';
</script>

<div class="about-welcome not-prose mt-4 mb-8 overflow-hidden rounded-3xl bg-gradient-to-br from-slate-50 via-white to-cyan-50 p-6 shadow-sm dark:border-mist-400 dark:from-slate-950 dark:via-slate-900 dark:to-slate-800 md:p-8 lg:mb-12 lg:p-10"
>
    <div class="grid gap-6 md:grid-cols-[auto,1fr] md:items-center lg:grid-cols-[14rem,1fr] lg:gap-10">
        <img
            alt="Martin Duchev portrait"
            src={Portrait}
            class="mx-auto size-36 rounded-full border-2 border-slate-600 object-cover shadow-lg dark:border-mist-200 p-2 md:mx-0 md:size-44 lg:size-52"
        />

        <div class="space-y-5 text-center md:text-left">
            <p class="text-xs font-semibold uppercase tracking-[0.24em] text-cyan-700 dark:text-cyan-300">
                About
            </p>
            <p class="max-w-2xl text-base leading-8 text-slate-700 dark:text-slate-300 lg:text-lg">
                Hey, I'm Martin! Whether you want someone to bring your idea to life from scratch or just need an extra set of hands while you build your own thing, I’d love to help
            </p>
            <Social />
        </div>
    </div>
</div>

<div class="not-prose grid gap-10 lg:grid-cols-[0.9fr,1.1fr] lg:items-start">
    <section>
        <p class="mb-3 text-xs font-semibold uppercase tracking-[0.2em] text-cyan-700 dark:text-cyan-300">
            Focus
        </p>
        <h2 class="text-xl font-semibold tracking-tight text-slate-950 dark:text-slate-50">
            Practical software
        </h2>
        <div class="mt-6 space-y-4 border-slate-200 pl-5 dark:border-slate-700">
            <p class="text-sm leading-7 text-slate-700 dark:text-slate-300">
                Long live simplicity, even agents nowadays prefer simplicity.
            </p>
            <p class="text-sm leading-7 text-slate-700 dark:text-slate-300">
                Frictionless architecture, automation is key.
            </p>
            <p class="text-sm leading-7 text-slate-700 dark:text-slate-300">
                Interfaces that outstand the stigma.
            </p>
        </div>
    </section>

    <div class="grid gap-8">
        <section class="border-t border-slate-200 pt-6 dark:border-slate-700">
            <h2 class="text-xl font-semibold tracking-tight text-slate-950 dark:text-slate-50">
                Stack
            </h2>
            <dl class="mt-5 grid gap-x-8 gap-y-5 sm:grid-cols-2">
                <div>
                    <dt class="text-xs font-semibold uppercase tracking-[0.18em] text-slate-500 dark:text-slate-400">
                        Backend
                    </dt>
                    <dd class="mt-2 text-sm leading-7 text-slate-700 dark:text-slate-300 flex gap-2 flex-wrap max-w-sm">
                        <span class="dev-icon">
                             <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/php/php-original.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original-wordmark.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/denojs/denojs-original.svg" />
                        </span>
                        <span class="dev-icon">
                             <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bun/bun-original.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original-wordmark.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" />
                        </span>
                    </dd>
                </div>
                <div>
                    <dt class="text-xs font-semibold uppercase tracking-[0.18em] text-slate-500 dark:text-slate-400">
                        Frontend
                    </dt>
                    <dd class="mt-2 text-sm leading-7 text-slate-700 dark:text-slate-300 flex flex-wrap gap-2">
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" />
                        </span>
                        <span class="dev-icon">
                            <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/svelte/svelte-original.svg" />
                        </span>
                    </dd>
                </div>
            </dl>
        </section>

        <section class="border-t border-slate-200 pt-6 dark:border-slate-700">
            <h2 class="text-xl font-semibold tracking-tight text-slate-950 dark:text-slate-50">
                Experience
            </h2>
            <ul class="mt-5 grid gap-3 text-sm leading-7 text-slate-700 dark:text-slate-300 sm:grid-cols-2">
                <li>Designed and shipped production applications end to end.</li>
                <li>Built REST APIs and integrated third-party services.</li>
                <li>Improved database performance through query and schema work.</li>
                <li>Refactored legacy codebases without overengineering the fix.</li>
            </ul>
        </section>
    </div>
</div>

<style>
    @keyframes about-welcome {
        from {
            opacity: 0;
            transform: translateY(0.75rem);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .about-welcome {
        animation: about-welcome 650ms cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    @media (prefers-reduced-motion: reduce) {
        .about-welcome {
            animation: none;
        }
    }

    .dev-icon img {
        width: 35px;
    }
</style>
