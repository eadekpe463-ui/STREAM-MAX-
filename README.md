# STREAM-MAX-
Website 
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StreamMax | Unlimited Entertainment, One Low Price</title>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Montserrat:wght@500;700;800;900&display=swap" rel="stylesheet">
    
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- PayPal payments go to: reverend371@gmail.com — Replace YOUR_CLIENT_ID with your PayPal app Client ID from developer.paypal.com -->
    <script src="https://www.paypal.com/sdk/js?client-id=YOUR_CLIENT_ID&currency=USD"></script>

    <!-- Tailwind Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            red: '#E50914',
                            darkRed: '#b20710',
                            black: '#141414',
                            dark: '#0f0f0f',
                            gold: '#f5c518'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        heading: ['Montserrat', 'sans-serif'],
                    },
                    backgroundImage: {
                        'hero-pattern': "url('https://placehold.co/1920x1080/141414/333333?text=Cinematic+Movie+Collage+Background')",
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #141414;
            color: #ffffff;
            overflow-x: hidden;
        }

        /* Hide Scrollbar for Horizontal Scroll */
        .hide-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .hide-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Accordion transition */
        .faq-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-out, padding 0.3s ease;
        }
        .faq-content.open {
            max-height: 500px;
        }

        /* Glowing text effect */
        .text-glow {
            text-shadow: 0 0 15px rgba(229, 9, 20, 0.6);
        }

        /* Custom Scrollbar for the main page */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #141414; 
        }
        ::-webkit-scrollbar-thumb {
            background: #333; 
            border-radius: 5px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E50914; 
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-brand-red selection:text-white">

    <!-- Sticky Navigation Bar -->
    <nav id="navbar" class="fixed w-full z-50 transition-all duration-300 py-4 px-6 lg:px-12 flex justify-between items-center bg-gradient-to-b from-black/90 to-transparent">
        <div class="flex items-center gap-8">
            <a href="#" class="text-3xl font-heading font-black text-brand-red tracking-tighter">STREAM<span class="text-white">MAX</span></a>
            
            <!-- Desktop Links -->
            <div class="hidden md:flex gap-6 text-sm font-medium text-gray-300">
                <a href="#home" class="hover:text-white transition-colors">Home</a>
                <a href="#browse" class="hover:text-white transition-colors">Browse</a>
                <a href="#pricing" class="hover:text-white transition-colors">Plans</a>
                <a href="#contact" class="hover:text-white transition-colors">Contact</a>
            </div>
        </div>

        <div class="flex items-center gap-4">
            <button class="hidden md:block text-sm font-medium text-gray-300 hover:text-white transition-colors">Log In</button>
            <a href="#pricing" class="bg-brand-red hover:bg-brand-darkRed text-white px-5 py-2 rounded-md font-semibold transition-all shadow-lg shadow-brand-red/30 hover:scale-105 transform">
                Start Watching
            </a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="relative h-screen flex items-center justify-center min-h-[600px]">
        <!-- Background Image with Overlay -->
        <div class="absolute inset-0 w-full h-full bg-hero-pattern bg-cover bg-center bg-no-repeat"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-brand-black via-brand-black/70 to-brand-black/30"></div>
        <div class="absolute inset-0 bg-gradient-to-r from-brand-black via-transparent to-transparent opacity-80"></div>

        <div class="relative z-10 text-center px-4 max-w-4xl mx-auto mt-16">
            <!-- Trust Badge / Urgency -->
            <div class="inline-flex items-center gap-2 bg-white/10 border border-white/20 backdrop-blur-md rounded-full px-4 py-1.5 mb-6 animate-pulse">
                <span class="w-2 h-2 rounded-full bg-green-500"></span>
                <span class="text-sm font-medium tracking-wide uppercase">First 7 Days Free!</span>
            </div>

            <h1 class="text-5xl md:text-7xl font-heading font-black leading-tight mb-6 text-glow">
                Unlimited Entertainment, <br/> <span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-red to-red-400">One Low Price.</span>
            </h1>
            
            <p class="text-lg md:text-2xl text-gray-300 mb-10 font-light max-w-2xl mx-auto">
                Stream thousands of exclusive movies, hit TV shows, and award-winning originals on any device. Cancel anytime.
            </p>

            <form class="flex flex-col sm:flex-row gap-3 justify-center items-center max-w-xl mx-auto" onsubmit="event.preventDefault(); window.location.hash='#pricing';">
                <input type="email" placeholder="Email address" required class="w-full sm:w-auto flex-1 px-6 py-4 rounded-md bg-brand-dark/80 border border-gray-600 focus:border-brand-red focus:ring-1 focus:ring-brand-red text-white placeholder-gray-400 outline-none transition-all">
                <button type="submit" class="w-full sm:w-auto bg-brand-red hover:bg-brand-darkRed text-white px-8 py-4 rounded-md font-bold text-lg flex items-center justify-center gap-2 transition-colors whitespace-nowrap shadow-xl shadow-brand-red/20 hover:-translate-y-1 transform">
                    Get Started Free <i class="fas fa-chevron-right text-sm"></i>
                </button>
            </form>
            
            <p class="mt-4 text-sm text-gray-400">Ready to watch? Enter your email to create or restart your membership.</p>
        </div>
    </section>

    <!-- Featured Content -->
    <section id="browse" class="py-16 bg-brand-black overflow-hidden relative z-20 -mt-10">
        <div class="px-6 lg:px-12 mb-6 flex justify-between items-end">
            <div>
                <h2 class="text-2xl md:text-3xl font-heading font-bold mb-1">Trending Now</h2>
                <p class="text-gray-400 text-sm">Our top picks for you this week.</p>
            </div>
            <div class="flex gap-2">
                <button id="scrollLeftBtn" class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center transition-colors"><i class="fas fa-chevron-left"></i></button>
                <button id="scrollRightBtn" class="w-10 h-10 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center transition-colors"><i class="fas fa-chevron-right"></i></button>
            </div>
        </div>

        <!-- Scrollable Container -->
        <div id="slider" class="flex gap-4 overflow-x-auto hide-scrollbar px-6 lg:px-12 pb-8 snap-x snap-mandatory">
            <script>
                const genres = ['Sci-Fi Thriller', 'Action', 'Drama', 'Comedy', 'Horror', 'Documentary', 'Anime', 'Romance'];
                const titles = ['Neon Paradox', 'Bullet Train 2', 'The Last Echo', 'Office Chaos', 'Midnight House', 'Deep Ocean', 'Cyber Ninja', 'Summer Tears'];
                
                for(let i=0; i<8; i++) {
                    document.write(`
                        <div class="flex-none w-[280px] sm:w-[320px] aspect-[16/9] relative group rounded-md overflow-hidden cursor-pointer snap-center shadow-lg bg-gray-900">
                            <img src="https://placehold.co/600x338/222222/555555?text=${titles[i].replace(' ', '+')}" alt="Movie" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110">
                            
                            <!-- Default Overlay -->
                            <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent p-4 flex flex-col justify-end transition-opacity duration-300">
                                <span class="text-xs font-bold text-brand-gold uppercase tracking-wider mb-1">${genres[i]}</span>
                                <h3 class="text-lg font-bold">${titles[i]}</h3>
                            </div>
                            
                            <!-- Hover Overlay -->
                            <div class="absolute inset-0 bg-black/80 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col items-center justify-center p-4 text-center">
                                <a href="#pricing" class="w-12 h-12 rounded-full bg-white text-black flex items-center justify-center text-xl mb-3 hover:bg-brand-red hover:text-white transition-colors transform group-hover:scale-110 duration-300">
                                    <i class="fas fa-play ml-1"></i>
                                </a>
                                <h3 class="font-bold text-lg mb-1">${titles[i]}</h3>
                                <p class="text-xs text-gray-300 line-clamp-2 mb-3">Experience the ultimate cinematic journey exclusively on StreamMax.</p>
                                <a href="#pricing" class="text-xs font-semibold text-brand-red border border-brand-red px-3 py-1 rounded hover:bg-brand-red hover:text-white transition-colors">Watch Now</a>
                            </div>
                        </div>
                    `);
                }
            </script>
        </div>
    </section>

    <!-- Subscription Plans -->
    <section id="pricing" class="py-20 px-6 lg:px-12 bg-brand-dark">
        <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-heading font-bold mb-4">Choose the Plan That's Right for You</h2>
            <p class="text-gray-400">Downgrade or upgrade at any time. No hidden fees, ever.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 max-w-6xl mx-auto items-center">
            
            <!-- Basic Plan -->
            <div class="bg-brand-black border border-gray-800 rounded-xl p-8 hover:border-gray-600 transition-all duration-300 group">
                <h3 class="text-2xl font-heading font-bold mb-2">Basic</h3>
                <p class="text-gray-400 mb-6 text-sm">A great way to enjoy our library.</p>
                <div class="mb-6">
                    <span class="text-4xl font-bold">$5.99</span><span class="text-gray-400">/mo</span>
                </div>
                <button onclick="openCheckout('Basic', '5.99')" class="w-full bg-white/10 group-hover:bg-brand-red text-white font-semibold py-3 rounded-md transition-colors mb-8 border border-white/10 group-hover:border-brand-red">
                    Subscribe Now
                </button>
                <ul class="space-y-4 text-sm text-gray-300">
                    <li class="flex items-center gap-3"><i class="fas fa-check text-gray-500"></i> Video Quality: Good (SD)</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-gray-500"></i> Resolution: 480p</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-gray-500"></i> Screens at once: 1</li>
                    <li class="flex items-center gap-3 opacity-50"><i class="fas fa-times text-gray-600"></i> Ad-free viewing</li>
                </ul>
            </div>

            <!-- Standard Plan (Highlighted) -->
            <div class="relative bg-gradient-to-b from-brand-red/10 to-brand-black border-2 border-brand-red rounded-xl p-8 transform md:scale-105 shadow-2xl shadow-brand-red/10 z-10">
                <div class="absolute -top-4 left-1/2 -translate-x-1/2 bg-brand-red text-white text-xs font-bold px-4 py-1 rounded-full uppercase tracking-wider shadow-lg">
                    Most Popular
                </div>
                <h3 class="text-2xl font-heading font-bold mb-2 text-brand-red">Standard</h3>
                <p class="text-gray-400 mb-6 text-sm">Perfect for individuals and couples.</p>
                <div class="mb-6">
                    <span class="text-4xl font-bold text-white">$11.99</span><span class="text-gray-400">/mo</span>
                </div>
                <button onclick="openCheckout('Standard', '11.99')" class="w-full bg-brand-red hover:bg-brand-darkRed text-white font-bold py-3 rounded-md transition-colors mb-8 shadow-lg shadow-brand-red/30 transform hover:-translate-y-1">
                    Subscribe Now
                </button>
                <ul class="space-y-4 text-sm text-gray-200">
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-red"></i> Video Quality: Better (HD)</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-red"></i> Resolution: 1080p</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-red"></i> Screens at once: 2</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-red"></i> Ad-free viewing</li>
                </ul>
            </div>

            <!-- Premium Plan -->
            <div class="bg-brand-black border border-gray-800 rounded-xl p-8 hover:border-gray-600 transition-all duration-300 group">
                <h3 class="text-2xl font-heading font-bold mb-2">Premium</h3>
                <p class="text-gray-400 mb-6 text-sm">The ultimate cinematic experience.</p>
                <div class="mb-6">
                    <span class="text-4xl font-bold">$17.99</span><span class="text-gray-400">/mo</span>
                </div>
                <button onclick="openCheckout('Premium', '17.99')" class="w-full bg-white/10 group-hover:bg-brand-red text-white font-semibold py-3 rounded-md transition-colors mb-8 border border-white/10 group-hover:border-brand-red">
                    Subscribe Now
                </button>
                <ul class="space-y-4 text-sm text-gray-300">
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-gold"></i> Video Quality: Best (4K+HDR)</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-gold"></i> Resolution: 4K (Ultra HD)</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-gold"></i> Screens at once: 4</li>
                    <li class="flex items-center gap-3"><i class="fas fa-check text-brand-gold"></i> Ad-free viewing</li>
                </ul>
            </div>

        </div>
        
        <!-- Trust Signals -->
        <div class="mt-12 flex flex-wrap justify-center items-center gap-6 text-gray-500 text-sm">
            <span class="flex items-center gap-2"><i class="fas fa-lock text-gray-400"></i> 256-bit Secure Checkout</span>
            <span class="flex items-center gap-2"><i class="fab fa-paypal text-xl text-blue-500"></i> PayPal Protected</span>
            <span class="flex items-center gap-2"><i class="fas fa-undo text-gray-400"></i> 7-Day Money-Back Guarantee</span>
        </div>
    </section>

    <!-- Why Choose Us -->
    <section class="py-20 px-6 lg:px-12 bg-brand-black border-y border-gray-900">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-3xl font-heading font-bold text-center mb-16">More Reasons to Join</h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="bg-brand-dark p-8 rounded-xl border border-gray-800 text-center hover:-translate-y-2 transition-transform duration-300">
                    <div class="w-16 h-16 bg-gradient-to-br from-brand-red to-orange-500 rounded-full flex items-center justify-center text-2xl mb-6 mx-auto shadow-lg shadow-brand-red/20">
                        <i class="fas fa-film text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Unlimited Content</h3>
                    <p class="text-gray-400 text-sm">Enjoy an ever-growing library of movies, shows, and exclusive originals.</p>
                </div>
                
                <div class="bg-brand-dark p-8 rounded-xl border border-gray-800 text-center hover:-translate-y-2 transition-transform duration-300">
                    <div class="w-16 h-16 bg-gradient-to-br from-brand-red to-orange-500 rounded-full flex items-center justify-center text-2xl mb-6 mx-auto shadow-lg shadow-brand-red/20">
                        <i class="fas fa-ban text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">No Ads on Premium</h3>
                    <p class="text-gray-400 text-sm">Watch everything completely ad-free on our Standard and Premium tiers.</p>
                </div>

                <div class="bg-brand-dark p-8 rounded-xl border border-gray-800 text-center hover:-translate-y-2 transition-transform duration-300">
                    <div class="w-16 h-16 bg-gradient-to-br from-brand-red to-orange-500 rounded-full flex items-center justify-center text-2xl mb-6 mx-auto shadow-lg shadow-brand-red/20">
                        <i class="fas fa-calendar-times text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Cancel Anytime</h3>
                    <p class="text-gray-400 text-sm">No lock-in contracts. You can easily cancel your membership online with one click.</p>
                </div>

                <div class="bg-brand-dark p-8 rounded-xl border border-gray-800 text-center hover:-translate-y-2 transition-transform duration-300">
                    <div class="w-16 h-16 bg-gradient-to-br from-brand-red to-orange-500 rounded-full flex items-center justify-center text-2xl mb-6 mx-auto shadow-lg shadow-brand-red/20">
                        <i class="fas fa-laptop-house text-white"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-3">Multi-Device Support</h3>
                    <p class="text-gray-400 text-sm">Stream on your Smart TV, PlayStation, Xbox, Chromecast, Apple TV, PC, and Mobile.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-20 px-6 lg:px-12 bg-brand-dark">
        <div class="max-w-6xl mx-auto">
            <h2 class="text-3xl font-heading font-bold text-center mb-16">Trusted by 10,000+ Entertainment Lovers</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="bg-brand-black p-8 rounded-xl border border-gray-800 relative hover:border-gray-600 transition-colors">
                    <i class="fas fa-quote-left text-4xl text-gray-800 absolute top-4 left-4"></i>
                    <div class="flex text-brand-gold mb-4 relative z-10 mt-2">
                        <i class="fas fa-
