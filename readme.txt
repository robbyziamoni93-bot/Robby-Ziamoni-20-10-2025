1. Web Development (Pengembangan Web) berfokus secara spesifik pada pembuatan dan pemeliharaan situs web dan aplikasi web—yakni, perangkat lunak yang berjalan di dalam browser (seperti Chrome atau Firefox).

Software Engineering (Rekayasa Perangkat Lunak) adalah disiplin yang jauh lebih luas. Ini adalah penerapan prinsip-prinsip teknik (seperti desain, metodologi, pengujian, dan manajemen) untuk mendesain, mengembangkan, menguji, dan memelihara semua jenis perangkat lunak, termasuk (tetapi tidak terbatas pada) aplikasi web.

Sederhananya: Web Development adalah salah satu spesialisasi di dalam dunia Software Engineering.

Web Development (Pengembangan Web)

Fokus utama Web Development adalah membangun sesuatu yang diakses melalui internet menggunakan browser.

2. 1. Struktur Semantik HTML
   - Menambahkan elemen semantik seperti <header>, <main>, <footer>
   - Menambahkan landmark ARIA untuk navigasi yang lebih baik

  2. Aksesibilitas
   - Menambahkan skip link untuk navigasi keyboard
   - Menambahkan ARIA labels dan roles
   - Memperbaiki struktur form dengan error handling
   - Menambahkan indikator wajib diisi (*)

  3. Mode Gelap (Dark Mode)
   - Menambahkan dukungan mode gelap otomatis
   - Membuat toggle switch untuk beralih antar mode
   - Menyesuaikan warna untuk semua elemen

  4. Performa
   - Menambahkan loading="lazy" untuk semua gambar
   - Menambahkan atribut lebar/tinggi untuk mencegah layout shift
   - Menambahkan preconnect untuk sumber daya eksternal

  5. Responsif
   - Menjaga breakpoint responsif yang ada
   - Memastikan elemen interaktif ukuran sentuh yang memadai

  6. Form
   - Menambahkan atribut autocomplete
   - Memperbaiki validasi dan penanganan error


1. Di <head> - Ditambahkan:

     <!-- Preload critical resources -->
     <link rel="preload" as="image" href="https://images.unsplash.com/photo-1583912267550-5f0b29c0e78f?q=80&w=1600&auto=format&fit=crop">
     
     <!-- Performance optimizations -->
     <link rel="preconnect" href="https://cdn.tailwindcss.com">
     <link rel="preconnect" href="https://unpkg.com">
     <link rel="preconnect" href="https://images.unsplash.com">
     
     <!-- Tailwind CSS CDN - Ditambahkan dark mode -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        darkMode: 'class',  // Baris ini ditambahkan
        theme: {
          // ...
        }
      };
    </script>

  2. Di CSS Style - Ditambahkan:

     /* Dark mode styles */
     .dark {
       color-scheme: dark;
     }
     
     /* Dan banyak aturan warna untuk mode gelap */
     
     /* Skip link untuk aksesibilitas */
     .skip-link {
      position: absolute;
      top: -40px;
      left: 6px;
      background: #000;
      color: #fff;
      padding: 8px;
      text-decoration: none;
      z-index: 1000;
    }
    .skip-link:focus {
      top: 6px;
    }
    
    /* Dan lebih banyak style aksesibilitas */

  3. Di Body Tag - Ditambahkan kelas dark mode:

    <body class="antialiased text-slate-700 dark:bg-slate-900 dark:text-slate-200">

  4. Di Header - Ditambahkan skip link:

   <a href="#main-content" class="skip-link">Langsung ke konten utama</a>

  5. Di Navbar - Ditambahkan tombol dark mode:

     <div class="flex items-center gap-3">
       <button id="themeToggle" class="px-3 py-2 border rounded-xl" aria-label="Toggle dark mode">
         <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class=
      "w-5 h-5 sun-icon">
           <!-- icon svg untuk light mode -->
         </svg>
         <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class=
      "w-5 h-5 moon-icon hidden">
           <!-- icon svg untuk dark mode -->
         </svg>
       </button>
      <!-- sisa elemen navbar -->
    </div>

  6. Di Form - Ditambahkan aksesibilitas dan attributes:

     <label class="text-sm font-medium" for="nama">
       Nama Lengkap <span class="text-red-500" aria-label="wajib diisi">*</span>
     </label>
     <input
       id="nama"
       name="nama"
       required
       class="w-full px-3 py-2 mt-1 border rounded-xl"
       placeholder="Nama Anda"
      aria-describedby="nama-error"
      autocomplete="name"  <!-- Baris ini ditambahkan -->
    />

  7. Di Gambar - Ditambahkan atribut performa:

    <img
      class="rounded-3xl border w-full object-cover aspect-[4/3]"
      src="..."
      alt="..."
      loading="lazy"        <!-- Ditambahkan -->
      width="1600"          <!-- Ditambahkan -->
      height="1200"         <!-- Ditambahkan -->
    />

  8. Di JavaScript - Ditambahkan tema dan fungsi aksesibilitas:

     // Fungsi dark mode
     const prefersDarkScheme = window.matchMedia('(prefers-color-scheme: dark)');
     
     function setTheme(isDark) {
       if (isDark) {
         document.documentElement.classList.add('dark');
         // ganti tampilan ikon
       } else {
         document.documentElement.classList.remove('dark');
        // ganti tampilan ikon
      }
      localStorage.setItem('theme', isDark ? 'dark' : 'light');
    }
    
    // Toggle untuk dark mode
    const themeToggle = document.getElementById('themeToggle');
    themeToggle?.addEventListener('click', () => {
      const isCurrentlyDark = document.documentElement.classList.contains('dark');
      setTheme(!isCurrentlyDark);
    });

