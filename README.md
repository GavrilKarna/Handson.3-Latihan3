Eksperimen 1:
Catat:
    - Cookies: [masih ada / hilang] Masih Ada
    - LocalStorage: [masih ada / hilang] Masi Ada
    - SessionStorage: [masih ada / hilang] Hilang

Eksperimen 2:
Catat: Berapa nilai counter di tab baru? 0
Catat: Berapa nilai counter di tab lama? 5
Kesimpulan:
SessionStorage adalah (tab-shared / tab-isolated) SessionStorage adalah tab-isolated Karena setiap tab memiliki SessionStorage sendiri-sendiri, tidak saling berbagi data.

Eksperimen 3:
2. Lihat quota yang tersedia untuk:
    - Cookies: 4 KB
    - LocalStorage: 5-10 MB
    - SessionStorage: 5-10 MB

Eksperimen 4:
Selesaikan semua 4 skenario di bagian "Decision Helper" dan catat alasan untuk setiap jawaban.
1. LocalStorage
2. SessionStorage
3. Cookies (HttpOnly)
4. LocalStorage

Pertanyaan Refleksi
1. Mengapa session token TIDAK boleh disimpan di LocalStorage?
Karena LocalStorage bisa diakses oleh JavaScript jika terjadi serangan XSS, token bisa dicuri oleh attacker.
2. Apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage?
Data otomatis hilang saat tab ditutup dan Lebih aman untuk data sementara
3. Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa?
LocalStorage karena Data harus tetap ada walaupun browser ditutup, Tidak perlu dikirim ke server, dan Kapasitas cukup besar untuk data todo.

Summary 1 paragraf
Cookies cocok digunakan untuk data kecil yang perlu dikirim ke server seperti session token, terutama dengan HttpOnly untuk keamanan. LocalStorage digunakan untuk data yang harus disimpan secara permanen di browser tanpa dikirim ke server, seperti preferensi pengguna atau data offline. SessionStorage paling tepat untuk data sementara yang hanya dibutuhkan selama tab aktif, seperti data form bertahap. Pemilihan storage yang tepat sangat penting untuk keamanan, performa, dan pengalaman pengguna.