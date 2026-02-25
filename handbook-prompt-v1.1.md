# HANDOUT WORKSHOP HARI 1
## AI Entrepreneurship & Innovation - Prompt Templates & Panduan
### Untuk Siswa SMK Kelas 12

---

## 📋 TENTANG HANDOUT INI

Handout ini berisi **semua prompt templates** yang akan kamu gunakan hari ini untuk berinteraksi dengan AI tools (ChatGPT, Claude, dll).

**Cara pakai:**
1. Buka AI tool (ChatGPT atau Claude)
2. Copy-paste prompt dari handout ini
3. **Ganti bagian yang ada [TANDA KURUNG]** dengan informasi kamu
4. Tekan Enter/Submit
5. Baca hasil dari AI dengan teliti
6. Gunakan hasil tersebut untuk membuat keputusan

**Tips penting:**
- ✅ **Semakin detail input kamu, semakin bagus output AI**
- ✅ **Baca seluruh output AI** - jangan skip!
- ✅ **Jangan ragu revisi prompt** jika hasil kurang memuaskan
- ✅ **Tanya facilitator** jika bingung

Mari kita mulai! 🚀

---

## 🤖 AI TOOLS YANG KITA PAKAI

### **1. ChatGPT**
- **Website:** https://chat.openai.com
- **Account:** Gratis (cukup sign up dengan Google)
- **Best for:** Brainstorming, generate ideas cepat, general questions

### **2. Claude**
- **Website:** https://claude.ai
- **Account:** Gratis (sign up dengan Google/Email)
- **Best for:** Deep analysis, detailed output, validation & reasoning

### **3. Perplexity AI** (Optional)
- **Website:** https://www.perplexity.ai
- **Account:** Gratis
- **Best for:** Research dengan citations, competitor analysis

**Pilih mana?**
- Untuk **brainstorming & ideas:** ChatGPT atau Claude (sama-sama bagus)
- Untuk **deep validation:** Claude (lebih detail)
- Untuk **research:** Perplexity (kasih sumber)

---

## 📝 SESI 1: BRAINSTORMING MASALAH

### **PROMPT TEMPLATE 1: Brainstorming Masalah Umum**

**Kapan pakai:** Ketika kamu mau generate 10-15 masalah dari berbagai kategori

**Copy-paste prompt ini:**

```
Saya siswa SMK jurusan Sistem Informasi Jaringan dan Aplikasi (SIJA).

Bantu saya brainstorm 15 masalah yang:
1. Real & sering terjadi (bukan masalah imaginer)
2. Dialami banyak orang (bukan cuma saya sendiri)
3. Belum ada solusi yang memuaskan
4. Bisa saya solve dengan skill/resource yang saya punya
5. Ada potensi value (orang mau bayar atau ada benefit jelas)

Fokus pada kategori: [PILIH SALAH SATU: "Rumah & Keluarga" ATAU "Sekolah & Teman" ATAU "Komunitas & UMKM Lokal" ATAU "Hobi & Interest"]

Format output untuk setiap masalah:
- Masalah: (deskripsi singkat masalah)
- Dialami oleh: (siapa yang punya masalah ini - target user)
- Kenapa penting: (apa dampak/konsekuensi dari masalah ini)
- Solusi existing: (apa yang orang lakukan sekarang untuk cope)
- Gap: (apa yang kurang dari solusi existing)

Berikan output dalam format yang clear dan mudah dibaca.
```

**Contoh hasil yang kamu harapkan:**
```
KATEGORI: Komunitas & UMKM Lokal

1. Masalah: Toko ATK dekat sekolah masih mencatat penjualan pakai nota manual
   Dialami oleh: Pemilik toko ATK/Fotokopi di sekitar sekolah
   Kenapa penting: Proses transaksi lambat saat jam istirahat, rawan salah hitung, dan sulit rekap laporan bulanan
   Solusi existing: Mencatat di buku nota kertas manual
   Gap: Tidak ada sistem pencatatan digital yang cepat dan bisa rekap otomatis via HP

2. Masalah: UMKM kesulitan memantau laba harian karena pencatatan campur aduk
   [... dan seterusnya sampai 15 masalah]
```

---

### **PROMPT TEMPLATE 2: Brainstorming Berdasarkan Jurusan**

**Kapan pakai:** Ketika kamu mau fokus ke masalah yang bisa di-solve dengan skill jurusan kamu

**Copy-paste prompt ini:**

```
Saya siswa SMK jurusan Sistem Informasi Jaringan dan Aplikasi (SIJA).

Identifikasi 10 masalah yang:
1. Bisa di-solve dengan skill dan pengetahuan jurusan saya
2. Ada di komunitas lokal saya (tidak harus online/tech)
3. Berpotensi jadi mini startup (bisa dikembangkan atau minimal sustainable)
4. Memiliki target user yang jelas dan reachable

Untuk setiap masalah, berikan:
- Masalah: (deskripsi)
- Target User: (siapa dan berapa banyak)
- Solusi Potensial: (ide high-level, 1-2 kalimat)
- Tech/Skills Required: (tools dan skill yang dibutuhkan)
- Estimasi Budget Awal: (perkiraan biaya untuk start, target <Rp 500k)
- Tingkat Kesulitan: (Mudah/Sedang/Sulit untuk siswa SMK)

Prioritaskan masalah yang bisa dimulai dengan budget minimal dan tools gratis.
```

**Contoh untuk SIJA:**
```
1. Masalah: Toko buku/ATK lokal masih pakai nota kertas manual yang menghambat pelayanan
   Target User: Pemilik toko ATK/Fotokopi di sekitar sekolah (estimasi 5-10 toko)
   Solusi Potensial: Aplikasi kasir sederhana (POS) berbasis web yang bisa diakses via HP untuk cetak struk digital
   Tech/Skills Required: Basic web development (HTML/CSS), Google Sheets sebagai database, AppSheet
   Estimasi Budget Awal: Rp 0 (menggunakan tools gratis)
   Tingkat Kesulitan: Sedang - butuh waktu belajar integrasi database no-code

[... 9 masalah lainnya]
```

---

### **PROMPT TEMPLATE 3: Eksplorasi Problem dari Pain Points Pribadi**

**Kapan pakai:** Ketika kamu punya pengalaman pribadi yang bisa jadi starting point

**Copy-paste prompt ini:**

```
Saya siswa SMK dan saya pernah mengalami masalah ini:
[CERITAKAN PENGALAMAN KAMU: 2-3 kalimat tentang masalah yang pernah kamu alami atau lihat teman/keluarga alami]

Contoh:
"Saya sering melihat pemilik toko ATK depan sekolah saya sibuk sekali menulis nota manual setiap kali jam istirahat. Karena terburu-buru, terkadang dia salah hitung kembalian dan pembeli harus menunggu lama hanya untuk selembar nota."

Bantu saya:
1. Validasi apakah ini masalah yang worth solving (berikan severity score 1-10)
2. Estimasi berapa banyak orang yang mengalami masalah serupa
3. Apa solusi yang sudah ada di market (list 3-5 kompetitor atau alternatif)
4. Apa gap yang belum ter-address oleh solusi existing
5. Ide solusi MVP yang bisa saya build sebagai siswa SMK (realistic, low budget)

Berikan analisis yang objektif dan data-driven jika ada data yang relevan.
```

---

## 🔍 SESI 2: VALIDASI MASALAH

### **PROMPT TEMPLATE 4: Deep Problem Validation**

**Kapan pakai:** Setelah kamu pilih 1 masalah dan mau validate lebih dalam dengan AI

**Copy-paste prompt ini:**

```
Saya ingin validasi apakah masalah ini worth solving:

MASALAH: 
[Tulis deskripsi masalah kamu dalam 2-3 kalimat yang jelas. Contoh: "Pemilik toko ATK dekat sekolah masih menggunakan nota manual kertas. Hal ini menyebabkan antrean panjang saat jam istirahat dan pemilik sering kesulitan mencari kembali data penjualan minggu lalu untuk laporan."]

TARGET USER: 
[Siapa yang mengalami masalah ini? Spesifik. Contoh: "Pemilik toko ATK dan alat tulis, sekitar 5-8 toko di lingkungan sekolah saya."]

CONTEXT: 
[Kapan dan di mana masalah ini terjadi? Contoh: "Setiap jam istirahat sekolah (pukul 10:00 - 11:00) dan saat tutup toko di sore hari saat buat laporan bulanan."]

CURRENT SOLUTIONS: 
[Apa yang orang lakukan sekarang? Contoh: "Menulis manual di blok nota berkas, merobeknya untuk pembeli, dan menyimpan salinannya dalam tumpukan map."]

Tolong analisis dengan detail:

1. **Problem Severity Score (0-10):** 
   Seberapa serius masalah ini? Berikan score dan reasoning berdasarkan:
   - Impact ke user (minor inconvenience vs major pain)
   - Frequency (seberapa sering terjadi)
   - Consequence (apa yang terjadi jika tidak diselesaikan)

2. **Market Size Estimation:** 
   Berapa orang yang terdampak?
   - Di lokasi saya (sekolah/kota saya)
   - Di Indonesia (jika bisa di-scale)
   - Berikan estimasi realistis dengan reasoning

3. **Competitive Landscape:** 
   Apa solusi yang sudah ada?
   - List 3-5 kompetitor atau alternatif (bisa apps, services, atau workarounds)
   - Untuk setiap kompetitor, jelaskan: apa yang mereka offer, kelebihan, dan kekurangan

4. **Gap Analysis:** 
   Apa yang belum ter-solve dari solusi existing?
   - Pain points yang masih ada
   - Kebutuhan user yang belum terpenuhi
   - Opportunity untuk differentiate

5. **Opportunity Score (0-10):** 
   Seberapa bagus opportunity ini untuk dijadikan startup?
   Pertimbangkan:
   - Problem severity × Market size
   - Feasibility untuk siswa SMK (budget, skill, time)
   - Potential untuk monetization atau create value
   
   Berikan score dan detailed reasoning.

6. **Recommendation: YES atau NO**
   Apakah masalah ini worth solving sebagai mini startup?
   
   Jika YES:
   - Apa yang harus saya validate lebih lanjut sebelum mulai build?
   - Siapa 5 orang pertama yang harus saya interview?
   
   Jika NO:
   - Kenapa tidak worth it?
   - Apa masalah alternatif yang lebih promising (jika ada saran)?

Format output: Structured dengan headers jelas, pakai bullet points, dan berikan numbers/data jika possible.
```

**Tips menggunakan prompt ini:**
- Isi setiap section dengan **detail & spesifik**
- Jangan tulis "siswa" tapi tulis "siswa SMK kelas 12 jurusan SIJA, sekitar 30 orang"
- Semakin detail input, semakin akurat output AI

---

### **PROMPT TEMPLATE 5: Refine Problem Statement**

**Kapan pakai:** Setelah dapat validation dari AI, kamu mau polish problem statement agar lebih compelling

**Copy-paste prompt ini:**

```
Tolong refine problem statement saya agar lebih clear, compelling, dan data-driven:

DRAFT PROBLEM STATEMENT:
[Copy-paste problem statement draft kamu di sini. Contoh: "Pemilik toko ATK sering kewalahan tulis nota manual pas jam istirahat, bikin antrean panjang dan data penjualan berantakan."]

ADDITIONAL CONTEXT:
- Target User: [Siapa - sespesifik mungkin]
- Problem Impact: [Apa konsekuensi dari masalah ini]
- Validation Data: [Jika ada - contoh: "Wawancara 3 pemilik toko ATK, semuanya bilang butuh waktu >1 menit cuma tulis 1 nota"]

Tolong:
1. **Improve Clarity:** Buat lebih specific dan less ambiguous
2. **Add Emotional Hook:** Why should people care? Buat lebih relatable
3. **Strengthen dengan Data:** Integrate data/numbers untuk credibility
4. **Make it Compelling:** Formulasi yang bikin orang interested untuk tahu solusinya

Output format:
Berikan 2 versi:
- Versi 1: Problem statement untuk pitch (1-2 kalimat, catchy)
- Versi 2: Problem statement lengkap (3-4 kalimat, detailed untuk canvas)

Juga berikan brief explanation: apa yang kamu improve dari draft original?
```

---

## 💡 SESI 3: GENERATE SOLUTION IDEAS

### **PROMPT TEMPLATE 6: MVP Solution Generator**

**Kapan pakai:** Ketika kamu sudah punya validated problem dan mau generate 5 solution ideas

**Copy-paste prompt ini:**

```
Saya ingin solve masalah berikut dan butuh 5 MVP solution ideas:

PROBLEM: 
[Copy-paste problem statement yang sudah kamu validate]

TARGET USER: 
[Persona detail - siapa mereka, apa behaviors mereka, apa yang mereka value]

MY CONSTRAINTS:
- Budget: Maksimal Rp 500,000
- Timeline: Harus bisa dibuild dalam 2-4 minggu
- Skills: [List skill yang kamu punya - contoh: "Web development basic, setting database Sheets, UI/UX design basic di Canva, jurusan SIJA"]
- Tools Available: [Tools gratis yang bisa kamu akses - contoh: "Google Sheets, WhatsApp Business, AppSheet, Claude, ChatGPT"]

Generate 5 MVP solution ideas dengan format berikut:

Untuk SETIAP idea (1-5):

**IDEA #[nomor]: [Nama Solution - buat catchy & memorable]**

1. **What it does (Value Proposition):** 
   [1 kalimat: Apa yang solution ini lakukan dan value apa yang dikasih ke user]

2. **How it works (User Flow):**
   [Simple step-by-step, 4-6 steps dari user perspective]
   Step 1: [User action]
   Step 2: [What happens]
   Step 3: [Result]
   ...

3. **Tech Stack / Tools Needed:**
   [List specific tools & platforms yang dipakai]
   - Tool 1: [Nama] - [Purpose]
   - Tool 2: [Nama] - [Purpose]
   ...

4. **Build Complexity:**
   [LOW/MEDIUM/HIGH - dengan brief explanation kenapa]

5. **Estimated Cost:**
   [Breakdown biaya dalam Rupiah]
   - Item 1: Rp XXX
   - Item 2: Rp XXX
   Total: Rp XXX

6. **Time to MVP:**
   [Berapa minggu untuk build MVP pertama yang bisa di-test]
   - Week 1: [Tasks]
   - Week 2: [Tasks]
   ...

7. **Pros (Advantages):**
   - [Pro 1]
   - [Pro 2]
   - [Pro 3]

8. **Cons (Risks/Challenges):**
   - [Con 1]
   - [Con 2]
   - [Con 3]

9. **Unique Angle (Differentiation):**
   [Apa yang membuat solution ini beda dari alternatif existing? What's the "hook"?]

10. **First 3 Users Strategy:**
    [Bagaimana cara dapat 3 user pertama untuk test MVP ini?]

PRIORITAS:
- Solutions harus bisa di-build dengan AI tools (no-code/low-code preferred)
- Budget-friendly (ideally Rp 0 - Rp 300k)
- Testable cepat (bisa dapat feedback dalam 1-2 minggu)
- Realistic untuk siswa SMK (tidak butuh deep technical skill)

Berikan output yang detail dan actionable. Saya akan pilih 1 dari 5 ideas ini untuk di-execute.
```

**Catatan penting:**
- Prompt ini panjang karena kita mau output yang comprehensive
- AI akan butuh 30-60 detik untuk generate (lebih lama dari prompt biasa)
- Hasilnya akan panjang (500-800 kata per idea) - **baca dengan teliti!**

---

### **PROMPT TEMPLATE 7: Solution Comparison & Recommendation**

**Kapan pakai:** Setelah generate 5 ideas, kamu mau AI bantu compare dan recommend mana yang terbaik

**Copy-paste prompt ini:**

```
Saya punya 2 solution ideas untuk masalah yang sama. Tolong compare dan recommend mana yang sebaiknya saya pilih:

SOLUTION IDEA 1:
[Copy-paste detail lengkap idea 1 dari output sebelumnya - atau summarize: nama, value prop, tech stack, complexity, pros/cons]

SOLUTION IDEA 2:
[Copy-paste detail lengkap idea 2]

MY CONTEXT:
- Skills: [Jujur apa skill kamu - programming? design? cooking? marketing?]
- Time Available: [Berapa jam per minggu bisa dedicate untuk project ini - contoh: "10 jam/minggu after school"]
- Budget: [Berapa yang benar-benar bisa kamu invest - contoh: "Rp 200k maksimal"]
- Goal: [Apa yang paling penting - contoh: "Validate idea fast" ATAU "Build something scalable" ATAU "Learn new skills"]

Tolong:

1. **Side-by-Side Comparison Table:**
   Buat table comparing:
   - Reach (berapa user potential)
   - Impact (seberapa besar solve problem)
   - Feasibility (seberapa realistic untuk saya)
   - Speed to Market (berapa cepat bisa launch)
   - Learning Value (skill apa yang akan saya dapat)

2. **RICE Score untuk Masing-Masing:**
   Calculate: (Reach × Impact × Confidence) ÷ Effort
   - Berikan score untuk setiap component (scale 1-10)
   - Hitung final RICE score
   - Idea dengan RICE score lebih tinggi = more promising

3. **Recommendation:**
   Based on RICE score dan MY CONTEXT, recommend idea mana yang lebih suitable.
   
   Format:
   **RECOMMENDED: [Idea 1/2]**
   
   **Reasoning:**
   - [Alasan 1 kenapa ini lebih baik]
   - [Alasan 2]
   - [Alasan 3]
   
   **What You're Trading Off:**
   [Dengan pilih ini, apa yang kamu sacrifice dari idea satunya - transparency important]

4. **Next Steps untuk Idea yang Dipilih:**
   Jika saya commit ke idea ini, apa 5 action items pertama yang harus saya lakukan minggu ini?
   1. [Action item 1 - spesifik & actionable]
   2. [Action item 2]
   ...

Berikan recommendation yang honest dan practical untuk siswa SMK level.
```

---

## 📋 SESI 4: DESIGN MVP CANVAS

### **PROMPT TEMPLATE 8: Auto-Fill Mini Startup Canvas**

**Kapan pakai:** Setelah pilih 1 solution idea dan mau buat complete blueprint

**Copy-paste prompt ini:**

```
Tolong bantu saya isi Mini Startup Canvas untuk MVP saya dengan detail yang konkret dan actionable:

PROBLEM: 
[Copy-paste validated problem statement]

SOLUTION IDEA: 
[Copy-paste chosen solution idea - atau minimal: nama, value prop, dan how it works]

TARGET USER: 
[Persona lengkap]

Isi canvas dengan detail yang specific (bukan generic):

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**1. PROBLEM (Reformulate dengan compelling):**
[Tulis ulang dalam 2-3 kalimat yang menarik dan data-driven]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**2. TARGET USER (Detailed Persona):**

**Demographics:**
- Usia: [range]
- Pekerjaan/Status: [contoh: "Siswa SMK kelas 11-12" atau "Mahasiswa tahun 1-2"]
- Lokasi: [di mana mereka berada]
- Tech Savviness: [seberapa familiar dengan technology]

**Psychographics:**
- Goals: [Apa yang mereka mau achieve]
- Pain Points: [Apa yang membuat mereka frustrated sehari-hari]
- Values: [Apa yang penting buat mereka - contoh: efficiency, harga murah, kualitas]

**Behaviors:**
- Daily Routine: [Kapan dan bagaimana mereka encounter problem ini]
- Current Solutions: [Tools/apps apa yang mereka pakai sekarang]
- Decision Making: [Apa yang influence mereka untuk try something new]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**3. SOLUTION / MVP:**

**Product Name:** 
[Catchy name - 1-2 kata, memorable]

**Tagline/Value Proposition:** 
[1 kalimat yang explain value dalam <10 kata. Contoh: "Nota Digital Kilat, Transaksi Gak Pake Telat"]

**Key Features (MVP - Top 3 ONLY):**
Feature 1: [Nama] - [Deskripsi 1 kalimat + kenapa penting]
Feature 2: [Nama] - [Deskripsi + kenapa penting]
Feature 3: [Nama] - [Deskripsi + kenapa penting]

[Note: MVP = Minimum. Jangan list 10 features. Cukup 3 yang PALING critical]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**4. USER JOURNEY (Step-by-Step Flow):**

[Tulis dari perspective user, 5-7 steps max]

**Before Using MVP:**
[Apa yang user lakukan sekarang - contoh: "Menulis nama barang dan harga di nota kertas secara manual satu per satu"]

**Using MVP:**
Step 1: [User action - contoh: "User scan/pilih barang di web app saat ada penjualan"]
Step 2: [What happens - contoh: "Sistem otomatis menghitung total harga dan kembalian"]
Step 3: [Next action - contoh: "User lihat dashboard stok yang mulai menipis"]
Step 4: [System response - contoh: "Kirim nota digital via WhatsApp ke pelanggan"]
Step 5: [Final step - contoh: "Data penjualan otomatis tersimpan di laporan harian Sheets"]

**After (Outcome):**
[Apa yang user achieve - contoh: "Transaksi 3x lebih cepat, tidak ada salah hitung, laporan harian beres otomatis"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**5. UNIQUE VALUE PROPOSITION:**

**Why Choose Us vs Alternatives:**
[3 bullet points yang jelas differentiate dari status quo atau kompetitor]

- [Differentiator 1 - contoh: "Input sangat cepat dengan fitur 'Barang Favorit' (Top 5 barang sekolah)"]
- [Differentiator 2 - contoh: "Bisa jalan secara offline dan sinkronisasi saat ada internet"]
- [Differentiator 3 - contoh: "Fitur 'Kirim WA' yang buat nota profesional langsung ke HP pembeli"]

**One-Liner Hook:**
[1 kalimat catchy untuk marketing - contoh: "Update Nota Manual ke Digital Cuma Pake HP"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**6. REVENUE / VALUE MODEL:**

**How to Make Money or Create Value:**

Option A: [Model 1 - contoh: "Langganan laporan bulanan otomatis Rp 5,000"]
- Example calculation: [contoh: "5 Toko ATK × Rp 50k/bulan setup fee = Rp 250k"]

Option B: [Model 2 - contoh: "Jasa setup inventaris awal Rp 50k - 100k"]
- Value proposition to school: [kenapa UMKM mau bayar]

Option C: [Model 3 - future/optional]

**Pricing for Users:**
[Free or Paid? Berapa? Reasoning?]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**7. BUILD PLAN:**

**Tools & Platforms:**
[List 3-5 tools yang akan dipakai, dengan purpose masing-masing]

1. [Tool Name] ([Website])
   - Purpose: [Apa fungsinya dalam MVP]
   - Why: [Kenapa pilih tool ini]
   - Cost: [Gratis atau berapa]

2. [Tool 2]...

**Timeline (4 Minggu):**

**Week 1: Design & Setup**
- Day 1-2: [Specific tasks]
- Day 3-4: [Tasks]
- Day 5-7: [Tasks]

**Week 2: Build Core Features**
- Day 1-3: [Tasks]
- Day 4-7: [Tasks]

**Week 3: Test & Iterate**
- Day 1-2: [Tasks]
- Day 3-5: [Tasks]
- Day 6-7: [Tasks]

**Week 4: Launch Prep**
- Day 1-3: [Tasks]
- Day 4-7: [Tasks]

**Budget Breakdown:**
- Item 1: Rp XXX ([what for])
- Item 2: Rp XXX
- Contingency (10%): Rp XXX
- **TOTAL: Rp XXX**

**Success Metrics (How to know if MVP works?):**

Week 1-2 (Testing Phase):
- Metric 1: [contoh: "Min 20 users sign up"]
- Metric 2: [contoh: "4.0+ rating dari user feedback"]
- Metric 3: [contoh: "<5% error rate"]

Month 1 (Post-Launch):
- Metric 1: [contoh: "100+ active users"]
- Metric 2: [contoh: "50%+ repeat usage rate"]
- Metric 3: [contoh: "Break-even on costs"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Pastikan semua output:
- Specific (bukan "beberapa", tapi "20 users")
- Actionable (bisa langsung di-execute)
- Realistic (untuk siswa SMK dengan budget terbatas)
- Measurable (ada numbers & targets jelas)
```

**Perhatian:**
- Ini prompt TERPANJANG - AI akan generate 800-1000+ kata
- Output akan sangat detail - **print or save** untuk reference besok
- Baca semua section dengan teliti, highlight yang penting

---

## 🎯 SESI 5: COMPETITOR RESEARCH (Homework)

### **PROMPT TEMPLATE 9: Competitor Analysis**

**Kapan pakai:** Homework - untuk research kompetitor sebelum Day 2

**Copy-paste prompt ini:**

```
Riset kompetitor untuk solution saya:

SOLUTION CONCEPT: 
[Describe solution kamu dalam 1-2 kalimat]

TARGET MARKET: 
[Indonesia / Jakarta / specific city / specific niche]

Tolong:

1. **List 5 Kompetitor atau Alternatif Existing:**
   
   Untuk SETIAP kompetitor:
   
   **Kompetitor #[number]: [Nama]**
   - Type: [App/Website/Service/Offline business]
   - What they offer: [Core value proposition]
   - Target user: [Siapa customer mereka]
   - Pricing: [Model bisnis - gratis/subscription/per transaction/dll]
   - Strengths: [Apa yang mereka lakukan dengan baik]
   - Weaknesses: [Pain points yang masih ada, user complaints]
   - Market position: [Leader/Growing/Niche player]

2. **Gap Analysis:**
   
   Based on kompetitor analysis di atas, apa yang TIDAK ditawarkan oleh existing solutions?
   
   - Gap 1: [Unmet need]
   - Gap 2: [Unmet need]
   - Gap 3: [Unmet need]
   
   [Ini adalah opportunity untuk differentiate]

3. **Differentiation Strategy:**
   
   Bagaimana cara solution saya bisa stand out?
   
   - Strategy 1: [Contoh: "Focus on specific niche (kantin sekolah) vs generic (semua F&B)"]
   - Strategy 2: [Contoh: "Emphasize speed (pre-order) vs quality"]
   - Strategy 3: [Positioning/brand angle]

4. **Learning from Kompetitor:**
   
   Apa yang bisa saya pelajari dari kompetitor untuk improve MVP saya?
   
   **Features to Adopt:**
   - [Feature yang terbukti work dan saya bisa implement]
   
   **Mistakes to Avoid:**
   - [Apa yang kompetitor lakukan yang dapat user complaint]
   
   **Opportunities They Missed:**
   - [Apa yang mereka belum exploit yang bisa saya ambil]

5. **Competitive Positioning Statement:**
   
   Write 1 kalimat yang clearly position MVP saya vs kompetitor:
   
   "Unlike [kompetitor], [Product Name] [unique value] for [specific target user]."
   
   Contoh: "Unlike Buku Nota Manual, NotaKilat didesain khusus agar pemilik toko ATK bisa hitung total belanjaan <10 detik tanpa salah hitung kembalian."

Berikan analysis yang objective dan actionable. Include sources/links jika ada.
```

---

## 🗣️ SESI 6: USER VALIDATION QUESTIONS (Homework)

### **Interview Script Template**

**Kapan pakai:** Homework - untuk interview 5 orang tentang solution idea kamu

**Script Interview (copy ini untuk guide kamu):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW SCRIPT: USER VALIDATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**PERKENALAN (30 detik):**

"Hai [Nama], terima kasih sudah bersedia diwawancara sebentar. Saya [Nama Kamu], siswa SMK yang lagi bikin project entrepreneurship. Saya mau tanya pendapat kamu tentang ide produk/layanan yang sedang saya develop. Wawancara ini cuma 5-10 menit, dan jawaban kamu akan sangat membantu. Boleh?"

[Tunggu persetujuan]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**BAGIAN 1: VALIDASI MASALAH (2 menit)**

Q1: "Apakah kamu pernah mengalami [describe problem]?"

[Jika NO → Thank them, end interview]
[Jika YES → Lanjut Q2]

Q2: "Seberapa sering kamu mengalami masalah ini?"
   ☐ Setiap hari
   ☐ Beberapa kali seminggu
   ☐ Beberapa kali sebulan
   ☐ Jarang (kurang dari sebulan sekali)

Q3: "Dari skala 1-10, seberapa annoying/frustrating masalah ini buat kamu?"
   [Minta mereka kasih angka dan reason]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**BAGIAN 2: CURRENT SOLUTION (2 menit)**

Q4: "Sekarang, apa yang kamu lakukan untuk handle masalah ini?"
   [Dengar dengan teliti - ini adalah kompetitor atau workaround kamu]

Q5: "Apakah solusi yang kamu pakai sekarang sudah memuaskan?"
   [Jika belum → tanya: "Apa yang kurang?"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**BAGIAN 3: SOLUTION VALIDATION (3 menit)**

Q6: "Kalau ada [describe solution kamu - value prop, how it works dalam 2-3 kalimat], apakah kamu akan tertarik untuk pakai?"

☐ Sangat tertarik (akan pakai pasti)
☐ Cukup tertarik (mungkin akan pakai)
☐ Tidak yakin
☐ Tidak tertarik

[Tanya follow-up]: "Kenapa [tertarik/tidak tertarik]?"

Q7: "Apa yang kamu expect dari solusi ini? Fitur apa yang paling penting buat kamu?"
   [Catat 3 hal teratas yang mereka sebut]

Q8: "Apa concern atau kekhawatiran kamu tentang pakai solusi ini?"
   [Ini penting - objection yang perlu kamu address]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**BAGIAN 4: WILLINGNESS TO PAY (2 menit)**

Q9: "Jika solusi ini berbayar, berapa kamu willing to pay?"
   ☐ Per bulan: Rp _______
   ☐ Per transaksi: Rp _______
   ☐ One-time: Rp _______
   ☐ Prefer gratis

[Jangan suggest harga - biar mereka yang sebut angka]

Q10: "Jika saya launch solusi ini minggu depan dalam bentuk simple MVP (basic version), apakah kamu mau jadi early user untuk test dan kasih feedback?"

☐ Yes, definitely
☐ Maybe, tergantung [apa]
☐ No

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**CLOSING (30 detik):**

"Terima kasih banyak atas waktunya! Feedback kamu sangat berharga. Boleh saya contact lagi nanti kalau product nya sudah jadi untuk kamu test?"

[Minta contact - WA atau email jika mereka agree]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**POST-INTERVIEW: CATAT INSIGHTS**

Setelah interview selesai, langsung tulis:

1. Key insights (apa yang surprising atau important):
   - 
   - 
   - 

2. Quote memorable (exact words mereka yang striking):
   " "

3. Overall impression:
   ☐ Very positive - definitely will use
   ☐ Positive with concerns - interested but have doubts
   ☐ Neutral - not convinced
   ☐ Negative - not interested

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**TIPS INTERVIEW:**
✅ Jangan leading questions ("Kamu setuju kan kalau X itu masalah?")
✅ Listen more, talk less
✅ Dig deeper - always ask "Kenapa?" untuk understand reasoning
✅ Don't defend your idea - terima semua feedback (even negative)
✅ Record audio (dengan permission) atau catat notes real-time
```

---

## 🛠️ TOOL SETUP CHECKLIST (Homework)

### **Checklist: Tools untuk Day 2 BUILD**

**Print atau screenshot checklist ini dan check satu per satu:**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOOL SETUP CHECKLIST - DAY 2 PREP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**CRITICAL TOOLS (Wajib):**

☐ **Canva**
   - Website: https://www.canva.com
   - Action: Sign up (gunakan Google account untuk cepat)
   - Test: Create 1 simple design (anything - poster, IG post)
   - Familiarize: Explore templates, AI image generator
   - Time: 5 menit

☐ **Google Workspace (Forms, Sheets, Sites)**
   - Website: https://www.google.com
   - Action: Pastikan kamu punya Google account & bisa akses
   - Test: Create 1 Google Form, submit test response
   - Bonus: Explore Google Sites (jika mau buat simple website)
   - Time: 5 menit

☐ **AI Tools (ChatGPT atau Claude)**
   - Confirm: Kamu sudah punya account & bisa login
   - Test: Submit 1 prompt (anything simple)
   - Bookmark: Save URL di browser untuk quick access
   - Time: 2 menit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**OPTIONAL TOOLS (Pilih based on MVP type):**

☐ **Lovable.dev** (For building web apps dengan AI)
   - Website: https://lovable.dev
   - Action: Sign up, explore 1 template/example
   - When to use: Jika MVP kamu adalah website atau web app
   - Time: 10 menit

☐ **Bolt.new** (Alternative web app builder)
   - Website: https://bolt.new
   - Action: Try 1 simple project creation
   - When to use: Alternative untuk Lovable
   - Time: 10 menit

☐ **Figma** (For UI/UX mockup design)
   - Website: https://www.figma.com
   - Action: Sign up, explore "Get Started" tutorial
   - When to use: Jika mau design app interface yang detailed
   - Time: 10 menit

☐ **WhatsApp Business**
   - Download: From Play Store / App Store (gratis)
   - Setup: Buat business profile
   - When to use: Jika MVP pakai WA untuk customer interaction
   - Time: 5 menit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**DEVICE CHECKLIST:**

☐ Laptop/Tablet battery >70% (charge malam ini!)
☐ Charger dibawa
☐ Smartphone dibawa (untuk test MVP)
☐ Internet stable (test speed: fast.com)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**MENTAL PREP:**

☐ Review Mini Startup Canvas yang sudah diisi hari ini
☐ Baca notes dari homework (user interviews, competitor research)
☐ Visualize: Apa yang mau kamu build besok
☐ Set intention: "Tomorrow I BUILD something real"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**TOTAL TIME: 30-60 menit (depending on optional tools)**

Besok kita BUILD. Hari ini, invest time untuk prep.
Small prep today = Massive efficiency tomorrow! 🚀
```

---

## ❓ FAQ: TROUBLESHOOTING PROMPTS

### **"AI output saya aneh/tidak relevan. Kenapa?"**

**Kemungkinan:**
1. **Prompt terlalu vague** → Solution: Tambah detail spesifik
2. **Lupa ganti [TANDA KURUNG]** → Solution: Isi semua placeholders
3. **Context kurang** → Solution: Kasih lebih banyak background info

**Contoh buruk:**
"Generate business ideas untuk saya"

**Contoh bagus:**
"Saya siswa SMK SIJA di Jakarta. Generate 10 business ideas yang bisa saya mulai dengan budget <Rp 500k, skill networking/web, dan target market UMKM lokal."

---

### **"Output AI terlalu panjang. Saya bingung."**

**Solution:**
1. Baca section by section (jangan sekaligus)
2. Highlight atau screenshot bagian penting
3. Fokus ke **recommendation** atau **summary** dulu
4. Tanya facilitator jika tetap bingung

---

### **"Saya mau output AI lebih pendek/panjang."**

**Tambahkan di akhir prompt:**

Untuk lebih pendek:
```
Berikan output yang concise. Maximum 300 kata.
```

Untuk lebih detail:
```
Berikan output yang very detailed dengan examples konkret.
```

---

### **"AI tidak kasih angka/data. Terlalu general."**

**Tambahkan di prompt:**
```
Berikan numbers dan data spesifik jika possible. Jangan tulis "banyak orang" tapi "estimasi 500-1000 orang". Jangan tulis "cukup mahal" tapi "sekitar Rp 100k-200k".
```

---

### **"Tool yang AI suggest tidak gratis. Saya tidak punya budget."**

**Tanya follow-up:**
```
Tools yang kamu suggest ada yang berbayar. Apakah ada alternatif GRATIS yang bisa saya pakai untuk achieve hasil yang sama? Prioritaskan tools dengan free tier atau completely free untuk students.
```

---

## 📞 NEED HELP?

**During Workshop:**
- 🙋 Raise hand → Facilitator akan datang
- 💬 Tanya teman sebelah
- 🖥️ Check slide atau handout ini lagi

**After Workshop:**
- 📧 Email: [workshop-support-email]
- 📱 WhatsApp Group: [link grup]
- 🌐 Resources: [website dengan extra materials]

---

## ✅ FINAL CHECKLIST HARI INI

Before kamu pulang, pastikan kamu punya:

☐ **Validated Problem Statement** (tertulis di canvas atau notes)
☐ **Chosen Solution Idea** (1 dari 5 ideas yang di-generate AI)
☐ **Completed Mini Startup Canvas** (minimal 80% filled)
☐ **3 Homework Tasks Noted** (User validation, Competitor research, Tool setup)
☐ **This Handout** (simpan baik-baik - kamu akan butuh besok!)

**Remember:**
> "Done is better than perfect"
> "AI is your co-pilot, not your replacement"
> "Start before you're ready"

**See you tomorrow untuk BUILD DAY! 🚀**

---

## 🎉 BONUS: QUICK PROMPT REFERENCE

**Copy-paste cepat untuk common tasks:**

**Generate ideas:**
```
Generate 10 [topic] ideas untuk [target user] dengan constraints [budget/time/skills].
```

**Explain concept:**
```
Explain [concept] dalam bahasa sederhana untuk siswa SMK. Gunakan analogy dan contoh konkret.
```

**Improve writing:**
```
Improve clarity dan impact dari text ini: [paste text]
```

**Brainstorm names:**
```
Generate 20 catchy product names untuk [describe product]. Names harus: memorable, short (1-2 kata), easy to pronounce, relevant ke value prop.
```

**Create user persona:**
```
Create detailed user persona untuk [target user]. Include: demographics, psychographics, behaviors, goals, pain points, dan quote.
```

---

*Handout prepared by Mini Startup Framework Team*
*For Workshop Day 1 - AI Entrepreneurship & Innovation*
*Version 1.0 - February 2026*
*Total: 27 pages | All prompts tested & working*

**GOOD LUCK! Kamu pasti bisa! 💪**
