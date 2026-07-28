<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>X لȺȺͲ ͲƐȺⱮ | Pro Admin Panel</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;900&display=swap" rel="stylesheet">
    
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #030305; color: #ffffff; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        
        /* True RGB Animations */
        @keyframes rgbFlow { 0% { background-position: 0% 50%; } 100% { background-position: 100% 50%; } }
        
        .text-rgb { background: linear-gradient(90deg, #ff0000, #ffff00, #00ff00, #00ffff, #0000ff, #ff00ff, #ff0000); background-size: 200% auto; -webkit-background-clip: text; -webkit-text-fill-color: transparent; animation: rgbFlow 3s linear infinite; filter: drop-shadow(0 0 10px rgba(255,255,255,0.1)); }
        .border-rgb { background: linear-gradient(90deg, #ff0000, #ffff00, #00ff00, #00ffff, #0000ff, #ff00ff, #ff0000); background-size: 200% auto; animation: rgbFlow 3s linear infinite; }
        
        .btn-rgb { background: linear-gradient(90deg, #ff0000, #ffff00, #00ff00, #00ffff, #0000ff, #ff00ff, #ff0000); background-size: 200% auto; animation: rgbFlow 3s linear infinite; color: white; position: relative; z-index: 1; transition: all 0.3s; }
        .btn-rgb::after { content: ""; position: absolute; inset: 2px; background: #0a0a0c; border-radius: inherit; z-index: -1; transition: opacity 0.3s ease; }
        .btn-rgb:hover::after { opacity: 0; }
        .btn-rgb:hover { box-shadow: 0 0 20px rgba(0, 255, 255, 0.4); }

        .input-dark { background: #0a0a0f; border: 1px solid #1f1f2e; color: white; border-radius: 12px; padding: 14px; width: 100%; transition: 0.3s; box-shadow: inset 0 2px 5px rgba(0,0,0,0.5); }
        .input-dark:focus { border-color: #00e5ff; outline: none; box-shadow: 0 0 10px rgba(0,229,255,0.2), inset 0 2px 5px rgba(0,0,0,0.5); }
        
        @keyframes splashZoom { 0% { opacity: 0; transform: scale(0.7); } 100% { opacity: 1; transform: scale(1); } }
        .animate-splash { animation: splashZoom 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
        
        .modal-enter { animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
        @keyframes popIn { from { opacity: 0; transform: scale(0.9) translateY(20px); } to { opacity: 1; transform: scale(1) translateY(0); } }

        /* Dashboard Stat Card */
        .stat-card { background: linear-gradient(145deg, #11111a, #0a0a0f); border: 1px solid #1a1a24; position: relative; overflow: hidden; }
        .stat-card::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 3px; background: linear-gradient(90deg, #ff0000, #ffff00, #00ff00, #00ffff, #0000ff, #ff00ff, #ff0000); background-size: 200% auto; animation: rgbFlow 3s linear infinite; }
    </style>
</head>
<body class="bg-[#030305] text-white">

    <!-- SPLASH SCREEN -->
    <div id="splash-screen" class="fixed inset-0 bg-[#030305] flex justify-center items-center z-50 transition-opacity duration-700">
        <div class="text-center animate-splash relative z-10 flex flex-col items-center">
            <div class="flex flex-col leading-none">
                <span class="text-6xl font-black text-rgb tracking-widest mb-2">X لȺȺͲ</span>
                <span class="text-xl font-bold tracking-[0.5em] text-white opacity-80">ADMIN PANEL</span>
            </div>
        </div>
    </div>

    <!-- LOGIN SCREEN -->
    <div id="login-screen" class="hidden min-h-screen flex items-center justify-center p-4 bg-[radial-gradient(ellipse_at_center,_var(--tw-gradient-stops))] from-gray-900/40 via-black to-black">
        <div class="bg-[#0a0a0c] p-8 rounded-3xl border border-white/5 w-full max-w-md shadow-[0_0_40px_rgba(0,0,0,0.8)] relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-[4px] border-rgb"></div>
            <h2 class="text-3xl font-black text-center text-rgb mb-8 tracking-wider">ADMIN SECURE LOGIN</h2>
            <form id="login-form" class="space-y-5">
                <div><input type="email" id="email" class="input-dark" placeholder="Admin Email" required></div>
                <div><input type="password" id="password" class="input-dark" placeholder="Password" required></div>
                <button type="submit" class="w-full p-1 rounded-xl btn-rgb text-center text-lg font-bold mt-2"><div class="py-3 px-4 rounded-[10px] w-full h-full">LOGIN TO DASHBOARD</div></button>
            </form>
            <p id="login-error" class="text-red-500 text-center mt-4 font-bold hidden bg-red-500/10 py-2 rounded-lg"></p>
        </div>
    </div>

    <!-- DASHBOARD SCREEN -->
    <div id="dashboard-screen" class="hidden min-h-screen pb-10">
        
        <!-- Header -->
        <header class="px-6 py-4 flex justify-between items-center bg-black/90 backdrop-blur-md border-b border-white/10 sticky top-0 z-20">
            <div class="flex flex-col leading-tight">
                <span class="text-2xl font-black text-rgb tracking-wide">X لȺȺͲ</span>
                <span class="text-[10px] font-bold tracking-[0.2em] text-gray-400">CONTROL CENTER</span>
            </div>
            <button id="logout-btn" class="bg-red-600/20 border border-red-500/50 hover:bg-red-600 text-red-500 hover:text-white px-5 py-2 rounded-xl font-bold text-sm transition-all shadow-[0_0_10px_rgba(255,0,0,0.1)] hover:shadow-[0_0_20px_rgba(255,0,0,0.4)]">LOGOUT</button>
        </header>

        <main class="max-w-6xl mx-auto p-4 sm:p-6 mt-4 space-y-8">
            
            <!-- STATS & ACTION BUTTON SECTION -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 items-center">
                
                <!-- Stat Card: Total Apps -->
                <div class="stat-card rounded-2xl p-6 shadow-2xl flex items-center justify-between md:col-span-1">
                    <div>
                        <p class="text-gray-400 text-sm font-bold tracking-widest uppercase mb-1">Total Uploaded</p>
                        <h2 id="total-apps-count" class="text-5xl font-black text-white">0</h2>
                    </div>
                    <div class="p-4 bg-white/5 rounded-full border border-white/10">
                        <svg class="w-8 h-8 text-rgb" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path></svg>
                    </div>
                </div>

                <!-- Big Upload Button -->
                <div class="md:col-span-2">
                    <button onclick="window.openModal()" class="w-full p-1 rounded-2xl btn-rgb text-center shadow-[0_0_20px_rgba(255,255,255,0.1)] hover:shadow-[0_0_30px_rgba(0,255,255,0.3)] transition-all transform hover:-translate-y-1">
                        <div class="py-6 px-4 rounded-[14px] w-full h-full flex items-center justify-center space-x-3 bg-[#0a0a0c] hover:bg-transparent transition-colors">
                            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 4v16m8-8H4"></path></svg>
                            <span class="text-white font-black text-2xl tracking-wide drop-shadow-md">UPLOAD NEW APP</span>
                        </div>
                    </button>
                </div>
            </div>

            <!-- APPS MANAGEMENT LIST -->
            <div class="bg-[#0a0a0c] rounded-3xl border border-white/5 shadow-2xl overflow-hidden">
                <div class="p-6 border-b border-white/5 bg-[#0f0f14]">
                    <h3 class="text-xl font-bold text-white tracking-widest">MANAGED APPS LIST</h3>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left text-sm">
                        <thead class="text-gray-400 bg-[#08080a] uppercase text-xs tracking-wider">
                            <tr>
                                <th class="p-4 font-bold">App Info</th>
                                <th class="p-4 font-bold">Category</th>
                                <th class="p-4 font-bold text-right">Actions</th>
                            </tr>
                        </thead>
                        <tbody id="admin-apps-list" class="divide-y divide-white/5">
                            <!-- Apps will load here automatically -->
                        </tbody>
                    </table>
                </div>
            </div>
        </main>
    </div>

    <!-- MODAL: UPLOAD / EDIT FORM (HIDDEN BY DEFAULT) -->
    <div id="app-form-modal" class="hidden fixed inset-0 bg-black/90 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-[#0a0a0f] w-full max-w-2xl rounded-3xl border border-white/10 shadow-[0_0_50px_rgba(0,0,0,1)] relative modal-enter max-h-[90vh] overflow-y-auto no-scrollbar">
            
            <!-- Modal Header -->
            <div class="p-6 border-b border-white/5 flex justify-between items-center sticky top-0 bg-[#0a0a0f]/95 backdrop-blur-md z-10">
                <h3 id="form-title" class="text-2xl font-black text-rgb tracking-wide">UPLOAD NEW APP</h3>
                <button onclick="window.closeModal()" class="p-2 bg-white/5 hover:bg-red-500/20 text-gray-400 hover:text-red-500 rounded-full transition-colors border border-white/5">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
                </button>
            </div>

            <!-- Form Body -->
            <div class="p-6">
                <form id="app-form" class="space-y-5">
                    <input type="hidden" id="edit-id">
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                        <div>
                            <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">App Name</label>
                            <input type="text" id="app-name" class="input-dark" placeholder="Enter App Name" required>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">Version</label>
                            <input type="text" id="app-version" class="input-dark" placeholder="e.g. 1.0.0" required>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">Category</label>
                        <select id="app-category" class="input-dark cursor-pointer" required>
                            <option value="" disabled selected>Select Category...</option>
                            <option value="OTT APPS">OTT APPS</option>
                            <option value="18+ APPS">18+ APPS</option>
                            <option value="EDITING APPS">EDITING APPS</option>
                            <option value="ACTION GAMES">ACTION GAMES</option>
                            <option value="ADVENTURE GAMES">ADVENTURE GAMES</option>
                            <option value="EDUCATION APPS">EDUCATION APPS</option>
                            <option value="ENTERTAINMENT APPS">ENTERTAINMENT APPS</option>
                            <option value="SOCIAL APPS">SOCIAL APPS</option>
                            <option value="MUSIC APPS">MUSIC APPS</option>
                            <option value="SPORTS GAMES">SPORTS GAMES</option>
                            <option value="AI APPS">AI APPS</option>
                            <option value="ROLE-PLAYING GAMES">ROLE-PLAYING GAMES</option>
                            <option value="PUZZLE GAMES">PUZZLE GAMES</option>
                            <option value="RACING GAMES">RACING GAMES</option>
                            <option value="SIMULATION GAMES">SIMULATION GAMES</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">Icon Image URL</label>
                        <input type="url" id="app-icon" class="input-dark" placeholder="https://example.com/icon.png" required>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">Direct Download Link</label>
                        <input type="url" id="app-download" class="input-dark" placeholder="https://..." required>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-400 mb-1 ml-1 tracking-wider uppercase">App Description / Mod Features</label>
                        <textarea id="app-desc" class="input-dark h-28 resize-none" placeholder="Write description or mod features here..." required></textarea>
                    </div>
                    
                    <button type="submit" class="w-full p-1 rounded-xl btn-rgb text-center text-lg font-bold mt-4 shadow-lg">
                        <div id="submit-btn-text" class="bg-[#0a0a0c] hover:bg-transparent transition-colors py-3.5 px-4 rounded-[10px] w-full h-full text-white">PUBLISH APP</div>
                    </button>
                </form>
            </div>
        </div>
    </div>

    <!-- Firebase JS Logic -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-app.js";
        import { getAuth, signInWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-auth.js";
        import { getDatabase, ref, push, update, remove, onValue } from "https://www.gstatic.com/firebasejs/9.15.0/firebase-database.js";

        // FIREBASE CONFIGURATION (100% SAFE)
        const firebaseConfig = { apiKey: "AIzaSyBMFfzC9xvyuyPXrsAhI3Uw343ELF7hFY0", authDomain: "indus-e63fe.firebaseapp.com", databaseURL: "https://indus-e63fe-default-rtdb.firebaseio.com", projectId: "indus-e63fe", storageBucket: "indus-e63fe.firebasestorage.app", messagingSenderId: "382250178549", appId: "1:382250178549:web:d0e2476ceb916b19fcf2bc" };
        
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getDatabase(app);

        // Screens & Elements
        const splashScreen = document.getElementById('splash-screen');
        const loginScreen = document.getElementById('login-screen');
        const dashboardScreen = document.getElementById('dashboard-screen');
        const formModal = document.getElementById('app-form-modal');
        let allApps = [];

        // SPLASH SCREEN TIMING
        window.onload = () => { setTimeout(() => { splashScreen.style.opacity = '0'; setTimeout(() => splashScreen.classList.add('hidden'), 700); }, 2000); };

        // AUTHENTICATION LOGIC
        onAuthStateChanged(auth, (user) => {
            if (user) { loginScreen.classList.add('hidden'); dashboardScreen.classList.remove('hidden'); loadApps(); } 
            else { dashboardScreen.classList.add('hidden'); loginScreen.classList.remove('hidden'); }
        });

        document.getElementById('login-form').addEventListener('submit', (e) => {
            e.preventDefault();
            signInWithEmailAndPassword(auth, document.getElementById('email').value, document.getElementById('password').value)
                .catch(error => { const err = document.getElementById('login-error'); err.textContent = "Access Denied: Wrong Credentials!"; err.classList.remove('hidden'); });
        });

        document.getElementById('logout-btn').addEventListener('click', () => signOut(auth));

        // DATABASE LOGIC (FETCH APPS & UPDATE STATS)
        const loadApps = () => {
            onValue(ref(db, 'apps'), (snapshot) => {
                const data = snapshot.val();
                const list = document.getElementById('admin-apps-list');
                const countDisplay = document.getElementById('total-apps-count');
                
                list.innerHTML = '';
                
                if (!data) { 
                    list.innerHTML = '<tr><td colspan="3" class="text-center p-8 text-gray-500 font-bold tracking-widest">NO APPS UPLOADED YET</td></tr>'; 
                    countDisplay.textContent = '0';
                    allApps = [];
                    return; 
                }
                
                allApps = Object.entries(data).map(([id, appData]) => ({ id, ...appData }));
                countDisplay.textContent = allApps.length; // UPADATE DASHBOARD STAT
                
                // Show latest apps first
                allApps.reverse().forEach(app => {
                    list.innerHTML += `
                        <tr class="hover:bg-white/5 transition-colors group">
                            <td class="p-4 flex items-center space-x-4">
                                <img src="${app.iconUrl}" class="w-12 h-12 rounded-[10px] object-cover bg-black border border-white/10 shadow-lg">
                                <div>
                                    <div class="font-bold text-white text-base leading-tight">${app.name}</div>
                                    <div class="text-xs text-gray-500 font-semibold mt-0.5">Version ${app.version}</div>
                                </div>
                            </td>
                            <td class="p-4">
                                <span class="px-3 py-1 bg-[#00ffff]/10 text-[#00ffff] border border-[#00ffff]/30 rounded-lg text-xs font-bold uppercase tracking-wider">${app.category}</span>
                            </td>
                            <td class="p-4 text-right space-x-2">
                                <button onclick="window.editApp('${app.id}')" class="bg-blue-600/20 border border-blue-500/50 hover:bg-blue-600 text-blue-500 hover:text-white px-4 py-2 rounded-xl text-xs font-bold transition-all">EDIT</button>
                                <button onclick="window.deleteApp('${app.id}')" class="bg-red-600/20 border border-red-500/50 hover:bg-red-600 text-red-500 hover:text-white px-4 py-2 rounded-xl text-xs font-bold transition-all">DELETE</button>
                            </td>
                        </tr>`;
                });
            });
        };

        // MODAL TOGGLE FUNCTIONS (Attached to window for inline onclick)
        window.openModal = () => {
            resetForm();
            formModal.classList.remove('hidden');
        };

        window.closeModal = () => {
            formModal.classList.add('hidden');
            resetForm();
        };

        // EDIT APP LOGIC
        window.editApp = (id) => {
            const app = allApps.find(a => a.id === id);
            if(app) {
                document.getElementById('edit-id').value = app.id;
                document.getElementById('app-name').value = app.name;
                document.getElementById('app-version').value = app.version || '';
                document.getElementById('app-category').value = app.category;
                document.getElementById('app-icon').value = app.iconUrl;
                document.getElementById('app-download').value = app.downloadUrl;
                document.getElementById('app-desc').value = app.description;
                
                document.getElementById('form-title').textContent = "EDIT APP DETAILS";
                document.getElementById('submit-btn-text').textContent = "SAVE CHANGES";
                
                formModal.classList.remove('hidden');
            }
        };

        // DELETE APP LOGIC
        window.deleteApp = (id) => {
            if(confirm("Dhyan se! Kya aap sach mein is app ko delete karna chahte hain?")) {
                remove(ref(db, 'apps/' + id));
            }
        };

        // FORM SUBMISSION (ADD / UPDATE)
        document.getElementById('app-form').addEventListener('submit', (e) => {
            e.preventDefault();
            
            const submitBtn = document.getElementById('submit-btn-text');
            submitBtn.textContent = "SAVING...";

            const id = document.getElementById('edit-id').value;
            const appData = {
                name: document.getElementById('app-name').value,
                version: document.getElementById('app-version').value,
                category: document.getElementById('app-category').value,
                iconUrl: document.getElementById('app-icon').value,
                downloadUrl: document.getElementById('app-download').value,
                description: document.getElementById('app-desc').value,
                status: 'active',
                timestamp: Date.now()
            };

            if (id) { 
                update(ref(db, 'apps/' + id), appData).then(() => window.closeModal()); 
            } else { 
                push(ref(db, 'apps'), appData).then(() => window.closeModal()); 
            }
        });

        function resetForm() {
            document.getElementById('app-form').reset();
            document.getElementById('edit-id').value = '';
            document.getElementById('form-title').textContent = "UPLOAD NEW APP";
            document.getElementById('submit-btn-text').textContent = "PUBLISH APP";
        }
    </script>
</body>
</html>
