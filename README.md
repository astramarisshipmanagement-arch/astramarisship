<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AstraMaris Ship Management | Interactive Profile</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .chart-container {
            position: relative;
            margin: auto;
            height: 40vh;
            width: 100%;
            max-width: 450px;
            max-height: 450px;
        }
        .service-card {
            transition: all 0.3s ease-in-out;
        }
        .service-card.active {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
            border-color: #10b981; /* New Green Accent */
        }
        .service-details {
            display: none;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-in-out;
        }
        .service-details.open {
            display: block;
            max-height: 500px;
        }
        .nav-link {
            transition: color 0.2s;
        }
        .nav-link:hover {
            color: #10b981;
        }
        .brand-text-accent {
            color: #10b981; /* New Green from Logo */
        }
        .brand-bg-accent {
            background-color: #10b981;
        }
        .brand-border-accent {
            border-color: #10b981;
        }
        .brand-bg-primary {
             background-color: #0284c7; /* New Blue from Logo */
        }
        .brand-text-primary {
             color: #0284c7; /* New Blue from Logo */
        }
    </style>
</head>
<body class="text-slate-700">

    <!-- Header & Navigation -->
    <header class="bg-white/80 backdrop-blur-lg sticky top-0 z-50 shadow-sm">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <!-- SVG Logo inspired by uploaded image -->
                <svg width="40" height="40" viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <defs>
                        <linearGradient id="logoGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                            <stop offset="0%" style="stop-color:#10b981;stop-opacity:1" />
                            <stop offset="100%" style="stop-color:#0284c7;stop-opacity:1" />
                        </linearGradient>
                    </defs>
                    <!-- Group for common styles -->
                    <g stroke="url(#logoGradient)" stroke-width="9" stroke-linecap="round" stroke-linejoin="round">
                        <!-- Compass Star Path -->
                        <path d="M100,20 L115,85 L180,100 L115,115 L100,180 L85,115 L20,100 L85,85 Z" />
                        <!-- Outer Circle -->
                        <circle cx="100" cy="100" r="80" />
                        <!-- Waves overlayed on top -->
                        <path d="M30,120 C 50,50 120,60 145,100" />
                        <path d="M170,80 C 150,150 80,140 55,100" />
                    </g>
                </svg>
                <span class="text-2xl font-bold brand-text-primary">AstraMaris</span>
            </div>
            <div class="hidden md:flex space-x-8">
                <a href="#dashboard" class="nav-link font-medium">Dashboard</a>
                <a href="#services" class="nav-link font-medium">Services</a>
                <a href="#expertise" class="nav-link font-medium">Expertise</a>
                <a href="#contact" class="nav-link font-medium">Contact</a>
            </div>
            <div class="md:hidden">
                <button id="mobile-menu-button" class="text-slate-800 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </nav>
        <div id="mobile-menu" class="hidden md:hidden">
            <a href="#dashboard" class="block py-2 px-6 text-sm hover:bg-slate-100">Dashboard</a>
            <a href="#services" class="block py-2 px-6 text-sm hover:bg-slate-100">Services</a>
            <a href="#expertise" class="block py-2 px-6 text-sm hover:bg-slate-100">Expertise</a>
            <a href="#contact" class="block py-2 px-6 text-sm hover:bg-slate-100">Contact</a>
        </div>
    </header>

    <main>
        <!-- Hero Section -->
        <section class="bg-white pt-16 pb-20">
            <div class="container mx-auto px-6 text-center">
                 <h1 class="text-4xl md:text-6xl font-bold leading-tight">
                    <span class="brand-text-accent">ASTRA MARIS</span>
                    <span class="brand-text-primary"> SHIP MANAGEMENT</span>
                </h1>
                <p class="mt-4 text-lg md:text-xl font-semibold text-slate-600">Navigating Management & Compliance</p>
                <p class="mt-6 max-w-3xl mx-auto text-slate-600">
                    Established in 2025, AstraMaris is a specialized and integrated maritime management firm delivering operational excellence through a dual focus on asset technical integrity and rigorous regulatory adherence. We act as a single, expert partner for maritime asset owners and investors globally.
                </p>
            </div>
        </section>

        <!-- Dashboard Section -->
        <section id="dashboard" class="py-20">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl font-bold"><span class="brand-text-accent">Operational</span> <span class="brand-text-primary">Dashboard</span></h2>
                    <p class="mt-2 text-slate-600">A high-level overview of our management scope.</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                    <!-- At a Glance Metrics -->
                    <div class="bg-white p-6 rounded-lg shadow-md text-center">
                        <div class="text-5xl font-bold brand-text-primary" id="vessels-managed">10</div>
                        <p class="mt-2 text-slate-600 font-medium">Vessels Under Ship Management</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md text-center">
                        <div class="text-5xl font-bold brand-text-primary" id="seafarers-managed">38</div>
                        <p class="mt-2 text-slate-600 font-medium">Shipping Companies Under Crew Management</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md text-center">
                        <div class="text-5xl font-bold brand-text-primary" id="service-categories">4</div>
                        <p class="mt-2 text-slate-600 font-medium">Strategic Service Categories</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-md text-center">
                        <div class="text-5xl font-bold brand-text-primary" id="yoe">2025</div>
                        <p class="mt-2 text-slate-600 font-medium">Established</p>
                    </div>
                    <!-- Fleet Composition Chart -->
                    <div class="bg-white p-6 rounded-lg shadow-md md:col-span-2 lg:col-span-4">
                        <h3 class="text-xl font-semibold text-center brand-text-primary mb-4">Managed Fleet Composition</h3>
                        <p class="text-center text-sm text-slate-500 mb-4">This chart visualizes the diversity of the 10 vessels currently under our technical and operational ship management. Hover over any segment to see the specific vessel type and quantity.</p>
                        <div class="chart-container">
                            <canvas id="fleetChart"></canvas>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl font-bold brand-text-primary">Comprehensive Service Categories</h2>
                    <p class="mt-2 max-w-2xl mx-auto text-slate-600">We provide integrated support across the entire asset lifecycle. Click on any service pillar below to explore the detailed offerings within that category.</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8" id="service-grid">
                    <!-- Service cards will be injected here by JS -->
                </div>
            </div>
        </section>

        <!-- Expertise Section -->
        <section id="expertise" class="py-20">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl font-bold brand-text-primary">The AstraMaris Difference: Founder's Expertise</h2>
                    <p class="mt-2 max-w-2xl mx-auto text-slate-600">Our firm is built upon the hands-on expertise and deep regulatory knowledge of our founder, Bibek Biswas, ensuring a compliance-first approach from inception.</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                    <div class="bg-white p-8 rounded-lg shadow-md">
                        <div class="text-4xl brand-text-accent mb-4">&#9875;</div>
                        <h3 class="text-xl font-semibold brand-text-primary mb-2">Compliance Specialization</h3>
                        <p class="text-slate-600">Deep expertise in ISM/ISPS Codes, MLC, and COSWP, ensuring rigorous adherence to all international maritime regulations.</p>
                    </div>
                    <div class="bg-white p-8 rounded-lg shadow-md">
                        <div class="text-4xl brand-text-accent mb-4">&#128200;</div>
                        <h3 class="text-xl font-semibold brand-text-primary mb-2">Proven Operational Track Record</h3>
                        <p class="text-slate-600">History of optimizing delivery schedules, managing vessel budgets, and achieving significant cost reductions in supply and transport.</p>
                    </div>
                    <div class="bg-white p-8 rounded-lg shadow-md">
                        <div class="text-4xl brand-text-accent mb-4">&#128270;</div>
                        <h3 class="text-xl font-semibold brand-text-primary mb-2">In-Depth Technical Oversight</h3>
                        <p class="text-slate-600">Experienced in supervising all technical maintenance, repairs, dry docking, and liaising with Flag Administrations & Classification Societies.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Footer -->
        <footer id="contact" class="brand-bg-primary text-white">
            <div class="container mx-auto px-6 py-12 text-center">
                <h2 class="text-2xl font-bold">Partner with AstraMaris</h2>
                <p class="mt-4 max-w-xl mx-auto">Ready to enhance your maritime operations with a focus on expert management and unwavering compliance? Contact our team today.</p>
                <div class="mt-8 flex flex-col md:flex-row items-center justify-center gap-4 md:gap-8">
                    <a href="tel:+971585505345" class="bg-white brand-text-primary font-bold py-3 px-6 rounded-lg hover:bg-slate-100 transition-colors w-full md:w-auto">
                        +971 585505345
                    </a>
                    <a href="mailto:ASTRA@ASTRAMARISSHIP.COM" class="bg-white brand-text-primary font-bold py-3 px-6 rounded-lg hover:bg-slate-100 transition-colors w-full md:w-auto">
                        ASTRA@ASTRAMARISSHIP.COM
                    </a>
                </div>
                <div class="mt-8 text-sm text-slate-300">
                    <p>&copy; 2025 AstraMaris Ship Management. All Rights Reserved.</p>
                </div>
            </div>
        </footer>
    </main>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Data for the application
            const fleetData = {
                labels: ['Oil Tankers', 'Chemical Tanker', 'Tug', 'Barges'],
                datasets: [{
                    label: 'Number of Vessels',
                    data: [6, 1, 1, 2],
                    backgroundColor: [
                        '#0284c7', // New Blue
                        '#10b981', // New Green
                        '#38bdf8', // Lighter Blue
                        '#6ee7b7'  // Lighter Green
                    ],
                    borderColor: '#f8fafc',
                    borderWidth: 4,
                    hoverOffset: 8
                }]
            };

            const servicesData = [
                {
                    title: 'Ship Management & Operations',
                    icon: '⚓',
                    description: 'Focuses on technical integrity, operational efficiency, and legal standing.',
                    details: [
                        'P&I Inspections',
                        'Pre-Sale and Purchase Inspections',
                        'Light Ship Survey',
                        'Vessel Registry',
                        'Vessel Insurance',
                        'Radio Accounting',
                        'Navigational Equipment Supplies and Service',
                        'Vessel Demolition (compliant processes)'
                    ]
                },
                {
                    title: 'Maritime Compliance & Safety',
                    icon: '🛡️',
                    description: 'Driven by founder’s expertise to ensure absolute adherence to international mandates.',
                    details: [
                        'Safety Management Systems (SMS) Development',
                        'Cyber Security & ISM Related Manuals',
                        'Vessel Statutory Plan Drawing with Class Approval',
                        'Trim Calculation (for stability optimization)'
                    ]
                },
                {
                    title: 'Newbuilding & Project Management',
                    icon: '🏗️',
                    description: 'Leveraging naval architectural and engineering capability to develop new maritime assets.',
                    details: [
                        'Pleasure Craft',
                        'High-Speed Craft',
                        'Supply Vessels',
                        'Crew Boats',
                        'Pilot Boats',
                        'Tug Boats'
                    ]
                },
                {
                    title: 'Financial & Business Consultancy',
                    icon: '💼',
                    description: 'Providing strategic advisory services to support the commercial and investment interests of clients.',
                    details: [
                        'Offshore Company Formation',
                        'Offshore Banking Consultancy'
                    ]
                }
            ];

            // Mobile Menu Toggle
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            
            // Close mobile menu when a link is clicked
            document.querySelectorAll('#mobile-menu a').forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });

            // Fleet Composition Chart
            const ctx = document.getElementById('fleetChart').getContext('2d');
            const fleetChart = new Chart(ctx, {
                type: 'doughnut',
                data: fleetData,
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: {
                                font: {
                                    size: 14,
                                    family: 'Inter, sans-serif'
                                },
                                color: '#475569'
                            }
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed !== null) {
                                        label += context.parsed;
                                    }
                                    return label;
                                }
                            }
                        }
                    },
                    cutout: '60%'
                }
            });

            // Services Section Population & Interaction
            const serviceGrid = document.getElementById('service-grid');
            servicesData.forEach((service, index) => {
                const cardHTML = `
                    <div class="service-card bg-white p-6 rounded-lg shadow-md border-2 border-transparent cursor-pointer" data-index="${index}">
                        <div class="flex items-start">
                            <div class="text-3xl mr-4">${service.icon}</div>
                            <div>
                                <h3 class="text-xl font-semibold brand-text-primary mb-2">${service.title}</h3>
                                <p class="text-slate-600">${service.description}</p>
                            </div>
                        </div>
                        <div class="service-details mt-4 pl-10" id="details-${index}">
                            <ul class="list-disc list-inside space-y-2 text-slate-600">
                                ${service.details.map(item => `<li>${item}</li>`).join('')}
                            </ul>
                        </div>
                    </div>
                `;
                serviceGrid.innerHTML += cardHTML;
            });
            
            serviceGrid.addEventListener('click', function(e) {
                const card = e.target.closest('.service-card');
                if (!card) return;

                const index = card.dataset.index;
                const details = document.getElementById(`details-${index}`);
                const isActive = card.classList.contains('active');

                // Close all other cards
                document.querySelectorAll('.service-card').forEach(c => {
                    if (c !== card) {
                        c.classList.remove('active');
                        c.querySelector('.service-details').classList.remove('open');
                    }
                });

                // Toggle the clicked card
                card.classList.toggle('active', !isActive);
                details.classList.toggle('open', !isActive);
            });
            
        });
    </script>
</body>
</html>

