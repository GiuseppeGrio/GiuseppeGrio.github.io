<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Giuseppe Grio - Musicista</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #1a1a1a;
            color: #f3f4f6;
        }
        .container {
            max-width: 1200px;
            margin: auto;
            padding: 1.5rem;
        }
        .section-title {
            position: relative;
            text-align: center;
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 2rem;
            color: #d1d5db;
        }
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -0.5rem;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background-color: #6366f1;
            border-radius: 9999px;
        }
        .card {
            background-color: #2a2a2a;
            border-radius: 1rem;
            padding: 2rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
            cursor: pointer;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px rgba(0, 0, 0, 0.2);
        }
        .nav-link {
            transition: color 0.3s ease-in-out, transform 0.3s ease-in-out;
        }
        .nav-link:hover {
            color: #6366f1;
            transform: scale(1.05);
        }
        .cta-button {
            background-color: #6366f1;
            color: #ffffff;
            font-weight: 700;
            padding: 0.75rem 2rem;
            border-radius: 9999px;
            transition: background-color 0.3s ease-in-out, transform 0.3s ease-in-out;
        }
        .cta-button:hover {
            background-color: #4f46e5;
            transform: scale(1.05);
        }
        .grid-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
        }
        .grid-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 0.75rem;
            transition: transform 0.3s ease-in-out;
        }
        .grid-item:hover img {
            transform: scale(1.05);
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-100">

    <!-- Navbar -->
    <header class="bg-gray-800 bg-opacity-80 backdrop-filter backdrop-blur-lg sticky top-0 z-50 shadow-lg">
        <nav class="container flex justify-between items-center py-4">
            <a href="#" class="text-3xl font-bold text-gray-50">Giuseppe Grio</a>
            <div class="space-x-8 hidden md:flex">
                <a href="#biografia" class="nav-link text-lg text-gray-300">Biografia</a>
                <a href="#galleria" class="nav-link text-lg text-gray-300">Galleria</a>
                <a href="#eventi" class="nav-link text-lg text-gray-300">Eventi</a>
                <a href="#contatti" class="nav-link text-lg text-gray-300">Contatti</a>
            </div>
            <div class="md:hidden">
                <button id="menu-button" class="text-gray-300 focus:outline-none">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </nav>
        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-gray-800 bg-opacity-90 backdrop-filter backdrop-blur-lg px-6 py-4">
            <a href="#biografia" class="block py-2 text-lg text-gray-300">Biografia</a>
            <a href="#galleria" class="block py-2 text-lg text-gray-300">Galleria</a>
            <a href="#eventi" class="block py-2 text-lg text-gray-300">Eventi</a>
            <a href="#contatti" class="block py-2 text-lg text-gray-300">Contatti</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="hero" class="bg-cover bg-center h-screen flex items-center justify-center relative" style="background-image: url('https://placehold.co/1920x1080/1f2937/d1d5db?text=Giuseppe+Grio+Live')">
        <div class="absolute inset-0 bg-black opacity-60"></div>
        <div class="text-center relative z-10 px-4">
            <h1 class="text-5xl md:text-7xl font-bold text-white mb-4 animate-fadeInDown">Giuseppe Grio</h1>
            <p class="text-xl md:text-2xl text-gray-200 mb-8 animate-fadeInUp">Musicista, Compositore, Artista</p>
            <a href="#eventi" class="cta-button text-lg animate-zoomIn">Prossimi Eventi</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="biografia" class="py-20 bg-gray-900">
        <div class="container">
            <h2 class="section-title">Biografia</h2>
            <div class="card p-8 flex flex-col md:flex-row items-center space-y-8 md:space-y-0 md:space-x-12">
                <div class="md:w-1/3 w-full">
                    <img src="https://placehold.co/400x400/374151/d1d5db?text=Giuseppe+Grio" alt="Giuseppe Grio" class="rounded-full shadow-lg w-full h-auto object-cover border-4 border-indigo-500">
                </div>
                <div class="md:w-2/3 w-full">
                    <h3 class="text-3xl font-bold mb-4 text-indigo-400">La mia storia</h3>
                    <p class="text-lg leading-relaxed text-gray-300">
                        Giuseppe Grio è un talentuoso musicista e compositore, la cui passione per la musica lo ha portato a esplorare una vasta gamma di generi, dal jazz al pop, dalla musica classica all'elettronica, dal pene alla vagina. Cresciuto in una famiglia di pqzzi, Giuseppe ha iniziato a suonare il pianoforte all'età di 16 anni, per poi dedicarsi a diversi strumenti e alla composizione. Il suo stile unico e la sua abilità nel fondere suoni e melodie lo rendono un artista eclettico e apprezzato. Attualmente continua la sua formazione musicale nella prestigiosa accademia "La Casa dei Froci", dove ha conseguito il dottorato come "Ricchionazzo" con 110 e gode e succhiotto alla vagina.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="galleria" class="py-20 bg-gray-800">
        <div class="container">
            <h2 class="section-title">Galleria</h2>
            <div class="grid-gallery">
                <!-- Gallery Item 1 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=Giuseppe+Live" alt="Giuseppe Grio Live 1">
                </div>
                <!-- Gallery Item 2 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=In+Studio" alt="Giuseppe Grio in studio">
                </div>
                <!-- Gallery Item 3 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=Concerto+1" alt="Concerto di Giuseppe Grio">
                </div>
                <!-- Gallery Item 4 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=Concerto+2" alt="Concerto di Giuseppe Grio">
                </div>
                <!-- Gallery Item 5 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=Concerto+3" alt="Concerto di Giuseppe Grio">
                </div>
                <!-- Gallery Item 6 -->
                <div class="grid-item card">
                    <img src="https://placehold.co/500x350/252525/e5e7eb?text=Concerto+4" alt="Concerto di Giuseppe Grio">
                </div>
            </div>
        </div>
    </section>

    <!-- Events Section -->
    <section id="eventi" class="py-20 bg-gray-900">
        <div class="container">
            <h2 class="section-title">Prossimi Eventi</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Event 1 -->
                <div class="card p-6">
                    <h3 class="text-2xl font-bold mb-2 text-indigo-400">Concerto acustico</h3>
                    <p class="text-gray-300">Data: 15 Ottobre 2025</p>
                    <p class="text-gray-300">Luogo: La casa dei Froci, Roma</p>
                    <p class="text-gray-400 mt-4">Un'intima serata con i brani più celebri di Giuseppe Grio in una versione acustica unica.</p>
                </div>
                <!-- Event 2 -->
                <div class="card p-6">
                    <h3 class="text-2xl font-bold mb-2 text-indigo-400">Tour estivo</h3>
                    <p class="text-gray-300">Data: Luglio/Agosto 2026</p>
                    <p class="text-gray-300">Luogo: Varie città italiane</p>
                    <p class="text-gray-400 mt-4">Giuseppe Grio porterà la sua musica e il suo pene in giro per l'Italia con un tour estivo imperdibile.</p>
                </div>
                <!-- Event 3 -->
                <div class="card p-6">
                    <h3 class="text-2xl font-bold mb-2 text-indigo-400">Workshop di composizione</h3>
                    <p class="text-gray-300">Data: 20 Novembre 2025</p>
                    <p class="text-gray-300">Luogo: Online (piattaforma Jamulus)</p>
                    <p class="text-gray-400 mt-4">Un'opportunità per imparare le tecniche di composizione direttamente da Giuseppe. Possibili uscite di uccello in cam.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contatti" class="py-20 bg-gray-800">
        <div class="container text-center">
            <h2 class="section-title">Contatti</h2>
            <div class="card p-8 inline-block">
                <p class="text-lg md:text-xl text-gray-300 mb-4">Per prenotazioni, collaborazioni o informazioni, contattami:</p>
                <p class="text-xl md:text-2xl font-bold text-indigo-400">info@giuseppegrio.it</p>
            </div>
            <div class="flex justify-center space-x-6 mt-8">
                <a href="#" class="text-gray-400 hover:text-indigo-400 transition-colors">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                        <path fill-rule="evenodd" d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.505 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd" />
                    </svg>
                </a>
                <a href="#" class="text-gray-400 hover:text-indigo-400 transition-colors">
                    <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                        <path d="M12 2C6.477 2 2 6.477 2 12c0 4.418 2.863 8.167 6.84 9.53a.75.75 0 0 0 1.06-.885l-.55-2.614c-.16-.763-.44-1.6-.8-2.26a.75.75 0 0 0-1.07-.638l-.66.5a.75.75 0 0 1-.786-.184l-1.428-1.5c-.32-.34-.14-1.03.35-1.28l1.3-.35a.75.75 0 0 0 .58-.45l.44-1.46a.75.75 0 0 1 1.25-.13l.87.87a.75.75 0 0 0 .53.22h.93a.75.75 0 0 0 .75-.75V8.5c0-.41-.34-.75-.75-.75h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25a.75.75 0 0 0 .75.75h.93a.75.75 0 0 0 .75-.75V8.5a.75.75 0 0 0-.75-.75h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25a.75.75 0 0 0 .75.75h.93a.75.75 0 0 0 .75-.75V8.5a.75.75 0 0 0-.75-.75h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.25-.53l-.87-.87a.75.75 0 0 0-.53-.22h-.93a.75.75 0 0 0-.75.75v3.25c0 .32.26.58.58.58h1.25a.75.75 0 0 0 .75-.75V9a.75.75 0 0 0-1.2
