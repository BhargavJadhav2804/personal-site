<script lang="ts">
    import { onMount } from 'svelte';
    import * as THREE from 'three';
    import gsap from 'gsap';
    import { ScrollTrigger } from 'gsap/ScrollTrigger';
    import Lenis from 'lenis';

    // Type definitions
    type ThemeKey = 'cosmic' | 'toxic' | 'cyber' | 'solar' | 'vapor';
    type ThemeColor = { x: number; y: number; z: number };
    type Theme = {
        color1: ThemeColor;
        color2: ThemeColor;
        color3: ThemeColor;
        highlight: ThemeColor;
        interaction: ThemeColor;
        accent: string;
    };
    type ShaderUniforms = {
        uTime: { value: number };
        uResolution: { value: THREE.Vector2 };
        uMouse: { value: THREE.Vector2 };
        uVelocity: { value: THREE.Vector2 };
        uColor1: { value: THREE.Vector3 };
        uColor2: { value: THREE.Vector3 };
        uColor3: { value: THREE.Vector3 };
        uHighlight: { value: THREE.Vector3 };
        uInteraction: { value: THREE.Vector3 };
    };

    // State using Svelte 5 runes
    // Non-reactive perf vars (never read in template -> plain lets, skip reactivity overhead)
    let mouseX = 0;
    let mouseY = 0;
    let isMobileMenuOpen = $state(false);
    let currentSpeedIndex = $state(0);
    let currentSpeed = $state(1.0);
    let hoveredRow: EventTarget | null = null;
    let hoveringButton = false;
    let isScrolling = false;

    // WebGL render scale: buffer rendered at 75% of CSS pixels.
    // st coords normalized by buffer size -> shader output identical, ~44% fewer pixels.
    const RENDER_SCALE = 0.75;

    // Cached viewport dims (avoid per-frame layout reads)
    let viewportW = 0;
    let viewportH = 0;
    let showFlowFeedback = $state(false);
    let isCopied = $state(false);
    let showThemeTooltip = $state(false);

    const speeds = [1.0, 2.0, 4.0, 0.5];
    const labels = ['100%', '200%', '400%', '50%'];
    const rotations = [0, 90, 180, -90];

    let currentFlowLabel = $derived(labels[currentSpeedIndex]);
    let currentRotation = $derived(rotations[currentSpeedIndex]);

    // Theme state
    let activeTheme: ThemeKey = $state('toxic');

    const themes: Record<ThemeKey, Theme> = {
        cosmic: { color1: { x: 0.1, y: 0.0, z: 0.2 }, color2: { x: 0.6, y: 0.0, z: 0.8 }, color3: { x: 0.0, y: 0.0, z: 0.05 }, highlight: { x: 0.0, y: 1.0, z: 1.0 }, interaction: { x: 1.0, y: 0.8, z: 0.5 }, accent: "#d946ef" },
        toxic: { color1: { x: 0.1, y: 0.4, z: 0.2 }, color2: { x: 0.2, y: 1.1, z: 0.4 }, color3: { x: 0.0, y: 0.0, z: 0.0 }, highlight: { x: 0.8, y: 1.0, z: 0.8 }, interaction: { x: 0.2, y: 0.5, z: 0.2 }, accent: "#00ff41" },
        cyber: { color1: { x: 0.05, y: 0.1, z: 0.3 }, color2: { x: 0.0, y: 0.8, z: 1.0 }, color3: { x: 0.0, y: 0.0, z: 0.02 }, highlight: { x: 1.0, y: 1.0, z: 1.0 }, interaction: { x: 0.8, y: 0.9, z: 1.0 }, accent: "#00f0ff" },
        solar: { color1: { x: 0.6, y: 0.1, z: 0.0 }, color2: { x: 1.0, y: 0.6, z: 0.1 }, color3: { x: 0.1, y: 0.0, z: 0.0 }, highlight: { x: 1.0, y: 1.0, z: 0.8 }, interaction: { x: 1.0, y: 0.9, z: 0.5 }, accent: "#f59e0b" },
        vapor: { color1: { x: 0.0, y: 0.2, z: 0.2 }, color2: { x: 1.0, y: 0.0, z: 0.5 }, color3: { x: 0.1, y: 0.0, z: 0.2 }, highlight: { x: 0.0, y: 1.0, z: 1.0 }, interaction: { x: 1.0, y: 1.0, z: 1.0 }, accent: "#2dd4bf" }
    };

    let accentColor = $derived(themes[activeTheme].accent);

    // DOM References
    let canvasContainer: HTMLDivElement | null = $state(null);
    let previewWrapper: HTMLDivElement | null = $state(null);
    let previewImg: HTMLImageElement | null = $state(null);
    let flashOverlay: HTMLDivElement | null = $state(null);
    let contactDialog: HTMLDialogElement | null = $state(null);

    // Preview animation state
    let currentX = 0;
    let currentY = 0;
    let targetX = 0;
    let targetY = 0;

    // Three.js variables
    let scene: THREE.Scene | null = null;
    let camera: THREE.PerspectiveCamera | null = null;
    let renderer: THREE.WebGLRenderer | null = null;
    let uniforms: ShaderUniforms | null = null;
    let clock: THREE.Clock | null = null;
    let timeAccumulator = 0;

    // Damped mouse position & velocity tracking
    const lerpedMouse = new THREE.Vector2(0, 0);
    const mouseVelocity = new THREE.Vector2(0, 0);
    let prevMouseX = 0;
    let prevMouseY = 0;

    // Scroll timeout
    let scrollTimeout: ReturnType<typeof setTimeout> | undefined;
    let flowFeedbackTimeout: ReturnType<typeof setTimeout> | undefined;

    function handleMouseMove(e: MouseEvent) {
        mouseX = e.clientX;
        mouseY = e.clientY;
        targetX = e.clientX;
        targetY = e.clientY;
    }

    // Mouse left window / window blurred -> reset trackers. Else re-entry = teleport = velocity spike = flash gust.
    function handleMouseOut(e?: MouseEvent | FocusEvent) {
        if (e && 'relatedTarget' in e && e.relatedTarget) return;
        lerpedMouse.set(0, 0);
        mouseVelocity.set(0, 0);
        prevMouseX = 0;
        prevMouseY = 0;
    }

    function toggleMobileMenu() {
        isMobileMenuOpen = !isMobileMenuOpen;
    }

    function closeMobileMenu() {
        isMobileMenuOpen = false;
    }

    function toggleFlowRate() {
        currentSpeedIndex = (currentSpeedIndex + 1) % speeds.length;
        currentSpeed = speeds[currentSpeedIndex];
        showFlowFeedback = true;
        clearTimeout(flowFeedbackTimeout);
        flowFeedbackTimeout = setTimeout(() => {
            showFlowFeedback = false;
        }, 2000);
    }

    function dismissTooltip() {
        showThemeTooltip = false;
        localStorage.setItem('theme_tooltip_shown', 'true');
    }

    function setTheme(themeKey: ThemeKey) {
        activeTheme = themeKey;
        const t = themes[themeKey];
        document.documentElement.style.setProperty('--accent-main', t.accent);
        
        if (showThemeTooltip) {
            dismissTooltip();
        }

        if (uniforms) {
            gsap.to(uniforms.uColor1.value, { x: t.color1.x, y: t.color1.y, z: t.color1.z, duration: 1.5 });
            gsap.to(uniforms.uColor2.value, { x: t.color2.x, y: t.color2.y, z: t.color2.z, duration: 1.5 });
            gsap.to(uniforms.uColor3.value, { x: t.color3.x, y: t.color3.y, z: t.color3.z, duration: 1.5 });
            gsap.to(uniforms.uHighlight.value, { x: t.highlight.x, y: t.highlight.y, z: t.highlight.z, duration: 1.5 });
            gsap.to(uniforms.uInteraction.value, { x: t.interaction.x, y: t.interaction.y, z: t.interaction.z, duration: 1.5 });
        }
    }

    function handleContactClick() {
        if (window.innerWidth < 768) {
            contactDialog?.showModal();
        }
    }

    function closeContactDialog() {
        contactDialog?.close();
    }

    function copyEmail(e: MouseEvent) {
        e.stopPropagation();
        navigator.clipboard.writeText('contact@isbhargav.me').then(() => {
            isCopied = true;
            setTimeout(() => {
                isCopied = false;
                if (window.innerWidth < 768) closeContactDialog();
            }, 2000);
        });
    }

    function handleProjectRowEnter(e: MouseEvent, imgUrl: string) {
        const row = e.currentTarget;
        if (previewImg) {
            const absoluteUrl = new URL(imgUrl, window.location.origin).href;
            if (previewImg.src !== absoluteUrl) {
                gsap.to(previewImg, {
                    opacity: 0,
                    duration: 0.15,
                    overwrite: true,
                    onComplete: () => {
                        if (previewImg) {
                            previewImg.onload = () => {
                                gsap.to(previewImg, {
                                    opacity: 1,
                                    duration: 0.25,
                                    overwrite: true
                                });
                                if (previewImg) {
                                    previewImg.onload = null;
                                    previewImg.onerror = null;
                                }
                            };
                            previewImg.onerror = () => {
                                gsap.to(previewImg, {
                                    opacity: 1,
                                    duration: 0.25,
                                    overwrite: true
                                });
                                if (previewImg) {
                                    previewImg.onload = null;
                                    previewImg.onerror = null;
                                }
                            };
                            previewImg.src = imgUrl;
                        }
                    }
                });
            } else {
                gsap.set(previewImg, { opacity: 1 });
            }
        }
        targetX = e.clientX;
        targetY = e.clientY;
        currentX = targetX;
        currentY = targetY;
        
        if (previewWrapper) {
            gsap.set(previewWrapper, { x: currentX, y: currentY, xPercent: -50, yPercent: -50 });
        }
        hoveredRow = row;
        updatePreviewState();
    }

    function handleProjectRowLeave() {
        hoveredRow = null;
        updatePreviewState();
    }

    function handleProjectRowMove(e: MouseEvent) {
        targetX = e.clientX;
        targetY = e.clientY;
    }

    function handleButtonEnter() {
        hoveringButton = true;
        updatePreviewState();
    }

    function handleButtonLeave() {
        hoveringButton = false;
        updatePreviewState();
    }

    function updatePreviewState() {
        if (!previewWrapper) return;
        
        const shouldShow = hoveredRow && !hoveringButton && !isScrolling;
        const inner = previewWrapper.querySelector('.project-preview-inner');
        
        if (shouldShow) {
            gsap.to(previewWrapper, { 
                autoAlpha: 1, 
                duration: 0.4, 
                ease: "power3.out", 
                overwrite: true 
            });
            if (inner) {
                gsap.to(inner, {
                    scale: 1,
                    duration: 0.4,
                    ease: "power3.out",
                    overwrite: true
                });
            }
            
            if (Number(gsap.getProperty(previewWrapper, "opacity")) < 0.5 && flashOverlay) {
                gsap.fromTo(flashOverlay, { opacity: 0.3 }, { opacity: 0, duration: 0.3, overwrite: true });
            }
        } else {
            gsap.to(previewWrapper, { 
                autoAlpha: 0, 
                duration: 0.3, 
                ease: "power3.in", 
                overwrite: true 
            });
            if (inner) {
                gsap.to(inner, {
                    scale: 0.5,
                    duration: 0.3,
                    ease: "power3.in",
                    overwrite: true
                });
            }
        }
    }

    function handleScroll() {
        if (!isScrolling) {
            isScrolling = true;
            updatePreviewState();
        }
        clearTimeout(scrollTimeout);
        scrollTimeout = setTimeout(() => {
            isScrolling = false;
            updatePreviewState();
        }, 150);
    }
    const lerp = (s: number, e: number, f: number): number => s + (e - s) * f;

    function animatePreview() {
        if (!previewWrapper) {
            requestAnimationFrame(animatePreview);
            return;
        }

        // Skip math when preview hidden or no scroll state wired yet
        if (previewWrapper.style.opacity === '' || previewWrapper.style.opacity === '0') {
            previewWrapper.style.transform = `translate(${targetX}px, ${targetY}px) translate(-50%, -50%)`;
            requestAnimationFrame(animatePreview);
            return;
        }
        
        currentX = lerp(currentX, targetX, 0.1);
        currentY = lerp(currentY, targetY, 0.1);
        
        const vx = (targetX - currentX) * 0.1; 
        const vy = (targetY - currentY) * 0.1;
        const skewX = Math.min(Math.max(vx * 2, -15), 15); 
        const skewY = Math.min(Math.max(vy * 2, -15), 15);
        const speed = Math.sqrt(vx*vx + vy*vy);
        const scaleStr = Math.min(speed * 0.005, 0.15); 
        
        previewWrapper.style.transform = `translate(${currentX}px, ${currentY}px) translate(-50%, -50%) skew(${skewX}deg, ${skewY}deg) scale(${1 + scaleStr})`;
        
        if (previewImg) {
            previewImg.style.transform = `translate(${-vx * 2}px, ${-vy * 2}px) scale(1)`;
        }
        requestAnimationFrame(animatePreview);
    }

    function initThreeJS() {
        if (!canvasContainer) return;

        scene = new THREE.Scene();
        camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        // alpha:false -> opaque canvas (plane covers viewport), skips page blending each frame.
        // powerPreference:'high-performance' -> dGPU request. RENDER_SCALE -> smaller buffer.
        renderer = new THREE.WebGLRenderer({ alpha: false, antialias: true, powerPreference: 'high-performance' });
        renderer.setPixelRatio(RENDER_SCALE);
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setClearColor(0x030303, 1);
        canvasContainer.appendChild(renderer.domElement);

        const vertexShader = `varying vec2 vUv; void main() { vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0); }`;
        const fragmentShader = `
            uniform float uTime; uniform vec2 uResolution; uniform vec2 uMouse; uniform vec2 uVelocity;
            uniform vec3 uColor1; uniform vec3 uColor2; uniform vec3 uColor3; uniform vec3 uHighlight; uniform vec3 uInteraction;
            varying vec2 vUv;
            float random (in vec2 _st) { return fract(sin(dot(_st.xy, vec2(12.9898,78.233)))* 43758.5453123); }
            float noise (in vec2 _st) {
                vec2 i = floor(_st); vec2 f = fract(_st);
                float a = random(i); float b = random(i + vec2(1.0, 0.0));
                float c = random(i + vec2(0.0, 1.0)); float d = random(i + vec2(1.0, 1.0));
                // Quintic S-Curve for C2 continuous noise interpolation
                vec2 u = f * f * f * (f * (f * 6.0 - 15.0) + 10.0);
                return mix(a, b, u.x) + (c - a)* u.y * (1.0 - u.x) + (d - b) * u.x * u.y;
            }
            #define NUM_OCTAVES 5
            float fbm ( in vec2 _st) {
                float v = 0.0; float a = 0.5;
                mat2 rot = mat2(cos(0.5), sin(0.5), -sin(0.5), cos(0.50));
                for (int i = 0; i < NUM_OCTAVES; ++i) {
                    v += a * noise(_st); _st = rot * _st * 2.0 + vec2(100.0); a *= 0.5;
                }
                return v;
            }
            void main() {
                vec2 st = gl_FragCoord.xy/uResolution.xy; st.x *= uResolution.x/uResolution.y;
                vec2 mouse = uMouse.xy / uResolution.xy; mouse.x *= uResolution.x/uResolution.y;
                
                vec2 dir = st - mouse;
                float dist = length(dir);
                
                // Fluid/gas interaction calculation
                // Slow-moving noise wobbles effective radius -> organic blob edge instead of perfect circle
                float wobble = noise(st * 4.0 + uTime * 0.15) - 0.5;
                float mForce = smoothstep(0.28, 0.0, dist + wobble * 0.06); 
                
                // Swirl based on mouse speed (capped -> spike guard, never hits normal range)
                float speed = min(length(uVelocity), 0.75);
                vec2 swirl = vec2(-dir.y, dir.x) * speed * mForce * 0.45;
                
                // Directional drag
                vec2 drag = uVelocity * mForce * 0.35;
                
                // Tiny static push
                vec2 staticPush = dir * mForce * 0.01;
                
                vec2 interaction = swirl + drag + staticPush;
                
                vec2 q = vec2(0.);
                q.x = fbm( st + 0.14 * uTime + interaction);
                q.y = fbm( st + vec2(1.0) + interaction);
                vec2 r = vec2(0.);
                r.x = fbm( st + 1.0*q + vec2(1.7,9.2)+ 0.22*uTime );
                r.y = fbm( st + 1.0*q + vec2(8.3,2.8)+ 0.20*uTime );
                float f = fbm(st+r);
                vec3 color = mix(uColor1, uColor2, clamp((f*f)*4.0, 0.0, 1.0));
                color = mix(color, uColor3, clamp(length(q), 0.0, 1.0));
                color = mix(color, uHighlight, clamp(length(r.x), 0.0, 1.0)*0.1); 
                
                // Reactive brightness highlight based on movement speed
                color += uInteraction * mForce * (0.05 + speed * 0.4);
                
                gl_FragColor = vec4((f*f*f + 0.8*f*f + 0.7*f) * color * 1.4, 1.0);
            }
        `;

        const t = themes.toxic;
        uniforms = {
            uTime: { value: 0.0 },
            uResolution: { value: new THREE.Vector2(window.innerWidth * RENDER_SCALE, window.innerHeight * RENDER_SCALE) },
            uMouse: { value: new THREE.Vector2(0.0, 0.0) },
            uVelocity: { value: new THREE.Vector2(0.0, 0.0) },
            uColor1: { value: new THREE.Vector3(t.color1.x, t.color1.y, t.color1.z) },
            uColor2: { value: new THREE.Vector3(t.color2.x, t.color2.y, t.color2.z) },
            uColor3: { value: new THREE.Vector3(t.color3.x, t.color3.y, t.color3.z) },
            uHighlight: { value: new THREE.Vector3(t.highlight.x, t.highlight.y, t.highlight.z) },
            uInteraction: { value: new THREE.Vector3(t.interaction.x, t.interaction.y, t.interaction.z) }
        };

        const material = new THREE.ShaderMaterial({ uniforms, vertexShader, fragmentShader, transparent: true, opacity: 0.8 });
        const mesh = new THREE.Mesh(new THREE.PlaneGeometry(10, 10), material);
        scene.add(mesh);
        camera.position.z = 1;

        clock = new THREE.Clock();
        animateThree();
    }

    function animateThree() {
        if (!clock || !uniforms || !renderer || !scene || !camera) return;
        
        // Delta clamp -> tab-switch/hiccup no longer causes uTime jump (noise "teleport" glitch)
        const delta = Math.min(clock.getDelta(), 0.05);
        timeAccumulator += delta * currentSpeed;
        uniforms.uTime.value = timeAccumulator;

        // Dynamic mouse smoothing
        const targetX = mouseX;
        const targetY = viewportH - mouseY;
        
        if (lerpedMouse.x === 0 && lerpedMouse.y === 0) {
            lerpedMouse.set(targetX, targetY);
            prevMouseX = targetX;
            prevMouseY = targetY;
        } else {
            lerpedMouse.x += (targetX - lerpedMouse.x) * 0.08;
            lerpedMouse.y += (targetY - lerpedMouse.y) * 0.08;
        }

        // Resolution-independent velocity calculation
        const h = viewportH || 1;
        const vx = (targetX - prevMouseX) / h;
        const vy = (targetY - prevMouseY) / h;

        mouseVelocity.x += (vx - mouseVelocity.x) * 0.1;
        mouseVelocity.y += (vy - mouseVelocity.y) * 0.1;

        prevMouseX = targetX;
        prevMouseY = targetY;

        uniforms.uMouse.value.set(lerpedMouse.x * RENDER_SCALE, lerpedMouse.y * RENDER_SCALE);
        uniforms.uVelocity.value.copy(mouseVelocity);

        renderer.render(scene, camera);
        requestAnimationFrame(animateThree);
    }

    function handleResize() {
        if (!camera || !renderer || !uniforms) return;
        const w = (viewportW = window.innerWidth);
        const h = (viewportH = window.innerHeight);
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
        renderer.setSize(w, h);
        uniforms.uResolution.value.set(w * RENDER_SCALE, h * RENDER_SCALE);
    }

    // Track if initial animation has completed
    let animationComplete = $state(false);

    function initAnimations() {
        gsap.registerPlugin(ScrollTrigger);

        // Entrance animations
        const tl = gsap.timeline({
            onComplete: () => {
                animationComplete = true;
            }
        });
        tl.to('.mask-child', { y: "0%", duration: 1.2, stagger: 0.1, ease: "power4.out", delay: 0.2 });

        // Variable font animation
        const fontText = document.querySelectorAll('.var-font-anim');
        fontText.forEach(text => {
            gsap.fromTo(text, { fontWeight: 200 }, { fontWeight: 800, scrollTrigger: { trigger: text, start: "top bottom", end: "top top", scrub: 1 } });
        });
    }

    function initLenis() {
        const lenis = new Lenis({ duration: 1.2, wheelMultiplier: 1 });
        function raf(time: number) { lenis.raf(time); requestAnimationFrame(raf); }
        requestAnimationFrame(raf);
    }

    onMount(() => {
        initLenis();
        initThreeJS();
        initAnimations();
        animatePreview();

        // Show theme selection tooltip on first visit
        const tooltipShown = localStorage.getItem('theme_tooltip_shown');
        if (!tooltipShown) {
            showThemeTooltip = true;
        }

        if (window.innerWidth > 768) {
            window.addEventListener('scroll', handleScroll, { passive: true });
        }

        viewportW = window.innerWidth;
        viewportH = window.innerHeight;
        window.addEventListener('resize', handleResize);
        document.addEventListener('mouseout', handleMouseOut);
        window.addEventListener('blur', handleMouseOut);

        return () => {
            window.removeEventListener('scroll', handleScroll);
            window.removeEventListener('resize', handleResize);
            document.removeEventListener('mouseout', handleMouseOut);
            window.removeEventListener('blur', handleMouseOut);
        };
    });
</script>

<svelte:head>
    <title>Bhargav Jadhav | Fullstack Systems</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">
    <!-- Fonts: Unbounded (Variable Weight), Share Tech Mono, Space Grotesk -->
    <link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@200..900&family=Share+Tech+Mono&family=Space+Grotesk:wght@300;400;500&display=swap" rel="stylesheet">
</svelte:head>

<svelte:window onmousemove={handleMouseMove} />

<div class="noise"></div>
<div id="canvas-container" bind:this={canvasContainer}></div>

<!-- Elastic Preview -->
<div class="project-preview-wrapper" id="preview-wrapper" bind:this={previewWrapper}>
    <div class="project-preview-inner">
        <img id="preview-img" bind:this={previewImg} src="" alt="Project Preview">
        <div class="flash-overlay" bind:this={flashOverlay}></div>
    </div>
</div>

<!-- Navbar -->
<nav class="fixed top-4 w-[96%] left-1.5 md:left-20 md:w-[90%] max-w-[1600px] z-[1000] nav-backdrop rounded-2xl">
    <div class="px-6 py-4 md:px-8 md:py-4 flex justify-between items-center">
        <div class="flex items-center gap-3">
            <div class="w-2 h-2 rounded-full bg-accent animate-pulse" style="background-color: {accentColor}; transition: background-color 1s ease;"></div>
            <a href="/" class="text-sm font-display font-bold tracking-tighter text-white hover-text-accent transition-colors">BHARGAV</a>
        </div>
        <div class="hidden md:flex items-center gap-8 lg:gap-12">
            <div class="flex gap-8 lg:gap-10 text-[11px] font-sys tracking-[0.15em] uppercase text-neutral-300">
                <a href="#about" class="nav-link">Stack</a>
                <a href="#projects" class="nav-link">Projects</a>
                <a href="#contact" class="nav-link">Contact</a>
            </div>
            <div class="flex gap-3 border-l border-white/10 pl-6 lg:pl-8">
                <button aria-label="toggle-gas-btn" data-tooltip="toxic" class="theme-btn {activeTheme === 'toxic' ? 'active' : ''}" style="background-color: #00ff41;" onclick={() => setTheme('toxic')}></button>
                <button aria-label="toggle-gas-btn" data-tooltip="cyber" class="theme-btn {activeTheme === 'cyber' ? 'active' : ''}" style="background-color: #00f0ff;" onclick={() => setTheme('cyber')}></button>
                <button aria-label="toggle-gas-btn" data-tooltip="cosmic" class="theme-btn {activeTheme === 'cosmic' ? 'active' : ''}" style="background-color: #d946ef;" onclick={() => setTheme('cosmic')}>
                    {#if showThemeTooltip}
                        <!-- Desktop Tooltip -->
                        <div role="presentation" onclick={(e) => e.stopPropagation()} class="theme-popover absolute top-[28px] left-1/2 -translate-x-1/2 z-[1100] px-4 py-2 rounded-lg border border-accent/30 text-white font-sys text-[11px] tracking-wider uppercase backdrop-blur-md bg-black/95 shadow-[0_10px_30px_-5px_rgba(0,0,0,0.8)] flex items-center gap-2.5 whitespace-nowrap" style="border-color: {accentColor};">
                            <div class="popover-arrow absolute bottom-full left-1/2 -translate-x-1/2 w-0 h-0 border-8 border-transparent border-b-black/95"></div>
                            <div class="w-1.5 h-1.5 rounded-full bg-accent animate-pulse" style="background-color: {accentColor};"></div>
                            <span>Switch gas colors!</span>
                        </div>
                    {/if}
                </button>
                <button aria-label="toggle-gas-btn" data-tooltip="solar" class="theme-btn {activeTheme === 'solar' ? 'active' : ''}" style="background-color: #fb923c;" onclick={() => setTheme('solar')}></button>
                <button aria-label="toggle-gas-btn" data-tooltip="vapor" class="theme-btn {activeTheme === 'vapor' ? 'active' : ''}" style="background-color: #2dd4bf;" onclick={() => setTheme('vapor')}></button>
            </div>
            <div class="flow-container relative ml-4">
                <button id="flow-knob" class="flow-knob" onclick={toggleFlowRate} title="Adjust Flow Rate" style="transform: rotate({currentRotation}deg);"></button>
                <div id="flow-feedback" class="flow-feedback text-accent {showFlowFeedback ? 'show' : ''}">FLOW: {currentFlowLabel}</div>
            </div>
        </div>
        <button id="menu-btn" class="md:hidden text-[10px] font-sys border border-white/20 px-4 py-2 rounded-full hover:bg-white/10 uppercase tracking-widest text-white bg-white/5" onclick={toggleMobileMenu}>{isMobileMenuOpen ? 'CLOSE' : 'MENU'}</button>
    </div>
</nav>

<!-- Mobile Menu -->
<div id="mobile-menu" class="fixed inset-0 bg-black z-[999] flex flex-col justify-center items-center gap-8 md:hidden {isMobileMenuOpen ? 'open' : ''}">
    <a href="#about" class="mobile-link font-display text-3xl text-white hover-text-accent transition-colors" onclick={closeMobileMenu}>Stack</a>
    <a href="#projects" class="mobile-link font-display text-3xl text-white hover-text-accent transition-colors" onclick={closeMobileMenu}>Projects</a>
    <a href="#contact" class="mobile-link font-display text-3xl text-white hover-text-accent transition-colors" onclick={closeMobileMenu}>Contact</a>
    <div class="flex flex-col items-center gap-8 mt-8">
        <div class="flex items-center gap-4">
            <span class="font-sys text-xs text-neutral-500">FLOW RATE</span>
            <button aria-label="toggle-flow-rate" id="flow-knob-mobile" class="flow-knob" onclick={toggleFlowRate} style="transform: rotate({currentRotation}deg);"></button>
        </div>
        <div class="flex gap-6">
            <button aria-label="toggle-gas" class="theme-btn w-6 h-6 {activeTheme === 'toxic' ? 'active' : ''}" style="background-color: #00ff41;" onclick={() => setTheme('toxic')}></button>
            <button aria-label="toggle-gas" class="theme-btn w-6 h-6 {activeTheme === 'cyber' ? 'active' : ''}" style="background-color: #00f0ff;" onclick={() => setTheme('cyber')}></button>
            <button aria-label="toggle-gas" class="theme-btn w-6 h-6 {activeTheme === 'cosmic' ? 'active' : ''}" style="background-color: #d946ef;" onclick={() => setTheme('cosmic')}>
                {#if showThemeTooltip}
                    <!-- Mobile Tooltip -->
                    <div role="presentation" onclick={(e) => e.stopPropagation()} class="theme-popover absolute top-[38px] left-1/2 -translate-x-1/2 z-[1100] px-4 py-2 rounded-lg border border-accent/30 text-white font-sys text-[11px] tracking-wider uppercase backdrop-blur-md bg-black/95 shadow-[0_10px_30px_-5px_rgba(0,0,0,0.8)] flex items-center gap-2.5 whitespace-nowrap" style="border-color: {accentColor};">
                        <div class="popover-arrow absolute bottom-full left-1/2 -translate-x-1/2 w-0 h-0 border-8 border-transparent border-b-black/95"></div>
                        <div class="w-1.5 h-1.5 rounded-full bg-accent animate-pulse" style="background-color: {accentColor};"></div>
                        <span>Switch gas colors!</span>
                    </div>
                {/if}
            </button>
            <button aria-label="toggle-gas" class="theme-btn w-6 h-6 {activeTheme === 'solar' ? 'active' : ''}" style="background-color: #fb923c;" onclick={() => setTheme('solar')}></button>
            <button aria-label="toggle-gas" class="theme-btn w-6 h-6 {activeTheme === 'vapor' ? 'active' : ''}" style="background-color: #2dd4bf;" onclick={() => setTheme('vapor')}></button>
        </div>
    </div>
</div>

<main class="w-full relative z-10">

    <!-- HERO SECTION -->
    <section class="min-h-screen flex flex-col justify-center relative px-4 sm:px-6 md:px-20 pt-24 md:pt-20 overflow-hidden">
        <div class="w-full max-w-[1800px] mx-auto">
            <div class="relative z-10 w-full">
                <span class="text-lg font-sys md:text-3xl tracking-widest block mb-4 text-accent" style="color: {accentColor}; transition: color 1s ease;">
                    I build
                </span>
                <div class="mask-container">
                    <h1 class="mask-child font-display font-extrabold text-[12vw] sm:text-[11vw] md:text-[9.5vw] leading-[0.9] text-white tracking-tighter var-font-anim w-full whitespace-nowrap" style={animationComplete ? 'transform: translateY(0%)' : ''}>FULLSTACK</h1>
                </div>
                <div class="mask-container md:mt-2">
                    <h1 class="mask-child font-display font-extrabold text-[12vw] sm:text-[11vw] md:text-[9.5vw] leading-[0.9] outline-text tracking-tighter var-font-anim pl-[5vw] md:pl-[15vw] w-full whitespace-nowrap" style={animationComplete ? 'transform: translateY(0%)' : ''}>SYSTEMS</h1>
                </div>
            </div>
            <div class="mt-12 md:mt-20 w-full max-w-xl md:ml-[15vw] relative">
                <div class="mask-container">
                    <div class="mask-child flex flex-col border-l pl-6" style="border-color: {accentColor}; transition: border-color 1s ease; {animationComplete ? 'transform: translateY(0%)' : ''}">
                        <p class="font-sys text-sm md:text-xl text-neutral-200 leading-relaxed">Building high-performance web systems, edge-native applications, and fluid interfaces. Specialized in Svelte, Cloudflare Workers, and robust AI integrations.</p>
                        <div class="font-sys text-[10px] md:text-xs mt-6 tracking-[0.2em] uppercase" style="color: {accentColor}; transition: color 1s ease;">// React • Svelte • Node • AI</div>
                    </div>
                </div>
            </div>
        </div>
    </section>


    <!-- STACK / DIAGNOSTICS SECTION -->
    <section id="about" class="py-24 md:py-32 px-4 md:px-20 border-t border-white/10 relative">
        <div class="max-w-[1600px] mx-auto grid grid-cols-1 md:grid-cols-12 gap-12">
            <div class="md:col-span-4">
                <div class="sticky top-32">
                    <h2 class="font-display text-3xl md:text-5xl mb-6 md:mb-8 font-bold text-white">THE<br>STACK</h2>
                    <p class="font-sys text-sm text-neutral-300 leading-relaxed max-w-xs">
                        Precision tooling for high-performance environments. I prefer clarity over complexity. Some of my preferred tech/tools.
                    </p>
                </div>
            </div>

            <div class="md:col-span-8 grid grid-cols-1 lg:grid-cols-2 auto-rows-fr gap-4 md:gap-5 bg-white/10 border border-white/10">
                <!-- Stack Item 1 -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">SVELTE / SVELTEKIT</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Reactive primitives. No VDOM overhead.</p>
                    </div>
                </div>

                <!-- Stack Item 2 -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">REACT / NEXT.JS</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Enterprise-grade component ecosystems.</p>
                    </div>
                </div>

                <!-- Stack Item 3 -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">DENO / Node.js</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Secure runtime. Edge-native deployments.</p>
                    </div>
                </div>

                <!-- Stack Item 4 -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">AI AGENTS</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">LLM Integration, AI SDK orchestration.</p>
                    </div>
                </div>

                <!-- Stack Item 5: GSAP -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">GSAP</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Scroll-driven timelines & cinematic motion.</p>
                    </div>
                </div>

                <!-- Stack Item 6: Rust -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">RUST</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Memory-safe CLIs, WASM modules, high-perf services.</p>
                    </div>
                </div>

                <!-- Stack Item 7: Go -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">GO</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Concurrent APIs, distributed services, cloud tooling.</p>
                    </div>
                </div>

                <!-- Stack Item 8: Cloudflare Services -->
                <div class="bg-black/80 p-6 md:p-7 group hover:bg-neutral-900 transition-all duration-500 relative overflow-hidden h-full min-h-[12rem] flex">
                    <div class="card-content flex flex-col justify-between w-full">
                        <h3 class="font-display text-2xl md:text-3xl mb-2 group-hover:translate-x-2 transition-transform duration-300 text-white">CLOUDFLARE SERVICES</h3>
                        <div class="h-px w-0 bg-accent group-hover:w-12 transition-all duration-500 mb-4" style="background-color: {accentColor};"></div>
                        <p class="font-sys text-xs text-neutral-300">Durable Objects, D1, R2, Workers.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>


    <!-- PROJECTS -->
    <section id="projects" class="py-24 md:py-32 px-4 md:px-20">
        <div class="max-w-[1600px] mx-auto">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 md:mb-20 border-b border-white/10 pb-4">
                <h2 class="font-display text-3xl md:text-6xl font-bold text-white">PROJECTS</h2>
                <span class="font-sys text-[10px] md:text-xs tracking-widest mt-2 md:mt-0 text-accent" style="color: {accentColor}; transition: color 1s ease;">/// SELECTED PROJECTS</span>
            </div>
            
            <!-- svelte-ignore a11y_no_static_element_interactions -->
            <div class="flex flex-col">
                <!-- Project Row 1 -->
                <a 
                    href="https://doccius.app"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="project-row py-10 md:py-12 border-b border-white/5 group relative block no-underline" 
                    onmouseenter={(e) => handleProjectRowEnter(e, '/doccius-preview.png')}
                    onmouseleave={handleProjectRowLeave}
                    onmousemove={handleProjectRowMove}
                >
                    <div class="relative z-10 mix-blend-difference">
                        <h3 class="font-display text-3xl md:text-6xl text-neutral-200 group-hover:text-white transition-colors duration-300 pointer-events-none">DOCCIUS</h3>
                    </div>
                    <div class="font-sys text-sm text-neutral-200 mt-3 md:mt-4 group-hover:text-white transition-colors pointer-events-none">Doccius, a document collaboration platform.</div>
                </a>
                <!-- Project Row 2 -->
                <a 
                    href="https://microfy.isbhargav.me"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="project-row py-10 md:py-12 border-b border-white/5 group relative block no-underline" 
                    onmouseenter={(e) => handleProjectRowEnter(e, '/microfy-preview.png')}
                    onmouseleave={handleProjectRowLeave}
                    onmousemove={handleProjectRowMove}
                >
                    <div class="relative z-10 mix-blend-difference">
                        <h3 class="font-display text-3xl md:text-6xl text-neutral-200 group-hover:text-white transition-colors duration-300 pointer-events-none">MICROFY</h3>
                    </div>
                    <div class="font-sys text-sm text-neutral-200 mt-3 md:mt-4 group-hover:text-white transition-colors pointer-events-none">Microfy, an in-browser image optimization and compression engine, totally private and secure.</div>
                </a>
                <!-- Project Row 3 -->
                <a 
                    href="https://rewarder.isbhargav.me/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="project-row py-10 md:py-12 border-b border-white/5 group relative block no-underline" 
                    onmouseenter={(e) => handleProjectRowEnter(e, '/rewarder-preview.png')}
                    onmouseleave={handleProjectRowLeave}
                    onmousemove={handleProjectRowMove}
                >
                    <div class="relative z-10 mix-blend-difference">
                        <h3 class="font-display text-3xl md:text-6xl text-neutral-200 group-hover:text-white transition-colors duration-300 pointer-events-none">CANTEEN REWARDER</h3>
                    </div>
                    <div class="font-sys text-sm text-neutral-200 mt-3 md:mt-4 group-hover:text-white transition-colors pointer-events-none">Canteen Rewarder, a loyalty reward program web application integrated in college canteens.</div>
                </a>
                <!-- Project Row 4 -->
                <a 
                    href="https://canteen-forecast.isbhargav.me/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="project-row py-10 md:py-12 border-b border-white/5 group relative block no-underline" 
                    onmouseenter={(e) => handleProjectRowEnter(e, '/canteen-forecast-preview.png')}
                    onmouseleave={handleProjectRowLeave}
                    onmousemove={handleProjectRowMove}
                >
                    <div class="relative z-10 mix-blend-difference">
                        <h3 class="font-display text-3xl md:text-6xl text-neutral-200 group-hover:text-white transition-colors duration-300 pointer-events-none">CANTEEN FORECAST</h3>
                    </div>
                    <div class="font-sys text-sm text-neutral-200 mt-3 md:mt-4 group-hover:text-white transition-colors pointer-events-none">Canteen Forecast, a machine learning demand forecasting engine for college canteens.</div>
                </a>
            </div>
        </div>
    </section>


    <!-- CONTACT -->
    <section id="contact" class="min-h-[80vh] flex flex-col justify-center items-center relative px-4">
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <div class="group relative block text-center cursor-pointer" onclick={handleContactClick} onkeydown={(e) => e.key === 'Enter' && handleContactClick()} role="button" tabindex="0">
            <div class="mask-container">
                <h2 class="mask-child font-display font-bold text-[11vw] md:text-[10vw] leading-none text-white group-hover-text-accent transition-colors duration-500">HELLO@</h2>
            </div>
            <div class="mask-container">
                <h2 class="mask-child font-display font-bold text-[11vw] md:text-[10vw] leading-none text-neutral-400 group-hover:text-white transition-colors duration-500">BHARGAV</h2>
            </div>
            <div class="hidden md:flex absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 gap-3 opacity-0 pointer-events-none group-hover:opacity-100 group-hover:pointer-events-auto transition-all duration-300 z-20 contact-tooltip">
                <a href="mailto:contact@isbhargav.me" class="tooltip-btn" onclick={(e) => e.stopPropagation()}>MAIL <span class="text-xs transform -rotate-45 group-hover:rotate-0 transition-transform">➜</span></a>
                <button type="button" onclick={copyEmail} class="tooltip-btn">
                    {#if isCopied}
                        COPIED! <span class="text-xs">✓</span>
                    {:else}
                        COPY <span class="text-xs">❐</span>
                    {/if}
                </button>
            </div>
        </div>
        <div class="absolute bottom-10 w-full px-6 md:px-8 flex justify-between items-end border-t border-white/10 pt-6">
            <span class="font-sys text-[10px] md:text-xs text-neutral-400">© 2025 SYSTEMS</span>
            <div class="flex gap-4 md:gap-6">
                <a href="https://github.com/BhargavJadhav2804" target="_blank" rel="noopener noreferrer" class="font-sys text-[10px] md:text-xs text-neutral-300 hover-text-accent uppercase transition-colors">Github</a>
            </div>
        </div>
    </section>

</main>

<!-- NATIVE HTML DIALOG -->
<dialog id="contact-dialog" class="backdrop:bg-black/50" bind:this={contactDialog}>
    <div class="flex flex-col gap-6 text-center">
        <div class="font-sys text-xs tracking-[0.2em] text-accent border-b border-white/10 pb-4" style="color: {accentColor}; transition: color 1s ease;">CONTACT OPTIONS</div>
        <a href="mailto:contact@isbhargav.me" class="font-display text-xl text-white hover-text-accent transition-colors flex items-center justify-center gap-2">OPEN MAIL APP <span>➜</span></a>
        <button onclick={copyEmail} class="font-display text-xl text-white hover-text-accent transition-colors flex items-center justify-center gap-2">
            {#if isCopied}
                COPIED! <span>✓</span>
            {:else}
                COPY ADDRESS <span>❐</span>
            {/if}
        </button>
        <button onclick={closeContactDialog} class="mt-4 font-sys text-xs text-neutral-500 uppercase hover:text-white transition-colors">[ CLOSE ]</button>
    </div>
</dialog>

<style>
    :root {
        --bg-color: #030303; 
        --text-main: #ffffff;
        /* Default to Toxic Green Accent */
        --accent-main: #00ff41; 
    }

    :global(body) {
        background-color: var(--bg-color);
        color: var(--text-main);
        font-family: 'Space Grotesk', sans-serif;
        overflow-x: hidden;
        cursor: default;
        margin: 0;
        -webkit-font-smoothing: antialiased;
    }

    /* Typography */
    :global(.font-display) { font-family: 'Unbounded', sans-serif; }
    :global(.font-sys) { font-family: 'Share Tech Mono', monospace; }
    
    /* Background Noise */
    .noise {
        position: fixed;
        top: 0; left: 0; width: 100%; height: 100%;
        pointer-events: none; z-index: 9999; opacity: 0.06;
        background: url('data:image/svg+xml;utf8,%3Csvg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg"%3E%3Cfilter id="noiseFilter"%3E%3CfeTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="3" stitchTiles="stitch"/%3E%3C/filter%3E%3Crect width="100%25" height="100%25" filter="url(%23noiseFilter)"/%3E%3C/svg%3E');
    }

    /* ThreeJS Canvas */
    #canvas-container {
        position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
        z-index: 0; 
        opacity: 0.95; 
    }

    /* --- ELASTIC PROJECT PREVIEW --- */
    .project-preview-wrapper {
        position: fixed;
        top: 0; left: 0;
        width: 624px; height: 300px;
        z-index: 100;
        pointer-events: none;
        opacity: 0;
        transform: translate(-1000px, -1000px);
        overflow: hidden;
        border-radius: 4px; 
        box-shadow: 0 20px 50px rgba(0,0,0,0.5);
        will-change: transform;
    }
    
    .project-preview-inner {
        width: 100%; height: 100%;
        position: relative;
        overflow: hidden;
        background: transparent;
        transform: scale(0.5);
        will-change: transform;
    }

    .project-preview-inner img {
        width: 100%; height: 100%;
        object-fit: contain;
        object-position: center;
        transform: scale(1);
        will-change: transform;
    }

    .flash-overlay {
        position: absolute; inset: 0; background: white;
        opacity: 0; pointer-events: none; mix-blend-mode: overlay;
    }

    /* Text Reveal Masking */
    :global(.mask-container) { overflow: hidden; display: block; padding-bottom: 0.2em; margin-bottom: -0.2em; }
    :global(.mask-child) { 
        transform: translateY(110%); 
        display: block;
        will-change: transform;
    }
    :global(.mask-child.animated) {
        transform: translateY(0%);
    }

    /* Navbar Styles - Floating Rounded */
    .nav-backdrop {
        background: rgba(10, 15, 10, 0.7);
        backdrop-filter: blur(16px);
        -webkit-backdrop-filter: blur(16px);
        border: 1px solid rgba(255, 255, 255, 0.08);
        box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
        transition: background 1s ease;
    }

    /* Magnetic Nav Items */
    :global(.nav-link) { display: inline-block; position: relative; padding: 4px 0; }
    :global(.nav-link::before) {
        content: ''; position: absolute; bottom: 0; left: 0; width: 0%; height: 1px;
        background: var(--accent-main); transition: width 0.3s ease, background 1s ease;
    }
    :global(.nav-link:hover::before) { width: 100%; }
    :global(.nav-link:hover) { color: white; }

    /* Mobile Menu */
    #mobile-menu {
        transform: translateY(-100%);
        transition: transform 0.6s cubic-bezier(0.87, 0, 0.13, 1);
    }
    #mobile-menu.open { transform: translateY(0); }

    /* Text Utilities */
    :global(.outline-text) {
        -webkit-text-stroke: 1px rgba(255,255,255,0.6);
        color: transparent;
        transition: color 0.3s ease;
    }
    @media (min-width: 768px) {
        :global(.outline-text) {
            -webkit-text-stroke: 1.5px rgba(255,255,255,0.6);
        }
    }
    :global(.outline-text:hover) {
        color: white;
    }
    
    /* Theme Toggles */
    .theme-btn {
        width: 12px; height: 12px; border-radius: 50%;
        cursor: pointer; border: 1px solid rgba(255,255,255,0.2);
        transition: all 0.3s ease;
        position: relative;
    }
    .theme-btn::after {
        content: ''; position: absolute; top: -4px; left: -4px; right: -4px; bottom: -4px;
        border: 1px solid transparent; border-radius: 50%;
        transition: border-color 0.3s ease;
    }
    .theme-btn.active::after {
        border-color: white;
    }
    .theme-btn:hover { transform: scale(1.2); }

    /* Theme Toggle Tooltip */
    .theme-btn::before {
        content: attr(data-tooltip);
        position: absolute;
        top: 180%;
        left: 50%;
        transform: translateX(-50%) translateY(-5px);
        background: rgba(0, 0, 0, 0.95);
        color: white;
        border: 1px solid var(--accent-main);
        font-family: 'Share Tech Mono', monospace;
        font-size: 9px;
        padding: 4px 8px;
        border-radius: 4px;
        white-space: nowrap;
        opacity: 0;
        pointer-events: none;
        transition: all 0.2s ease, border-color 1s ease;
        z-index: 1000;
        letter-spacing: 0.15em;
        text-transform: uppercase;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
    }
    .theme-btn:hover::before {
        opacity: 1;
        transform: translateX(-50%) translateY(0);
    }
    @media (max-width: 767px) {
        .theme-btn::before {
            display: none !important;
        }
    }
    
    /* Flow Control */
    .flow-knob {
        width: 24px; height: 24px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.3);
        position: relative; cursor: pointer; transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        background: transparent;
    }
    .flow-knob::after {
        content: ''; position: absolute; top: 2px; left: 50%; width: 2px; height: 6px;
        background: var(--accent-main); transform: translateX(-50%); transition: background 1s ease;
    }
    .flow-feedback {
        position: absolute; top: 100%; right: 0; margin-top: 8px;
        font-family: 'Share Tech Mono', monospace; font-size: 10px;
        background: rgba(0,0,0,0.8); padding: 4px 8px; border-radius: 4px; color: var(--accent-main);
        pointer-events: none; opacity: 0; transform: translateY(-5px); transition: all 0.2s ease;
        white-space: nowrap; border: 1px solid rgba(255,255,255,0.1);
    }
    .flow-container:hover .flow-feedback, .flow-feedback.show { opacity: 1; transform: translateY(0); }
    
    /* Accent Transition Utilities */
    :global(.text-accent) { color: var(--accent-main); transition: color 1s ease; }
    :global(.bg-accent) { background-color: var(--accent-main); transition: background-color 1s ease; }
    :global(.border-accent) { border-color: var(--accent-main); transition: border-color 1s ease; }
    :global(.hover-text-accent:hover) { color: var(--accent-main); transition: color 0.3s ease; }

    .case-study-btn { position: relative; z-index: 60; cursor: pointer; pointer-events: auto; }


    .card-content {
        position: relative;
        z-index: 10;
    }

    /* CONTACT TOOLTIP / MODAL */
    .contact-tooltip {
        background: rgba(5, 5, 5, 0.9);
        backdrop-filter: blur(12px);
        border: 1px solid var(--accent-main);
        padding: 8px;
        border-radius: 50px;
        box-shadow: 0 10px 30px -5px rgba(0,0,0,0.8);
        transition: border-color 1s ease;
    }
    .tooltip-btn {
        padding: 8px 20px; border-radius: 40px; font-family: 'Share Tech Mono', monospace; font-size: 12px;
        text-transform: uppercase; letter-spacing: 0.05em; transition: all 0.2s ease;
        border: 1px solid transparent; color: white; display: flex; align-items: center; gap: 8px;
        background: transparent;
    }
    .tooltip-btn:hover { background: var(--accent-main); color: black; font-weight: bold; }

    dialog {
        background: rgba(10, 10, 10, 0.95); 
        color: white; 
        border: 1px solid var(--accent-main);
        border-radius: 12px; 
        padding: 2rem; 
        max-width: 90vw; 
        width: 400px;
        backdrop-filter: blur(20px); 
        box-shadow: 0 0 50px rgba(0,0,0,0.8);
        /* Center the dialog */
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        margin: 0;
    }
    dialog::backdrop { 
        background: rgba(0, 0, 0, 0.6); 
        backdrop-filter: blur(4px); 
    }
    dialog[open] { 
        animation: dialog-in 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
    }
    @keyframes dialog-in { 
        from { 
            opacity: 0; 
            transform: translate(-50%, -50%) scale(0.9); 
        } 
        to { 
            opacity: 1; 
            transform: translate(-50%, -50%) scale(1); 
        } 
    }

    /* Theme Popover Animation */
    .theme-popover {
        animation: popover-bounce 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }
    
    @keyframes popover-bounce {
        from {
            opacity: 0;
            transform: translate(-50%, 15px);
        }
        to {
            opacity: 1;
            transform: translate(-50%, 0);
        }
    }
</style>
