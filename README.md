import React, { useState, useEffect } from 'react';
import { Clock, Flag, ChevronLeft, ChevronRight, CheckCircle, AlertTriangle, Menu, X, Sparkles, BrainCircuit, BookOpen, AlertCircle } from 'lucide-react';

// Data 60 Soal Kompetensi Manajerial dan Sosio Kultural Guru
const QUESTION_DATA = [
  { id: 1, text: "Sebagai seorang guru, Anda mendapati rekan sejawat sering datang terlambat dan membebani tugas piket kepada Anda. Sikap Anda yang paling tepat adalah...", options: ["A. Melaporkannya langsung kepada kepala sekolah agar diberikan sanksi tegas", "B. Menegurnya dengan keras di depan guru-guru lain agar ia merasa malu", "C. Mengajaknya berbicara secara personal, menanyakan kendalanya, dan mengingatkan komitmen kerja", "D. Membiarkannya saja karena tidak ingin merusak hubungan pertemanan"], answer: 2 },
  { id: 2, text: "Sekolah Anda akan mengadakan kegiatan perayaan hari besar keagamaan yang berbeda dengan keyakinan Anda. Kepala sekolah menunjuk Anda sebagai ketua panitia. Tindakan Anda...", options: ["A. Menolak dengan halus karena merasa kurang paham dengan tata cara perayaan tersebut", "B. Menerima tugas tersebut dan berkolaborasi dengan guru yang seagama dengan perayaan tersebut", "C. Meminta kepala sekolah menunjuk guru lain yang lebih sesuai keyakinannya", "D. Menerima dengan terpaksa dan menyerahkan semua urusan kepada wakil ketua"], answer: 1 },
  { id: 3, text: "Saat rapat dewan guru, usulan Anda mengenai metode pembelajaran baru ditolak oleh sebagian besar guru senior yang lebih suka metode konvensional. Respon Anda...", options: ["A. Merasa kecewa dan tidak mau lagi memberikan usulan di rapat berikutnya", "B. Mempertahankan usulan tersebut dengan berdebat keras dengan guru senior", "C. Menerima penolakan tersebut dan mencoba mengimplementasikan metode itu di kelas sendiri terlebih dahulu sebagai bukti", "D. Mengkritik guru-guru senior yang tidak mau mengikuti perkembangan zaman"], answer: 2 },
  { id: 4, text: "Ada seorang siswa baru pindahan dari luar pulau yang sering diejek oleh teman-temannya karena logat bicaranya yang berbeda. Sebagai wali kelas, yang Anda lakukan adalah...", options: ["A. Menghukum siswa yang mengejek agar mereka jera", "B. Memanggil siswa yang diejek dan menyuruhnya belajar logat setempat", "C. Memberikan pemahaman kepada seluruh siswa tentang kekayaan keberagaman budaya di Indonesia", "D. Membiarkan saja karena itu hal biasa dalam pergaulan anak-anak"], answer: 2 },
  { id: 5, text: "Anda ditugaskan mengikuti pelatihan kurikulum baru di luar kota selama seminggu, padahal saat itu Anda sedang sibuk mengurus persiapan akreditasi sekolah. Keputusan Anda...", options: ["A. Menolak tugas pelatihan dan fokus pada akreditasi sekolah", "B. Mengikuti pelatihan dan mendelegasikan tugas akreditasi kepada rekan guru dengan panduan yang jelas", "C. Meminta izin mengikuti pelatihan hanya 2 hari agar bisa kembali mengurus akreditasi", "D. Mengikuti pelatihan namun tidak fokus karena terus memikirkan akreditasi"], answer: 1 },
  { id: 6, text: "Seorang wali murid datang ke sekolah dan marah-marah karena anaknya diberi nilai rendah, padahal menurutnya anaknya rajin belajar di rumah. Sikap Anda...", options: ["A. Menghadapinya dengan emosi karena merasa otoritas sebagai guru dilecehkan", "B. Mempersilakan duduk, mendengarkan keluhannya, lalu menunjukkan bukti rekap nilai dan evaluasi anak tersebut secara objektif", "C. Mengabaikan wali murid tersebut sampai ia tenang sendiri", "D. Meminta maaf dan berjanji akan menaikkan nilai anaknya agar masalah cepat selesai"], answer: 1 },
  { id: 7, text: "Anda mengetahui bahwa ada anggaran dana BOS yang digunakan tidak sesuai peruntukannya oleh bendahara sekolah. Tindakan yang mencerminkan integritas adalah...", options: ["A. Membicarakan hal tersebut dengan bendahara dan meminta penjelasan, jika melanggar akan melaporkan ke kepala sekolah", "B. Menyebarkan informasi tersebut kepada seluruh guru agar bendahara dihakimi", "C. Diam saja karena takut menjadi masalah panjang dan mengganggu karir", "D. Meminta bagian dari dana tersebut dengan ancaman akan melaporkan"], answer: 0 },
  { id: 8, text: "Dalam sebuah tim penyusun soal ujian sekolah, Anda dipasangkan dengan guru yang memiliki perbedaan gaya kerja yang mencolok dan sering berselisih paham dengan Anda. Langkah Anda...", options: ["A. Meminta kepala sekolah memindahkan Anda ke tim lain", "B. Mengerjakan bagian Anda sendiri dan tidak peduli dengan bagiannya", "C. Berusaha mencari titik temu, membagi tugas dengan jelas, dan fokus pada tujuan penyusunan soal yang berkualitas", "D. Mendominasi pekerjaan agar tidak perlu berdebat dengannya"], answer: 2 },
  { id: 9, text: "Teknologi AI (Artificial Intelligence) semakin marak digunakan siswa untuk mengerjakan tugas esai. Sebagai guru, sikap Anda menghadapi perubahan ini adalah...", options: ["A. Melarang keras penggunaan internet dalam pembuatan tugas", "B. Mengubah format evaluasi dari esai di rumah menjadi ujian tulis di kelas sepenuhnya", "C. Mempelajari teknologi tersebut dan merancang tugas yang mengedepankan pemikiran kritis yang sulit dikerjakan oleh AI", "D. Mengabaikannya karena perkembangan teknologi tidak bisa dilawan"], answer: 2 },
  { id: 10, text: "Sekolah Anda berada di lingkungan masyarakat yang memegang teguh tradisi adat. Beberapa kegiatan adat terkadang menyita waktu belajar siswa. Sikap Anda...", options: ["A. Menentang kegiatan adat tersebut karena mengganggu pencapaian kurikulum", "B. Berdialog dengan tokoh adat untuk mencari solusi agar tradisi tetap berjalan tanpa mengorbankan waktu belajar utama siswa", "C. Menyalahkan orang tua siswa yang lebih mementingkan adat daripada sekolah", "D. Mengurangi materi pelajaran agar sesuai dengan sisa waktu yang ada"], answer: 1 },
  { id: 11, text: "Terdapat perbedaan pendapat yang tajam antara Anda dan rekan guru mengenai pemilihan siswa untuk lomba Olimpiade Sains. Rekan Anda memilih siswa berdasarkan kedekatan, sementara Anda berdasarkan hasil tes seleksi. Tindakan Anda...", options: ["A. Mengalah untuk menjaga hubungan baik dengan rekan guru", "B. Tetap pada pendirian dan mengajukan data hasil seleksi kepada kepala sekolah sebagai penengah", "C. Membatalkan keikutsertaan sekolah dalam lomba tersebut", "D. Melaporkan rekan guru ke dinas pendidikan karena nepotisme"], answer: 1 },
  { id: 12, text: "Anda menerima kritik dari pengawas sekolah mengenai metode pengajaran Anda yang dianggap kurang inovatif. Reaksi Anda sebaiknya...", options: ["A. Merasa tersinggung dan membela diri bahwa metode Anda sudah menghasilkan siswa lulusan terbaik", "B. Menerima kritik dengan terbuka, menanyakan saran perbaikan, dan mulai mempelajari metode pembelajaran yang inovatif", "C. Menganggap kritik tersebut sebagai angin lalu karena pengawas tidak tahu kondisi sebenarnya di kelas", "D. Meminta pindah mengajar ke kelas lain"], answer: 1 },
  { id: 13, text: "Salah satu siswa Anda yang berprestasi tiba-tiba mengalami penurunan nilai drastis dan sering terlihat murung. Sebagai guru, yang Anda lakukan...", options: ["A. Memarahinya karena tidak mempertahankan prestasinya", "B. Mengabaikannya, menganggap itu fase pubertas biasa", "C. Mengajaknya bicara dari hati ke hati secara pribadi untuk mencari tahu masalah yang sedang dihadapinya", "D. Langsung memanggil orang tuanya untuk memberikan teguran"], answer: 2 },
  { id: 14, text: "Ketika Anda sedang menjelaskan materi penting, ada beberapa siswa di barisan belakang yang terus mengobrol dan mengganggu konsentrasi kelas. Tindakan Anda...", options: ["A. Mengusir mereka dari kelas agar siswa lain bisa belajar tenang", "B. Menghentikan penjelasan sejenak, menatap mereka, dan meminta mereka mengulangi apa yang baru saja dijelaskan", "C. Melanjutkan pelajaran dan berpura-pura tidak tahu", "D. Melemparkan penghapus papan tulis ke arah mereka untuk memberi peringatan"], answer: 1 },
  { id: 15, text: "Anda diangkat menjadi wakil kepala sekolah bidang kesiswaan. Kebijakan pertama Anda untuk menertibkan siswa yang sering membolos adalah...", options: ["A. Memberikan hukuman fisik yang berat agar jera", "B. Mengeluarkan siswa yang membolos lebih dari 3 kali", "C. Menganalisis akar penyebab siswa membolos dan merancang program pembinaan serta komunikasi intensif dengan orang tua", "D. Membiarkan saja karena itu tugas guru bimbingan konseling (BK)"], answer: 2 },
  { id: 16, text: "Seorang kolega sedang sakit parah dan membutuhkan dana bantuan secara cepat. Anda sebagai ketua MGMP tingkat sekolah dituntut untuk mengambil peran. Langkah Anda...", options: ["A. Menggalang dana sumbangan sukarela dari seluruh guru dan staf dengan cepat dan transparan", "B. Hanya mendoakan dari jauh karena merasa tidak memiliki kewenangan", "C. Meminta sekolah mengeluarkan dana tak terduga dalam jumlah besar", "D. Memberikan sumbangan pribadi secara diam-diam dan tidak melibatkan guru lain"], answer: 0 },
  { id: 17, text: "Dalam lingkungan sekolah yang sangat majemuk (berbeda agama dan suku), ada sekelompok siswa yang mengeksklusifkan diri dan tidak mau bergaul dengan kelompok lain. Upaya Anda sebagai pendidik...", options: ["A. Membiarkan mereka memilih teman sesuai kenyamanan masing-masing", "B. Memisahkan mereka ke kelas yang berbeda", "C. Merancang tugas kelompok lintas agama dan suku secara berkala untuk memupuk kerja sama dan saling pengertian", "D. Menghukum kelompok yang eksklusif agar mereka membaur"], answer: 2 },
  { id: 18, text: "Sistem penilaian kinerja guru yang baru diluncurkan oleh Kementerian mengharuskan banyak pengisian administrasi digital yang rumit. Anda dan banyak rekan guru merasa kesulitan. Tindakan Anda...", options: ["A. Mengajukan protes dan menolak mengisi penilaian tersebut", "B. Membayar operator sekolah untuk mengerjakan milik Anda", "C. Mempelajari sistem tersebut secara mandiri dan menginisiasi sesi belajar bersama dengan rekan-rekan guru lain", "D. Mengisi seadanya yang penting gugur kewajiban"], answer: 2 },
  { id: 19, text: "Kepala sekolah mendelegasikan tugas penting kepada Anda, namun Anda merasa belum memiliki kompetensi yang cukup untuk tugas tersebut. Yang Anda lakukan...", options: ["A. Menolaknya secara langsung karena takut gagal", "B. Menerima tugas tersebut, lalu diam-diam meminta orang lain yang mengerjakannya", "C. Menerima tugas tersebut sebagai tantangan, mengkomunikasikan area yang Anda butuh bimbingan, dan segera belajar mandiri", "D. Menerima tugas dan mengerjakannya asal-asalan yang penting selesai"], answer: 2 },
  { id: 20, text: "Saat mengawasi ujian nasional, Anda melihat seorang siswa dari kelas yang Anda wali-i membawa contekan. Peraturan menyebutkan siswa tersebut harus didiskualifikasi. Tindakan Anda...", options: ["A. Pura-pura tidak melihat karena kasihan akan merusak masa depannya", "B. Mengambil contekannya secara diam-diam dan membiarkannya melanjutkan ujian", "C. Menjalankan prosedur dengan mengambil contekan, mencatat di berita acara, dan mengkomunikasikannya kepada panitia pusat", "D. Menampar siswa tersebut agar menjadi pelajaran"], answer: 2 },
  { id: 21, text: "Sekolah Anda mendapat bantuan alat laboratorium yang canggih, namun belum ada guru yang bisa mengoperasikannya. Anda bukan guru sains, tetapi Anda memiliki minat pada teknologi. Anda akan...", options: ["A. Membiarkan alat tersebut sampai ada instruktur yang datang", "B. Menawarkan diri kepada kepala sekolah untuk mempelajari manualnya dan membagikan pengetahuannya ke guru sains", "C. Menyuruh guru sains untuk wajib mempelajarinya sendiri", "D. Mengusulkan agar alat tersebut dijual dan uangnya dibagikan"], answer: 1 },
  { id: 22, text: "Anda memiliki jadwal mengajar padat. Di saat bersamaan, seorang siswa menangis histeris di ruang BK karena masalah keluarga dan guru BK sedang tidak di tempat. Sikap Anda...", options: ["A. Tetap masuk kelas untuk mengajar karena itu tanggung jawab utama", "B. Memberikan tugas mencatat kepada kelas Anda, lalu meluangkan waktu sejenak menenangkan siswa di ruang BK", "C. Memarahi siswa tersebut karena menangis keras dan mengganggu lingkungan sekolah", "D. Menyuruh satpam untuk menjaga siswa tersebut"], answer: 1 },
  { id: 23, text: "Sekolah mengadakan rapat evaluasi tahunan. Anda menyadari ada kesalahan data dalam laporan kinerja Anda yang dilaporkan oleh tata usaha, yang justru menguntungkan Anda secara finansial. Sikap Anda...", options: ["A. Diam saja karena itu adalah kesalahan tata usaha, bukan Anda", "B. Menyampaikan kesalahan tersebut dalam rapat agar dikoreksi meskipun akan berdampak pada penurunan insentif Anda", "C. Mengatakan kepada tata usaha secara diam-diam untuk membiarkannya tahun ini saja", "D. Menyalahkan tata usaha di depan umum karena tidak teliti"], answer: 1 },
  { id: 24, text: "Tingkat kedisiplinan guru di sekolah Anda menurun; sering datang terlambat. Kepala sekolah meminta pendapat Anda sebagai guru senior. Saran Anda...", options: ["A. Meminta kepala sekolah memotong gaji guru yang terlambat", "B. Menyarankan adanya absensi fingerprint tanpa pengecualian", "C. Mengusulkan dialog terbuka untuk mengetahui penyebabnya, lalu merumuskan komitmen kedisiplinan bersama yang disepakati seluruh guru", "D. Menyarankan untuk membiarkan saja, karena guru juga manusia yang bisa lelah"], answer: 2 },
  { id: 25, text: "Seorang rekan kerja sering mengkritik cara mengajar Anda di belakang, namun bersikap manis saat berhadapan langsung. Anda mengetahui hal ini dari rekan lain. Tindakan Anda...", options: ["A. Membalas mengkritiknya di belakang kepada guru-guru lain", "B. Mengabaikan saja dan menganggapnya iri terhadap Anda", "C. Mengajaknya berbicara secara asertif empat mata untuk mengklarifikasi dan meminta masukan langsung secara profesional", "D. Melaporkannya ke kepala sekolah atas tuduhan pencemaran nama baik"], answer: 2 },
  { id: 26, text: "Anda sedang mengikuti lokakarya nasional dan bertemu dengan perwakilan guru dari seluruh provinsi di Indonesia. Anda tergabung dalam kelompok kecil untuk membuat presentasi. Cara Anda berkontribusi...", options: ["A. Memaksakan ide dari sekolah Anda karena merasa yang paling maju", "B. Menjadi pendengar saja karena tidak terlalu mengenal mereka", "C. Mendorong setiap anggota untuk berbagi praktik baik dari daerah masing-masing dan meramunya menjadi presentasi komprehensif", "D. Mengerjakan seluruh presentasi sendiri agar cepat selesai"], answer: 2 },
  { id: 27, text: "Siswa Anda banyak yang berasal dari keluarga dengan latar belakang ekonomi menengah ke bawah. Menjelang ujian praktik, dibutuhkan bahan-bahan yang harus dibeli dan cukup mahal. Kebijakan Anda...", options: ["A. Membatalkan ujian praktik dan mengganti dengan teori", "B. Memaksa siswa untuk tetap membeli karena itu tuntutan kurikulum", "C. Merancang alternatif ujian praktik menggunakan bahan bekas atau bahan alam yang mudah ditemukan di sekitar tanpa biaya mahal", "D. Membelikan bahan untuk seluruh siswa dengan gaji Anda sendiri"], answer: 2 },
  { id: 28, text: "Dalam pelayanan PPDB (Penerimaan Peserta Didik Baru), ada orang tua calon siswa yang merupakan pejabat daerah meminta anaknya diluluskan meskipun nilainya kurang. Sebagai panitia, Anda...", options: ["A. Mengabulkan permintaannya untuk menjaga koneksi sekolah dengan pejabat daerah", "B. Menolak permintaannya secara kasar karena melanggar aturan", "C. Memberikan penjelasan yang sopan dan tegas mengenai kriteria dan prosedur PPDB yang transparan tanpa pandang bulu", "D. Melimpahkan keputusan tersebut kepada guru lain"], answer: 2 },
  { id: 29, text: "Di pertengahan semester, format silabus dan RPP dari kementerian mendadak berubah secara drastis. Sikap Anda menghadapi instruksi perubahan mendadak ini...", options: ["A. Mengeluh di media sosial tentang kebijakan pemerintah", "B. Menyesuaikan perangkat pembelajaran secara bertahap sambil tetap memastikan esensi materi tersampaikan dengan baik kepada siswa", "C. Mengabaikan instruksi dan tetap menggunakan format lama yang sudah Anda buat", "D. Mengunduh format RPP orang lain di internet dan mengganti namanya saja"], answer: 1 },
  { id: 30, text: "Anda menemukan dua kelompok siswa sering terlibat tawuran antar desa setelah pulang sekolah. Peran Anda sebagai pendidik dalam masalah sosial kultural ini...", options: ["A. Tidak ikut campur karena kejadiannya di luar jam dan wilayah sekolah", "B. Berkolaborasi dengan perangkat desa, kepolisian setempat, dan orang tua untuk memediasi dan memberikan program perdamaian", "C. Mengeluarkan siswa yang terlibat tawuran agar sekolah bersih dari masalah", "D. Menugaskan satpam sekolah untuk melerai tawuran setiap hari"], answer: 1 },
  { id: 31, text: "Sebagai wali kelas, Anda mendapati ada grup WhatsApp siswa yang digunakan khusus untuk menjelek-jelekkan teman sekelasnya (cyberbullying). Langkah Anda...", options: ["A. Membubarkan grup tersebut dan menghukum adminnya saja", "B. Mengumpulkan data, lalu memberikan edukasi literasi digital, bahaya bullying, dan konseling bagi pelaku dan korban", "C. Menyita semua HP siswa agar tidak ada lagi yang bermain WhatsApp", "D. Membiarkan karena itu privasi siswa di dunia maya"], answer: 1 },
  { id: 32, text: "Sekolah Anda ingin meningkatkan literasi digital siswa, namun fasilitas komputer sangat terbatas. Solusi manajerial yang Anda usulkan...", options: ["A. Menunda program sampai sekolah mampu membeli banyak komputer", "B. Membebankan biaya iuran komputer kepada orang tua siswa", "C. Menerapkan sistem rotasi penggunaan komputer, memanfaatkan HP siswa untuk belajar, serta mengajukan proposal bantuan ke dinas/CSR", "D. Mengeluhkan kurangnya fasilitas kepada dinas pendidikan setiap hari"], answer: 2 },
  { id: 33, text: "Anda adalah koordinator ekstrakurikuler. Beberapa pelatih ekstrakurikuler honorer mengeluh karena honor mereka sering terlambat cair dari yayasan. Sikap Anda...", options: ["A. Memprovokasi mereka untuk mogok mengajar sampai honor cair", "B. Menjembatani komunikasi antara pelatih honorer dan pihak yayasan untuk mencari tahu kendalanya dan mencari kepastian waktu pembayaran", "C. Menyuruh mereka bersabar dan ikhlas karena mengajar adalah pengabdian", "D. Menutupi kekurangan tersebut dengan uang pribadi secara terus-menerus"], answer: 1 },
  { id: 34, text: "Dalam diskusi kelompok di kelas, seorang siswa yang pandai selalu mendominasi dan tidak memberi kesempatan kepada teman lainnya yang lebih lambat. Cara Anda mengelolanya...", options: ["A. Memarahi siswa pandai tersebut agar diam", "B. Memberikan peran spesifik kepada setiap anggota kelompok (seperti pencatat, penyaji, dll) agar semua mendapat porsi berkontribusi", "C. Mengeluarkan siswa pandai tersebut dari kelompok", "D. Membiarkannya karena hasil tugas kelompok pasti akan bagus"], answer: 1 },
  { id: 35, text: "Salah satu pilar kompetensi sosio kultural adalah kepekaan terhadap perbedaan. Jika Anda ditempatkan di daerah dengan budaya patriarki yang kuat di mana anak perempuan dianggap tidak perlu sekolah tinggi, upaya Anda...", options: ["A. Memaksa masyarakat mengubah budayanya secara instan", "B. Mengundurkan diri dan meminta dipindahkan ke kota besar", "C. Memberikan contoh tokoh-tokoh perempuan sukses, dan berdialog persuasif dengan orang tua tentang pentingnya pendidikan bagi semua gender", "D. Diam saja dan hanya fokus mengajar anak laki-laki yang diizinkan sekolah"], answer: 2 },
  { id: 36, text: "Seorang siswa penyandang disabilitas (tunanetra) mendaftar di sekolah reguler Anda. Kepala sekolah ragu bisa menerimanya karena guru belum berpengalaman. Pendapat Anda...", options: ["A. Menyarankan kepala sekolah agar menolak dan mengarahkannya ke SLB", "B. Menyatakan kesediaan untuk menerima, belajar huruf braille/metode inklusif dasar, dan mengadvokasi sekolah agar lebih ramah disabilitas", "C. Menerima dengan syarat orang tuanya harus mendampingi penuh di dalam kelas", "D. Menerima namun tidak memberikan perlakuan khusus apa pun (dibiarkan mandiri sepenuhnya)"], answer: 1 },
  { id: 37, text: "Anda dipercaya mengelola koperasi sekolah. Akhir bulan, pembukuan menunjukkan defisit kecil yang sulit dilacak penyebabnya. Tindakan Anda...", options: ["A. Memanipulasi angka agar terlihat seimbang (balance) untuk menutupi kesalahan", "B. Melaporkan defisit tersebut apa adanya dalam forum rapat anggota, mengevaluasi sistem pencatatan, dan mengganti kerugian jika itu karena kelalaian Anda", "C. Menuduh siswa yang berjaga di koperasi mengambil uang", "D. Menutup koperasi untuk sementara waktu tanpa alasan jelas"], answer: 1 },
  { id: 38, text: "Rekan kerja Anda tiba-tiba menangis dan bercerita tentang masalah perceraiannya saat jam istirahat di ruang guru. Sikap empati yang Anda tunjukkan...", options: ["A. Menasihatinya agar segera rujuk kembali demi anak", "B. Mengalihkan pembicaraan agar suasana ruang guru tidak sedih", "C. Mendengarkan dengan saksama tanpa menghakimi, menjaga kerahasiaan ceritanya, dan menawarkan bantuan yang proporsional jika dibutuhkan", "D. Menceritakan kisah tersebut kepada guru lain agar mereka ikut berempati"], answer: 2 },
  { id: 39, text: "Terdapat isu yang beredar di masyarakat bahwa sekolah Anda melakukan praktik pungutan liar dalam kegiatan studi wisata. Sebagai bagian dari manajemen sekolah (Humas), respons Anda...", options: ["A. Membuat konferensi pers marah-marah menyangkal berita tersebut", "B. Mengadakan pertemuan terbuka dengan komite sekolah dan masyarakat, memberikan rincian transparansi anggaran kegiatan studi wisata secara akuntabel", "C. Mencari penyebar isu dan menuntutnya ke pihak berwajib", "D. Membatalkan acara studi wisata secara sepihak"], answer: 1 },
  { id: 40, text: "Ketika terjadi konflik panas akibat perbedaan pilihan politik menjelang Pemilu antar beberapa guru di grup WhatsApp sekolah. Tindakan Anda sebagai guru senior...", options: ["A. Ikut berdebat dan membela calon yang Anda dukung", "B. Keluar dari grup WhatsApp karena tidak suka keributan", "C. Menjadi penengah dengan mengingatkan kembali etika profesi guru sebagai pemersatu bangsa dan menjaga netralitas ASN di grup resmi", "D. Melaporkannya obrolan grup tersebut ke pengawas sekolah agar semua ditegur"], answer: 2 },
  { id: 41, text: "Anda merencanakan penilaian proyek membatik untuk melestarikan budaya. Namun, beberapa siswa merasa bosan dan menganggap kegiatan itu kuno. Strategi Anda...", options: ["A. Membakas siswa mengerjakan dengan ancaman nilai nol jika tidak selesai", "B. Mengganti proyek dengan membuat poster digital agar kekinian", "C. Mempadukan membatik tradisional dengan desain kontemporer/warna modern yang disukai remaja, serta menjelaskan filosofi luhurnya", "D. Menyuruh siswa yang tidak suka untuk keluar dari kelas praktik"], answer: 2 },
  { id: 42, text: "Sebagai pembina pramuka, Anda melihat saat berkemah, kelompok regu sering terpecah berdasarkan asal sekolah dasar (SD) mereka dulu. Tindakan Anda...", options: ["A. Mengacak kembali anggota regu secara paksa tanpa penjelasan", "B. Membuat permainan dinamika kelompok (team building) yang mengharuskan mereka bekerjasama melintasi batas pertemanan lama", "C. Membiarkan mereka berkelompok sesuai asalnya agar kegiatan lebih kondusif", "D. Mengurangi poin regu yang tidak mau berbaur"], answer: 1 },
  { id: 43, text: "Saat ujian akhir, terjadi listrik padam di sekolah yang mengakibatkan ujian berbasis komputer (CBT) terhenti. Siswa mulai panik. Langkah manajerial Anda di ruang ujian...", options: ["A. Ikut panik dan menyalahkan pihak PLN", "B. Menyuruh siswa pulang dan membatalkan ujian", "C. Menenangkan siswa, menginstruksikan untuk tetap di tempat duduk, lalu berkoordinasi cepat dengan teknisi/panitia terkait penggunaan genset atau penundaan waktu", "D. Meminta siswa menjawab sisa soal di kertas buram dengan ingatan seadanya"], answer: 2 },
  { id: 44, text: "Anda mendapatkan tugas menyusun pedoman tata tertib sekolah yang baru. Aspek krusial yang harus Anda pastikan adalah...", options: ["A. Tata tertib dibuat sesulit mungkin agar sekolah terlihat disiplin", "B. Tata tertib disusun dengan melibatkan aspirasi perwakilan siswa, guru, dan komite sekolah agar tercipta rasa memiliki dan keadilan", "C. Menyalin mentah-mentah tata tertib dari sekolah favorit di kota besar", "D. Hanya mengatur sanksi bagi siswa, tanpa ada pengaturan bagi guru"], answer: 1 },
  { id: 45, text: "Seorang wali murid memberikan hadiah barang mewah kepada Anda setelah anaknya dinyatakan lulus dengan nilai memuaskan. Mengacu pada integritas ASN/Guru, sikap Anda...", options: ["A. Menerimanya dengan senang hati sebagai rezeki", "B. Menerima hadiah tersebut lalu membagikannya kepada rekan guru lain", "C. Menolak dengan halus dan sopan, menjelaskan bahwa kelulusan adalah hasil jerih payah anak dan membantu siswa adalah kewajiban Anda tanpa perlu imbalan", "D. Menerimanya lalu menjual barang tersebut untuk didonasikan"], answer: 2 },
  { id: 46, text: "Dalam visi misi sekolah ditekankan tentang profil 'Pelajar Pancasila'. Pemahaman Anda mengenai kontribusi guru terhadap visi ini adalah...", options: ["A. Mengajarkan Pancasila hanya di mata pelajaran PPKn saja", "B. Mengharuskan siswa menghafal butir-butir Pancasila setiap hari", "C. Mengintegrasikan nilai-nilai karakter (gotong royong, berkebinekaan global, bernalar kritis) ke dalam seluruh mata pelajaran dan budaya sekolah", "D. Menugaskan pembuatan gapura Pancasila di depan kelas masing-masing"], answer: 2 },
  { id: 47, text: "Terdapat orang tua siswa yang berasal dari kalangan pejabat dan sering menuntut perlakuan khusus untuk anaknya. Sikap Anda sebagai wali kelas...", options: ["A. Menuruti permintaannya agar aman", "B. Menolak dengan tegas dan kasar", "C. Memberikan pengertian secara sopan bahwa semua siswa mendapat perlakuan yang sama dan adil", "D. Melaporkannya kepada kepala sekolah agar ditegur"], answer: 2 },
  { id: 48, text: "Sekolah menerapkan sistem informasi manajemen baru untuk presensi dan pengisian nilai yang cukup rumit. Anda kesulitan menggunakannya. Langkah Anda...", options: ["A. Meminta bantuan tata usaha untuk selalu mengisikan data Anda", "B. Protes kepada kepala sekolah agar kembali ke sistem manual", "C. Meluangkan waktu untuk mempelajari manual book dan bertanya kepada rekan yang sudah bisa", "D. Mengisi sebisanya saja meskipun banyak yang salah"], answer: 2 },
  { id: 49, text: "Di kelas Anda terdapat seorang anak berkebutuhan khusus (autisme ringan) yang kadang tantrum saat belajar. Beberapa orang tua siswa lain protes dan meminta anak tersebut dipindahkan. Tindakan Anda...", options: ["A. Meminta kepala sekolah memindahkan anak tersebut ke SLB", "B. Memarahi orang tua yang protes karena tidak punya empati", "C. Mengedukasi orang tua siswa lain tentang pendidikan inklusi dan memastikan anak tersebut mendapat pendampingan yang tepat", "D. Mengabaikan protes orang tua dan membiarkan situasi berjalan apa adanya"], answer: 2 },
  { id: 50, text: "Besok adalah tenggat waktu pengumpulan nilai rapor, namun laptop Anda tiba-tiba rusak dan data nilai belum sempat di-backup. Yang Anda lakukan...", options: ["A. Meminta perpanjangan waktu dengan alasan yang dilebih-lebihkan", "B. Mengarang nilai seadanya agar cepat selesai", "C. Segera meminjam laptop rekan, merekap ulang nilai dari berkas fisik yang ada, dan meminta maaf kepada panitia jika sedikit terlambat", "D. Menunggu laptop diperbaiki walau memakan waktu berhari-hari"], answer: 2 },
  { id: 51, text: "Anda mendengar dua orang siswa saling mengejek menggunakan sebutan bernada rasisme (SARA) saat jam istirahat. Respons Anda...", options: ["A. Pura-pura tidak dengar karena itu hanya candaan anak-anak", "B. Menghukum fisik keduanya agar tidak mengulangi perbuatannya", "C. Memanggil keduanya, memberikan teguran keras, dan menanamkan nilai toleransi serta bahaya diskriminasi", "D. Menertawakan candaan mereka untuk mencairkan suasana"], answer: 2 },
  { id: 52, text: "Anda terpilih sebagai ketua panitia perpisahan sekolah. Bendahara panitia sering telat memberikan laporan keuangan sehingga menghambat pekerjaan seksi lain. Tindakan Anda...", options: ["A. Mengambil alih tugas bendahara sepenuhnya", "B. Menegurnya di depan panitia lain agar ia disiplin", "C. Memanggilnya secara pribadi, menanyakan kendalanya, dan menawarkan solusi atau bantuan agar laporan bisa tepat waktu", "D. Membiarkannya karena tidak ingin ada konflik"], answer: 2 },
  { id: 53, text: "Siswa di kelas Anda terlihat jenuh dengan metode ceramah dan nilai rata-rata kelas menurun. Anda diminta untuk memperbaiki kualitas pembelajaran. Langkah Anda...", options: ["A. Menyalahkan siswa yang malas belajar", "B. Menerapkan model pembelajaran interaktif seperti Project Based Learning untuk meningkatkan motivasi", "C. Menurunkan standar ketuntasan (KKM) agar nilai siswa terlihat bagus", "D. Memberikan tugas mencatat buku paket sebanyak-banyaknya"], answer: 1 },
  { id: 54, text: "Anda ditugaskan mengajar di daerah terpelosok yang masyarakatnya masih sangat percaya pada mitos yang kadang bertentangan dengan sains. Saat mengajar IPA, sikap Anda...", options: ["A. Mengkritik mitos tersebut secara terang-terangan di depan kelas", "B. Memadukan penjelasan ilmiah dengan tetap menghargai kearifan lokal tanpa menyinggung kepercayaan masyarakat", "C. Hanya mengajarkan mitos tersebut agar disukai masyarakat", "D. Menghindari materi IPA yang berkaitan dengan mitos tersebut"], answer: 1 },
  { id: 55, text: "Anda dipercaya menjadi panitia pengadaan buku perpustakaan. Ada seorang rekanan (distributor) yang menawarkan komisi besar jika Anda memilih bukunya, padahal kualitas bukunya kurang bagus. Keputusan Anda...", options: ["A. Menerima tawaran tersebut karena komisinya bisa digunakan untuk kas sekolah", "B. Menolak dengan tegas dan tetap memilih buku berdasarkan standar kualitas yang telah ditentukan sekolah", "C. Menerima tawaran namun meminta rekanan untuk sedikit meningkatkan kualitas bukunya", "D. Mengadukan rekanan tersebut ke polisi"], answer: 1 },
  { id: 56, text: "Saat kegiatan studi wisata, waktu menunjukkan saatnya beribadah bagi agama tertentu, namun jadwal acara sedang sangat padat. Sebagai guru pendamping, Anda...", options: ["A. Menginstruksikan agar ibadah ditunda sampai semua acara selesai", "B. Berkoordinasi dengan panitia dan sopir bus untuk meluangkan waktu sejenak agar siswa dan guru yang bersangkutan dapat beribadah", "C. Menyuruh siswa yang ingin beribadah untuk turun dari bus dan mencari tempat ibadah sendiri", "D. Membatalkan kunjungan wisata ke satu tempat agar waktu beribadah lebih panjang"], answer: 1 },
  { id: 57, text: "Terdapat program beasiswa S2 dari pemerintah yang sangat linier dengan bidang Anda, namun syaratnya mengharuskan Anda membuat proposal penelitian yang cukup rumit. Anda...", options: ["A. Mengabaikan beasiswa tersebut karena merasa sudah nyaman dengan gelar S1", "B. Membayar jasa orang lain (joki) untuk membuatkan proposal penelitian tersebut", "C. Berusaha menyusun proposal sendiri dengan sungguh-sungguh sambil meminta bimbingan dari dosen atau rekan yang lebih berpengalaman", "D. Mengeluhkan sulitnya syarat beasiswa di media sosial"], answer: 2 },
  { id: 58, text: "Sekolah akan mengadakan peringatan HUT RI. Kepala sekolah tiba-tiba meminta Anda menjadi koordinator lomba, padahal H-3 acara Anda juga menjadi panitia lomba di lingkungan rumah Anda. Manajemen Anda...", options: ["A. Menolak tugas dari kepala sekolah karena sudah punya kesibukan lain", "B. Menerima tugas sekolah dan membatalkan kepanitiaan di lingkungan rumah", "C. Menyusun jadwal dengan cermat, mendelegasikan beberapa tugas taktis kepada anggota di kedua kepanitiaan agar keduanya berjalan lancar", "D. Mengerjakan keduanya seadanya asal selesai"], answer: 2 },
  { id: 59, text: "Salah satu siswa sering tertidur di kelas. Setelah ditelusuri, ia harus membantu orang tuanya berjualan di pasar hingga larut malam. Sebagai guru, yang Anda lakukan...", options: ["A. Mengeluarkannya dari kelas karena dianggap tidak niat belajar", "B. Menasihati siswa tersebut agar berhenti membantu orang tuanya dan fokus sekolah", "C. Memanggil orang tuanya untuk berdiskusi mencari solusi agar anak tetap bisa membantu tanpa mengorbankan waktu istirahat dan belajarnya", "D. Membiarkannya tidur karena kasihan"], answer: 2 },
  { id: 60, text: "Dalam penilaian akhir semester, nilai rata-rata mata pelajaran yang Anda ampu berada di bawah standar. Saat rapat evaluasi, kepala sekolah menanyakan penyebabnya. Jawaban Anda...", options: ["A. Menjawab bahwa siswa angkatan sekarang memang malas dan sulit diatur", "B. Menyalahkan fasilitas sekolah yang tidak mendukung pembelajaran", "C. Meminta maaf, menyajikan analisis butir soal dan gaya belajar siswa, serta memaparkan rencana perbaikan metode mengajar untuk semester depan", "D. Diam saja dan menerima semua omelan kepala sekolah"], answer: 2 }
];

const TOTAL_QUESTIONS = QUESTION_DATA.length;
const EXAM_TIME_SECONDS = 90 * 60; // 90 Menit

export default function App() {
  const [started, setStarted] = useState(false);
  const [currentIndex, setCurrentIndex] = useState(0);
  const [answers, setAnswers] = useState({});
  const [doubtful, setDoubtful] = useState([]);
  const [timeLeft, setTimeLeft] = useState(EXAM_TIME_SECONDS);
  const [isFinished, setIsFinished] = useState(false);
  const [showConfirmModal, setShowConfirmModal] = useState(false);
  const [showSidebar, setShowSidebar] = useState(false); // Untuk mobile

  // State untuk Fitur Gemini API
  const [aiLoading, setAiLoading] = useState(false);
  const [aiExplanation, setAiExplanation] = useState("");
  const [aiAnalysis, setAiAnalysis] = useState("");
  const [showAiModal, setShowAiModal] = useState(false);
  const [aiError, setAiError] = useState("");

  // Handler API call dengan exponential backoff
  const callGemini = async (prompt, systemInstruction = "") => {
    const apiKey = ""; // Diset kosong, diisi otomatis pada environment runtime
    const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
    
    const payload = {
      contents: [{ parts: [{ text: prompt }] }]
    };
    if (systemInstruction) {
      payload.systemInstruction = { parts: [{ text: systemInstruction }] };
    }

    let delay = 1000;
    for (let i = 0; i < 5; i++) {
      try {
        const response = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });
        if (!response.ok) throw new Error('Permintaan API gagal');
        const data = await response.json();
        const text = data.candidates?.[0]?.content?.parts?.[0]?.text;
        if (text) return text;
        throw new Error('Respons kosong dari AI');
      } catch (err) {
        if (i === 4) throw err;
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
      }
    }
  };

  // Fitur 1: Meminta penjelasan detail dari AI mengenai soal saat ini
  const handleAskAiTutor = async () => {
    setAiLoading(true);
    setAiError("");
    setAiExplanation("");
    setShowAiModal(true);

    const q = QUESTION_DATA[currentIndex];
    const correctOpt = q.options[q.answer];
    const userSelectedOpt = answers[currentIndex] !== undefined ? q.options[answers[currentIndex]] : "Belum dijawab";

    const prompt = `
      Saya sedang belajar untuk Uji Kompetensi Manajerial & Sosio Kultural Guru.
      Soal: "${q.text}"
      
      Pilihan Jawaban:
      - ${q.options[0]}
      - ${q.options[1]}
      - ${q.options[2]}
      - ${q.options[3]}
      
      Jawaban yang saya pilih: "${userSelectedOpt}"
      Kunci jawaban terbaik/efektif: "${correctOpt}"
      
      Tolong analisis mengapa kunci jawaban tersebut memiliki bobot nilai tertinggi (skor maksimal) dalam perspektif penilaian kompetensi guru. Berikan penjelasan yang santun, logis, serta tips taktis guru dalam menghadapi situasi semacam ini di lingkungan sekolah.
    `;

    const systemPrompt = "Anda adalah Tutor Ahli Kompetensi Guru & Asesor ASN yang profesional, bijaksana, dan ramah. Berikan penjelasan yang terstruktur rapi, menggunakan bahasa Indonesia yang baik, motivatif, serta mudah dipahami oleh guru.";

    try {
      const responseText = await callGemini(prompt, systemPrompt);
      setAiExplanation(responseText);
    } catch (err) {
      setAiError("Gagal menghubungi Tutor AI. Silakan coba beberapa saat lagi.");
    } finally {
      setAiLoading(false);
    }
  };

  // Fitur 2: Analisis Kelemahan Komprehensif di Akhir Ujian
  const handleRequestAiAnalysis = async () => {
    setAiLoading(true);
    setAiError("");
    setAiAnalysis("");

    const correctCount = calculateScore();
    const wrongQuestions = [];
    
    // Cari daftar soal yang salah
    QUESTION_DATA.forEach((q, idx) => {
      if (answers[idx] === undefined || answers[idx] !== q.answer) {
        wrongQuestions.push({
          no: idx + 1,
          text: q.text,
          correctAnswer: q.options[q.answer],
          userAnswer: answers[idx] !== undefined ? q.options[answers[idx]] : "Tidak dijawab"
        });
      }
    });

    const prompt = `
      Saya telah menyelesaikan ujian simulasi CAT sebanyak 60 soal.
      Hasil Benar: ${correctCount} dari 60 soal.
      
      Berikut adalah daftar sampel soal yang saya jawab salah atau tidak dijawab:
      ${wrongQuestions.slice(0, 5).map(q => `
        - Soal No ${q.no}: "${q.text}"
          Jawaban Saya: "${q.userAnswer}"
          Kunci Terbaik: "${q.correctAnswer}"
      `).join('\n')}
      
      Tolong analisis kategori kelemahan utama saya (apakah di Kompetensi Manajerial seperti Integritas, Komunikasi, Pengambilan Keputusan, Orientasi pada hasil, ATAU di Kompetensi Sosio Kultural seperti Perekat Bangsa & Kepekaan Sosial).
      Berikan kesimpulan analisis performa saya secara menyeluruh, serta berikan 3 rekomendasi belajar yang konkret dan taktis untuk meningkatkan nilai saya agar lulus uji kompetensi!
    `;

    const systemPrompt = "Anda adalah Konsultan Karir dan Pelatih Kompetensi Guru Profesional. Berikan analisis performa ujian guru yang memotivasi, solutif, terstruktur, dan ramah dalam bahasa Indonesia.";

    try {
      const responseText = await callGemini(prompt, systemPrompt);
      setAiAnalysis(responseText);
    } catch (err) {
      setAiError("Gagal memuat analisis AI. Silakan coba kembali.");
    } finally {
      setAiLoading(false);
    }
  };

  useEffect(() => {
    let timer;
    if (started && !isFinished && timeLeft > 0) {
      timer = setInterval(() => {
        setTimeLeft((prev) => prev - 1);
      }, 1000);
    } else if (timeLeft === 0 && !isFinished) {
      handleFinishExam();
    }
    return () => clearInterval(timer);
  }, [started, isFinished, timeLeft]);

  const formatTime = (seconds) => {
    const h = Math.floor(seconds / 3600);
    const m = Math.floor((seconds % 3600) / 60);
    const s = seconds % 60;
    return `${h.toString().padStart(2, '0')}:${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
  };

  const handleOptionSelect = (qIndex, optIndex) => {
    setAnswers({ ...answers, [qIndex]: optIndex });
  };

  const toggleDoubtful = (qIndex) => {
    if (doubtful.includes(qIndex)) {
      setDoubtful(doubtful.filter((i) => i !== qIndex));
    } else {
      setDoubtful([...doubtful, qIndex]);
    }
  };

  const calculateScore = () => {
    let correct = 0;
    Object.keys(answers).forEach((qIndex) => {
      if (answers[qIndex] === QUESTION_DATA[qIndex].answer) {
        correct++;
      }
    });
    return correct;
  };

  const handleFinishExam = () => {
    setIsFinished(true);
    setShowConfirmModal(false);
  };

  const getPaletteButtonClass = (index) => {
    const isAnswered = answers[index] !== undefined;
    const isDoubtful = doubtful.includes(index);
    const isCurrent = currentIndex === index;

    let baseClass = "w-10 h-10 rounded text-sm font-semibold flex items-center justify-center transition-all ";
    
    if (isCurrent) {
      baseClass += "ring-4 ring-blue-300 border-2 border-blue-600 ";
    } else {
      baseClass += "border border-gray-300 hover:opacity-80 ";
    }

    if (isDoubtful) return baseClass + "bg-yellow-400 text-yellow-900";
    if (isAnswered) return baseClass + "bg-green-500 text-white";
    return baseClass + "bg-white text-gray-700";
  };

  if (!started) {
    return (
      <div className="min-h-screen bg-gray-50 flex items-center justify-center p-4">
        <div className="bg-white p-8 rounded-xl shadow-lg max-w-lg w-full text-center border border-gray-100">
          <div className="mb-6 flex justify-center">
            <div className="h-20 w-20 bg-blue-600 rounded-full flex items-center justify-center text-white relative">
              <CheckCircle size={40} />
              <div className="absolute -top-1 -right-1 bg-yellow-400 text-yellow-950 rounded-full p-1 border border-white">
                <Sparkles size={16} className="animate-spin-slow" />
              </div>
            </div>
          </div>
          <h1 className="text-2xl font-bold text-gray-800 mb-2">Simulasi CAT Uji Kompetensi Guru</h1>
          <p className="text-gray-600 mb-4">Materi: Kompetensi Manajerial & Sosio Kultural<br/>Jumlah Soal: {TOTAL_QUESTIONS} Butir<br/>Waktu: 90 Menit</p>
          
          <div className="flex justify-center gap-2 mb-6">
            <span className="bg-gradient-to-r from-blue-500 to-indigo-600 text-white text-xs font-semibold px-3 py-1.5 rounded-full flex items-center gap-1.5 shadow-sm">
              <BrainCircuit size={14} /> Terintegrasi ✨ Tutor AI Pintar
            </span>
          </div>

          <div className="bg-blue-50 text-blue-800 p-4 rounded-lg mb-8 text-sm text-left border border-blue-100">
            <strong>Petunjuk & Fitur Baru:</strong>
            <ul className="list-disc pl-5 mt-2 space-y-1">
              <li>Pilih salah satu jawaban yang paling tepat (SJT).</li>
              <li>Gunakan tombol "Ragu-ragu" jika belum yakin dengan jawaban.</li>
              <li>Sistem dilengkapi <strong>✨ Tutor AI</strong> yang bisa Anda tanya di setiap soal untuk penjelasan logis.</li>
              <li>Setelah selesai, dapatkan **✨ Analisis Kelemahan Personal** langsung dari AI.</li>
            </ul>
          </div>
          <button 
            onClick={() => setStarted(true)}
            className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg transition-colors shadow-md hover:shadow-lg"
          >
            Mulai Ujian Sekarang
          </button>
        </div>
      </div>
    );
  }

  if (isFinished) {
    const correctAnswers = calculateScore();
    const score = Math.round((correctAnswers / TOTAL_QUESTIONS) * 100);
    
    return (
      <div className="min-h-screen bg-gray-50 py-10 px-4">
        <div className="max-w-3xl mx-auto flex flex-col gap-6">
          <div className="bg-white p-8 rounded-xl shadow-lg text-center border border-gray-100">
            <h2 className="text-3xl font-bold text-gray-800 mb-4">Ujian Selesai!</h2>
            <div className="my-8">
              <div className="text-6xl font-black text-blue-600 mb-2">{score}</div>
              <p className="text-gray-500 font-medium tracking-wider">NILAI AKHIR</p>
            </div>
            
            <div className="grid grid-cols-2 gap-4 mb-8">
              <div className="bg-green-50 p-4 rounded-lg border border-green-200">
                <p className="text-green-800 font-bold text-2xl">{correctAnswers}</p>
                <p className="text-green-600 text-sm">Benar</p>
              </div>
              <div className="bg-red-50 p-4 rounded-lg border border-red-200">
                <p className="text-red-800 font-bold text-2xl">{TOTAL_QUESTIONS - correctAnswers}</p>
                <p className="text-red-600 text-sm">Salah / Kosong</p>
              </div>
            </div>

            {/* Fitur Analisis AI di halaman hasil */}
            <div className="border-t pt-6 text-left">
              <div className="flex items-center gap-2 mb-4">
                <Sparkles className="text-amber-500" />
                <h3 className="font-bold text-lg text-gray-800">✨ Analisis Kelemahan & Rekomendasi Belajar AI</h3>
              </div>
              
              {!aiAnalysis && !aiLoading && (
                <div className="text-center py-4">
                  <p className="text-gray-500 text-sm mb-4">Minta asisten AI kami untuk mendiagnosis hasil ujian Anda secara personal.</p>
                  <button
                    onClick={handleRequestAiAnalysis}
                    className="inline-flex items-center gap-2 bg-gradient-to-r from-amber-500 to-orange-600 text-white font-semibold px-6 py-2.5 rounded-lg shadow-md hover:from-amber-600 hover:to-orange-700 transition-all text-sm"
                  >
                    <BrainCircuit size={18} /> ✨ Analisis Hasil Saya Sekarang
                  </button>
                </div>
              )}

              {aiLoading && (
                <div className="flex flex-col items-center justify-center py-8 text-gray-600 gap-3">
                  <div className="w-10 h-10 border-4 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
                  <p className="text-sm font-medium animate-pulse">Asisten AI sedang menelaah jawaban Anda...</p>
                </div>
              )}

              {aiError && (
                <div className="bg-red-50 text-red-700 p-4 rounded-lg flex items-center gap-3 border border-red-100">
                  <AlertCircle size={20} />
                  <p className="text-sm">{aiError}</p>
                </div>
              )}

              {aiAnalysis && (
                <div className="bg-amber-50/50 border border-amber-200/80 rounded-xl p-6 shadow-inner text-gray-800 leading-relaxed max-h-[400px] overflow-y-auto whitespace-pre-line">
                  {aiAnalysis}
                </div>
              )}
            </div>

            <div className="mt-8 pt-6 border-t flex justify-center">
              <button 
                onClick={() => window.location.reload()}
                className="bg-gray-800 hover:bg-gray-900 text-white font-semibold py-2.5 px-6 rounded-lg transition-colors shadow"
              >
                Kembali ke Beranda
              </button>
            </div>
          </div>
        </div>
      </div>
    );
  }

  const currentQuestion = QUESTION_DATA[currentIndex];
  const answeredCount = Object.keys(answers).length;

  return (
    <div className="min-h-screen bg-gray-100 flex flex-col font-sans">
      {/* Header */}
      <header className="bg-blue-900 text-white shadow-md sticky top-0 z-20">
        <div className="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <button className="lg:hidden p-1 rounded hover:bg-blue-800" onClick={() => setShowSidebar(true)}>
              <Menu size={24} />
            </button>
            <div>
              <h1 className="font-bold text-lg leading-tight hidden sm:block">CAT UJI KOMPETENSI GURU</h1>
              <h1 className="font-bold text-lg leading-tight sm:hidden">CAT GURU</h1>
              <p className="text-xs text-blue-200">Peserta Simulasi</p>
            </div>
          </div>
          
          <div className="flex items-center gap-4">
            <div className={`flex items-center gap-2 px-4 py-2 rounded-lg font-mono font-bold text-lg ${timeLeft < 300 ? 'bg-red-600 animate-pulse' : 'bg-blue-800'}`}>
              <Clock size={20} />
              {formatTime(timeLeft)}
            </div>
          </div>
        </div>
      </header>

      {/* Main Content */}
      <main className="flex-grow max-w-7xl mx-auto w-full flex flex-col lg:flex-row gap-6 p-4">
        
        {/* Left Column: Question */}
        <div className="flex-grow flex flex-col bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden relative">
          <div className="p-6 flex-grow">
            <div className="flex justify-between items-center mb-6 border-b pb-4">
              <div className="flex items-center gap-3">
                <h2 className="text-xl font-bold text-gray-800">Soal No. {currentIndex + 1}</h2>
                <button
                  onClick={handleAskAiTutor}
                  className="bg-blue-50 hover:bg-blue-100 text-blue-700 text-xs font-semibold px-3 py-1.5 rounded-full flex items-center gap-1.5 border border-blue-200 transition-colors shadow-sm"
                  title="Tanya Tutor AI untuk Pembahasan"
                >
                  <Sparkles size={14} className="text-blue-500 animate-pulse" /> ✨ Tanya AI Tutor
                </button>
              </div>
              <span className="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-sm font-medium">
                Sisa Waktu: {formatTime(timeLeft)}
              </span>
            </div>
            
            <div className="text-lg text-gray-800 mb-8 leading-relaxed">
              {currentQuestion.text}
            </div>

            <div className="space-y-3">
              {currentQuestion.options.map((opt, idx) => (
                <label 
                  key={idx} 
                  className={`flex items-start p-4 border rounded-lg cursor-pointer transition-all ${
                    answers[currentIndex] === idx 
                      ? 'border-blue-500 bg-blue-50 shadow-sm ring-1 ring-blue-500' 
                      : 'border-gray-200 hover:bg-gray-50'
                  }`}
                >
                  <div className="flex-shrink-0 mt-0.5">
                    <input 
                      type="radio" 
                      name={`question-${currentIndex}`} 
                      className="w-5 h-5 text-blue-600 border-gray-300 focus:ring-blue-500"
                      checked={answers[currentIndex] === idx}
                      onChange={() => handleOptionSelect(currentIndex, idx)}
                    />
                  </div>
                  <div className="ml-3 text-gray-700">
                    {opt}
                  </div>
                </label>
              ))}
            </div>
          </div>

          {/* Bottom Navigation */}
          <div className="bg-gray-50 p-4 border-t border-gray-200 flex flex-wrap gap-3 justify-between items-center">
            <button 
              onClick={() => setCurrentIndex(prev => Math.max(0, prev - 1))}
              disabled={currentIndex === 0}
              className="flex items-center gap-1 bg-white border border-gray-300 text-gray-700 px-4 py-2 rounded shadow-sm hover:bg-gray-100 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              <ChevronLeft size={20} /> <span className="hidden sm:inline">Soal Sebelumnya</span>
            </button>

            <button 
              onClick={() => toggleDoubtful(currentIndex)}
              className={`flex items-center gap-2 px-6 py-2 rounded shadow-sm font-medium transition-colors ${
                doubtful.includes(currentIndex) 
                  ? 'bg-yellow-400 hover:bg-yellow-500 text-yellow-900' 
                  : 'bg-white border border-yellow-400 text-yellow-600 hover:bg-yellow-50'
              }`}
            >
              <Flag size={18} className={doubtful.includes(currentIndex) ? "fill-current" : ""} /> 
              Ragu-Ragu
            </button>

            {currentIndex < TOTAL_QUESTIONS - 1 ? (
              <button 
                onClick={() => setCurrentIndex(prev => Math.min(TOTAL_QUESTIONS - 1, prev + 1))}
                className="flex items-center gap-1 bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded shadow-sm"
              >
                <span className="hidden sm:inline">Soal Selanjutnya</span> <ChevronRight size={20} />
              </button>
            ) : (
              <button 
                onClick={() => setShowConfirmModal(true)}
                className="flex items-center gap-2 bg-green-600 hover:bg-green-700 text-white font-bold px-6 py-2 rounded shadow-sm"
              >
                <CheckCircle size={20} /> Selesai Ujian
              </button>
            )}
          </div>
        </div>

        {/* Right Column: Sidebar Palette */}
        {/* Desktop Sidebar */}
        <div className="hidden lg:flex w-80 flex-col bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden h-fit sticky top-20">
          <div className="p-4 border-b bg-gray-50 flex justify-between items-center">
            <h3 className="font-bold text-gray-800">Navigasi Soal</h3>
            <span className="text-sm bg-blue-100 text-blue-800 px-2 py-0.5 rounded-full font-medium">
              {answeredCount}/{TOTAL_QUESTIONS} Terjawab
            </span>
          </div>
          <div className="p-4 flex-grow overflow-y-auto max-h-[60vh]">
            <div className="grid grid-cols-5 gap-2">
              {QUESTION_DATA.map((_, index) => (
                <button
                  key={index}
                  onClick={() => setCurrentIndex(index)}
                  className={getPaletteButtonClass(index)}
                >
                  {index + 1}
                </button>
              ))}
            </div>
          </div>
          <div className="p-4 bg-gray-50 border-t border-gray-200">
             <div className="flex flex-col gap-2 text-sm text-gray-600">
               <div className="flex items-center gap-2"><div className="w-4 h-4 bg-green-500 rounded-sm"></div> Sudah Dijawab</div>
               <div className="flex items-center gap-2"><div className="w-4 h-4 bg-yellow-400 rounded-sm"></div> Ragu-Ragu</div>
               <div className="flex items-center gap-2"><div className="w-4 h-4 bg-white border border-gray-300 rounded-sm"></div> Belum Dijawab</div>
             </div>
             <button 
                onClick={() => setShowConfirmModal(true)}
                className="w-full mt-4 flex items-center justify-center gap-2 bg-gray-800 hover:bg-gray-900 text-white font-bold px-4 py-3 rounded shadow-sm"
              >
                Akhiri Ujian
              </button>
          </div>
        </div>
      </main>

      {/* Mobile Sidebar Overlay */}
      {showSidebar && (
        <div className="fixed inset-0 z-50 flex justify-end lg:hidden">
          <div className="absolute inset-0 bg-black/50" onClick={() => setShowSidebar(false)}></div>
          <div className="w-80 max-w-[80vw] bg-white h-full flex flex-col relative animate-slide-in-right">
            <div className="p-4 border-b bg-gray-50 flex justify-between items-center">
              <h3 className="font-bold text-gray-800">Navigasi Soal</h3>
              <button onClick={() => setShowSidebar(false)} className="p-1 text-gray-500 hover:bg-gray-200 rounded">
                <X size={24} />
              </button>
            </div>
            <div className="p-4 overflow-y-auto flex-grow">
              <div className="grid grid-cols-5 gap-2">
                {QUESTION_DATA.map((_, index) => (
                  <button
                    key={index}
                    onClick={() => { setCurrentIndex(index); setShowSidebar(false); }}
                    className={getPaletteButtonClass(index)}
                  >
                    {index + 1}
                  </button>
                ))}
              </div>
            </div>
            <div className="p-4 bg-gray-50 border-t border-gray-200">
               <button 
                  onClick={() => { setShowSidebar(false); setShowConfirmModal(true); }}
                  className="w-full mt-2 bg-gray-800 text-white font-bold px-4 py-3 rounded"
                >
                  Akhiri Ujian
                </button>
            </div>
          </div>
        </div>
      )}

      {/* AI Explanation Modal */}
      {showAiModal && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60">
          <div className="bg-white rounded-xl shadow-2xl max-w-2xl w-full flex flex-col max-h-[85vh] animate-fade-in border border-blue-100">
            <div className="p-6 border-b flex justify-between items-center bg-blue-900 text-white rounded-t-xl">
              <div className="flex items-center gap-2">
                <BrainCircuit className="text-yellow-400" />
                <h3 className="text-lg font-bold">✨ Pembahasan Tutor AI - Soal No {currentIndex + 1}</h3>
              </div>
              <button 
                onClick={() => setShowAiModal(false)}
                className="p-1 hover:bg-blue-800 rounded transition-colors text-white"
              >
                <X size={24} />
              </button>
            </div>
            
            <div className="p-6 overflow-y-auto flex-grow space-y-4">
              <div className="bg-gray-50 p-4 rounded-lg border text-sm text-gray-700">
                <p className="font-semibold text-gray-800 mb-1">Pertanyaan:</p>
                <p className="italic">"{currentQuestion.text}"</p>
              </div>

              {aiLoading ? (
                <div className="flex flex-col items-center justify-center py-12 text-gray-600 gap-3">
                  <div className="w-10 h-10 border-4 border-blue-600 border-t-transparent rounded-full animate-spin"></div>
                  <p className="text-sm font-medium animate-pulse">Menghubungi Tutor AI untuk menyusun pembahasan terbaik...</p>
                </div>
              ) : aiError ? (
                <div className="bg-red-50 text-red-700 p-4 rounded-lg flex items-center gap-3 border border-red-100">
                  <AlertCircle size={20} />
                  <p className="text-sm">{aiError}</p>
                </div>
              ) : (
                <div className="prose max-w-none text-gray-800 leading-relaxed text-sm whitespace-pre-line bg-blue-50/20 p-5 rounded-lg border border-blue-100">
                  {aiExplanation}
                </div>
              )}
            </div>

            <div className="p-4 bg-gray-50 border-t flex justify-end rounded-b-xl">
              <button
                onClick={() => setShowAiModal(false)}
                className="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-6 rounded-lg transition-colors text-sm shadow"
              >
                Selesai Membaca
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Finish Confirmation Modal */}
      {showConfirmModal && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60">
          <div className="bg-white rounded-xl shadow-2xl max-w-md w-full p-6 animate-fade-in">
            <div className="flex flex-col items-center text-center">
              <div className="w-16 h-16 bg-yellow-100 text-yellow-600 rounded-full flex items-center justify-center mb-4">
                <AlertTriangle size={32} />
              </div>
              <h3 className="text-xl font-bold text-gray-800 mb-2">Akhiri Ujian?</h3>
              <p className="text-gray-600 mb-6">
                Anda telah menjawab <strong>{answeredCount}</strong> dari <strong>{TOTAL_QUESTIONS}</strong> soal.
                <br/>Apakah Anda yakin ingin menyelesaikan ujian dan melihat hasil akhir? Waktu masih tersisa.
              </p>
              <div className="flex gap-3 w-full">
                <button 
                  onClick={() => setShowConfirmModal(false)}
                  className="flex-1 bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold py-3 px-4 rounded-lg transition-colors"
                >
                  Batal
                </button>
                <button 
                  onClick={handleFinishExam}
                  className="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg transition-colors"
                >
                  Ya, Selesai
                </button>
              </div>
            </div>
          </div>
        </div>
      )}
      
      {/* Custom Keyframes for Animations */}
      <style dangerouslySetInnerHTML={{__html: `
        @keyframes slide-in-right {
          from { transform: translateX(100%); }
          to { transform: translateX(0); }
        }
        .animate-slide-in-right {
          animation: slide-in-right 0.3s ease-out;
        }
        @keyframes fade-in {
          from { opacity: 0; transform: scale(0.95); }
          to { opacity: 1; transform: scale(1); }
        }
        .animate-fade-in {
          animation: fade-in 0.2s ease-out;
        }
        .animate-spin-slow {
          animation: spin 6s linear infinite;
        }
        @keyframes spin {
          from { transform: rotate(0deg); }
          to { transform: rotate(360deg); }
        }
      `}} />
    </div>
  );
}
