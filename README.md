<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pune MetroRail Hub</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            metro: {
              50: '#ecfeff',
              100: '#cffafe',
              200: '#a5f3fc',
              300: '#67e8f9',
              400: '#22d3ee',
              500: '#06b6d4',
              600: '#0891b2',
              700: '#0e7490',
              800: '#155e75',
              900: '#164e63'
            }
          }
        }
      }
    }
  </script>
  <style>
    html { scroll-behavior: smooth; }
    .glass { background: rgba(255,255,255,0.08); backdrop-filter: blur(18px); }
    .panel {
      background: linear-gradient(180deg, rgba(15, 23, 42, 0.82), rgba(15, 23, 42, 0.60));
      border: 1px solid rgba(255,255,255,0.10);
      box-shadow: 0 20px 60px rgba(2, 6, 23, 0.45);
    }
    .metro-grid {
      background-image:
        linear-gradient(rgba(255,255,255,0.06) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.06) 1px, transparent 1px);
      background-size: 28px 28px;
    }
    .hide-scrollbar::-webkit-scrollbar { display: none; }
    .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .section { animation: fadeIn 0.45s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen">
  <div class="fixed inset-0 -z-10 bg-[radial-gradient(circle_at_top,_rgba(34,211,238,0.20),_transparent_35%),radial-gradient(circle_at_bottom_right,_rgba(14,116,144,0.24),_transparent_30%),linear-gradient(135deg,#020617_0%,#0f172a_55%,#111827_100%)]"></div>

  <header class="sticky top-0 z-50 border-b border-white/10 bg-slate-950/75 backdrop-blur-xl">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <button onclick="showSection('home')" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center shadow-lg shadow-cyan-500/30 group-hover:scale-105 transition">
            <span class="font-black text-slate-950">P</span>
          </div>
          <div class="text-left">
            <div class="font-bold text-lg leading-none">Pune MetroRail Hub</div>
            <div class="text-xs text-slate-400">Modern metro travel experience</div>
          </div>
        </button>

        <nav class="hidden lg:flex items-center gap-2 text-sm">
          <button onclick="showSection('home')" class="navBtn">Home</button>
          <button onclick="showSection('trip')" class="navBtn">Trip Planner</button>
          <button onclick="showSection('fare')" class="navBtn">Fare Calculator</button>
          <button onclick="showSection('lines')" class="navBtn">Metro Lines</button>
          <button onclick="showSection('map')" class="navBtn">Route Map</button>
          <button onclick="showSection('timetable')" class="navBtn">Timetable</button>
          <button onclick="showSection('booking')" class="navBtn">Ticket Booking</button>
          <button onclick="showSection('care')" class="navBtn">Customer Care</button>
          <button onclick="showSection('contact')" class="navBtn">Contact Us</button>
        </nav>

        <div class="flex items-center gap-2">
          <button onclick="showSection('login')" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/15 border border-white/10 transition">Login / Signup</button>
          <button id="menuBtn" class="lg:hidden w-10 h-10 rounded-xl bg-white/10 border border-white/10">☰</button>
        </div>
      </div>

      <div id="mobileMenu" class="lg:hidden hidden pb-4">
        <div class="grid grid-cols-2 gap-2 text-sm">
          <button onclick="showSection('home')" class="mobileBtn">Home</button>
          <button onclick="showSection('trip')" class="mobileBtn">Trip Planner</button>
          <button onclick="showSection('fare')" class="mobileBtn">Fare Calculator</button>
          <button onclick="showSection('lines')" class="mobileBtn">Metro Lines</button>
          <button onclick="showSection('map')" class="mobileBtn">Route Map</button>
          <button onclick="showSection('timetable')" class="mobileBtn">Timetable</button>
          <button onclick="showSection('booking')" class="mobileBtn">Ticket Booking</button>
          <button onclick="showSection('care')" class="mobileBtn">Customer Care</button>
          <button onclick="showSection('contact')" class="mobileBtn col-span-2">Contact Us</button>
        </div>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
    <section id="home" class="section">
      <div class="grid lg:grid-cols-2 gap-8 items-center">
        <div class="space-y-6">
          <span class="inline-flex items-center gap-2 px-4 py-2 rounded-full border border-cyan-400/30 bg-cyan-400/10 text-cyan-200">
            <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
            Smart Pune Metro Travel Platform
          </span>
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black leading-tight">
            Travel Faster with a
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 to-blue-500">Modern Metro Website</span>
          </h1>
          <p class="text-slate-300 text-lg max-w-xl">
            Plan trips, calculate fares, check routes, book tickets, view timetables, and access customer care in one responsive Pune metro portal.
          </p>
          <div class="flex flex-wrap gap-3">
            <button onclick="showSection('trip')" class="px-5 py-3 rounded-2xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-semibold transition">Plan Trip</button>
            <button onclick="showSection('booking')" class="px-5 py-3 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/10 transition">Book Ticket</button>
            <button onclick="showSection('map')" class="px-5 py-3 rounded-2xl bg-white/10 hover:bg-white/15 border border-white/10 transition">View Route Map</button>
          </div>

          <div class="grid sm:grid-cols-3 gap-4 pt-4">
            <div class="glass rounded-2xl p-4 border border-white/10">
              <div class="text-2xl font-bold text-cyan-300">24/7</div>
              <div class="text-slate-300 text-sm">Online support</div>
            </div>
            <div class="glass rounded-2xl p-4 border border-white/10">
              <div class="text-2xl font-bold text-cyan-300">16</div>
              <div class="text-slate-300 text-sm">Pune metro stations demo</div>
            </div>
            <div class="glass rounded-2xl p-4 border border-white/10">
              <div class="text-2xl font-bold text-cyan-300">Fast</div>
              <div class="text-slate-300 text-sm">Responsive experience</div>
            </div>
          </div>
        </div>

        <div class="relative">
          <div class="absolute inset-0 bg-cyan-500/20 blur-3xl rounded-full"></div>
          <div class="relative glass rounded-3xl border border-white/10 p-6 shadow-2xl shadow-cyan-950/30 metro-grid overflow-hidden">
            <div class="flex items-center justify-between mb-6">
              <div>
                <h2 class="text-xl font-bold">Pune Metro Dashboard</h2>
                <p class="text-sm text-slate-300">Live service overview</p>
              </div>
              <div class="px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-300 text-sm border border-emerald-400/20">Running</div>
            </div>

            <div class="space-y-4">
              <div class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10">
                <div>
                  <div class="font-semibold">Nearest Station</div>
                  <div class="text-sm text-slate-300">Shivajinagar</div>
                </div>
                <div class="text-cyan-300 font-semibold">1.2 km</div>
              </div>
              <div class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10">
                <div>
                  <div class="font-semibold">Next Train</div>
                  <div class="text-sm text-slate-300">Purple Line → Swargate</div>
                </div>
                <div class="text-cyan-300 font-semibold">06 min</div>
              </div>
              <div class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10">
                <div>
                  <div class="font-semibold">Estimated Fare</div>
                  <div class="text-sm text-slate-300">Based on trip distance</div>
                </div>
                <div class="text-cyan-300 font-semibold">₹28</div>
              </div>

              <div class="flex items-center justify-between p-4 rounded-2xl bg-white/5 border border-white/10">
                <div>
                  <div class="font-semibold">Featured City</div>
                  <div class="text-sm text-slate-300">Pune metro-inspired experience</div>
                </div>
                <div class="text-violet-300 font-semibold">Added</div>
              </div>
            </div>

            <div class="mt-6 grid grid-cols-3 gap-3">
              <div class="h-28 rounded-2xl bg-gradient-to-b from-cyan-400/25 to-transparent border border-white/10"></div>
              <div class="h-28 rounded-2xl bg-gradient-to-b from-blue-500/25 to-transparent border border-white/10"></div>
              <div class="h-28 rounded-2xl bg-gradient-to-b from-emerald-400/25 to-transparent border border-white/10"></div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="trip" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Trip Planner</h2>
        <p class="text-slate-400 mt-1">Find the best Pune metro route in seconds.</p>
        <div class="grid md:grid-cols-2 gap-6 mt-6">
          <div class="space-y-4">
            <input class="input" placeholder="From Station" id="tripFrom" value="Hinjewadi" />
            <input class="input" placeholder="To Station" id="tripTo" value="Swargate" />
            <div class="grid sm:grid-cols-2 gap-4">
              <select class="input" id="tripPref">
                <option>Fastest Route</option>
                <option>Fewest Changes</option>
                <option>Least Walking</option>
              </select>
              <button onclick="planTrip()" class="btnPrimary">Plan Route</button>
            </div>
          </div>
          <div class="resultCard" id="tripResult">
            Enter stations and click “Plan Route” to generate a sample trip plan.
          </div>
        </div>
      </div>
    </section>

    <section id="fare" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Fare Calculator</h2>
        <div class="grid md:grid-cols-2 gap-6 mt-6">
          <div class="space-y-4">
            <label class="label">Distance (km)</label>
            <input type="range" min="1" max="30" value="10" id="distanceRange" class="w-full accent-cyan-400" oninput="updateFare()" />
            <div class="flex items-center justify-between text-sm text-slate-300">
              <span>1 km</span><span id="distanceValue" class="font-semibold text-cyan-300">10 km</span><span>30 km</span>
            </div>
            <button onclick="updateFare()" class="btnPrimary">Calculate Fare</button>
          </div>
          <div class="resultCard">
            <div class="flex items-end justify-between">
              <div>
                <div class="text-slate-300 text-sm">Estimated Fare</div>
                <div id="fareOutput" class="text-4xl font-black text-cyan-300 mt-2">₹30</div>
              </div>
              <div class="text-right text-sm text-slate-400">
                Base fare + distance rate
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="lines" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Metro Lines Information</h2>
        <div class="grid md:grid-cols-2 gap-4 mt-6">
          <div class="lineCard border-cyan-400/30">
            <div class="text-cyan-300 font-bold text-lg">Purple Line</div>
            <p class="text-slate-300 text-sm mt-2">PCMC → Shivajinagar → Swargate</p>
            <p class="text-slate-400 text-sm mt-3">12 stations • 28 min</p>
          </div>
          <div class="lineCard border-emerald-400/30">
            <div class="text-emerald-300 font-bold text-lg">Aqua Line</div>
            <p class="text-slate-300 text-sm mt-2">Vanaz → Kothrud → Pune University</p>
            <p class="text-slate-400 text-sm mt-3">9 stations • 21 min</p>
          </div>
          <div class="lineCard border-violet-400/30">
            <div class="text-violet-300 font-bold text-lg">Red Line</div>
            <p class="text-slate-300 text-sm mt-2">Ramwadi → Kalyani Nagar → Civil Court</p>
            <p class="text-slate-400 text-sm mt-3">14 stations • 33 min</p>
          </div>
          <div class="lineCard border-amber-400/30">
            <div class="text-amber-300 font-bold text-lg">Pune Connector</div>
            <p class="text-slate-300 text-sm mt-2">Hinjewadi → Wakad → Shivajinagar</p>
            <p class="text-slate-400 text-sm mt-3">16 stations • 31 min • Integrated city showcase for Pune</p>
          </div>
        </div>
      </div>
    </section>

    <section id="map" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Route Map</h2>
        <div class="mt-6 rounded-3xl border border-white/10 bg-slate-900/70 p-6 overflow-x-auto hide-scrollbar">
          <div class="min-w-[900px]">
            <div class="flex items-center justify-between text-sm text-slate-400 mb-4">
              <span>Hinjewadi</span><span>Wakad</span><span>Shivajinagar</span><span>Civil Court</span><span>Swargate</span><span>PCMC</span>
            </div>
            <div class="relative h-28">
              <div class="absolute top-1/2 left-0 right-0 h-1 bg-gradient-to-r from-cyan-400 via-blue-500 to-violet-500 rounded-full"></div>
              <div class="stationDot" style="left:5%"></div>
              <div class="stationDot" style="left:22%"></div>
              <div class="stationDot" style="left:40%"></div>
              <div class="stationDot" style="left:58%"></div>
              <div class="stationDot" style="left:76%"></div>
              <div class="stationDot" style="left:94%"></div>
            </div>
            <div class="grid grid-cols-6 gap-4 text-center text-sm">
              <div>Hinjewadi</div>
              <div>Wakad</div>
              <div>Shivajinagar</div>
              <div>Civil Court</div>
              <div>Swargate</div>
              <div>PCMC</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="timetable" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Timetable</h2>
        <div class="grid md:grid-cols-2 gap-4 mt-6">
          <div class="scheduleCard">
            <div class="font-semibold text-cyan-300">Morning Peak</div>
            <div class="text-slate-300 mt-2">06:00, 06:15, 06:30, 06:45, 07:00</div>
          </div>
          <div class="scheduleCard">
            <div class="font-semibold text-emerald-300">Midday Service</div>
            <div class="text-slate-300 mt-2">11:00, 11:20, 11:40, 12:00, 12:20</div>
          </div>
          <div class="scheduleCard">
            <div class="font-semibold text-violet-300">Evening Peak</div>
            <div class="text-slate-300 mt-2">17:00, 17:10, 17:20, 17:30, 17:40</div>
          </div>
          <div class="scheduleCard">
            <div class="font-semibold text-amber-300">Night Service</div>
            <div class="text-slate-300 mt-2">21:00, 21:30, 22:00, 22:30</div>
          </div>
        </div>
      </div>
    </section>

    <section id="booking" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Ticket Booking</h2>
        <div class="grid lg:grid-cols-2 gap-6 mt-6">
          <div class="space-y-4">
            <input class="input" placeholder="Passenger Name" id="bookName" />
            <input class="input" placeholder="Mobile Number" id="bookMobile" />
            <div class="grid sm:grid-cols-2 gap-4">
              <input class="input" placeholder="From" id="bookFrom" />
              <input class="input" placeholder="To" id="bookTo" />
            </div>
            <div class="grid sm:grid-cols-2 gap-4">
              <input class="input" type="date" id="bookDate" />
              <select class="input" id="bookClass">
                <option>Standard</option>
                <option>Premium</option>
                <option>Family Pass</option>
              </select>
            </div>
            <button onclick="bookTicket()" class="btnPrimary">Confirm Booking</button>
          </div>
          <div class="resultCard" id="bookingResult">
            Your ticket confirmation will appear here.
          </div>
        </div>
      </div>
    </section>

    <section id="care" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Customer Care</h2>
        <div class="grid md:grid-cols-3 gap-4 mt-6">
          <div class="helpCard">
            <div class="text-xl font-bold text-cyan-300">Helpline</div>
            <p class="text-slate-300 mt-2">24/7 support for travel issues and station assistance.</p>
          </div>
          <div class="helpCard">
            <div class="text-xl font-bold text-emerald-300">Lost & Found</div>
            <p class="text-slate-300 mt-2">Report missing items and get help from the support desk.</p>
          </div>
          <div class="helpCard">
            <div class="text-xl font-bold text-violet-300">Emergency</div>
            <p class="text-slate-300 mt-2">Immediate help for safety alerts, medical support, and evacuation.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="section hidden">
      <div class="panel rounded-3xl p-6">
        <h2 class="text-3xl font-black">Contact Us</h2>
        <div class="grid lg:grid-cols-2 gap-6 mt-6">
          <div class="space-y-4">
            <input class="input" placeholder="Your Name" id="contactName" />
            <input class="input" placeholder="Email Address" id="contactEmail" />
            <textarea class="input min-h-36" placeholder="Your message..." id="contactMsg"></textarea>
            <button onclick="sendMessage()" class="btnPrimary">Send Message</button>
          </div>
          <div class="resultCard" id="contactResult">
            Contact support, suggest improvements, or report station/service issues.
          </div>
        </div>
      </div>
    </section>

    <section id="login" class="section hidden">
      <div class="grid lg:grid-cols-2 gap-8 items-center">
        <div class="panel rounded-3xl p-6">
          <h2 class="text-3xl font-black">Login</h2>
          <div class="space-y-4 mt-6">
            <input class="input" placeholder="Username or Email" id="loginUser" />
            <input class="input" type="password" placeholder="Password" id="loginPass" />
            <button onclick="authAction('login')" class="btnPrimary">Login</button>
          </div>
        </div>
        <div class="panel rounded-3xl p-6">
          <h2 class="text-3xl font-black">Signup</h2>
          <div class="space-y-4 mt-6">
            <input class="input" placeholder="Full Name" id="signupName" />
            <input class="input" placeholder="Email Address" id="signupEmail" />
            <input class="input" type="password" placeholder="Create Password" id="signupPass" />
            <button onclick="authAction('signup')" class="btnPrimary">Create Account</button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <style>
    .navBtn, .mobileBtn {
      padding: 0.5rem 0.85rem;
      border-radius: 0.75rem;
      color: #cbd5e1;
      transition: all 0.2s ease;
    }
    .navBtn:hover, .mobileBtn:hover {
      color: white;
      background: rgba(255,255,255,0.10);
    }
    .panel {
      border-radius: 1.5rem;
    }
    .input {
      width: 100%;
      padding: 0.85rem 1rem;
      border-radius: 1rem;
      background: rgba(2,6,23,0.72);
      border: 1px solid rgba(255,255,255,0.10);
      outline: none;
      transition: all 0.2s ease;
      color: #e2e8f0;
    }
    .input:focus {
      border-color: rgba(34,211,238,0.5);
      box-shadow: 0 0 0 3px rgba(34,211,238,0.15);
    }
    .btnPrimary {
      padding: 0.85rem 1.25rem;
      border-radius: 1rem;
      background: linear-gradient(90deg, #22d3ee, #3b82f6);
      color: #020617;
      font-weight: 700;
      transition: transform 0.2s ease, filter 0.2s ease;
      box-shadow: 0 10px 25px rgba(34,211,238,0.15);
    }
    .btnPrimary:hover { transform: translateY(-1px); filter: brightness(1.05); }
    .resultCard {
      border-radius: 1.5rem;
      border: 1px solid rgba(255,255,255,0.10);
      background: rgba(2,6,23,0.60);
      padding: 1.5rem;
      color: #e2e8f0;
      min-height: 10rem;
    }
    .lineCard, .helpCard, .scheduleCard {
      border-radius: 1.5rem;
      border: 1px solid rgba(255,255,255,0.10);
      background: rgba(255,255,255,0.05);
      padding: 1.25rem;
      backdrop-filter: blur(18px);
    }
    .label {
      display: block;
      font-size: 0.875rem;
      color: #cbd5e1;
      margin-bottom: 0.5rem;
    }
    .stationDot {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      width: 1.2rem;
      height: 1.2rem;
      border-radius: 9999px;
      background: white;
      border: 4px solid #22d3ee;
      box-shadow: 0 0 18px rgba(34,211,238,0.35);
    }
  </style>

  <script>
    const sections = document.querySelectorAll('.section');
    const mobileMenu = document.getElementById('mobileMenu');
    document.getElementById('menuBtn').addEventListener('click', () => mobileMenu.classList.toggle('hidden'));

    function showSection(id) {
      sections.forEach(s => s.classList.add('hidden'));
      document.getElementById(id).classList.remove('hidden');
      mobileMenu.classList.add('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateFare() {
      const d = Number(document.getElementById('distanceRange').value);
      document.getElementById('distanceValue').innerText = d + ' km';
      const fare = Math.max(10, 10 + d * 2);
      document.getElementById('fareOutput').innerText = '₹' + fare;
    }

    function planTrip() {
      const from = document.getElementById('tripFrom').value || 'Origin';
      const to = document.getElementById('tripTo').value || 'Destination';
      const pref = document.getElementById('tripPref').value;
      document.getElementById('tripResult').innerHTML = `
        <div class="space-y-3">
          <div class="text-cyan-300 font-bold text-xl">${from} → ${to}</div>
          <div><span class="text-slate-400">Preference:</span> ${pref}</div>
          <div><span class="text-slate-400">Suggested Line:</span> Purple Line + Aqua Line interchange</div>
          <div><span class="text-slate-400">Travel Time:</span> 34 min</div>
          <div><span class="text-slate-400">Transfers:</span> 1</div>
        </div>`;
    }

    function bookTicket() {
      const name = document.getElementById('bookName').value || 'Passenger';
      const from = document.getElementById('bookFrom').value || 'Start';
      const to = document.getElementById('bookTo').value || 'End';
      const cls = document.getElementById('bookClass').value;
      document.getElementById('bookingResult').innerHTML = `
        <div class="space-y-3">
          <div class="text-2xl font-black text-emerald-300">Booking Confirmed</div>
          <div>Name: ${name}</div>
          <div>Route: ${from} → ${to}</div>
          <div>Class: ${cls}</div>
          <div>PNR: MTR${Math.floor(100000 + Math.random() * 900000)}</div>
        </div>`;
    }

    function sendMessage() {
      const name = document.getElementById('contactName').value || 'User';
      document.getElementById('contactResult').innerHTML = `
        <div class="text-2xl font-bold text-cyan-300">Thank you, ${name}!</div>
        <p class="mt-3 text-slate-300">Your message has been received by the Pune Metro support team. We’ll respond soon.</p>`;
    }

    function authAction(type) {
      const msg = type === 'login'
        ? 'Login successful. Welcome back to Pune MetroRail Hub!'
        : 'Signup complete. Your account is ready.';
      alert(msg);
    }

    updateFare();
    showSection('home');
  </script>
</body>
</html>
