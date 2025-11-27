<script>
    // Reactive state using Svelte 5 runes
    let isLogin = $state(true);
    let loaderDisplay = $state('flex');

    // DOM references
    let loginForm;
    let signupForm;
    let toggleText;
    let formTitle;
    let formDesc;
    let container;
    let loader;

    // Track if entrance animation has run
    let hasAnimated = false;

    // Toggle between login and signup forms
    function toggleMode() {
        const tl = gsap.timeline();
        
        // Fade out forms
        tl.to([loginForm, signupForm], {
            opacity: 0,
            x: -10,
            duration: 0.2,
            onComplete: () => {
                isLogin = !isLogin;
                if (isLogin) {
                    loginForm.classList.remove('hidden');
                    signupForm.classList.add('hidden');
                    toggleText.innerHTML = "Don't have an account? <span class='text-[#D9FF00] font-bold ml-1'>Join Waitlist</span>";
                    formTitle.textContent = "Welcome Back";
                    formDesc.textContent = "Enter your credentials to access your dashboard.";
                } else {
                    signupForm.classList.remove('hidden');
                    loginForm.classList.add('hidden');
                    toggleText.innerHTML = "Already have an account? <span class='text-[#D9FF00] font-bold ml-1'>Sign In</span>";
                    formTitle.textContent = "Create Account";
                    formDesc.textContent = "Join the network to start tracking products.";
                }
            }
        })
        // Fade in new form
        .fromTo([loginForm, signupForm], 
            { opacity: 0, x: 10 },
            { opacity: 1, x: 0, duration: 0.2 }
        );
    }

    // Entrance animation on mount
    $effect(() => {
        if (typeof window !== 'undefined' && loader && container && !hasAnimated) {
            hasAnimated = true;
            const tl = gsap.timeline();

            // Hide Loader
            tl.to(loader, {
                opacity: 0,
                duration: 0.5,
                onComplete: () => { 
                    loaderDisplay = 'none';
                }
            })
            // Reveal Card
            .to(container, {
                opacity: 1,
                y: 0,
                scale: 1,
                duration: 0.8,
                ease: "power3.out",
                startAt: { y: 20, scale: 0.98 }
            });
        }
    });
</script>

<svelte:head>
    <title>SHOPLOX | Sign In</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Unbounded:wght@200;300;400;500;600;700;900&display=swap" rel="stylesheet">
    
    <!-- GSAP -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
</svelte:head>

<div class="grid-bg"></div>

<!-- Loader -->
<div class="loader-overlay" bind:this={loader} style="display: {loaderDisplay};">
    <div class="flex flex-col items-center">
        <div class="display-font text-2xl text-white mb-4 tracking-tight font-bold">SHOPLOX</div>
        <div class="w-12 h-12 border-2 border-white/10 border-t-[#D9FF00] rounded-full animate-spin"></div>
    </div>
</div>

<!-- Main Auth Card -->
<!-- Removed fixed height on desktop, replaced with min-h to allow growth -->
<div class="w-full max-w-5xl md:min-h-[650px] bg-[#0a0a0a] border border-white/10 flex flex-col md:flex-row relative overflow-hidden shadow-2xl rounded-lg opacity-0 my-8 md:my-0" bind:this={container}>
    
    <!-- Left Side: Abstract Pattern & Stats (Hidden on Mobile) -->
    <div class="hidden md:flex w-1/2 relative flex-col justify-between p-12 border-r border-white/10 overflow-hidden auth-pattern-bg">
        <!-- Geometric Decoration -->
        <div class="mesh-overlay"></div>
        
        <!-- Top Deco -->
        <div class="relative z-10 pt-4">
            <div class="w-12 h-12 border border-white/20 rounded-full flex items-center justify-center mb-6">
                <div class="w-2 h-2 bg-[#D9FF00]"></div>
            </div>
        </div>

        <div class="relative z-10">
            <h2 class="text-4xl lg:text-5xl font-bold text-white display-font leading-tight mb-4">
                Shopping,<br><span class="text-[#D9FF00]">Elevated.</span>
            </h2>
            <p class="text-white/60 text-sm leading-relaxed max-w-sm">
                Access the autonomous intelligence network that finds the unfindable and negotiates the best price for you.
            </p>
        </div>
        
        <!-- Stats Row -->
        <div class="relative z-10 mt-8 flex gap-12 border-t border-white/10 pt-8">
            <div>
                <div class="text-2xl font-light font-mono text-white mb-1">4.2M+</div>
                <div class="text-[10px] uppercase tracking-widest text-white/40 font-bold">Products Tracked</div>
            </div>
            <div>
                <div class="text-2xl font-light font-mono text-white mb-1">$82M</div>
                <div class="text-[10px] uppercase tracking-widest text-white/40 font-bold">User Savings</div>
            </div>
        </div>
    </div>

    <!-- Right Side: Clean Form -->
    <!-- Added flex-grow to ensure it fills height, and proper padding -->
    <div class="w-full md:w-1/2 p-8 md:p-12 lg:p-16 flex flex-col justify-center bg-[#0a0a0a] relative z-10 flex-grow">
        
        <!-- Mobile Header Logo (Visible only on mobile inside card) -->
        <div class="md:hidden mb-8 flex items-center gap-2">
            <div class="w-4 h-4 bg-[#D9FF00] rounded-full"></div>
            <span class="text-lg font-bold display-font text-white">SHOPLOX</span>
        </div>

        <!-- Dynamic Content Container -->
        <div class="relative w-full">
            <div class="mb-8">
                <h1 class="text-2xl md:text-3xl font-bold text-white display-font mb-2" bind:this={formTitle}>Welcome Back</h1>
                <p class="text-sm text-white/40" bind:this={formDesc}>Enter your credentials to access your dashboard.</p>
            </div>

            <!-- Login Form -->
            <form bind:this={loginForm} class="space-y-5">
                <div>
                    <label class="input-label">Email Address</label>
                    <input type="email" class="auth-input" placeholder="name@example.com" required>
                </div>
                <div>
                    <label class="input-label">Password</label>
                    <input type="password" class="auth-input" placeholder="••••••••" required>
                </div>
                
                <div class="flex justify-between items-center text-sm text-white/50 pt-2 flex-wrap gap-2">
                    <label class="flex items-center gap-2 hover:text-white cursor-pointer select-none">
                        <input type="checkbox" class="accent-[#D9FF00] w-4 h-4 bg-transparent border-white/20 rounded">
                        Remember me
                    </label>
                    <a href="#" class="hover:text-[#D9FF00] transition-colors text-xs font-medium uppercase tracking-wide">Forgot Password?</a>
                </div>

                <button type="submit" class="primary-btn mt-4">
                    Sign In
                </button>
            </form>

            <!-- Sign Up Form (Hidden by default) -->
            <form bind:this={signupForm} class="space-y-5 hidden">
                <div>
                    <label class="input-label">Full Name</label>
                    <input type="text" class="auth-input" placeholder="Jane Doe" required>
                </div>
                <div>
                    <label class="input-label">Email Address</label>
                    <input type="email" class="auth-input" placeholder="name@example.com" required>
                </div>
                <div>
                    <label class="input-label">Create Password</label>
                    <input type="password" class="auth-input" placeholder="••••••••" required>
                </div>
                
                <button type="submit" class="primary-btn mt-4">
                    Create Account
                </button>
            </form>

            <!-- Divider -->
            <div class="relative my-8">
                <div class="absolute inset-0 flex items-center">
                    <div class="w-full border-t border-white/10"></div>
                </div>
                <div class="relative flex justify-center text-[10px] uppercase tracking-widest font-bold">
                    <span class="px-2 bg-[#0a0a0a] text-white/30">Or continue with</span>
                </div>
            </div>

            <!-- Social Auth -->
            <div class="grid grid-cols-2 gap-4">
                <button class="social-btn">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
                    GitHub
                </button>
                <button class="social-btn">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12.545,10.239v3.821h5.445c-0.712,2.315-2.647,3.972-5.445,3.972c-3.332,0-6.033-2.701-6.033-6.032s2.701-6.032,6.033-6.032c1.498,0,2.866,0.549,3.921,1.453l2.814-2.814C17.503,2.988,15.139,2,12.545,2C7.021,2,2.543,6.477,2.543,12s4.478,10,10.002,10c8.396,0,10.249-7.85,9.426-11.748L12.545,10.239z"/></svg>
                    Google
                </button>
            </div>

            <!-- Toggle Mode -->
            <div class="mt-8 text-center pb-4 md:pb-0">
                <button onclick={toggleMode} class="text-xs font-mono text-white/50 hover:text-[#D9FF00] transition-colors uppercase tracking-widest">
                    <span bind:this={toggleText}>Don't have an account? <span class="text-[#D9FF00] font-bold ml-1">Join Waitlist</span></span>
                </button>
            </div>
        </div>

    </div>
</div>

<style>
    :root {
        --bg-body: #050505;
        --bg-card: #0a0a0a;
        --text-primary: #ffffff;
        --text-secondary: rgba(255, 255, 255, 0.5);
        --border-color: rgba(255, 255, 255, 0.1);
        --accent-lime: #D9FF00;
        --grid-line: rgba(255, 255, 255, 0.04);
    }

    :global(body) {
        background-color: var(--bg-body);
        color: var(--text-primary);
        font-family: 'Space Grotesk', sans-serif;
        overflow-x: hidden; 
        overflow-y: auto;
        display: flex;
        align-items: center;
        justify-content: center;
        min-height: 100vh;
        position: relative;
        padding: 1rem;
    }

    @media (min-width: 768px) {
        :global(body) {
            padding: 1.5rem;
        }
    }

    :global(h1), :global(h2), :global(h3), .display-font {
        font-family: 'Unbounded', sans-serif;
    }

    /* Subtle Background Grid */
    .grid-bg {
        position: fixed;
        inset: 0;
        background-image: 
            linear-gradient(var(--grid-line) 1px, transparent 1px),
            linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
        background-size: 60px 60px;
        z-index: -2;
        pointer-events: none;
        opacity: 0.3;
    }

    /* Abstract Pattern for Left Panel */
    .auth-pattern-bg {
        background-color: #080808;
        background-image: 
            radial-gradient(circle at 0% 0%, rgba(217, 255, 0, 0.08) 0%, transparent 50%),
            radial-gradient(circle at 100% 100%, rgba(255, 255, 255, 0.03) 0%, transparent 50%);
        position: relative;
    }
    
    .mesh-overlay {
        position: absolute;
        inset: 0;
        background-image: radial-gradient(rgba(255, 255, 255, 0.1) 1px, transparent 1px);
        background-size: 30px 30px;
        opacity: 0.3;
    }

    /* Clean Input Styles */
    .auth-input {
        background: transparent;
        border: 1px solid var(--border-color);
        color: white;
        padding: 1rem 1.2rem;
        width: 100%;
        font-family: 'Space Grotesk', sans-serif;
        font-size: 0.95rem;
        border-radius: 4px;
        transition: all 0.2s ease;
    }
    .auth-input::placeholder {
        color: rgba(255, 255, 255, 0.2);
    }
    .auth-input:focus {
        outline: none;
        border-color: var(--accent-lime);
        background: rgba(255, 255, 255, 0.02);
        box-shadow: 0 0 0 4px rgba(217, 255, 0, 0.05); /* Added subtle focus ring */
    }
    
    .input-label {
        display: block;
        font-size: 0.75rem;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: var(--text-secondary);
        margin-bottom: 0.5rem;
        font-weight: 600;
    }

    /* Button Styles */
    .primary-btn {
        background: var(--accent-lime);
        color: black;
        font-weight: 700;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        padding: 1rem;
        width: 100%;
        transition: all 0.2s ease;
        border-radius: 4px;
        border: none;
    }
    .primary-btn:hover {
        transform: translateY(-1px);
        box-shadow: 0 4px 20px rgba(217, 255, 0, 0.2);
    }

    .social-btn {
        background: transparent;
        border: 1px solid var(--border-color);
        color: var(--text-primary);
        padding: 0.8rem;
        width: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 0.6rem;
        transition: all 0.2s;
        font-size: 0.85rem;
        border-radius: 4px;
        font-weight: 500;
    }
    .social-btn:hover {
        background: rgba(255,255,255,0.05);
        border-color: rgba(255,255,255,0.2);
    }

    /* Loader */
    .loader-overlay {
        position: fixed;
        inset: 0;
        background: var(--bg-body);
        z-index: 100;
        display: flex;
        justify-content: center;
        align-items: center;
        transition: opacity 0.5s ease-out;
    }

    /* Hidden class for form toggle */
    :global(.hidden) {
        display: none;
    }
</style>
