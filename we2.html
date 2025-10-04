<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DoubtSolve - Student Dashboard</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Custom configuration for dark theme and font -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-dark': '#0a0a0a', // Deep black for background
                        'secondary-dark': '#1f2937', // Slightly lighter dark for cards
                        'accent-indigo': {
                            400: '#818cf8',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                        },
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        /* Ensures the header stays on top */
        .fixed-header {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(5px); /* Subtle blur effect on scroll */
        }
        /* Style for the main action button */
        .ask-cta {
            transition: all 0.2s;
        }
        .ask-cta:hover {
            transform: scale(1.02);
            box-shadow: 0 10px 20px rgba(99, 102, 241, 0.4);
        }
    </style>
</head>
<body class="bg-primary-dark text-white font-sans min-h-screen pt-20">

    <!-- 1. HEADER (Fixed Navigation Bar) -->
    <nav class="fixed-header w-full bg-primary-dark/95 z-50 top-0 left-0 border-b border-gray-700/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                
                <!-- Logo -->
                <div class="flex-shrink-0">
                    <h1 class="text-2xl font-bold tracking-tight">
                        <span class="text-white">Doubt</span><span class="text-accent-indigo-500">Solve</span>
                    </h1>
                </div>

                <!-- Search Bar (Primary Tool) -->
                <div class="flex-1 max-w-xl mx-4 hidden md:block">
                    <label for="search" class="sr-only">Search Doubts</label>
                    <div class="relative">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <svg class="h-5 w-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
                        </div>
                        <input id="search" name="search" class="block w-full py-2 pl-10 pr-4 text-sm rounded-lg bg-gray-800 border border-gray-700 focus:border-accent-indigo-500 focus:ring-accent-indigo-500 text-gray-100 placeholder-gray-400" placeholder="Search for doubts, topics, or course codes (e.g., MATH101)">
                    </div>
                </div>

                <!-- User Actions (Ask Button, Navigation Dropdown, Notifications, Profile) -->
                <div class="flex items-center space-x-3 sm:space-x-4">
                    
                    <!-- 1. Ask Doubt Button (Highly visible CTA) -->
                    <button class="ask-cta flex items-center space-x-1 px-3 py-2 text-sm font-bold rounded-lg bg-accent-indigo-600 hover:bg-accent-indigo-700 transition shadow-lg shadow-accent-indigo-600/30">
                        <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                        <span class="hidden sm:inline">Ask Doubt</span>
                        <span class="sm:hidden">Ask</span>
                    </button>

                    <!-- 2. Navigation Dropdown -->
                    <div class="relative inline-block text-left">
                        <button id="menu-button" onclick="toggleDropdown()" class="inline-flex justify-center w-full rounded-lg px-2 sm:px-4 py-2 text-sm font-medium text-gray-300 bg-gray-800 hover:bg-gray-700 transition focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-offset-primary-dark focus:ring-accent-indigo-500">
                            <span class="hidden sm:inline">Navigation</span>
                            <svg class="h-5 w-5 sm:-mr-1 sm:ml-2" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" /></svg>
                        </button>

                        <div id="nav-dropdown" class="origin-top-right absolute right-0 mt-2 w-56 rounded-md shadow-2xl bg-gray-800 ring-1 ring-white/10 hidden" role="menu" aria-orientation="vertical" aria-labelledby="menu-button">
                            <div class="py-1" role="none">
                                <!-- Popular Doubts -->
                                <a href="#" class="flex items-center space-x-3 px-4 py-2 text-sm text-yellow-400 hover:bg-gray-700/70" role="menuitem">
                                    <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                                    <span>Popular Doubts</span>
                                </a>
                                <!-- My Doubts -->
                                <a href="#" class="flex items-center space-x-3 px-4 py-2 text-sm text-accent-indigo-400 hover:bg-gray-700/70" role="menuitem">
                                    <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 15l7-7 7 7"></path></svg>
                                    <span>My Doubts (Unresolved)</span>
                                </a>
                                <div class="border-t border-gray-700 my-1"></div>
                                <!-- My Courses -->
                                <a href="#" class="flex items-center space-x-3 px-4 py-2 text-sm text-red-400 hover:bg-gray-700/70" role="menuitem">
                                    <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M7 15h10M3 15h18v-5H3v5z"></path></svg>
                                    <span>My Courses</span>
                                </a>
                                <!-- Resolved Doubts -->
                                <a href="#" class="flex items-center space-x-3 px-4 py-2 text-sm text-green-400 hover:bg-gray-700/70" role="menuitem">
                                    <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.108a12.025 12.025 0 013.116 8.356c0 6.627-5.373 12-12 12s-12-5.373-12-12c0-3.053 1.157-5.83 3.116-8.356M20 12l-1.42 1.42"></path></svg>
                                    <span>Resolved Doubts</span>
                                </a>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Notification Bell -->
                    <button class="p-2 rounded-full text-gray-400 hover:text-white hover:bg-gray-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-offset-primary-dark focus:ring-accent-indigo-500">
                        <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v2a3 3 0 11-6 0v-2m6 0H9"></path></svg>
                    </button>
                    <!-- Profile Placeholder -->
                    <div class="relative">
                        <button class="flex items-center space-x-2 p-1 rounded-full text-sm bg-accent-indigo-500 hover:bg-accent-indigo-600 transition">
                            <img class="h-8 w-8 rounded-full object-cover" src="https://placehold.co/100x100/4f46e5/ffffff?text=U" alt="User Profile">
                            <span class="hidden sm:inline text-white font-medium pr-2">Student Name</span>
                        </button>
                    </div>
                </div>
            </div>
            <!-- Search Bar visible on Mobile -->
             <div class="md:hidden py-2">
                <input class="block w-full py-2 pl-10 pr-4 text-sm rounded-lg bg-gray-800 border border-gray-700 focus:border-accent-indigo-500 focus:ring-accent-indigo-500 text-gray-100 placeholder-gray-400" placeholder="Search doubts or topics...">
             </div>
        </div>
    </nav>

    <!-- 2. MAIN DASHBOARD CONTENT (Now Full Width) -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-4">
        <div class="grid grid-cols-1"> <!-- Removed the 12-column grid and sidebar -->

            <!-- Main Doubt Feed (Full Width) -->
            <div class="w-full">
                <h2 class="text-3xl font-bold mb-6 text-gray-100">Latest Activity Feed</h2>

                <!-- Placeholder Doubt Card 1 -->
                <div class="mb-4 p-6 bg-secondary-dark rounded-xl border border-gray-700/50 hover:border-accent-indigo-500 transition duration-200">
                    <div class="flex justify-between items-start mb-3">
                        <span class="text-sm font-medium text-accent-indigo-400 bg-gray-800 px-3 py-1 rounded-full">CS201 - Data Structures</span>
                        <div class="flex items-center text-gray-400 text-sm space-x-4">
                            <span title="Answers">
                                4 Answers
                            </span>
                            <span class="flex items-center space-x-1" title="Views">
                                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.477 0 8.268 2.943 9.542 7-1.274 4.057-5.065 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                                98 Views
                            </span>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold mb-2 text-gray-50">
                        What is the difference between a HashMap and a TreeMap in Java?
                    </h3>
                    <p class="text-gray-400 text-sm line-clamp-2 mb-3">
                        I'm struggling to understand when I should choose one over the other for my assignment. Does it affect performance significantly?
                    </p>
                    <a href="#" class="text-accent-indigo-400 hover:text-accent-indigo-500 text-sm font-medium">View Discussion &rarr;</a>
                </div>

                <!-- Placeholder Doubt Card 2 -->
                <div class="mb-4 p-6 bg-secondary-dark rounded-xl border border-gray-700/50 hover:border-accent-indigo-500 transition duration-200">
                    <div class="flex justify-between items-start mb-3">
                        <span class="text-sm font-medium text-accent-indigo-400 bg-gray-800 px-3 py-1 rounded-full">PHYS102 - Electromagnetism</span>
                        <div class="flex items-center text-gray-400 text-sm space-x-4">
                            <span title="Answers" class="text-green-400 font-semibold">
                                Resolved (1 Verified)
                            </span>
                            <span class="flex items-center space-x-1" title="Views">
                                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.477 0 8.268 2.943 9.542 7-1.274 4.057-5.065 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                                210 Views
                            </span>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold mb-2 text-gray-50">
                        Deriving the boundary conditions for the Electric Field at a conductor surface.
                    </h3>
                    <p class="text-gray-400 text-sm line-clamp-2 mb-3">
                        I keep getting stuck when applying Gauss's Law to the cylindrical pillbox. Can someone show the correct setup?
                    </p>
                    <a href="#" class="text-accent-indigo-400 hover:text-accent-indigo-500 text-sm font-medium">View Discussion &rarr;</a>
                </div>

                <!-- Placeholder Doubt Card 3 -->
                <div class="mb-4 p-6 bg-secondary-dark rounded-xl border border-gray-700/50 hover:border-accent-indigo-500 transition duration-200">
                    <div class="flex justify-between items-start mb-3">
                        <span class="text-sm font-medium text-accent-indigo-400 bg-gray-800 px-3 py-1 rounded-full">HIST305 - Modern Europe</span>
                        <div class="flex items-center text-gray-400 text-sm space-x-4">
                            <span title="Answers">
                                7 Answers
                            </span>
                            <span class="flex items-center space-x-1" title="Views">
                                <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.477 0 8.268 2.943 9.542 7-1.274 4.057-5.065 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path></svg>
                                145 Views
                            </span>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold mb-2 text-gray-50">
                        Key differences between Fascism and Nazism for the upcoming essay.
                    </h3>
                    <p class="text-gray-400 text-sm line-clamp-2 mb-3">
                        My professor emphasized conceptual differences beyond just the historical context of Germany and Italy.
                    </p>
                    <a href="#" class="text-accent-indigo-400 hover:text-accent-indigo-500 text-sm font-medium">View Discussion &rarr;</a>
                </div>

                <!-- More doubts would be loaded here... -->
                <div class="text-center mt-8">
                    <button class="px-6 py-2 text-sm font-semibold rounded-full bg-gray-700 text-gray-300 hover:bg-gray-600 transition">Load More Doubts</button>
                </div>
                
            </div>
            
        </div>
    </div>

    <!-- JavaScript for Dropdown Toggle -->
    <script>
        // Function to toggle the dropdown menu visibility
        function toggleDropdown() {
            const dropdown = document.getElementById('nav-dropdown');
            dropdown.classList.toggle('hidden');
        }

        // Close the dropdown if the user clicks anywhere outside of it
        window.onclick = function(event) {
            const menuButton = document.getElementById('menu-button');
            if (menuButton && !menuButton.contains(event.target)) {
                const dropdown = document.getElementById('nav-dropdown');
                if (dropdown && !dropdown.classList.contains('hidden')) {
                    dropdown.classList.add('hidden');
                }
            }
        }
    </script>
    
</body>
</html>
