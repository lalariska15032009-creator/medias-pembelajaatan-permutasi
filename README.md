# media-pembelajaatan-permutasi
```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MathLab: Permutasi, Kombinasi & Peluang</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                            900: '#312e81',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

    <!-- Header & Navigasi Utama -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6">
            <div class="flex items-center justify-between h-16">
                <!-- Logo & Judul -->
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 flex items-center justify-center text-white font-bold shadow-md">
                        <i class="fa-solid fa-dice text-lg"></i>
                    </div>
                    <div>
                        <span class="font-extrabold text-slate-900 tracking-tight text-base sm:text-lg block leading-none">MathLab Interaktif</span>
                        <span class="text-xs text-slate-500 font-medium">Matematika SMA/SMK • Kaidah Pencacahan & Peluang</span>
                    </div>
                </div>

                <!-- Badge Status Progres -->
                <div class="hidden sm:flex items-center gap-2 bg-indigo-50 text-indigo-700 px-3 py-1.5 rounded-full text-xs font-semibold border border-indigo-100">
                    <i class="fa-solid fa-graduation-cap"></i>
                    <span id="header-progress">Siap Belajar</span>
                </div>
            </div>

            <!-- Tab Navigasi Responsif (Horizontal Scroll di HP) -->
            <nav class="flex space-x-1 sm:space-x-2 overflow-x-auto pb-2 pt-1 no-scrollbar" aria-label="Navigasi Materi">
                <button onclick="switchTab('beranda')" id="tab-beranda" class="nav-btn active-tab flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all bg-indigo-600 text-white shadow-sm">
                    <i class="fa-solid fa-bullseye"></i>
                    <span>1. Tujuan</span>
                </button>
                <button onclick="switchTab('materi')" id="tab-materi" class="nav-btn flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100">
                    <i class="fa-solid fa-book-open"></i>
                    <span>2. Materi & Kalkulator</span>
                </button>
                <button onclick="switchTab('contoh')" id="tab-contoh" class="nav-btn flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100">
                    <i class="fa-solid fa-lightbulb"></i>
                    <span>3. 10 Contoh Soal</span>
                </button>
                <button onclick="switchTab('latihan')" id="tab-latihan" class="nav-btn flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100">
                    <i class="fa-solid fa-pen-to-square"></i>
                    <span>4. Latihan (8 Soal)</span>
                </button>
                <button onclick="switchTab('latihan')" id="tab-latihan" class="nav-btn flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100">
                    <i class="fa-solid fa-pen-to-square"></i>
                    <span>4. Latihan (A–E)</span>
                </button>
                <button onclick="switchTab('refleksi')" id="tab-refleksi" class="nav-btn flex items-center gap-2 px-3.5 py-2.5 rounded-xl text-xs sm:text-sm font-semibold whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100">
                    <i class="fa-solid fa-comments"></i>
                    <span>5. Refleksi</span>
                </button>
            </nav>
        </div>
    </header>

    <!-- Area Konten Utama -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

        <!-- BAGIAN 1: BERANDA & TUJUAN PEMBELAJARAN -->
        <section id="section-beranda" class="tab-section space-y-6">
            <!-- Hero Card -->
            <div class="bg-gradient-to-br from-indigo-600 via-indigo-700 to-violet-800 rounded-3xl p-6 sm:p-10 text-white shadow-xl relative overflow-hidden">
                <div class="relative z-10 max-w-2xl space-y-4">
                    <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 text-indigo-100 text-xs font-semibold backdrop-blur-sm">
                        <i class="fa-solid fa-sparkles"></i> Modul Digital Interaktif • Kelas XI / XII
                    </span>
                    <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight leading-tight">
                        Menguasai Permutasi, Kombinasi, dan Peluang
                    </h1>
                    <p class="text-indigo-100 text-sm sm:text-base leading-relaxed">
                        Pernahkah kamu bertanya-tanya berapa banyak kombinasi PIN HP yang mungkin dibuat, atau seberapa besar peluang memenangkan undian? Di modul ini, kita akan belajar menghitung kemungkinan secara logis dan menyenangkan!
                    </p>
                    <div class="pt-2 flex flex-wrap gap-3">
                        <button onclick="switchTab('materi')" class="px-5 py-3 bg-white text-indigo-700 font-bold rounded-xl text-sm shadow-md hover:bg-indigo-50 transition flex items-center gap-2">
                            <span>Mulai Belajar Materi</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                        <button onclick="switchTab('latihan')" class="px-5 py-3 bg-indigo-500/40 text-white border border-white/25 font-semibold rounded-xl text-sm hover:bg-indigo-500/60 transition">
                            Langsung Uji Kemampuan
                        </button>
                    </div>
                </div>
                <!-- Dekorasi Abstrak -->
                <div class="hidden md:flex absolute right-8 bottom-6 opacity-20 text-8xl font-black select-none pointer-events-none">
                    P(A)
                </div>
            </div>

            <!-- Tujuan Pembelajaran -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-6">
                <div class="flex items-center gap-3 border-b border-slate-100 pb-4">
                    <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-600 flex items-center justify-center text-lg">
                        <i class="fa-solid fa-bullseye"></i>
                    </div>
                    <div>
                        <h2 class="text-xl font-bold text-slate-900">Tujuan Pembelajaran</h2>
                        <p class="text-xs sm:text-sm text-slate-500">Setelah mempelajari media ini, kamu diharapkan mampu:</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- Tujuan 1 -->
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex gap-3.5 items-start">
                        <span class="w-7 h-7 rounded-lg bg-indigo-600 text-white font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">1</span>
                        <div>
                            <h3 class="font-bold text-slate-900 text-sm sm:text-base">Membedakan Konsep</h3>
                            <p class="text-slate-600 text-xs sm:text-sm mt-1 leading-relaxed">
                                Membedakan situasi masalah kontekstual yang memperhatikan urutan (<strong>permutasi</strong>) dan yang tidak memperhatikan urutan (<strong>kombinasi</strong>).
                            </p>
                        </div>
                    </div>

                    <!-- Tujuan 2 -->
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex gap-3.5 items-start">
                        <span class="w-7 h-7 rounded-lg bg-indigo-600 text-white font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">2</span>
                        <div>
                            <h3 class="font-bold text-slate-900 text-sm sm:text-base">Menghitung Permutasi</h3>
                            <p class="text-slate-600 text-xs sm:text-sm mt-1 leading-relaxed">
                                Menentukan banyaknya susunan menggunakan rumus <strong>permutasi unsur berbeda</strong>, <strong>permutasi unsur sama</strong>, dan <strong>permutasi siklis</strong>.
                            </p>
                        </div>
                    </div>

                    <!-- Tujuan 3 -->
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex gap-3.5 items-start">
                        <span class="w-7 h-7 rounded-lg bg-indigo-600 text-white font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">3</span>
                        <div>
                            <h3 class="font-bold text-slate-900 text-sm sm:text-base">Menghitung Kombinasi</h3>
                            <p class="text-slate-600 text-xs sm:text-sm mt-1 leading-relaxed">
                                Menghitung banyaknya cara pemilihan kelompok atau himpunan bagian menggunakan rumus <strong>kombinasi</strong> secara tepat.
                            </p>
                        </div>
                    </div>

                    <!-- Tujuan 4 -->
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex gap-3.5 items-start">
                        <span class="w-7 h-7 rounded-lg bg-indigo-600 text-white font-bold text-sm flex items-center justify-center shrink-0 mt-0.5">4</span>
                        <div>
                            <h3 class="font-bold text-slate-900 text-sm sm:text-base">Menyelesaikan Masalah Peluang</h3>
                            <p class="text-slate-600 text-xs sm:text-sm mt-1 leading-relaxed">
                                Menentukan nilai <strong>peluang suatu kejadian</strong> dengan memanfaatkan konsep permutasi dan kombinasi dalam penentuan titik sampel dan ruang sampel.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- BAGIAN 2: MATERI PEMBELAJARAN & KALKULATOR MINI -->
        <section id="section-materi" class="tab-section hidden space-y-6">
            
            <!-- Sub-menu Materi Cepat -->
            <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-3">
                <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Lompat ke Topik:</span>
                <div class="flex flex-wrap gap-2">
                    <a href="#topik-permutasi" class="px-3 py-1.5 rounded-lg bg-indigo-50 text-indigo-700 text-xs font-semibold hover:bg-indigo-100">A. Permutasi</a>
                    <a href="#topik-kombinasi" class="px-3 py-1.5 rounded-lg bg-emerald-50 text-emerald-700 text-xs font-semibold hover:bg-emerald-100">B. Kombinasi</a>
                    <a href="#topik-peluang" class="px-3 py-1.5 rounded-lg bg-amber-50 text-amber-700 text-xs font-semibold hover:bg-amber-100">C. Peluang Kejadian</a>
                    <a href="#topik-kalkulator" class="px-3 py-1.5 rounded-lg bg-violet-50 text-violet-700 text-xs font-semibold hover:bg-violet-100"><i class="fa-solid fa-calculator mr-1"></i>Kalkulator nPr & nCr</a>
                </div>
            </div>

            <!-- Materi A: Permutasi -->
            <article id="topik-permutasi" class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-5">
                <div class="flex items-center justify-between flex-wrap gap-2">
                    <span class="px-3 py-1 rounded-full bg-indigo-100 text-indigo-700 text-xs font-bold">TOPIK A</span>
                    <span class="text-xs font-semibold text-rose-600 bg-rose-50 px-3 py-1 rounded-full border border-rose-100">
                        <i class="fa-solid fa-arrow-down-1-9 mr-1"></i> Kunci: URUTAN DIPERHATIKAN (AB ≠ BA)
                    </span>
                </div>
                <h2 class="text-2xl font-extrabold text-slate-900">1. Permutasi</h2>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                    <strong>Permutasi</strong> adalah susunan yang dibentuk dari sebagian atau seluruh elemen suatu himpunan dengan <strong>memperhatikan urutannya</strong>. Misalnya, memilih Ketua dan Wakil Ketua dari Budi dan Ani menghasilkan dua susunan berbeda: (Budi = Ketua, Ani = Wakil) berbeda dengan (Ani = Ketua, Budi = Wakil).
                </p>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4 pt-2">
                    <!-- Jenis 1 -->
                    <div class="p-5 rounded-2xl bg-indigo-50/60 border border-indigo-100 space-y-3">
                        <h3 class="font-bold text-indigo-950 text-base">a. Permutasi Unsur Berbeda</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Menyusun <em>r</em> unsur dari <em>n</em> unsur yang semuanya berbeda (<em>r ≤ n</em>).
                        </p>
                        <div class="bg-white p-3 rounded-xl border border-indigo-200 text-center font-mono text-sm sm:text-base font-bold text-indigo-700">
                            P(n, r) = n! / (n - r)!
                        </div>
                        <p class="text-xs text-slate-500">
                            <strong>Catatan:</strong> n! = n × (n-1) × ... × 1, dan 0! = 1.
                        </p>
                    </div>

                    <!-- Jenis 2 -->
                    <div class="p-5 rounded-2xl bg-indigo-50/60 border border-indigo-100 space-y-3">
                        <h3 class="font-bold text-indigo-950 text-base">b. Permutasi Unsur Sama</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Menyusun <em>n</em> unsur yang memuat beberapa unsur yang kembar/sama (k₁, k₂, ...).
                        </p>
                        <div class="bg-white p-3 rounded-xl border border-indigo-200 text-center font-mono text-sm sm:text-base font-bold text-indigo-700">
                            P = n! / (k₁! · k₂! · ...)
                        </div>
                        <p class="text-xs text-slate-500">
                            <strong>Contoh kasus:</strong> Menyusun huruf dari kata "MATEMATIKA".
                        </p>
                    </div>

                    <!-- Jenis 3 -->
                    <div class="p-5 rounded-2xl bg-indigo-50/60 border border-indigo-100 space-y-3">
                        <h3 class="font-bold text-indigo-950 text-base">c. Permutasi Siklis</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            Menyusun <em>n</em> unsur berbeda dalam posisi melingkar (seperti duduk mengelilingi meja bundar).
                        </p>
                        <div class="bg-white p-3 rounded-xl border border-indigo-200 text-center font-mono text-sm sm:text-base font-bold text-indigo-700">
                            P<sub>siklis</sub> = (n - 1)!
                        </div>
                        <p class="text-xs text-slate-500">
                            <strong>Contoh kasus:</strong> 5 orang duduk melingkar = (5-1)! = 4! = 24 cara.
                        </p>
                    </div>
                </div>
            </article>

            <!-- Materi B: Kombinasi -->
            <article id="topik-kombinasi" class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-5">
                <div class="flex items-center justify-between flex-wrap gap-2">
                    <span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-700 text-xs font-bold">TOPIK B</span>
                    <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-full border border-emerald-200">
                        <i class="fa-solid fa-layer-group mr-1"></i> Kunci: URUTAN TIDAK DIPERHATIKAN (AB = BA)
                    </span>
                </div>
                <h2 class="text-2xl font-extrabold text-slate-900">2. Kombinasi</h2>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                    <strong>Kombinasi</strong> adalah pemilihan sebagian atau seluruh elemen dari suatu himpunan <strong>tanpa memperhatikan urutannya</strong>. Jika kamu memilih 2 siswa (Budi dan Ani) untuk mewakili lomba cerdas cermat tanpa jabatan tertentu, maka memilih {Budi, Ani} sama saja dengan memilih {Ani, Budi}.
                </p>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-center">
                    <div class="p-5 rounded-2xl bg-emerald-50/70 border border-emerald-200 space-y-3">
                        <h3 class="font-bold text-emerald-950 text-base">Rumus Kombinasi</h3>
                        <div class="bg-white p-4 rounded-xl border border-emerald-200 text-center font-mono text-base sm:text-lg font-bold text-emerald-700">
                            C(n, r) = n! / [ r! · (n - r)! ]
                        </div>
                        <p class="text-xs text-slate-600">
                            Sering juga ditulis dalam notasi <sub>n</sub>C<sub>r</sub> atau kurung vektor atas-bawah.
                        </p>
                    </div>

                    <!-- Tabel Perbandingan Cepat -->
                    <div class="overflow-hidden rounded-2xl border border-slate-200">
                        <table class="w-full text-left text-xs sm:text-sm">
                            <thead class="bg-slate-100 text-slate-800 font-bold">
                                <tr>
                                    <th class="p-3">Aspek</th>
                                    <th class="p-3 text-indigo-700">Permutasi</th>
                                    <th class="p-3 text-emerald-700">Kombinasi</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-200 bg-white">
                                <tr>
                                    <td class="p-3 font-semibold">Urutan</td>
                                    <td class="p-3">Diperhatikan (AB ≠ BA)</td>
                                    <td class="p-3">Diabaikan (AB = BA)</td>
                                </tr>
                                <tr>
                                    <td class="p-3 font-semibold">Kata Kunci Soal</td>
                                    <td class="p-3">Susunan, jabatan, juara 1-2-3, antrean, kode/PIN</td>
                                    <td class="p-3">Memilih tim, jabat tangan, mengambil bola acak</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </article>

            <!-- Materi C: Peluang Kejadian -->
            <article id="topik-peluang" class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-5">
                <div class="flex items-center justify-between flex-wrap gap-2">
                    <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold">TOPIK C</span>
                    <span class="text-xs font-semibold text-amber-800 bg-amber-50 px-3 py-1 rounded-full border border-amber-200">
                        Nilai Peluang: 0 ≤ P(A) ≤ 1
                    </span>
                </div>
                <h2 class="text-2xl font-extrabold text-slate-900">3. Peluang Suatu Kejadian</h2>
                <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                    <strong>Peluang (probabilitas)</strong> mengukur seberapa besar kemungkinan terjadinya suatu kejadian dari seluruh hasil yang mungkin terjadi dalam suatu percobaan acak.
                </p>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                        <h4 class="font-bold text-slate-900 text-sm">Ruang Sampel (S)</h4>
                        <p class="text-xs text-slate-600 mt-1">Himpunan semua hasil yang mungkin terjadi. Banyak anggotanya ditulis <strong>n(S)</strong>.</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                        <h4 class="font-bold text-slate-900 text-sm">Titik Sampel & Kejadian (A)</h4>
                        <p class="text-xs text-slate-600 mt-1">Setiap anggota ruang sampel disebut titik sampel. Kejadian A adalah himpunan bagian dari S dengan banyak anggota <strong>n(A)</strong>.</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-amber-50 border border-amber-200">
                        <h4 class="font-bold text-amber-950 text-sm">Rumus Peluang Teoretis</h4>
                        <div class="mt-2 bg-white py-2 px-3 rounded-lg border border-amber-200 font-mono font-bold text-center text-amber-700 text-sm">
                            P(A) = n(A) / n(S)
                        </div>
                    </div>
                </div>

                <div class="p-4 rounded-2xl bg-indigo-50 border border-indigo-100 flex gap-3 items-start">
                    <i class="fa-solid fa-link text-indigo-600 mt-1"></i>
                    <p class="text-xs sm:text-sm text-indigo-950 leading-relaxed">
                        <strong>Keterkaitan dengan Permutasi & Kombinasi:</strong> Saat percobaan melibatkan pengambilan banyak objek sekaligus (misal: mengambil 3 bola dari kotak berisi 10 bola), menghitung <strong>n(A)</strong> dan <strong>n(S)</strong> secara manual akan sangat lama. Di sinilah kita menggunakan rumus <strong>Kombinasi</strong> atau <strong>Permutasi</strong>!
                    </p>
                </div>
            </article>

            <!-- Kalkulator Interaktif Mini -->
            <div id="topik-kalkulator" class="bg-gradient-to-br from-slate-900 to-indigo-950 rounded-3xl p-6 sm:p-8 text-white shadow-lg space-y-5">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl bg-indigo-500/30 border border-indigo-400/30 flex items-center justify-center text-indigo-300">
                        <i class="fa-solid fa-calculator"></i>
                    </div>
                    <div>
                        <h3 class="text-lg sm:text-xl font-bold">Kalkulator Mini Eksplorasi nPr & nCr</h3>
                        <p class="text-xs text-indigo-200">Uji coba nilai n (total unsur) dan r (unsur dipilih) untuk melihat perbandingan hasilnya!</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
                    <div>
                        <label for="calc-n" class="block text-xs font-semibold text-indigo-200 mb-1.5">Total Unsur (n) [maks 20]</label>
                        <input type="number" id="calc-n" min="0" max="20" value="5" oninput="calculateCombinatorics()" class="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white font-bold focus:outline-none focus:ring-2 focus:ring-indigo-400">
                    </div>
                    <div>
                        <label for="calc-r" class="block text-xs font-semibold text-indigo-200 mb-1.5">Unsur Dipilih (r) [r ≤ n]</label>
                        <input type="number" id="calc-r" min="0" max="20" value="2" oninput="calculateCombinatorics()" class="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white font-bold focus:outline-none focus:ring-2 focus:ring-indigo-400">
                    </div>
                    <div id="calc-error" class="hidden text-xs text-rose-300 bg-rose-500/20 border border-rose-400/30 px-3 py-2.5 rounded-xl">
                        Pastikan 0 ≤ r ≤ n dan n ≤ 20.
                    </div>
                </div>

                <div id="calc-results" class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                    <div class="bg-white/10 border border-white/15 rounded-2xl p-4">
                        <span class="text-xs text-indigo-300 font-semibold block">Permutasi P(n, r) — Urutan Penting</span>
                        <span id="res-perm" class="text-2xl sm:text-3xl font-extrabold text-white mt-1 block">20</span>
                        <span id="step-perm" class="text-xs text-slate-300 font-mono mt-1 block">5! / (5 - 2)! = 120 / 6</span>
                    </div>
                    <div class="bg-white/10 border border-white/15 rounded-2xl p-4">
                        <span class="text-xs text-emerald-300 font-semibold block">Kombinasi C(n, r) — Urutan Diabaikan</span>
                        <span id="res-comb" class="text-2xl sm:text-3xl font-extrabold text-emerald-300 mt-1 block">10</span>
                        <span id="step-comb" class="text-xs text-slate-300 font-mono mt-1 block">5! / (2! × 3!) = 120 / 12</span>
                    </div>
                </div>
            </div>

            <div class="flex justify-end">
        <!-- BAGIAN 3: CONTOH SOAL & PEMBAHASAN (10 SOAL KONTEKSTUAL A-E) -->
        <section id="section-contoh" class="tab-section hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <span class="px-3 py-1 rounded-full bg-indigo-100 text-indigo-700 text-xs font-bold">10 CONTOH SOAL KONTEKSTUAL</span>
                    <h2 class="text-2xl font-extrabold text-slate-900 mt-2">Contoh Soal & Pembahasan Lengkap</h2>
                    <p class="text-sm text-slate-600 mt-1">
                        Pelajari 10 variasi soal pilihan ganda (A–E) berikut. Klik tombol <strong>"Lihat Jawaban & Pembahasan"</strong> pada tiap nomor untuk melihat langkah penyelesaiannya.
                    </p>
                </div>
                <button onclick="toggleAllPembahasan()" id="btn-toggle-all" class="shrink-0 px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold transition flex items-center gap-2">
                    <i class="fa-solid fa-list-check"></i>
                    <span>Buka Semua Pembahasan</span>
                </button>
            </div>

            <div id="contoh-container" class="space-y-6">
                <!-- Diisi secara dinamis oleh JavaScript (10 Soal) -->
            </div>

            <div class="flex justify-end">
                <button onclick="switchTab('latihan')" class="px-6 py-3 bg-indigo-600 text-white font-bold rounded-xl text-sm shadow-md hover:bg-indigo-700 transition flex items-center gap-2">
                    <span>Kerjakan 8 Soal Latihan</span>
                    <i class="fa-solid fa-arrow-right"></i>
                </button>
            </div>
        </section>

        <!-- BAGIAN 4: LATIHAN SOAL PILIHAN GANDA (8 SOAL A-E INTERAKTIF) -->
        <section id="section-latihan" class="tab-section hidden space-y-6">
            <!-- Header & Skor Latihan -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <h2 class="text-2xl font-extrabold text-slate-900">Latihan Soal Pilihan Ganda (8 Soal • Opsi A–E)</h2>
                    <p class="text-sm text-slate-600 mt-1">Pilih satu jawaban terbaik (A, B, C, D, atau E) pada setiap nomor, lalu klik tombol periksa skor di bagian bawah.</p>
                </div>
                <div id="quiz-score-badge" class="hidden shrink-0 px-5 py-3 rounded-2xl bg-indigo-600 text-white text-center shadow-md">
                    <span class="text-xs uppercase tracking-wider font-semibold block opacity-80">Skor Akhir Kamu</span>
                    <span id="quiz-score-text" class="text-2xl font-black">0 / 100</span>
                </div>
            </div>

            <!-- Pesan Peringatan Custom (Pengganti alert) -->
            <div id="quiz-alert" class="hidden p-4 rounded-2xl bg-amber-50 border border-amber-300 text-amber-900 text-sm font-medium flex items-center justify-between gap-3">
                <div class="flex items-center gap-2.5">
                    <i class="fa-solid fa-circle-exclamation text-amber-600 text-lg"></i>
                    <span id="quiz-alert-msg">Masih ada soal yang belum dijawab. Yuk lengkapi semua jawaban dulu!</span>
                </div>
                <button onclick="document.getElementById('quiz-alert').classList.add('hidden')" class="text-amber-700 hover:text-amber-950 font-bold px-2">✕</button>
            </div>

            <!-- Daftar Soal Latihan -->
            <div id="latihan-container" class="space-y-6">
                <!-- Diisi oleh JavaScript -->
            </div>

            <!-- Tombol Aksi Latihan -->
            <div class="bg-white p-5 rounded-3xl border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-4">
                <button onclick="resetQuiz()" class="px-5 py-3 rounded-xl border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-100 transition flex items-center gap-2">
                    <i class="fa-solid fa-rotate-right"></i>
                    <span>Ulangi Latihan</span>
                </button>
                <button onclick="submitQuiz()" id="btn-submit-quiz" class="px-6 py-3 rounded-xl bg-emerald-600 text-white font-bold text-sm shadow-md hover:bg-emerald-700 transition flex items-center gap-2">
                    <i class="fa-solid fa-check-double"></i>
                    <span>Periksa Skor & Pembahasan</span>
                </button>
            </div>
        </section>

        <!-- BAGIAN 5: REFLEKSI PEMBELAJARAN -->
        <section id="section-refleksi" class="tab-section hidden space-y-6">
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-6">
                <div class="flex items-center gap-3 border-b border-slate-100 pb-4">
                    <div class="w-10 h-10 rounded-xl bg-violet-100 text-violet-600 flex items-center justify-center text-lg">
                        <i class="fa-solid fa-pen-nib"></i>
                    </div>
                    <div>
                        <h2 class="text-2xl font-extrabold text-slate-900">Refleksi Pembelajaran</h2>
                        <p class="text-xs sm:text-sm text-slate-500">Luangkan waktu 2 menit untuk mengevaluasi pemahamanmu hari ini.</p>
                    </div>
                </div>

                <!-- Form Refleksi Interaktif -->
                <div class="space-y-5">
                    <div>
                        <label class="block font-bold text-slate-800 text-sm mb-2">
                            1. Bagaimana tingkat pemahamanmu setelah mempelajari materi Permutasi, Kombinasi, dan Peluang?
                        </label>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3" id="mood-selector">
                            <button type="button" onclick="selectMood(this, 'Sangat Paham & Siap Ujian')" class="mood-btn p-3.5 rounded-2xl border-2 border-slate-200 text-left hover:border-indigo-400 transition flex items-center gap-3">
                                <span class="text-2xl">🤩</span>
                                <span class="text-xs sm:text-sm font-semibold text-slate-700">Sangat Paham & Siap Ujian</span>
                            </button>
                            <button type="button" onclick="selectMood(this, 'Cukup Paham, Perlu Latihan Lagi')" class="mood-btn p-3.5 rounded-2xl border-2 border-slate-200 text-left hover:border-indigo-400 transition flex items-center gap-3">
                                <span class="text-2xl">🙂</span>
                                <span class="text-xs sm:text-sm font-semibold text-slate-700">Cukup Paham, Perlu Latihan</span>
                            </button>
                            <button type="button" onclick="selectMood(this, 'Masih Bingung Membedakan Rumus')" class="mood-btn p-3.5 rounded-2xl border-2 border-slate-200 text-left hover:border-indigo-400 transition flex items-center gap-3">
                                <span class="text-2xl">🤔</span>
                                <span class="text-xs sm:text-sm font-semibold text-slate-700">Masih Bingung Membedakan</span>
                            </button>
                        </div>
                    </div>

                    <div>
                        <label for="ref-q1" class="block font-bold text-slate-800 text-sm mb-1.5">
                            2. Dengan bahasamu sendiri, bagaimana cara membedakan soal Permutasi dan Kombinasi?
                        </label>
                        <textarea id="ref-q1" rows="2" placeholder="Contoh: Kalau permutasi urutannya penting seperti juara 1-2-3, kalau kombinasi urutannya bebas..." class="w-full p-3.5 rounded-2xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
                    </div>

                    <div>
                        <label for="ref-q2" class="block font-bold text-slate-800 text-sm mb-1.5">
                            3. Bagian materi atau soal mana yang terasa paling menantang bagimu?
                        </label>
                        <textarea id="ref-q2" rows="2" placeholder="Tuliskan bagian yang masih perlu kamu pelajari ulang..." class="w-full p-3.5 rounded-2xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
                    </div>

                    <div>
                        <label for="ref-q3" class="block font-bold text-slate-800 text-sm mb-1.5">
                            4. Sebutkan satu contoh penerapan permutasi, kombinasi, atau peluang dalam kehidupan sehari-hari!
                        </label>
                        <textarea id="ref-q3" rows="2" placeholder="Contoh: Membuat password akun, peluang cuaca hujan, atau menyusun jadwal piket..." class="w-full p-3.5 rounded-2xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
                    </div>

                    <div class="flex flex-wrap items-center gap-3 pt-2">
                        <button onclick="saveReflection()" class="px-6 py-3 bg-indigo-600 text-white font-bold rounded-xl text-sm shadow-md hover:bg-indigo-700 transition flex items-center gap-2">
                            <i class="fa-solid fa-floppy-disk"></i>
                            <span>Simpan Ringkasan Refleksi</span>
                        </button>
                        <button id="btn-copy-ref" onclick="copyReflection()" class="hidden px-5 py-3 bg-slate-100 text-slate-800 border border-slate-300 font-semibold rounded-xl text-sm hover:bg-slate-200 transition flex items-center gap-2">
                            <i class="fa-solid fa-copy"></i>
                            <span>Salin Teks Refleksi</span>
                        </button>
                        <button id="btn-print-ref" onclick="window.print()" class="hidden px-5 py-3 bg-emerald-50 text-emerald-700 border border-emerald-200 font-semibold rounded-xl text-sm hover:bg-emerald-100 transition flex items-center gap-2">
                            <i class="fa-solid fa-print"></i>
                            <span>Cetak / Simpan PDF</span>
                        </button>
                    </div>
                </div>

                <!-- Ringkasan Hasil Refleksi -->
                <div id="reflection-summary" class="hidden p-5 rounded-2xl bg-emerald-50 border border-emerald-200 space-y-2">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold uppercase tracking-wider text-emerald-700"><i class="fa-solid fa-circle-check mr-1"></i> Ringkasan Refleksimu Tersimpan</span>
                        <span id="copy-feedback" class="text-xs font-semibold text-indigo-600 hidden">Berhasil disalin!</span>
                    </div>
                    <pre id="reflection-output" class="whitespace-pre-wrap font-sans text-sm text-slate-700 leading-relaxed bg-white p-4 rounded-xl border border-emerald-100"></pre>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-6 mt-auto">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <p>Media Pembelajaran Matematika SMA/SMK — <strong>Permutasi, Kombinasi & Peluang</strong></p>
            <p>Siap dipublikasikan melalui GitHub Pages</p>
        </div>
    </footer>

    <!-- Logika Aplikasi Interaktif -->
    <script>
        // ==========================================
        // DATA 10 CONTOH SOAL (PILIHAN GANDA A - E)
        // ==========================================
        const contohSoalData = [
            {
                id: 1,
                kategori: "1. Permutasi Unsur Berbeda (Jabatan)",
                badgeColor: "bg-indigo-100 text-indigo-700",
                pertanyaan: "Dalam sebuah organisasi OSIS yang terdiri dari 8 pengurus inti, akan dipilih 3 orang untuk menduduki jabatan Ketua, Sekretaris, dan Bendahara. Banyaknya susunan pengurus berbeda yang dapat dibentuk adalah...",
                opsi: {
                    A: "56 susunan",
                    B: "168 susunan",
                    C: "336 susunan",
                    D: "512 susunan",
                    E: "6.720 susunan"
                },
                jawabanBenar: "C",
                pembahasan: [
                    "<strong>Langkah 1 (Identifikasi Konsep):</strong> Jabatan yang dipilih berbeda-beda (Ketua, Sekretaris, Bendahara). Karena urutan jabatan berpengaruh, digunakan <strong>Permutasi Unsur Berbeda</strong>.",
                    "<strong>Langkah 2 (Tentukan Nilai n dan r):</strong> Total calon n = 8, banyak jabatan dipilih r = 3.",
                    "<strong>Langkah 3 (Hitung Rumus):</strong> P(8, 3) = 8! / (8 - 3)! = 8! / 5! = 8 × 7 × 6 = <strong>336 susunan</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>C</strong>."
                ]
            },
            {
                id: 2,
                kategori: "2. Permutasi Unsur Berbeda (Susunan Bilangan)",
                badgeColor: "bg-indigo-100 text-indigo-700",
                pertanyaan: "Dari angka-angka 2, 3, 5, 7, 8, dan 9 akan disusun kode PIN ATM yang terdiri atas 4 angka berbeda. Banyaknya kode PIN berbeda yang dapat dibuat adalah...",
                opsi: {
                    A: "15 kode",
                    B: "120 kode",
                    C: "240 kode",
                    D: "360 kode",
                    E: "1.296 kode"
                },
                jawabanBenar: "D",
                pembahasan: [
                    "<strong>Langkah 1 (Identifikasi Konsep):</strong> Kode PIN memperhatikan urutan posisi angka (misal 2357 berbeda dengan 7532), sehingga menggunakan <strong>Permutasi</strong>.",
                    "<strong>Langkah 2 (Tentukan Nilai n dan r):</strong> Tersedia 6 angka (n = 6), diambil 4 angka berbeda (r = 4).",
                    "<strong>Langkah 3 (Hitung Rumus):</strong> P(6, 4) = 6! / (6 - 4)! = 6! / 2! = 6 × 5 × 4 × 3 = <strong>360 kode</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>D</strong>."
                ]
            },
            {
                id: 3,
                kategori: "3. Permutasi Unsur Sama",
                badgeColor: "bg-indigo-100 text-indigo-700",
                pertanyaan: "Banyaknya susunan kata berbeda yang dapat dibentuk dari semua huruf pada kata \"MATEMATIKA\" adalah...",
                opsi: {
                    A: "151.200 susunan",
                    B: "302.400 susunan",
                    C: "453.600 susunan",
                    D: "604.800 susunan",
                    E: "3.628.800 susunan"
                },
                jawabanBenar: "A",
                pembahasan: [
                    "<strong>Langkah 1 (Identifikasi Unsur):</strong> Kata \"MATEMATIKA\" terdiri dari total 10 huruf (n = 10). Terdapat beberapa huruf kembar: M = 2, A = 3, T = 2 (sedangkan E = 1, I = 1, K = 1).",
                    "<strong>Langkah 2 (Gunakan Permutasi Unsur Sama):</strong><br>P = 10! / (2! × 3! × 2!)",
                    "<strong>Langkah 3 (Hitung Nilai):</strong><br>P = (10 × 9 × 8 × 7 × 6 × 5 × 4 × 3!) / (2 × 3! × 2) = (10 × 9 × 8 × 7 × 6 × 5 × 4) / 4 = <strong>151.200 susunan</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>A</strong>."
                ]
            },
            {
                id: 4,
                kategori: "4. Permutasi Siklis (Melingkar)",
                badgeColor: "bg-indigo-100 text-indigo-700",
                pertanyaan: "Suatu rapat panitia pensi dihadiri oleh Ketua, Wakil Ketua, Sekretaris, Bendahara, dan 3 koordinator seksi yang duduk mengelilingi sebuah meja bundar. Jika Ketua dan Wakil Ketua harus selalu duduk berdampingan, banyaknya susunan duduk melingkar yang mungkin adalah...",
                opsi: {
                    A: "120 susunan",
                    B: "240 susunan",
                    C: "360 susunan",
                    D: "720 susunan",
                    E: "1.440 susunan"
                },
                jawabanBenar: "B",
                pembahasan: [
                    "<strong>Langkah 1 (Kelompokkan Unsur Berdampingan):</strong> Total ada 7 orang. Karena Ketua dan Wakil Ketua selalu berdampingan, anggap keduanya sebagai 1 kesatuan unsur, sehingga tersisa 6 unsur yang duduk melingkar.",
                    "<strong>Langkah 2 (Hitung Permutasi Siklis):</strong> P<sub>siklis</sub> = (6 - 1)! = 5! = 120 cara.",
                    "<strong>Langkah 3 (Perhatikan Tukar Posisi Internal):</strong> Ketua dan Wakil Ketua dapat bertukar posisi duduk di antara mereka berdua sebanyak 2! = 2 cara.",
                    "<strong>Langkah 4 (Kalikan):</strong> Total susunan = 120 × 2 = <strong>240 susunan</strong>. Jawaban benar: <strong>B</strong>."
                ]
            },
            {
                id: 5,
                kategori: "5. Kombinasi (Pemilihan Tim)",
                badgeColor: "bg-emerald-100 text-emerald-700",
                pertanyaan: "Seorang pelatih futsal memiliki 10 pemain berbakat. Untuk pertandingan pembuka, ia harus memilih 5 pemain utama yang akan turun ke lapangan. Banyaknya cara pelatih tersebut memilih tim utama adalah...",
                opsi: {
                    A: "50 cara",
                    B: "120 cara",
                    C: "252 cara",
                    D: "3.024 cara",
                    E: "30.240 cara"
                },
                jawabanBenar: "C",
                pembahasan: [
                    "<strong>Langkah 1 (Identifikasi Konsep):</strong> Pemilihan 5 pemain menjadi satu tim tidak memperhatikan urutan siapa yang dipanggil lebih dulu, sehingga menggunakan <strong>Kombinasi</strong>.",
                    "<strong>Langkah 2 (Tentukan Nilai n dan r):</strong> Total pemain n = 10, pemain dipilih r = 5.",
                    "<strong>Langkah 3 (Hitung Rumus):</strong> C(10, 5) = 10! / (5! × 5!) = (10 × 9 × 8 × 7 × 6) / (5 × 4 × 3 × 2 × 1) = 30.240 / 120 = <strong>252 cara</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>C</strong>."
                ]
            },
            {
                id: 6,
                kategori: "6. Kombinasi Bersyarat (Panitia)",
                badgeColor: "bg-emerald-100 text-emerald-700",
                pertanyaan: "Dari 6 siswa putra dan 4 siswa putri akan dibentuk tim delegasi lomba cerdas cermat yang beranggotakan 3 putra dan 2 putri. Banyaknya cara membentuk tim delegasi tersebut adalah...",
                opsi: {
                    A: "26 cara",
                    B: "60 cara",
                    C: "90 cara",
                    D: "120 cara",
                    E: "240 cara"
                },
                jawabanBenar: "D",
                pembahasan: [
                    "<strong>Langkah 1 (Pilih Siswa Putra):</strong> Memilih 3 putra dari 6 putra tanpa urutan:<br>C(6, 3) = (6 × 5 × 4) / (3 × 2 × 1) = 20 cara.",
                    "<strong>Langkah 2 (Pilih Siswa Putri):</strong> Memilih 2 putri dari 4 putri tanpa urutan:<br>C(4, 2) = (4 × 3) / (2 × 1) = 6 cara.",
                    "<strong>Langkah 3 (Aturan Perkalian):</strong> Karena keduanya dipilih bersamaan untuk satu tim, kalikan hasilnya: 20 × 6 = <strong>120 cara</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>D</strong>."
                ]
            },
            {
                id: 7,
                kategori: "7. Kombinasi (Geometri / Jabat Tangan)",
                badgeColor: "bg-emerald-100 text-emerald-700",
                pertanyaan: "Pada sebuah bidang datar terdapat 8 titik yang tidak segaris (tidak ada tiga titik yang terletak pada satu garis lurus). Banyaknya segitiga berbeda yang dapat dibuat dengan menghubungkan titik-titik tersebut adalah...",
                opsi: {
                    A: "24 segitiga",
                    B: "28 segitiga",
                    C: "56 segitiga",
                    D: "112 segitiga",
                    E: "336 segitiga"
                },
                jawabanBenar: "C",
                pembahasan: [
                    "<strong>Langkah 1 (Identifikasi Konsep):</strong> Sebuah segitiga dibentuk dengan menghubungkan 3 titik. Segitiga ABC sama dengan segitiga BCA (urutan titik tidak mengubah bentuk segitiga), maka digunakan <strong>Kombinasi</strong>.",
                    "<strong>Langkah 2 (Hitung Rumus):</strong> Dari n = 8 titik dipilih r = 3 titik:<br>C(8, 3) = 8! / (3! × 5!) = (8 × 7 × 6) / (3 × 2 × 1) = <strong>56 segitiga</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>C</strong>."
                ]
            },
            {
                id: 8,
                kategori: "8. Peluang Kejadian (Pengambilan Bola)",
                badgeColor: "bg-amber-100 text-amber-800",
                pertanyaan: "Sebuah kotak berisi 6 bola merah dan 4 bola biru. Jika dari dalam kotak diambil 2 bola sekaligus secara acak, peluang terambilnya kedua bola berwarna merah adalah...",
                opsi: {
                    A: "1/6",
                    B: "1/3",
                    C: "2/5",
                    D: "3/5",
                    E: "2/3"
                },
                jawabanBenar: "B",
                pembahasan: [
                    "<strong>Langkah 1 (Hitung Ruang Sampel n(S)):</strong> Total bola = 6 + 4 = 10 bola. Diambil 2 bola sekaligus:<br>n(S) = C(10, 2) = (10 × 9) / 2 = <strong>45</strong>.",
                    "<strong>Langkah 2 (Hitung Kejadian n(A)):</strong> Terambil 2 bola merah dari 6 bola merah:<br>n(A) = C(6, 2) = (6 × 5) / 2 = <strong>15</strong>.",
                    "<strong>Langkah 3 (Hitung Peluang):</strong> P(A) = n(A) / n(S) = 15 / 45 = <strong>1/3</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>B</strong>."
                ]
            },
            {
                id: 9,
                kategori: "9. Peluang Kejadian (Kombinasi Majemuk)",
                badgeColor: "bg-amber-100 text-amber-800",
                pertanyaan: "Dalam sebuah keranjang terdapat 7 buah apel segar dan 3 buah apel yang mulai memar. Jika diambil 3 buah apel secara acak sekaligus, peluang terambilnya 2 apel segar dan 1 apel memar adalah...",
                opsi: {
                    A: "7/40",
                    B: "21/120",
                    C: "7/24",
                    D: "21/40",
                    E: "3/10"
                },
                jawabanBenar: "D",
                pembahasan: [
                    "<strong>Langkah 1 (Hitung Ruang Sampel n(S)):</strong> Total apel = 7 + 3 = 10. Diambil 3 buah sekaligus:<br>n(S) = C(10, 3) = (10 × 9 × 8) / (3 × 2 × 1) = <strong>120</strong>.",
                    "<strong>Langkah 2 (Hitung Kejadian n(A)):</strong> Terambil 2 apel segar (dari 7) DAN 1 apel memar (dari 3):<br>n(A) = C(7, 2) × C(3, 1) = [(7 × 6)/2] × 3 = 21 × 3 = <strong>63</strong>.",
                    "<strong>Langkah 3 (Hitung Peluang):</strong> P(A) = 63 / 120 = <strong>21/40</strong> (sama-sama dibagi 3).",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>D</strong>."
                ]
            },
            {
                id: 10,
                kategori: "10. Peluang Kejadian (Aplikasi Permutasi)",
                badgeColor: "bg-amber-100 text-amber-800",
                pertanyaan: "Empat orang sahabat yaitu Andi, Budi, Citra, dan Dedi berfoto bersama dalam satu barisan lurus. Peluang Andi dan Budi selalu berdiri berdampingan di dalam foto tersebut adalah...",
                opsi: {
                    A: "1/6",
                    B: "1/4",
                    C: "1/3",
                    D: "1/2",
                    E: "2/3"
                },
                jawabanBenar: "D",
                pembahasan: [
                    "<strong>Langkah 1 (Hitung Ruang Sampel n(S)):</strong> 4 orang berbaris lurus tanpa syarat memiliki susunan sebanyak:<br>n(S) = 4! = 4 × 3 × 2 × 1 = <strong>24</strong>.",
                    "<strong>Langkah 2 (Hitung Kejadian n(A)):</strong> Andi & Budi selalu berdampingan dianggap 1 blok, sehingga ada 3 blok yang berbaris (3! cara), dan posisi Andi-Budi bisa ditukar (2! cara):<br>n(A) = 3! × 2! = 6 × 2 = <strong>12</strong>.",
                    "<strong>Langkah 3 (Hitung Peluang):</strong> P(A) = n(A) / n(S) = 12 / 24 = <strong>1/2</strong>.",
                    "<strong>Kesimpulan:</strong> Jawaban yang benar adalah <strong>D</strong>."
                ]
            }
        ];

        // ==========================================
        // DATA LATIHAN SOAL (8 SOAL PILIHAN GANDA A - E)
        // ==========================================
        const latihanSoalData = [
            {
                id: 1,
                pertanyaan: "Banyaknya susunan kata berbeda yang dapat dibentuk dari semua huruf pada kata \"STATISTIKA\" adalah...",
                opsi: {
                    A: "37.800",
                    B: "50.400",
                    C: "75.600",
                    D: "151.200",
                    E: "302.400"
                },
                jawabanBenar: "C",
                pembahasan: "Kata 'STATISTIKA' memiliki 10 huruf (n = 10). Huruf yang sama: S = 2, T = 3, A = 2, I = 2. Menggunakan permutasi unsur sama: P = 10! / (2! × 3! × 2! × 2!) = 3.628.800 / 48 = 75.600."
            },
            {
                id: 2,
                pertanyaan: "Enam orang anggota keluarga duduk mengelilingi sebuah meja makan bundar. Banyaknya posisi duduk melingkar yang berbeda yang dapat dibentuk adalah...",
                opsi: {
                    A: "24 cara",
                    B: "60 cara",
                    C: "120 cara",
                    D: "360 cara",
                    E: "720 cara"
                },
                jawabanBenar: "C",
                pembahasan: "Duduk mengelilingi meja bundar merupakan kasus Permutasi Siklis dengan n = 6. Rumus: P_siklis = (6 - 1)! = 5! = 5 × 4 × 3 × 2 × 1 = 120 cara."
            },
            {
                id: 3,
                pertanyaan: "Dalam sebuah pertemuan bisnis yang dihadiri oleh 9 orang, setiap orang saling berjabat tangan satu sama lain tepat satu kali. Banyaknya jabat tangan yang terjadi seluruhnya adalah...",
                opsi: {
                    A: "18 kali",
                    B: "36 kali",
                    C: "45 kali",
                    D: "72 kali",
                    E: "81 kali"
                },
                jawabanBenar: "B",
                pembahasan: "Jabat tangan melibatkan 2 orang tanpa memperhatikan urutan (A jabat tangan dengan B sama dengan B dengan A). Gunakan Kombinasi: C(9, 2) = (9 × 8) / 2 = 36 kali."
            },
            {
                id: 4,
                pertanyaan: "Dari angka-angka 1, 2, 3, 4, 5, dan 6 akan disusun bilangan ratusan yang terdiri atas 3 angka berbeda. Banyaknya bilangan yang dapat disusun adalah...",
                opsi: {
                    A: "20 bilangan",
                    B: "60 bilangan",
                    C: "120 bilangan",
                    D: "180 bilangan",
                    E: "216 bilangan"
                },
                jawabanBenar: "C",
                pembahasan: "Menyusun bilangan ratusan memperhatikan urutan (misal 123 berbeda dengan 321). Dari n = 6 angka dipilih r = 3 angka: P(6, 3) = 6 × 5 × 4 = 120 bilangan."
            },
            {
                id: 5,
                pertanyaan: "Sebuah kantong berisi 5 kelereng hijau dan 3 kelereng kuning. Jika diambil 2 kelereng sekaligus secara acak, peluang terambilnya 1 kelereng hijau dan 1 kelereng kuning adalah...",
                opsi: {
                    A: "15/56",
                    B: "8/28",
                    C: "15/28",
                    D: "5/14",
                    E: "3/8"
                },
                jawabanBenar: "C",
                pembahasan: "Total kelereng = 8. n(S) = C(8, 2) = (8 × 7)/2 = 28. Kejadian A (1 hijau dari 5 dan 1 kuning dari 3): n(A) = C(5, 1) × C(3, 1) = 5 × 3 = 15. Jadi P(A) = 15/28."
            },
            {
                id: 6,
                pertanyaan: "Pada pelemparan dua buah dadu bersisi enam secara bersamaan satu kali, peluang munculnya mata dadu berjumlah 9 adalah...",
                opsi: {
                    A: "1/12",
                    B: "1/9",
                    C: "1/6",
                    D: "5/36",
                    E: "1/4"
                },
                jawabanBenar: "B",
                pembahasan: "Ruang sampel 2 dadu: n(S) = 6 × 6 = 36. Pasangan mata dadu berjumlah 9 adalah {(3,6), (4,5), (5,4), (6,3)}, sehingga n(A) = 4. Peluang P(A) = 4/36 = 1/9."
            },
            {
                id: 7,
                pertanyaan: "Dari 8 orang calon pengurus karang taruna akan dipilih 4 orang sebagai panitia bakti sosial tanpa pembagian jabatan khusus. Banyaknya susunan panitia yang dapat dibentuk adalah...",
                opsi: {
                    A: "32 susunan",
                    B: "56 susunan",
                    C: "70 susunan",
                    D: "140 susunan",
                    E: "1.680 susunan"
                },
                jawabanBenar: "C",
                pembahasan: "Karena tidak ada pembagian jabatan khusus, urutan tidak diperhatikan sehingga menggunakan Kombinasi: C(8, 4) = (8 × 7 × 6 × 5) / (4 × 3 × 2 × 1) = 1.680 / 24 = 70 susunan."
            },
            {
                id: 8,
                pertanyaan: "Dalam sebuah kotak terdapat 4 kartu bernomor 1, 2, 3, dan 4. Jika diambil 2 kartu satu per satu tanpa pengembalian untuk disusun menjadi bilangan dua angka, peluang terbentuknya bilangan kelipatan 2 (genap) adalah...",
                opsi: {
                    A: "1/4",
                    B: "1/3",
                    C: "1/2",
                    D: "2/3",
                    E: "3/4"
                },
                jawabanBenar: "C",
                pembahasan: "Ruang sampel menyusun 2 angka berbeda dari 4 kartu: n(S) = P(4, 2) = 4 × 3 = 12. Bilangan genap harus berakhiran angka 2 atau 4 (ada 2 pilihan satuan), sedangkan puluhannya sisa 3 kartu: n(A) = 3 × 2 = 6. Peluang P(A) = 6/12 = 1/2."
            }
        ];

        // State Aplikasi
        let userAnswers = {};
        let quizSubmitted = false;
        let selectedMood = "";
        let allPembahasanOpen = false;
                    `;
                }).join('');

                // Box pembahasan muncul setelah disubmit
                let feedbackHTML = "";
                if (quizSubmitted) {
            // Update status header
            const labels = {
                beranda: "Tahap 1: Tujuan",
                materi: "Tahap 2: Materi",
                contoh: "Tahap 3: 10 Contoh Soal",
                latihan: "Tahap 4: Latihan (8 Soal)",
                refleksi: "Tahap 5: Refleksi"
            };
            document.getElementById('header-progress').textContent = labels[tabName] || "Belajar";
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

                return `
                    <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="px-3 py-1 rounded-full bg-slate-100 text-slate-700 text-xs font-bold">Soal Nomor ${idx + 1}</span>
                            ${userAnswers[soal.id] && !quizSubmitted ? '<span class="text-xs font-semibold text-indigo-600"><i class="fa-solid fa-check mr-1"></i>Terjawab</span>' : ''}
                        </div>
                        <div class="pt-2">
                            <button onclick="togglePembahasan(${item.id})" id="btn-pembahasan-${item.id}" class="px-4 py-2.5 rounded-xl bg-indigo-50 text-indigo-700 hover:bg-indigo-100 font-bold text-xs sm:text-sm transition flex items-center gap-2">
                                <i class="fa-solid fa-eye"></i>
                                <span>Lihat Jawaban & Pembahasan</span>
                            </button>
                        </div>

                        <div id="box-pembahasan-${item.id}" class="pembahasan-box hidden p-5 rounded-2xl bg-emerald-50/70 border border-emerald-200 space-y-2.5">
                            <div class="flex items-center gap-2 text-emerald-800 font-bold text-sm border-b border-emerald-200 pb-2">
                                <i class="fa-solid fa-circle-check"></i>
                                <span>Jawaban Benar: ${item.jawabanBenar} (${item.opsi[item.jawabanBenar]})</span>
                            </div>
                            ${langkahHTML}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function togglePembahasan(id) {
            const box = document.getElementById(`box-pembahasan-${id}`);
            const btn = document.getElementById(`btn-pembahasan-${id}`);
            const isHidden = box.classList.contains('hidden');
            
            if (isHidden) {
                box.classList.remove('hidden');
                btn.innerHTML = `<i class="fa-solid fa-eye-slash"></i><span>Sembunyikan Pembahasan</span>`;
            } else {
                box.classList.add('hidden');
                btn.innerHTML = `<i class="fa-solid fa-eye"></i><span>Lihat Jawaban & Pembahasan</span>`;
            }
        }

        function toggleAllPembahasan() {
            allPembahasanOpen = !allPembahasanOpen;
            const toggleBtn = document.getElementById('btn-toggle-all');
            contohSoalData.forEach(item => {
                const box = document.getElementById(`box-pembahasan-${item.id}`);
                const btn = document.getElementById(`btn-pembahasan-${item.id}`);
                if (allPembahasanOpen) {
                    box.classList.remove('hidden');
                    btn.innerHTML = `<i class="fa-solid fa-eye-slash"></i><span>Sembunyikan Pembahasan</span>`;
                } else {
                    box.classList.add('hidden');
                    btn.innerHTML = `<i class="fa-solid fa-eye"></i><span>Lihat Jawaban & Pembahasan</span>`;
                }
            });
            toggleBtn.innerHTML = allPembahasanOpen
                ? `<i class="fa-solid fa-eye-slash"></i><span>Tutup Semua Pembahasan</span>`
                : `<i class="fa-solid fa-list-check"></i><span>Buka Semua Pembahasan</span>`;
        }

        // ==========================================
        // RENDER & LOGIKA LATIHAN SOAL
        // ==========================================
        // LOGIKA REFLEKSI PEMBELAJARAN
        // ==========================================
        function selectMood(btn, moodText) {
            selectedMood = moodText;
            document.querySelectorAll('.mood-btn').forEach(b => {
                b.classList.remove('border-indigo-600', 'bg-indigo-50');
                b.classList.add('border-slate-200');
            });
            btn.classList.remove('border-slate-200');
            btn.classList.add('border-indigo-600', 'bg-indigo-50');
        }

        function saveReflection() {
            const q1 = document.getElementById('ref-q1').value.trim() || "(Belum diisi)";
            const q2 = document.getElementById('ref-q2').value.trim() || "(Belum diisi)";
            const q3 = document.getElementById('ref-q3').value.trim() || "(Belum diisi)";
            const mood = selectedMood || "(Belum dipilih)";

            const ringkasan = `=== REFLEKSI BELAJAR: PERMUTASI, KOMBINASI & PELUANG ===\n` +
                              `• Tingkat Pemahaman: ${mood}\n` +
                              `• Cara Membedakan Permutasi vs Kombinasi:\n  ${q1}\n` +
                              `• Bagian Paling Menantang:\n  ${q2}\n` +
                              `• Contoh Penerapan Sehari-hari:\n  ${q3}`;

            document.getElementById('reflection-output').textContent = ringkasan;
            document.getElementById('reflection-summary').classList.remove('hidden');
            document.getElementById('btn-copy-ref').classList.remove('hidden');
            document.getElementById('btn-print-ref').classList.remove('hidden');
        }

        function copyReflection() {
            const text = document.getElementById('reflection-output').textContent;
            const tempInput = document.createElement('textarea');
            tempInput.value = text;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);

            const fb = document.getElementById('copy-feedback');
            fb.classList.remove('hidden');
            setTimeout(() => fb.classList.add('hidden'), 2500);
        }

        // Inisialisasi saat halaman dimuat
        window.onload = function() {
            renderContohSoal();
            renderLatihanSoal();
            calculateCombinatorics();
        };
    </script>
</body>
</html>
```
