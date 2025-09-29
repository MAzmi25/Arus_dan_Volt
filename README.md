<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Arus Listrik Yang Mengalir Searah?", "id": "Arus Searah (DC)." },
  { "en": "Arus Listrik Yang Arahnya Bolak-Balik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Nilainya Selalu Konstan?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan Yang Nilainya Berubah Periodik?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Oleh Baterai?", "id": "Arus Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Generator Listrik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Pada Stop Kontak Rumah?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Tegangan Pada Perangkat Elektronik Portabel?", "id": "Tegangan Searah (DC)." },
  { "en": "Bentuk Gelombang Arus Listrik PLN?", "id": "Arus Bolak-Balik Sinusoidal." },
  { "en": "Arus Dengan Polaritas Tetap?", "id": "Arus Searah (DC)." },
  { "en": "Arus Dengan Polaritas Yang Berubah?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Jenis Tegangan Pada Adaptor Laptop?", "id": "Tegangan Searah (DC)." },
  { "en": "Fungsi Mengisi Ulang Baterai Ponsel?", "id": "Arus Searah (DC)." },
  { "en": "Fungsi Menyalakan Lampu Pijar Di Rumah?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Nilai Arus Yang Tidak Berubah Terhadap Waktu?", "id": "Arus Searah Murni." },
  { "en": "Nilai Tegangan Maksimum Gelombang AC?", "id": "Tegangan Puncak (Vp)." },
  { "en": "Nilai Tegangan AC Yang Setara Dengan DC?", "id": "Tegangan Efektif (Vrms)." },
  { "en": "Arus Untuk Transmisi Daya Jarak Jauh?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diukur Oleh Voltmeter DC?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan Yang Diukur Oleh Voltmeter AC?", "id": "Tegangan Efektif (Vrms)." },
  { "en": "Arus Yang Digunakan Pada Motor Induksi?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Arus Pada Rangkaian Lampu LED (Light Emitting Diode)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Dari Puncak Ke Puncak Gelombang?", "id": "Tegangan Puncak-Ke-Puncak (Vpp)." },
  { "en": "Nilai Rata-Rata Tegangan AC Sinusoidal Murni?", "id": "Nol Volt." },
  { "en": "Arus Hasil Penyearahan Setengah Gelombang?", "id": "Arus Searah Berdenyut." },
  { "en": "Tegangan Yang Dihasilkan Sel Surya?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Untuk Proses Elektrolisis?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Memiliki Frekuensi?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Frekuensinya Nol Hertz?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Hanya Satu Arah?", "id": "Arus Searah (DC)." },
  { "en": "Arus Yang Grafiknya Berbentuk Garis Lurus?", "id": "Arus Searah Murni." },
  { "en": "Tegangan Yang Grafiknya Berbentuk Sinusoida?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Untuk Menjalankan Komponen Komputer?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Output Dari Power Supply Unit?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mudah Diubah Tegangannya?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Alat Untuk Mengubah AC (Arus Bolak-Balik) Menjadi DC (Arus Searah)?", "id": "Penyearah (Rectifier)." },
  { "en": "Alat Untuk Mengubah DC (Arus Searah) Menjadi AC (Arus Bolak-Balik)?", "id": "Inverter." },
  { "en": "Tegangan Pada Aki Mobil?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Las Listrik?", "id": "Arus Searah Atau Bolak-Balik." },
  { "en": "Tegangan Yang Memerlukan Transformator Untuk Diubah?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Aman Disentuh Langsung?", "id": "Tidak Ada Arus Aman." },
  { "en": "Tegangan Sangat Rendah Untuk Keamanan?", "id": "Tegangan Ekstra Rendah (SELV)." },
  { "en": "Arus Yang Hanya Memiliki Magnitudo?", "id": "Arus Searah (DC)." },
  { "en": "Arus Yang Memiliki Magnitudo Dan Fasa?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Antara Dua Fase Pada Sistem Tiga Fasa?", "id": "Tegangan Antar Fasa (Line Voltage)." },
  { "en": "Tegangan Antara Fase Dan Netral?", "id": "Tegangan Fasa-Netral (Phase Voltage)." },
  { "en": "Arus Yang Dihasilkan Oleh Termokopel?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dapat Disimpan Dalam Kapasitor?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Rangkaian Terbuka?", "id": "Nol Ampere." },
  { "en": "Tegangan Yang Menyebabkan Kejutan Listrik?", "id": "Tegangan Tinggi." },
  { "en": "Arus Yang Menyebabkan Pemanasan Pada Konduktor?", "id": "Arus Searah Dan Bolak-Balik." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Piezoelektrik?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Galvanisasi Logam?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diukur Dalam Root Mean Square?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Tanpa Perubahan Arah?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Dengan Polaritas Yang Tetap?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Bergerak Maju Dan Mundur?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Pada Sistem Transmisi Listrik?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Motor DC (Arus Searah)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Output Baterai Jam Dinding?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Dioda Zener?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dibutuhkan Oleh Sirkuit Digital?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Berubah Secara Sinusoidal?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Menyebabkan Aliran Elektron Konstan?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Pada Kumparan Primer Transformator?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Pada Kumparan Sekunder Transformator?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Memiliki Siklus Positif Dan Negatif?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Tidak Memiliki Siklus?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Pada Panel Surya?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Dari Gesekan?", "id": "Tegangan Statis." },
  { "en": "Arus Yang Mengalir Dalam Waktu Sangat Singkat?", "id": "Arus Transien." },
  { "en": "Tegangan Yang Muncul Saat Saklar Dibuka?", "id": "Tegangan Transien." },
  { "en": "Arus Yang Dihasilkan Oleh Dinamo Sepeda?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Menyebabkan Efek Kulit (Skin Effect)?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Mengalir Merata Di Penampang Kawat?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Pada Kereta Listrik?", "id": "Tegangan Searah Atau Bolak-Balik." },
  { "en": "Arus Yang Dihasilkan Oleh Sambaran Petir?", "id": "Arus Searah Berdenyut." },
  { "en": "Tegangan Yang Dapat Diatur Menggunakan Dimmer?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Dari Reaksi Kimia?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menghasilkan Medan Magnet Konstan?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan Yang Menghasilkan Medan Elektromagnetik?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Pada Jaringan Telekomunikasi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Operasi Untuk Sebagian Besar IC (Integrated Circuit)?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Bocor Pada Peralatan Listrik?", "id": "Arus Sisa (Residual Current)." },
  { "en": "Tegangan Yang Digunakan Untuk Terapi Kejut?", "id": "Tegangan Tinggi Berdenyut." },
  { "en": "Arus Yang Digunakan Untuk Pengelasan Titik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diatur Oleh Dioda Zener?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Turbin Angin?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Digunakan Pada Sistem Audio Mobil?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Menyebabkan Korosi Galvanik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Alternator Mobil?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Pengisian Kapasitor Dalam Rangkaian DC?", "id": "Arus Searah Tidak Konstan." },
  { "en": "Tegangan Jatuh Pada Dioda Silikon?", "id": "Tegangan Searah (Sekitar 0.7V)." },
  { "en": "Arus Pada Heater Atau Pemanas?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Digunakan Untuk Elektroplating?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Tanpa Sumber Tegangan?", "id": "Arus Hubung Singkat." },
  { "en": "Tegangan Yang Ada Meskipun Arus Nol?", "id": "Tegangan Rangkaian Terbuka (Voc)." },
  { "en": "Arus Yang Mengalir Pada Saat Awal Motor Listrik?", "id": "Arus Mula (Starting Current)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator AC?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Berbahaya Bagi Jantung Manusia?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dapat Diubah Oleh Transformator?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Dalam Rangkaian Seri?", "id": "Sama Di Semua Titik." },
  { "en": "Tegangan Yang Terbagi Dalam Rangkaian Seri?", "id": "Berbeda Di Setiap Komponen." },
  { "en": "Arus Yang Terbagi Dalam Rangkaian Paralel?", "id": "Berbeda Di Setiap Cabang." },
  { "en": "Tegangan Yang Sama Dalam Rangkaian Paralel?", "id": "Sama Di Semua Cabang." },
  { "en": "Arus Yang Digunakan Untuk Elektrokardiogram (ECG)?", "id": "Arus Biopotensial." },
  { "en": "Tegangan Yang Digunakan Untuk Menggerakkan Solenoida?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Dari Efek Fotovoltaik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Turbin Uap?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Anoda Tabung Vakum?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diberikan Ke Katoda Tabung Sinar Katoda?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Untuk Mengoperasikan Relay?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Pada Keluaran Penyearah Gelombang Penuh?", "id": "Tegangan Searah Berdenyut." },
  { "en": "Arus Yang Dihasilkan Oleh Alternator Sepeda Motor?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diperlukan Untuk Proses Pengelasan?", "id": "Tegangan Searah Atau Bolak-Balik." },
  { "en": "Arus Yang Menyebabkan Efek Hall?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Dari Efek Seebeck?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Spektrometri Massa?", "id": "Arus Ion." },
  { "en": "Tegangan Yang Digunakan Untuk Mempercepat Partikel?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Terjadi Saat Hubungan Singkat?", "id": "Arus Sangat Tinggi." },
  { "en": "Tegangan Yang Dihasilkan Oleh Reaksi Redoks?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Kawat Netral Sistem Tiga Fasa?", "id": "Tergantung Keseimbangan Beban." },
  { "en": "Tegangan Yang Digunakan Untuk Sistem Kontrol Industri?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sensor Tekanan?", "id": "Arus Sangat Kecil." },
  { "en": "Tegangan Yang Digunakan Pada Mikroskop Elektron?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Digunakan Untuk Pengujian Isolasi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sel Bahan Bakar?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Melalui Tubuh Saat Tersengat Listrik?", "id": "Arus Kejut (Shock Current)." },
  { "en": "Tegangan Yang Dianggap Aman Untuk Disentuh?", "id": "Tegangan Ekstra Rendah." },
  { "en": "Arus Yang Dihasilkan Oleh Gerakan Konduktor Dalam Medan Magnet?", "id": "Arus Induksi." },
  { "en": "Tegangan Yang Dihasilkan Oleh Perubahan Fluks Magnetik?", "id": "Tegangan Induksi." },
  { "en": "Arus Eddy Yang Timbul Pada Inti Transformator?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Digunakan Untuk Pencahayaan Darurat?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Sistem Pentanahan?", "id": "Arus Tanah (Ground Current)." },
  { "en": "Tegangan Antara Awan Dan Tanah Sebelum Petir?", "id": "Tegangan Statis Sangat Tinggi." },
  { "en": "Arus Yang Dihasilkan Oleh Perbedaan Suhu?", "id": "Arus Termoelektrik." },
  { "en": "Tegangan Yang Dihasilkan Oleh Kristal Kuarsa?", "id": "Tegangan Piezoelektrik." },
  { "en": "Arus Yang Digunakan Dalam Proses Pelapisan Emas?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Pada Sistem Alarm Kebakaran?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Dioda Saat Disipasi Maju?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Dioda Avalanche Breakdown?", "id": "Tegangan Mundur Tinggi." },
  { "en": "Arus Yang Dihasilkan Oleh Generator Van de Graaff?", "id": "Arus Searah Sangat Kecil." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator Van de Graaff?", "id": "Tegangan Statis Sangat Tinggi." },
  { "en": "Arus Yang Digunakan Untuk Mengisi Daya Kendaraan Listrik?", "id": "Arus Searah Atau Bolak-Balik." },
  { "en": "Tegangan Pada Baterai Lithium-Ion?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Sel Saraf?", "id": "Arus Ionik." },
  { "en": "Tegangan Membran Sel Saraf Saat Istirahat?", "id": "Tegangan Searah (Potensial Istirahat)." },
  { "en": "Arus Yang Digunakan Untuk Merangsang Otot?", "id": "Arus Searah Berdenyut." },
  { "en": "Tegangan Yang Digunakan Pada Defibrilator?", "id": "Tegangan Tinggi Berdenyut." },
  { "en": "Arus Yang Dihasilkan Oleh Pembangkit Listrik Tenaga Nuklir?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Pembangkit Listrik Tenaga Air?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Pada Sistem Pengereman Regeneratif?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Kembali Saat Pengereman Regeneratif?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Cairan Konduktif?", "id": "Arus Ionik." },
  { "en": "Tegangan Yang Menyebabkan Busur Api Listrik?", "id": "Tegangan Tinggi." },
  { "en": "Arus Yang Digunakan Untuk Memotong Logam (Plasma Cutting)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Untuk Membentuk Plasma?", "id": "Tegangan Tinggi." },
  { "en": "Arus Yang Mengalir Pada Elektroda Dalam Proses Pengelasan?", "id": "Arus Searah Atau Bolak-Balik." },
  { "en": "Tegangan Busur Api Saat Pengelasan?", "id": "Tegangan Relatif Rendah." },
  { "en": "Arus Yang Digunakan Untuk Speaker Elektromagnetik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Merepresentasikan Sinyal Audio?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Oleh Mikrofon Dinamis?", "id": "Arus Bolak-Balik Sangat Kecil." },
  { "en": "Tegangan Yang Diperlukan Untuk Mikrofon Kondensor?", "id": "Tegangan Searah (Phantom Power)." },
  { "en": "Arus Yang Mengalir Pada Jarum Alat Ukur Analog?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Piroelektrik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Dari Perubahan Suhu?", "id": "Arus Piroelektrik." },
  { "en": "Tegangan Yang Digunakan Pada Pagar Listrik?", "id": "Tegangan Tinggi Berdenyut." },
  { "en": "Arus Yang Mengalir Saat Seseorang Menyentuh Pagar Listrik?", "id": "Arus Kejut Singkat." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator Magnetohidrodinamik (MHD)?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Plasma Pada Generator MHD?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Untuk Menggerakkan Motor Stepper?", "id": "Tegangan Searah Berdenyut." },
  { "en": "Arus Yang Mengalir Pada Setiap Lilitan Motor Stepper?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Belut Listrik?", "id": "Tegangan Searah Berdenyut." },
  { "en": "Arus Yang Dihasilkan Oleh Belut Listrik?", "id": "Arus Searah Berdenyut." },
  { "en": "Tegangan Yang Digunakan Dalam Elektroforesis?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Memisahkan Molekul Dalam Elektroforesis?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Kincir Angin?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Oleh Pembangkit Listrik Tenaga Gelombang Laut?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Digunakan Untuk Komunikasi Serat Optik?", "id": "Tidak Menggunakan Tegangan Listrik." },
  { "en": "Arus Yang Dihasilkan Dari Efek Fotoelektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menghentikan Emisi Elektron Fotoelektrik?", "id": "Tegangan Henti (Stopping Potential)." },
  { "en": "Arus Yang Digunakan Dalam Tabung Pengganda Foton?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Tinggi Yang Digunakan Dalam Tabung Pengganda Foton?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Sinar-X?", "id": "Arus Searah Berdenyut." },
  { "en": "Tegangan Yang Digunakan Untuk Menghasilkan Sinar-X?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Mengalir Pada Filamen Pemanas Tabung Sinar-X?", "id": "Arus Searah Atau Bolak-Balik." },
  { "en": "Tegangan Yang Digunakan Pada Senapan Elektron?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Terdiri Dari Aliran Elektron?", "id": "Arus Elektron." },
  { "en": "Tegangan Yang Menyebabkan Aliran Lubang (Hole)?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Terdiri Dari Aliran Lubang (Hole)?", "id": "Arus Lubang (Hole Current)." },
  { "en": "Tegangan Yang Menciptakan Daerah Deplesi Pada Dioda?", "id": "Tegangan Internal (Built-in)." },
  { "en": "Arus Yang Mengalir Saat Dioda Diberi Bias Mundur?", "id": "Arus Bocor Mundur." },
  { "en": "Tegangan Yang Menyebabkan Dioda Menghantar?", "id": "Tegangan Maju (Forward Voltage)." },
  { "en": "Arus Yang Dihasilkan Oleh Generator Termionik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Untuk Emisi Termionik?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan AC Sisa Pada Keluaran Penyearah?", "id": "Tegangan Riak (Ripple Voltage)." },
  { "en": "Arus AC Sisa Pada Keluaran Penyearah?", "id": "Arus Riak (Ripple Current)." },
  { "en": "Tegangan Dengan Bentuk Gelombang Persegi?", "id": "Tegangan Gelombang Kotak." },
  { "en": "Arus Yang Bentuknya Seperti Gigi Gergaji?", "id": "Arus Gelombang Gigi Gergaji." },
  { "en": "Tegangan Yang Bentuknya Seperti Segitiga?", "id": "Tegangan Gelombang Segitiga." },
  { "en": "Arus Sesaat Yang Sangat Tinggi Saat Alat Dinyalakan?", "id": "Arus Puncak (Inrush Current)." },
  { "en": "Tegangan Minimum Untuk Menyalakan Transistor MOSFET?", "id": "Tegangan Ambang (Threshold Voltage)." },
  { "en": "Arus Yang Mengalir Ke Basis Transistor BJT?", "id": "Arus Basis (Base Current)." },
  { "en": "Arus Yang Mengalir Dari Kolektor Ke Emitor?", "id": "Arus Kolektor (Collector Current)." },
  { "en": "Tegangan Antara Kolektor Dan Emitor Transistor?", "id": "Tegangan Kolektor-Emitor (Vce)." },
  { "en": "Arus Yang Mengalir Ke Gerbang (Gate) MOSFET?", "id": "Arus Gerbang (Gate Current)." },
  { "en": "Arus Yang Mengalir Dari Drain Ke Source MOSFET?", "id": "Arus Drain (Drain Current)." },
  { "en": "Tegangan Yang Diberikan Untuk Mengatur Kondisi Operasi?", "id": "Tegangan Bias." },
  { "en": "Arus Yang Mengalir Tanpa Sinyal Input?", "id": "Arus Diam (Quiescent Current)." },
  { "en": "Tegangan DC Yang Ditumpangi Sinyal AC?", "id": "Tegangan DC Bias." },
  { "en": "Arus Yang Melebihi Nilai Normal?", "id": "Arus Lebih (Overcurrent)." },
  { "en": "Tegangan Yang Melebihi Batas Normal?", "id": "Tegangan Lebih (Overvoltage)." },
  { "en": "Arus Yang Mengalir Saat Terjadi Gangguan Listrik?", "id": "Arus Gangguan (Fault Current)." },
  { "en": "Tegangan Yang Muncul Di Antara Dua Benda Berbeda Muatan?", "id": "Tegangan Elektrostatik." },
  { "en": "Arus Pelepasan Muatan Listrik Statis?", "id": "Arus ESD (Electrostatic Discharge)." },
  { "en": "Tegangan Yang Dihasilkan Dari Gerakan Mekanis?", "id": "Tegangan Piezoelektrik." },
  { "en": "Arus Yang Frekuensinya Berada Di Atas Rentang Audio?", "id": "Arus Frekuensi Radio (RF)." },
  { "en": "Tegangan Yang Digunakan Untuk Transmisi Sinyal Radio?", "id": "Tegangan Frekuensi Radio (RF)." },
  { "en": "Arus Yang Mengalir Pada Antena Pemancar?", "id": "Arus Frekuensi Radio (RF)." },
  { "en": "Tegangan Yang Diinduksi Pada Antena Penerima?", "id": "Tegangan Frekuensi Radio (RF)." },
  { "en": "Arus Yang Berdenyut Dengan Frekuensi Tetap?", "id": "Arus Pulsa." },
  { "en": "Tegangan Yang Hanya Muncul Dalam Pulsa Singkat?", "id": "Tegangan Pulsa." },
  { "en": "Arus Yang Digunakan Dalam Komunikasi Digital?", "id": "Arus Pulsa Digital." },
  { "en": "Tegangan Yang Merepresentasikan Logika '1' Dan '0'?", "id": "Tegangan Logika Digital." },
  { "en": "Arus Yang Digunakan Untuk Menjalankan Motor Servo?", "id": "Arus Pulsa Termodulasi (PWM)." },
  { "en": "Tegangan Yang Lebar Pulsanya Diubah-ubah?", "id": "Tegangan PWM (Pulse Width Modulation)." },
  { "en": "Arus Yang Mengalir Dalam Konduktor Tanpa Hambatan?", "id": "Arus Superkonduktor." },
  { "en": "Tegangan Yang Diperlukan Untuk Menjaga Arus Superkonduktor?", "id": "Nol Volt." },
  { "en": "Arus Yang Dihasilkan Oleh Medan Magnet Bumi?", "id": "Arus Telluric." },
  { "en": "Tegangan Yang Terinduksi Oleh Badai Matahari?", "id": "Tegangan Geomagnetically Induced." },
  { "en": "Arus Yang Mengalir Di Permukaan Konduktor Pada Frekuensi Tinggi?", "id": "Arus Efek Kulit." },
  { "en": "Tegangan Yang Tidak Menghasilkan Arus Sama Sekali?", "id": "Tegangan Potensial." },
  { "en": "Arus Konvensional Yang Mengalir Dari Positif Ke Negatif?", "id": "Arus Konvensional." },
  { "en": "Arus Sebenarnya Dari Aliran Elektron?", "id": "Arus Elektron." },
  { "en": "Tegangan Yang Diperlukan Untuk Memecah Isolator?", "id": "Tegangan Tembus (Breakdown Voltage)." },
  { "en": "Arus Yang Mengalir Setelah Isolator Tembus?", "id": "Arus Tembus (Breakdown Current)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator Tiga Fasa?", "id": "Tegangan Bolak-Balik Tiga Fasa." },
  { "en": "Arus Yang Mengalir Pada Setiap Fasa Generator?", "id": "Arus Fasa." },
  { "en": "Arus Yang Mengalir Pada Kabel Saluran Transmisi?", "id": "Arus Saluran (Line Current)." },
  { "en": "Tegangan Referensi Dalam Suatu Rangkaian?", "id": "Tegangan Tanah (Ground Voltage)." },
  { "en": "Arus Yang Tidak Diinginkan Dan Mengalir Ke Tanah?", "id": "Arus Bocor Tanah." },
  { "en": "Tegangan Yang Muncul Pada Benda Akibat Induksi?", "id": "Tegangan Terinduksi." },
  { "en": "Arus Yang Melawan Penyebab Perubahan Fluks Magnetik?", "id": "Arus Eddy (Eddy Current)." },
  { "en": "Tegangan Yang Dihasilkan Akibat Efek Hall?", "id": "Tegangan Hall." },
  { "en": "Arus Yang Digunakan Untuk Menghidupkan Lampu Neon?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Awal Yang Tinggi Untuk Menyalakan Lampu Neon?", "id": "Tegangan Pemicu (Striking Voltage)." },
  { "en": "Arus Yang Mengalir Pada Lampu Fluorescent?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Operasi Normal Lampu Fluorescent?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dimodulasi Untuk Membawa Informasi?", "id": "Arus Termodulasi." },
  { "en": "Tegangan Pembawa Sinyal Informasi?", "id": "Tegangan Pembawa (Carrier Voltage)." },
  { "en": "Arus Yang Berosilasi Pada Frekuensi Sangat Tinggi?", "id": "Arus Mikrogelombang." },
  { "en": "Tegangan Yang Digunakan Dalam Oven Microwave?", "id": "Tegangan Mikrogelombang." },
  { "en": "Arus Yang Digunakan Dalam Sistem Radar?", "id": "Arus Pulsa Mikrogelombang." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sel Galvanik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Sel Elektrolitik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Pada Sel Elektrolitik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Untuk Pengisian Ulang Akumulator?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Terminal Akumulator Saat Diisi?", "id": "Tegangan Pengisian." },
  { "en": "Arus Yang Dikeluarkan Oleh Akumulator Saat Digunakan?", "id": "Arus Pengosongan." },
  { "en": "Tegangan Terminal Baterai Tanpa Beban?", "id": "Tegangan Rangkaian Terbuka (Voc)." },
  { "en": "Arus Maksimum Yang Dapat Diberikan Baterai?", "id": "Arus Hubung Singkat (Isc)." },
  { "en": "Tegangan Yang Hilang Di Dalam Sumber Listrik?", "id": "Tegangan Jatuh Internal." },
  { "en": "Arus Yang Mengalir Pada Rangkaian Resonansi?", "id": "Arus Resonansi." },
  { "en": "Tegangan Pada Kapasitor Saat Resonansi Seri?", "id": "Tegangan Sangat Tinggi." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Asap Ionisasi?", "id": "Arus Ionisasi." },
  { "en": "Tegangan Yang Digunakan Untuk Mengionisasi Udara?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Gelap Pada Fotodioda?", "id": "Arus Bocor Tanpa Cahaya." },
  { "en": "Tegangan Yang Dihasilkan Fotodioda Saat Kena Cahaya?", "id": "Tegangan Fotovoltaik." },
  { "en": "Arus Yang Proporsional Dengan Intensitas Cahaya?", "id": "Arus Foto (Photocurrent)." },
  { "en": "Tegangan Pada Dioda Emisi Cahaya (LED)?", "id": "Tegangan Maju (Forward Voltage)." },
  { "en": "Arus Yang Membuat LED (Light Emitting Diode) Menyala?", "id": "Arus Maju (Forward Current)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Panel Surya?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Maksimum Dari Panel Surya?", "id": "Arus Titik Daya Maksimum." },
  { "en": "Tegangan Operasi Optimal Panel Surya?", "id": "Tegangan Titik Daya Maksimum." },
  { "en": "Arus Harmonik Dalam Sistem Tenaga Listrik?", "id": "Arus Dengan Frekuensi Kelipatan." },
  { "en": "Tegangan Yang Terdistorsi Oleh Beban Non-Linear?", "id": "Tegangan Harmonik." },
  { "en": "Arus Yang Mengalir Tanpa Melakukan Kerja Nyata?", "id": "Arus Reaktif." },
  { "en": "Tegangan Yang Berhubungan Dengan Daya Reaktif?", "id": "Tegangan Reaktif." },
  { "en": "Arus Yang Melakukan Kerja Nyata?", "id": "Arus Aktif (Resistif)." },
  { "en": "Tegangan Yang Menghasilkan Daya Aktif?", "id": "Tegangan Aktif (Resistif)." },
  { "en": "Arus Total Dalam Rangkaian AC?", "id": "Arus Tampak (Apparent Current)." },
  { "en": "Tegangan Total Dari Sumber AC?", "id": "Tegangan Tampak (Apparent Voltage)." },
  { "en": "Arus Yang Dihasilkan Dari Gerakan Air Garam Di Medan Magnet?", "id": "Arus Elektromagnetik." },
  { "en": "Tegangan Yang Digunakan Untuk Menjalankan Maglev Train?", "id": "Tegangan Bolak-Balik Terkendali." },
  { "en": "Arus Yang Menciptakan Medan Magnet Superkonduktor?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Pada Pemisah Partikel Siklotron?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Berbentuk Paket Gelombang?", "id": "Arus Soliton." },
  { "en": "Tegangan Yang Menjaga Bentuk Pulsa Soliton?", "id": "Tegangan Non-Linear." },
  { "en": "Arus Yang Dihasilkan Oleh Perbedaan Konsentrasi Ion?", "id": "Arus Difusi." },
  { "en": "Tegangan Yang Terbentuk Di Antara Membran Sel?", "id": "Tegangan Membran." },
  { "en": "Arus Yang Disebabkan Oleh Gerakan Medan Listrik?", "id": "Arus Geser (Displacement Current)." },
  { "en": "Tegangan Yang Menghasilkan Arus Geser?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Dalam Terapi Iontophoresis?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Mendorong Ion Obat Ke Kulit?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Elektroda pH Meter?", "id": "Arus Ionik Sangat Kecil." },
  { "en": "Tegangan Yang Dihasilkan Berdasarkan Konsentrasi Ion H+?", "id": "Tegangan Potensiometrik." },
  { "en": "Arus Yang Mengalir Saat Kapasitor Dikosongkan?", "id": "Arus Searah Tidak Konstan." },
  { "en": "Tegangan Pada Kapasitor Yang Dikosongkan?", "id": "Menurun Secara Eksponensial." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Jarum Galvanometer?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diukur Oleh Galvanometer Sensitif?", "id": "Tegangan Searah Sangat Kecil." },
  { "en": "Arus Yang Dihasilkan Oleh Gerakan Cairan Konduktif?", "id": "Arus Streaming." },
  { "en": "Tegangan Yang Terbentuk Akibat Aliran Fluida?", "id": "Potensial Streaming." },
  { "en": "Arus Yang Terkait Dengan Emisi Elektron Dari Logam Panas?", "id": "Arus Termionik." },
  { "en": "Tegangan Yang Diperlukan Untuk Menarik Elektron Termionik?", "id": "Tegangan Anoda." },
  { "en": "Arus Yang Mengalir Dalam Dioda Terowongan (Tunnel Diode)?", "id": "Arus Terowongan Kuantum." },
  { "en": "Tegangan Yang Menyebabkan Efek Terowongan Kuantum?", "id": "Tegangan Bias Sangat Rendah." },
  { "en": "Arus Yang Mengalir Pada Sambungan Josephson?", "id": "Arus Superkonduktor Josephson." },
  { "en": "Tegangan Yang Muncul Pada Sambungan Josephson?", "id": "Tegangan AC Josephson." },
  { "en": "Arus Yang Digunakan Dalam Pemindai Tomografi Terkomputasi (CT Scan)?", "id": "Arus Tabung Sinar-X." },
  { "en": "Tegangan Tinggi Untuk Tabung Sinar-X Pada CT Scan?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Peltier?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Pendinginan Atau Pemanasan Peltier?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Kawat Pemanas Setrika?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diberikan Pada Elemen Pemanas Setrika?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Dalam Proses Etsa Kimia?", "id": "Tidak Menggunakan Arus Listrik." },
  { "en": "Tegangan Yang Digunakan Untuk Elektrokimia Etsa?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Saat Pengujian Hipot (High Potential)?", "id": "Arus Bocor Isolasi." },
  { "en": "Tegangan Tinggi Yang Diterapkan Saat Pengujian Hipot?", "id": "Tegangan Searah Atau Bolak-Balik." },
  { "en": "Arus Yang Mengalir Dalam Detektor Geiger-Muller?", "id": "Arus Pulsa Ionisasi." },
  { "en": "Tegangan Tinggi Yang Diterapkan Pada Tabung Geiger?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Mengalir Pada Elektromagnet?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diberikan Ke Kumparan Elektromagnet?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Mikrofon Pita (Ribbon Microphone)?", "id": "Arus Bolak-Balik Sangat Kecil." },
  { "en": "Tegangan Yang Diinduksi Pada Pita Konduktif Mikrofon?", "id": "Tegangan Bolak-Balik Sangat Kecil." },
  { "en": "Arus Yang Dihasilkan Oleh Turbin Gas?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Keluaran Dari Pembangkit Listrik Tenaga Gas?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Menjalankan Pompa Air?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dibutuhkan Oleh Motor Pompa Air?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Dalam Sistem Proteksi Katodik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Untuk Mencegah Korosi?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Dari Efek Wiegand?", "id": "Arus Pulsa Singkat." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sensor Wiegand?", "id": "Tegangan Pulsa." },
  { "en": "Arus Yang Digunakan Pada Sistem Sonar?", "id": "Arus Pulsa Frekuensi Tinggi." },
  { "en": "Tegangan Yang Diberikan Ke Transduser Sonar?", "id": "Tegangan Pulsa Frekuensi Tinggi." },
  { "en": "Arus Yang Mengalir Saat Terjadi Efek Avalans?", "id": "Arus Avalans (Avalanche)." },
  { "en": "Tegangan Yang Memicu Efek Avalans Pada Semikonduktor?", "id": "Tegangan Tembus Avalans." },
  { "en": "Arus Yang Dihasilkan Dari Pembangkit Listrik Tenaga Panas Bumi?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Jaringan Dari Pembangkit Listrik Panas Bumi?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Kabel Koaksial?", "id": "Arus Frekuensi Radio (RF)." },
  { "en": "Tegangan Antara Konduktor Dalam Dan Luar Kabel Koaksial?", "id": "Tegangan Frekuensi Radio (RF)." },
  { "en": "Arus Yang Dihasilkan Oleh Sensor Efek Hall?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Keluaran Sensor Efek Hall?", "id": "Tegangan Hall." },
  { "en": "Arus Yang Digunakan Dalam Pengeras Suara (Loudspeaker)?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Sinyal Audio Yang Diberikan Ke Speaker?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Pemanasan Induksi?", "id": "Arus Bolak-Balik Frekuensi Tinggi." },
  { "en": "Tegangan Yang Menghasilkan Medan Magnet Untuk Pemanasan Induksi?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Mengalir Pada Detektor Loop Kendaraan?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Perubahan Induktansi Loop?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Motor Sinkron?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diberikan Pada Stator Motor Sinkron?", "id": "Tegangan Bolak-Balik Tiga Fasa." },
  { "en": "Arus Yang Diberikan Pada Rotor Motor Sinkron?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Digunakan Untuk Eksitasi Rotor?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Sistem Distribusi Listrik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Standar Jaringan Distribusi Tegangan Rendah?", "id": "220/380 Volt AC." },
  { "en": "Arus Yang Mengalir Pada Lampu Lalu Lintas LED?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Disediakan Untuk Lampu Lalu Lintas?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Pemacu Jantung?", "id": "Arus Pulsa Searah." },
  { "en": "Tegangan Yang Dihasilkan Oleh Baterai Pemacu Jantung?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Sistem Uninterruptible Power Supply (UPS)?", "id": "Arus Searah Dan Bolak-Balik." },
  { "en": "Tegangan Baterai Internal Pada UPS?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan Keluaran Normal Dari UPS?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Pengujian Non-Destructive (NDT) Arus Eddy?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diinduksi Oleh Cacat Material Dalam NDT?", "id": "Perubahan Tegangan AC." },
  { "en": "Arus Yang Digunakan Dalam Proses Anodisasi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Untuk Membentuk Lapisan Oksida?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Magnetometer Fluxgate?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Keluaran Dari Sensor Magnetometer Fluxgate?", "id": "Tegangan Harmonik Kedua." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Aktuator Piezoelektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Tinggi Yang Diterapkan Pada Aktuator Piezoelektrik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Strain Gauge?", "id": "Perubahan Arus Sangat Kecil." },
  { "en": "Tegangan Eksitasi Yang Diberikan Pada Strain Gauge?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Sel Bahan Bakar Oksida Padat?", "id": "Arus Ion Oksigen." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sel Bahan Bakar Oksida Padat?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Sistem Pemosisian Global (GPS)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Operasi Untuk Penerima Sinyal GPS?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Elemen Pemanas Kulkas (Defrost)?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Menyalakan Pemanas Defrost Kulkas?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Motor Kompresor Kulkas?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Disediakan Untuk Kompresor Kulkas?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Membuka Kunci Pintu Elektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diberikan Ke Solenoida Kunci Pintu?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Light Dependent Resistor (LDR)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diukur Pada Rangkaian LDR?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Dari Efek Elektrokinetik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Muncul Dari Gerakan Relatif Cairan Dan Padatan?", "id": "Potensial Zeta." },
  { "en": "Arus Yang Mengalir Dalam Larutan Elektrolit?", "id": "Arus Ionik." },
  { "en": "Tegangan Yang Menyebabkan Migrasi Ion?", "id": "Tegangan Elektrolisis." },
  { "en": "Arus Yang Dihasilkan Dari Gerakan Gelombang Otak?", "id": "Arus Biopotensial." },
  { "en": "Tegangan Yang Diukur Dalam Elektroensefalogram (EEG)?", "id": "Tegangan Biopotensial." },
  { "en": "Arus Sinyal Standar Dalam Otomasi Industri?", "id": "Arus Loop 4-20mA." },
  { "en": "Tegangan Yang Sesuai Dengan Arus Loop 4-20mA?", "id": "Tegangan Searah (1-5V)." },
  { "en": "Arus Yang Masih Mengalir Saat Saklar Terbuka Penuh?", "id": "Arus Bocor (Leakage Current)." },
  { "en": "Tegangan Yang Muncul Pada Kontak Saklar Terbuka?", "id": "Tegangan Pemulihan (Recovery Voltage)." },
  { "en": "Arus Yang Mengalir Dalam Dioda Terbalik (Reverse-Biased)?", "id": "Arus Saturasi Terbalik." },
  { "en": "Tegangan Yang Menyebabkan Saturasi Pada Transistor?", "id": "Tegangan Saturasi." },
  { "en": "Arus Yang Digunakan Dalam Terapi Stimulasi Saraf Listrik Transkutan (TENS)?", "id": "Arus Pulsa Bifasik." },
  { "en": "Tegangan Yang Digunakan Dalam Unit TENS?", "id": "Tegangan Pulsa Terkendali." },
  { "en": "Arus Yang Mengalir Antara Dua Generator Paralel?", "id": "Arus Sirkulasi (Circulating Current)." },
  { "en": "Tegangan Yang Harus Disamakan Sebelum Paralel Generator?", "id": "Tegangan Fasa Dan Urutan Fasa." },
  { "en": "Arus Yang Mengalir Ke Pentanahan Selama Gangguan Fasa-Tanah?", "id": "Arus Gangguan Tanah." },
  { "en": "Tegangan Pada Titik Netral Yang Tidak Ditanahkan?", "id": "Tegangan Mengambang (Floating Voltage)." },
  { "en": "Arus Komponen Urutan Nol Dalam Sistem Tiga Fasa?", "id": "Arus Urutan Nol." },
  { "en": "Tegangan Komponen Urutan Positif Dalam Sistem Tiga Fasa?", "id": "Tegangan Urutan Positif." },
  { "en": "Arus Komponen Urutan Negatif Dalam Sistem Tiga Fasa?", "id": "Arus Urutan Negatif." },
  { "en": "Tegangan Yang Merepresentasikan Level Hitam Dalam Sinyal Video?", "id": "Tegangan Blanking Level." },
  { "en": "Tegangan Pulsa Untuk Sinkronisasi Horizontal Sinyal Video?", "id": "Tegangan Pulsa Sinkronisasi Horizontal." },
  { "en": "Arus Yang Dibutuhkan Oleh Beban Semu (Dummy Load)?", "id": "Arus Uji." },
  { "en": "Tegangan Yang Diukur Pada Beban Semu?", "id": "Tegangan Uji." },
  { "en": "Arus Yang Mengalir Tanpa Adanya Beban Nyata?", "id": "Arus Beban Hantu (Phantom Load)." },
  { "en": "Tegangan Jatuh Yang Disebabkan Oleh Alat Ukur?", "id": "Tegangan Beban (Burden Voltage)." },
  { "en": "Arus Yang Ditarik Oleh Alat Ukur Dari Rangkaian?", "id": "Arus Beban (Burden Current)." },
  { "en": "Tegangan Yang Digunakan Untuk Menggerakkan Cermin Galvanometer?", "id": "Tegangan Searah Terkendali." },
  { "en": "Arus Yang Dihasilkan Oleh Tabung Foto Pengganda?", "id": "Arus Searah Sangat Kecil." },
  { "en": "Tegangan Tinggi Berjenjang Pada Tabung Foto Pengganda?", "id": "Tegangan Dynode." },
  { "en": "Arus Yang Digunakan Dalam Sistem Elektrokemiluminesens?", "id": "Arus Pemicu Reaksi." },
  { "en": "Tegangan Yang Diterapkan Untuk Memulai Emisi Cahaya?", "id": "Tegangan Elektrokemiluminesens." },
  { "en": "Arus Yang Mengalir Akibat Radiasi Latar Belakang?", "id": "Arus Gelap (Dark Current)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sensor Getaran?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Oleh Akselerometer Piezoelektrik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Mikrofon Laser?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Menjalankan Dioda Laser?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Di Atas Ambang Untuk Operasi Laser?", "id": "Tegangan Operasi Laser." },
  { "en": "Arus Yang Mengalir Dalam Reaktor Fusi Nuklir (Tokamak)?", "id": "Arus Plasma Sangat Besar." },
  { "en": "Tegangan Yang Menginduksi Arus Plasma Dalam Tokamak?", "id": "Tegangan Loop." },
  { "en": "Arus Yang Digunakan Untuk Pemanasan Ohmik Plasma?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Nernst?", "id": "Tegangan Nernst." },
  { "en": "Arus Yang Timbul Akibat Gradien Suhu Dan Medan Magnet?", "id": "Arus Nernst." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Ettingshausen?", "id": "Tegangan Ettingshausen." },
  { "en": "Arus Yang Mengalir Melalui Bahan Termoelektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Magnetooptik Kerr?", "id": "Perubahan Tegangan Optik." },
  { "en": "Arus Yang Digunakan Untuk Menghasilkan Medan Magnet Kuat?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diperlukan Untuk Magnet Resistif?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Inframerah?", "id": "Arus Searah Sangat Kecil." },
  { "en": "Tegangan Bias Untuk Detektor Fotokonduktif?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Kawat Memori Bentuk (Shape Memory Alloy)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Perubahan Fase Pada Kawat Memori?", "id": "Tegangan Pemanasan." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Katup Proporsional?", "id": "Arus Searah Terkendali." },
  { "en": "Tegangan Yang Diberikan Pada Kumparan Katup Proporsional?", "id": "Tegangan Searah Terkendali." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Fotoelektrokimia?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Dari Pemecahan Air Dengan Cahaya?", "id": "Tegangan Fotoelektrokimia." },
  { "en": "Arus Yang Digunakan Dalam Terapi Elektrokonvulsif (ECT)?", "id": "Arus Pulsa Singkat." },
  { "en": "Tegangan Yang Diterapkan Pada Kepala Selama ECT?", "id": "Tegangan Tinggi Terkendali." },
  { "en": "Arus Yang Mengalir Pada Ground Fault Circuit Interrupter (GFCI)?", "id": "Arus Diferensial." },
  { "en": "Tegangan Yang Diukur Oleh GFCI?", "id": "Tidak Mengukur Tegangan." },
  { "en": "Arus Yang Digunakan Untuk Pemurnian Logam Secara Elektrolitik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Dalam Proses Electrorefining?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Proses Electrowinning?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator Homopolar?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Sangat Tinggi Yang Dihasilkan Generator Homopolar?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Generator Kompresi Fluks?", "id": "Tegangan Pulsa Sangat Tinggi." },
  { "en": "Arus Pulsa Sangat Besar Yang Dihasilkan Generator Kompresi Fluks?", "id": "Arus Pulsa." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Giroskop?", "id": "Arus Bolak-Balik Tiga Fasa." },
  { "en": "Tegangan Yang Dibutuhkan Oleh Motor Giroskop?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Sel Otak (Neuron)?", "id": "Arus Ionik." },
  { "en": "Tegangan Pulsa Yang Dihasilkan Oleh Neuron?", "id": "Potensial Aksi." },
  { "en": "Arus Yang Mengalir Melalui Sinapsis Kimia?", "id": "Tidak Ada Arus Langsung." },
  { "en": "Tegangan Yang Berubah Pada Membran Pascasinaptik?", "id": "Potensial Pascasinaptik." },
  { "en": "Arus Yang Mengalir Melalui Sinapsis Listrik (Gap Junction)?", "id": "Arus Ionik Langsung." },
  { "en": "Tegangan Yang Dihasilkan Oleh Otot Jantung?", "id": "Potensial Aksi Jantung." },
  { "en": "Arus Yang Diukur Dalam Elektrokardiogram (ECG)?", "id": "Arus Permukaan Tubuh." },
  { "en": "Tegangan Yang Diukur Antara Elektroda ECG?", "id": "Tegangan Diferensial." },
  { "en": "Arus Yang Dihasilkan Oleh Gerakan Otot?", "id": "Arus Biopotensial." },
  { "en": "Tegangan Yang Diukur Dalam Elektromiografi (EMG)?", "id": "Tegangan Aksi Otot." },
  { "en": "Arus Yang Dihasilkan Oleh Retina Mata?", "id": "Arus Biopotensial." },
  { "en": "Tegangan Yang Diukur Dalam Elektroretinogram (ERG)?", "id": "Tegangan Potensial Retina." },
  { "en": "Arus Yang Digunakan Dalam Cochlear Implant?", "id": "Arus Pulsa Terkendali." },
  { "en": "Tegangan Yang Merangsang Saraf Pendengaran?", "id": "Tegangan Pulsa." },
  { "en": "Arus Yang Digunakan Dalam Stimulasi Otak Dalam (DBS)?", "id": "Arus Pulsa Searah." },
  { "en": "Tegangan Yang Diterapkan Pada Elektroda DBS?", "id": "Tegangan Pulsa Terkendali." },
  { "en": "Arus Yang Dihasilkan Oleh Listrik Atmosfer?", "id": "Arus Udara-Bumi." },
  { "en": "Tegangan Antara Ionosfer Dan Permukaan Bumi?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Timbul Akibat Efek Triboelektrik?", "id": "Arus Statis." },
  { "en": "Tegangan Yang Dihasilkan Dari Gesekan Dua Material?", "id": "Tegangan Triboelektrik." },
  { "en": "Arus Yang Mengalir Dalam Magnetometer SQUID?", "id": "Arus Superkonduktor." },
  { "en": "Tegangan Yang Dihasilkan Oleh SQUID?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Untuk Mengoperasikan Lampu Busur Karbon?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menjaga Busur Api Pada Lampu Karbon?", "id": "Tegangan Busur Api." },
  { "en": "Arus Yang Mengalir Pada Elemen Pemanas Kompor Listrik?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Standar Untuk Kompor Listrik?", "id": "Tegangan Bolak-Balik 220V." },
  { "en": "Arus Yang Digunakan Dalam Sistem Pengecatan Elektrostatis?", "id": "Arus Searah Sangat Kecil." },
  { "en": "Tegangan Tinggi Yang Memberi Muatan Pada Cat?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Mengalir Pada Precipitator Elektrostatis?", "id": "Arus Korona." },
  { "en": "Tegangan Tinggi Untuk Mengionisasi Partikel Debu?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Dari Efek Barkhausen?", "id": "Arus Pulsa Singkat." },
  { "en": "Tegangan Yang Diinduksi Oleh Perubahan Domain Magnetik?", "id": "Tegangan Pulsa Barkhausen." },
  { "en": "Tegangan Uji Standar Yang Menyerupai Petir?", "id": "Tegangan Impuls Petir." },
  { "en": "Arus Yang Mengalir Saat Uji Impuls Petir?", "id": "Arus Impuls Petir." },
  { "en": "Tegangan Lebih Yang Dihasilkan Oleh Operasi Saklar?", "id": "Tegangan Surja Hubung (Switching Surge)." },
  { "en": "Arus Pelepasan Sebagian Pada Isolasi Tegangan Tinggi?", "id": "Arus Korona." },
  { "en": "Tegangan Awal Terjadinya Pelepasan Korona?", "id": "Tegangan Kritis Korona." },
  { "en": "Arus Yang Dihasilkan Oleh Material Piroelektrik?", "id": "Arus Piroelektrik." },
  { "en": "Tegangan Yang Muncul Akibat Perubahan Suhu Material Piroelektrik?", "id": "Tegangan Piroelektrik." },
  { "en": "Arus Yang Mengalir Saat Polarisasi Material Feroelektrik Dibalik?", "id": "Arus Switching Feroelektrik." },
  { "en": "Tegangan Yang Diperlukan Untuk Membalik Polarisasi Feroelektrik?", "id": "Tegangan Koersif." },
  { "en": "Arus Yang Diukur Dari Gerakan Mata?", "id": "Arus Biopotensial." },
  { "en": "Tegangan Yang Dihasilkan Oleh Gerakan Bola Mata?", "id": "Tegangan Elektrookulogram (EOG)." },
  { "en": "Tegangan Pulsa Persegi Untuk Sinkronisasi Rangkaian Digital?", "id": "Tegangan Sinyal Jam (Clock)." },
  { "en": "Arus Yang Ditarik Oleh Gerbang Logika Saat Berubah Keadaan?", "id": "Arus Switching Dinamis." },
  { "en": "Tegangan Rata-Rata Yang Terdapat Pada Pasangan Jalur Sinyal?", "id": "Tegangan Moda Bersama (Common-Mode)." },
  { "en": "Arus Yang Mengalir Searah Pada Pasangan Jalur Sinyal?", "id": "Arus Moda Bersama (Common-Mode)." },
  { "en": "Tegangan Perbedaan Antara Dua Jalur Sinyal?", "id": "Tegangan Diferensial (Differential)." },
  { "en": "Arus Yang Mengalir Berlawanan Arah Pada Pasangan Jalur Sinyal?", "id": "Arus Diferensial (Differential)." },
  { "en": "Arus Yang Terus Mengalir Pada Beban Induktif Saat Saklar Mati?", "id": "Arus Roda Gila (Freewheeling)." },
  { "en": "Tegangan Yang Dijepit Oleh Dioda Roda Gila?", "id": "Tegangan Maju Dioda." },
  { "en": "Arus Yang Mengalir Pada Induktor Dalam Konverter Buck-Boost?", "id": "Arus Induktor." },
  { "en": "Tegangan Yang Muncul Akibat Efek Thomson?", "id": "Tegangan Thomson." },
  { "en": "Arus Yang Dibutuhkan Untuk Melihat Efek Thomson?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Potensial Kimia Dalam Larutan Elektrolit?", "id": "Potensial Elektrokimia." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Konsentrasi?", "id": "Arus Difusi Ionik." },
  { "en": "Tegangan Antara Elektroda Dan Elektrolit?", "id": "Potensial Setengah Sel." },
  { "en": "Arus Pertukaran Saat Keseimbangan Elektrokimia?", "id": "Arus Pertukaran (Exchange Current)." },
  { "en": "Tegangan Lebih Yang Diperlukan Untuk Mendorong Reaksi Elektrolisis?", "id": "Tegangan Lebih (Overpotential)." },
  { "en": "Arus Yang Digunakan Untuk Mengukur Impedansi Biologis?", "id": "Arus Bolak-Balik Frekuensi Rendah." },
  { "en": "Tegangan Yang Diterapkan Dalam Analisis Impedansi Bioelektrik?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Magnetometer Torsi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Magnetoelastik?", "id": "Perubahan Tegangan Akibat Regangan." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Fotomagnetoelektrik?", "id": "Arus Fotomagnetoelektrik." },
  { "en": "Tegangan Yang Muncul Akibat Cahaya Dan Medan Magnet?", "id": "Tegangan Fotomagnetoelektrik." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Bolometer?", "id": "Perubahan Arus Akibat Suhu." },
  { "en": "Tegangan Bias Yang Diberikan Pada Bolometer?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Termistor?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Jatuh Yang Berubah Sesuai Suhu Pada Termistor?", "id": "Tegangan Termistor." },
  { "en": "Arus Yang Digunakan Dalam Motor Reluktansi?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diberikan Pada Stator Motor Reluktansi?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Kumparan Pembelok Tabung Sinar Katoda?", "id": "Arus Gigi Gergaji." },
  { "en": "Tegangan Yang Diterapkan Pada Kumparan Pembelok?", "id": "Tegangan Gigi Gergaji." },
  { "en": "Arus Yang Digunakan Untuk Menghapus Memori Magnetik?", "id": "Arus Degaussing." },
  { "en": "Tegangan Yang Menghasilkan Medan Magnet Bolak-Balik Untuk Degaussing?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Pockels?", "id": "Tidak Menghasilkan Arus." },
  { "en": "Tegangan Yang Mengubah Indeks Bias Material Pockels?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Sel Kerr?", "id": "Arus Bocor Dielektrik." },
  { "en": "Tegangan Yang Mengubah Polarisasi Cahaya Dalam Sel Kerr?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Oleh Sensor Proksimitas Induktif?", "id": "Arus Eddy." },
  { "en": "Tegangan Osilator Yang Dipengaruhi Oleh Target Logam?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Oleh Sensor Proksimitas Kapasitif?", "id": "Arus Bolak-Balik Frekuensi Tinggi." },
  { "en": "Tegangan Yang Berubah Akibat Perubahan Kapasitansi?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Dioda Gunn?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Osilasi Gunn?", "id": "Tegangan Ambang Gunn." },
  { "en": "Arus Yang Mengalir Pada Dioda IMPATT?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Mundur Tinggi Pada Dioda IMPATT?", "id": "Tegangan Tembus Avalans." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Akustoelektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Muncul Akibat Gelombang Akustik Permukaan?", "id": "Tegangan Akustoelektrik." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Transduser Ultrasonik?", "id": "Arus Bolak-Balik Frekuensi Tinggi." },
  { "en": "Tegangan Yang Diberikan Pada Kristal Piezoelektrik Ultrasonik?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Dihasilkan Oleh Hidrofon?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Gelombang Suara Bawah Air?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Saat Terjadi Efek Zener?", "id": "Arus Zener." },
  { "en": "Tegangan Mundur Yang Menyebabkan Tembus Zener?", "id": "Tegangan Zener." },
  { "en": "Arus Penahan (Holding Current) Pada Thyristor?", "id": "Arus Searah Minimum." },
  { "en": "Tegangan Yang Diblokir Thyristor Saat Keadaan Mati?", "id": "Tegangan Blokir Maju." },
  { "en": "Arus Pemicu (Latching Current) Pada Thyristor?", "id": "Arus Searah Untuk Mengunci." },
  { "en": "Tegangan Yang Dihasilkan Dari Efek Spin Hall?", "id": "Tegangan Spin Hall." },
  { "en": "Arus Elektron Dengan Spin Terpolarisasi?", "id": "Arus Spin." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Fotovoltaik Lateral?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Antara Kontak Pada Sel Fotovoltaik Lateral?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Dember?", "id": "Tegangan Dember." },
  { "en": "Arus Yang Timbul Akibat Difusi Pembawa Muatan?", "id": "Arus Difusi." },
  { "en": "Tegangan Yang Dihasilkan Oleh Gradien Konsentrasi?", "id": "Potensial Difusi." },
  { "en": "Arus Yang Mengalir Akibat Gradien Medan Listrik?", "id": "Arus Hanyut (Drift Current)." },
  { "en": "Tegangan Yang Menyebabkan Gerakan Pembawa Muatan?", "id": "Tegangan Hanyut (Drift Voltage)." },
  { "en": "Arus Yang Dihasilkan Dalam Proses Oksidasi Anodik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Untuk Oksidasi Anodik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Pembersih Ultrasonik?", "id": "Arus Bolak-Balik Frekuensi Tinggi." },
  { "en": "Tegangan Yang Menggerakkan Transduser Pembersih Ultrasonik?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Mengalir Pada Elemen Pendingin Termoelektrik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Pada Modul Peltier?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Pompa Ion?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Tinggi Untuk Mengionisasi Gas Dalam Pompa Ion?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Oleh Anemometer Kawat Panas?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dipertahankan Konstan Pada Kawat Panas Anemometer?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Pemotong Kawat Panas?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Rendah Yang Diberikan Pada Kawat Pemotong?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Bahan Bakar Metanol Langsung?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Keluaran Dari Sel Bahan Bakar Metanol?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Untuk Memisahkan Isotop?", "id": "Arus Ionik." },
  { "en": "Tegangan Yang Digunakan Dalam Spektrometer Massa?", "id": "Tegangan Searah Dan Bolak-Balik." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Kawat Bergetar?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diinduksi Oleh Getaran Kawat Dalam Medan Magnet?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Dalam Bel Listrik Sederhana?", "id": "Arus Searah Terputus-putus." },
  { "en": "Tegangan Yang Diberikan Pada Kumparan Bel Listrik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Mata Listrik (Phototube)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Anoda-Katoda Pada Mata Listrik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Melalui Transistor Elektron Tunggal?", "id": "Arus Elektron Tunggal." },
  { "en": "Tegangan Yang Mengontrol Aliran Elektron Tunggal?", "id": "Tegangan Gerbang (Gate Voltage)." },
  { "en": "Arus Yang Dibatasi Oleh Muatan Ruang Dalam Dielektrik?", "id": "Arus Terbatas Muatan Ruang." },
  { "en": "Tegangan Yang Menyebabkan Injeksi Pembawa Muatan?", "id": "Tegangan Injeksi." },
  { "en": "Arus Yang Dibawa Oleh Getaran Kisi Kristal (Fonon)?", "id": "Arus Seret Fonon." },
  { "en": "Tegangan Yang Timbul Dari Interaksi Elektron-Fonon?", "id": "Tegangan Seret Fonon." },
  { "en": "Arus Yang Digunakan Untuk Menyeimbangkan Jembatan Wheatstone?", "id": "Arus Nol (Null Current)." },
  { "en": "Tegangan Yang Berlawanan Untuk Mengukur Sumber Tidak Dikenal?", "id": "Tegangan Lawan (Bucking Voltage)." },
  { "en": "Arus Yang Dikumpulkan Oleh Probe Dalam Plasma?", "id": "Arus Probe Langmuir." },
  { "en": "Tegangan Saat Arus Ion Dan Elektron Ke Probe Seimbang?", "id": "Potensial Mengambang (Floating)." },
  { "en": "Tegangan Yang Timbul Pada Batas Dua Cairan Elektrolit?", "id": "Potensial Sambungan Cair." },
  { "en": "Tegangan Keseimbangan Saat Laju Korosi Terjadi?", "id": "Potensial Korosi." },
  { "en": "Arus Yang Mengalir Pada Logam Yang Sedang Berkorosi?", "id": "Arus Korosi." },
  { "en": "Tegangan Yang Menggambarkan Keadaan Resistansi Memristor?", "id": "Tegangan Memristor." },
  { "en": "Arus Yang Mengubah Resistansi Internal Memristor?", "id": "Arus Pemrograman." },
  { "en": "Arus Yang Timbul Akibat Efek Fotodielektrik?", "id": "Perubahan Arus Kapasitif." },
  { "en": "Tegangan Yang Menyebabkan Perubahan Kapasitansi Akibat Cahaya?", "id": "Tegangan Fotodielektrik." },
  { "en": "Arus Yang Diinduksi Dalam Loop Oleh Perubahan Arus Di Dekatnya?", "id": "Arus Induksi Timbal Balik." },
  { "en": "Tegangan Yang Diinduksi Pada Kumparan Sekunder?", "id": "Tegangan Induksi Timbal Balik." },
  { "en": "Arus Yang Melawan Perubahan Dirinya Sendiri Dalam Sebuah Kumparan?", "id": "Arus Induksi Diri." },
  { "en": "Tegangan Yang Diinduksi Pada Kumparan Akibat Perubahan Arusnya Sendiri?", "id": "Tegangan Induksi Diri." },
  { "en": "Arus Yang Terkait Dengan Momen Dipol Listrik Molekul?", "id": "Arus Polarisasi." },
  { "en": "Tegangan Yang Menyebabkan Penjajaran Momen Dipol Listrik?", "id": "Tegangan Polarisasi." },
  { "en": "Arus Yang Terkait Dengan Momen Dipol Magnetik Atom?", "id": "Arus Magnetisasi (Amperian)." },
  { "en": "Tegangan Yang Menyebabkan Penjajaran Momen Dipol Magnetik?", "id": "Tidak Ada Tegangan Langsung." },
  { "en": "Arus Yang Dihasilkan Dari Efek Elektrostriksi?", "id": "Arus Piezoelektrik Sekunder." },
  { "en": "Tegangan Yang Menyebabkan Deformasi Material Elektrostriktif?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Saat Terjadi Efek Magnetokalori?", "id": "Tidak Ada Arus Listrik." },
  { "en": "Tegangan Yang Dihasilkan Oleh Efek Magnetokalori?", "id": "Tidak Ada Tegangan Listrik." },
  { "en": "Arus Yang Mengalir Akibat Efek Elektrokalori?", "id": "Arus Polarisasi." },
  { "en": "Tegangan Yang Menyebabkan Perubahan Suhu Pada Material Elektrokalori?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Dioda Schottky?", "id": "Arus Emisi Termionik." },
  { "en": "Tegangan Jatuh Yang Lebih Rendah Pada Dioda Schottky?", "id": "Tegangan Maju Schottky." },
  { "en": "Arus Pada Daerah Resistansi Negatif Dioda Terowongan?", "id": "Arus Lembah (Valley Current)." },
  { "en": "Tegangan Saat Arus Dioda Terowongan Mencapai Minimum?", "id": "Tegangan Lembah (Valley Voltage)." },
  { "en": "Arus Puncak Sebelum Memasuki Daerah Resistansi Negatif?", "id": "Arus Puncak (Peak Current)." },
  { "en": "Tegangan Saat Arus Dioda Terowongan Mencapai Maksimum?", "id": "Tegangan Puncak (Peak Voltage)." },
  { "en": "Arus Yang Mengalir Dalam Sel Konduktivitas?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Diterapkan Untuk Mengukur Konduktivitas Elektrolit?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Digunakan Dalam Voltametri Siklik?", "id": "Arus Searah Terprogram." },
  { "en": "Tegangan Yang Berbentuk Segitiga Dalam Voltametri Siklik?", "id": "Tegangan Sapuan (Sweep Voltage)." },
  { "en": "Arus Yang Diukur Saat Potensial Konstan Dalam Kronoamperometri?", "id": "Arus Cottrell." },
  { "en": "Tegangan Lonjakan Tiba-Tiba Yang Diterapkan Dalam Kronoamperometri?", "id": "Tegangan Langkah (Step Voltage)." },
  { "en": "Arus Yang Dihasilkan Oleh Elektroda Enzimatik?", "id": "Arus Biokatalitik." },
  { "en": "Tegangan Yang Diukur Pada Biosensor Potensiometrik?", "id": "Tegangan Biopotensial." },
  { "en": "Arus Yang Mengalir Saat Terjadi Rekombinasi Elektron-Lubang?", "id": "Arus Rekombinasi." },
  { "en": "Tegangan Yang Dibutuhkan Untuk Mengatasi Celah Pita Energi?", "id": "Tegangan Celah Pita (Bandgap)." },
  { "en": "Arus Yang Timbul Akibat Pembangkitan Termal Pembawa Muatan?", "id": "Arus Generasi Termal." },
  { "en": "Tegangan Yang Timbul Di Sepanjang Bahan Dengan Gradien Suhu?", "id": "Tegangan Seebeck." },
  { "en": "Arus Yang Disebabkan Oleh Gerakan Ion Dalam Medan Listrik?", "id": "Arus Migrasi." },
  { "en": "Tegangan Yang Mendorong Pergerakan Ion Dalam Elektrolit?", "id": "Tegangan Migrasi." },
  { "en": "Arus Yang Mengalir Pada Antarmuka Semikonduktor-Elektrolit?", "id": "Arus Fotoelektrokimia." },
  { "en": "Tegangan Pada Semikonduktor Yang Tercelup Dalam Elektrolit?", "id": "Potensial Pita Datar." },
  { "en": "Arus Yang Diukur Oleh Ujung Pemindai Mikroskop Terowongan?", "id": "Arus Terowongan (Tunneling Current)." },
  { "en": "Tegangan Bias Antara Ujung Dan Sampel Dalam STM?", "id": "Tegangan Bias STM." },
  { "en": "Arus Yang Dihasilkan Oleh Gaya Atom Dalam Mikroskop Gaya Atom?", "id": "Tidak Ada Arus Langsung." },
  { "en": "Tegangan Yang Diterapkan Pada Piezoelektrik Pemindai AFM?", "id": "Tegangan Pemindaian." },
  { "en": "Arus Yang Mengalir Dalam Reaksi Redoks?", "id": "Arus Faraday." },
  { "en": "Arus Yang Mengisi Lapis Ganda Listrik?", "id": "Arus Kapasitif Non-Faraday." },
  { "en": "Tegangan Saat Arus Faraday Bersih Adalah Nol?", "id": "Potensial Keseimbangan." },
  { "en": "Arus Batas Yang Ditentukan Oleh Laju Difusi?", "id": "Arus Batas Difusi." },
  { "en": "Tegangan Yang Digunakan Dalam Kromatografi Elektrokinetik?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Menggerakkan Aliran Elektroosmotik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Gerakan Cairan Dalam Kapiler?", "id": "Potensial Zeta." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Partikel Dalam Dielektroforesis?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Yang Menciptakan Medan Listrik Non-Seragam?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Dihasilkan Dari Efek Optogalvanik?", "id": "Perubahan Arus Akibat Laser." },
  { "en": "Tegangan Yang Berubah Dalam Plasma Saat Dikenai Laser?", "id": "Tegangan Optogalvanik." },
  { "en": "Arus Yang Mengalir Pada Dioda Varaktor?", "id": "Arus Bocor Terbalik." },
  { "en": "Tegangan Mundur Yang Mengatur Kapasitansi Varaktor?", "id": "Tegangan Penalaan (Tuning)." },
  { "en": "Arus Yang Mengalir Dalam Kristal Cair?", "id": "Arus Ionik." },
  { "en": "Tegangan Yang Mengatur Orientasi Molekul Kristal Cair?", "id": "Tegangan Ambang Batas." },
  { "en": "Arus Yang Digunakan Dalam Tampilan Elektrokromik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Mengubah Warna Material Elektrokromik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sensor Kelembaban Resistif?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diukur Pada Pembagi Tegangan Sensor Kelembaban?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sensor Gas Semikonduktor?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Pemanas Pada Sensor Gas Semikonduktor?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Elektroda Referensi?", "id": "Arus Sangat Kecil (Idealnya Nol)." },
  { "en": "Tegangan Stabil Yang Dihasilkan Elektroda Referensi?", "id": "Potensial Referensi." },
  { "en": "Arus Yang Digunakan Dalam Proses Elektrokoagulasi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diterapkan Untuk Mengolah Air Limbah?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Timbul Akibat Efek Wien?", "id": "Peningkatan Arus Konduktivitas." },
  { "en": "Tegangan Medan Listrik Kuat Yang Menyebabkan Efek Wien?", "id": "Tegangan Tinggi." },
  { "en": "Arus Yang Dihasilkan Dari Efek Elektro-Optik?", "id": "Tidak Menghasilkan Arus." },
  { "en": "Tegangan Yang Mengubah Sifat Optik Suatu Material?", "id": "Tegangan Elektro-Optik." },
  { "en": "Arus Yang Mengalir Pada Sel Surya Pewarna Tersensitisasi?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Sirkuit Terbuka Pada Sel Surya Pewarna?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Sel Surya Perovskite?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Tinggi Yang Dihasilkan Sel Surya Perovskite?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Generator Betavoltaik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Baterai Nuklir Betavoltaik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Akibat Tumbukan Ion?", "id": "Arus Tumbukan Ion." },
  { "en": "Tegangan Yang Diperlukan Untuk Mempercepat Ion?", "id": "Tegangan Pemercepat." },
  { "en": "Arus Yang Mengalir Dalam Dioda PIN?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Bias Terbalik Pada Dioda PIN?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Listrik Yang Menghubungkan Magnetosfer Dan Ionosfer Bumi?", "id": "Arus Birkeland." },
  { "en": "Tegangan Yang Mendorong Arus Birkeland Penyebab Aurora?", "id": "Potensial Konveksi Magnetosfer." },
  { "en": "Tegangan Yang Terukur Secara Alami Di Permukaan Bumi?", "id": "Potensial Diri (Self-Potential)." },
  { "en": "Arus Yang Dihasilkan Oleh Potensial Diri Dalam Eksplorasi Geofisika?", "id": "Arus Telluric." },
  { "en": "Arus Yang Mengalir Di MOSFET Saat Gerbang Di Bawah Ambang?", "id": "Arus Sub-Ambang (Subthreshold)." },
  { "en": "Tegangan Gerbang-Sumber Yang Menyebabkan Arus Sub-Ambang?", "id": "Di Bawah Tegangan Ambang." },
  { "en": "Arus Bocor Yang Diinduksi Gerbang Dekat Daerah Drain?", "id": "Arus GIDL (Gate-Induced Drain Leakage)." },
  { "en": "Tegangan Tinggi Antara Gerbang Dan Drain Yang Menyebabkan GIDL?", "id": "Tegangan Bias Tinggi." },
  { "en": "Arus Yang Mengalir Tanpa Henti Dalam Cincin Kuantum?", "id": "Arus Persisten." },
  { "en": "Tegangan Yang Diperlukan Untuk Menjaga Arus Persisten?", "id": "Nol Volt." },
  { "en": "Arus Yang Digunakan Untuk Membalik Magnetisasi Melalui Torsi Spin?", "id": "Arus Torsi Transfer Spin." },
  { "en": "Tegangan Yang Mendorong Arus Torsi Transfer Spin?", "id": "Tegangan Searah (DC)." },
  { "en": "Tegangan Potensial Kerja Yang Diukur Oleh Probe Kelvin?", "id": "Potensial Kontak (Contact Potential)." },
  { "en": "Arus Yang Dijaga Nol Dalam Pengukuran Probe Kelvin?", "id": "Arus Kapasitif." },
  { "en": "Arus Ion Yang Diukur Dalam Mikroskop Konduktansi Ion?", "id": "Arus Pikoampere." },
  { "en": "Tegangan Bias Antara Pipet Dan Sampel Dalam SICM?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Melewati Serbuk Logam Dalam Detektor Radio Awal?", "id": "Arus Koherer." },
  { "en": "Tegangan Gelombang Radio Yang Menurunkan Resistansi Koherer?", "id": "Tegangan Frekuensi Radio (RF)." },
  { "en": "Tegangan Statis Sangat Tinggi Yang Disimpan Dalam Toples Leyden?", "id": "Tegangan Elektrostatik." },
  { "en": "Arus Pelepasan Singkat Dan Kuat Dari Toples Leyden?", "id": "Arus Percikan (Spark Current)." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Marangoni?", "id": "Tidak Ada Arus Listrik." },
  { "en": "Tegangan Yang Timbul Akibat Gradien Tegangan Permukaan?", "id": "Potensial Marangoni." },
  { "en": "Arus Yang Mengalir Akibat Efek Elektrohidrodinamik (EHD)?", "id": "Arus Injeksi Ion." },
  { "en": "Tegangan Tinggi Yang Menyebabkan Gerakan Fluida?", "id": "Tegangan Elektrohidrodinamik." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Bahan Bakar Alkali?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Keluaran Dari Sel Bahan Bakar Alkali?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Bahan Bakar Asam Fosfat?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Operasi Sel Bahan Bakar Asam Fosfat?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Timbul Akibat Efek Elektro-Rotasi?", "id": "Tidak Ada Arus Konduksi." },
  { "en": "Tegangan Medan Listrik Berputar Untuk Memutar Partikel?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Dalam Detektor Sintilasi?", "id": "Arus Foto Pengganda." },
  { "en": "Tegangan Tinggi Yang Diberikan Pada Tabung Foto Pengganda?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Semikonduktor?", "id": "Arus Pulsa Elektron-Lubang." },
  { "en": "Tegangan Bias Mundur Pada Detektor Semikonduktor?", "id": "Tegangan Deplesi." },
  { "en": "Arus Yang Mengalir Dalam Pemecah Busur Api?", "id": "Arus Gangguan (Fault Current)." },
  { "en": "Tegangan Yang Muncul Kembali Setelah Arus Terputus?", "id": "Tegangan Pemulihan Transien (TRV)." },
  { "en": "Arus Yang Mengalir Dalam Varistor Oksida Logam (MOV)?", "id": "Arus Surja." },
  { "en": "Tegangan Saat Varistor Mulai Menghantar Secara Signifikan?", "id": "Tegangan Jepit (Clamping Voltage)." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Motor Histeresis?", "id": "Arus Bolak-Balik (AC)." },
  { "en": "Tegangan Medan Magnet Berputar Pada Motor Histeresis?", "id": "Tegangan Bolak-Balik (AC)." },
  { "en": "Arus Yang Mengalir Pada Sirkuit Terintegrasi Fotonik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Mengontrol Modulator Dalam Sirkuit Fotonik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Dalam Dioda Resonansi Terowongan (RTD)?", "id": "Arus Terowongan Resonansi." },
  { "en": "Tegangan Bias Yang Menyebabkan Puncak Arus Pada RTD?", "id": "Tegangan Resonansi." },
  { "en": "Arus Yang Dihasilkan Dari Efek Termofotovoltaik (TPV)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Sel Termofotovoltaik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Akibat Efek Auger?", "id": "Arus Rekombinasi Auger." },
  { "en": "Tegangan Yang Timbul Dari Emisi Elektron Auger?", "id": "Potensial Kinetik Elektron." },
  { "en": "Arus Yang Dihasilkan Dari Efek Termoakustik?", "id": "Tidak Ada Arus Listrik." },
  { "en": "Tegangan Yang Digunakan Untuk Menghasilkan Suara Dari Panas?", "id": "Tidak Ada Tegangan Listrik." },
  { "en": "Arus Yang Mengalir Pada Elektroda Dalam Proses Elektro-Osmo?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Menyebabkan Pergerakan Cairan Elektro-Osmo?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Dalam Pena Plasma?", "id": "Arus Bolak-Balik Frekuensi Tinggi." },
  { "en": "Tegangan Yang Menghasilkan Jet Plasma Dingin?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Bio-Fotovoltaik?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh Mikroorganisme Fotosintetik?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Dari Efek Elasto-Optik?", "id": "Tidak Ada Arus Listrik." },
  { "en": "Tegangan Yang Diukur Dari Perubahan Polarisasi Akibat Regangan?", "id": "Tegangan Elasto-Optik." },
  { "en": "Arus Yang Digunakan Dalam Aktor Polimer Elektroaktif (EAP)?", "id": "Arus Searah Atau Bolak-Balik." },
  { "en": "Tegangan Yang Menyebabkan Perubahan Bentuk Polimer EAP?", "id": "Tegangan Searah Atau Bolak-Balik." },
  { "en": "Arus Yang Mengalir Dalam Reaktor Ozon Korona?", "id": "Arus Korona." },
  { "en": "Tegangan Tinggi Untuk Menghasilkan Ozon?", "id": "Tegangan Bolak-Balik Frekuensi Tinggi." },
  { "en": "Arus Yang Dihasilkan Dari Efek Magneto-Resistif Raksasa (GMR)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diukur Pada Kepala Pembaca Hard Disk GMR?", "id": "Perubahan Tegangan Searah." },
  { "en": "Arus Yang Mengalir Dalam Sambungan Terowongan Magnetik (MTJ)?", "id": "Arus Terowongan Tergantung Spin." },
  { "en": "Tegangan Yang Diukur Pada Perangkat Berbasis MTJ?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Sel Surya Multijunction?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Tinggi Yang Dihasilkan Sel Surya Multijunction?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Untuk Menjalankan Kipas Ion?", "id": "Arus Korona." },
  { "en": "Tegangan Tinggi Untuk Menciptakan Angin Ion?", "id": "Tegangan Tinggi Searah." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Piroelektrik?", "id": "Arus Piroelektrik." },
  { "en": "Tegangan Yang Berubah Sesuai Fluks Panas?", "id": "Tegangan Piroelektrik." },
  { "en": "Arus Yang Mengalir Dalam Pembangkit Termoelektrik Radioisotop (RTG)?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Dihasilkan Oleh RTG Untuk Wahana Antariksa?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Balik Pada Sel Surya Saat Gelap?", "id": "Arus Gelap (Dark Current)." },
  { "en": "Tegangan Yang Mendorong Arus Gelap Sel Surya?", "id": "Tegangan Termal Internal." },
  { "en": "Arus Yang Digunakan Dalam Sistem Elektrodialisis?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Memisahkan Ion Melalui Membran?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Elektroda pH ISFET?", "id": "Arus Drain-Source." },
  { "en": "Tegangan Ambang Yang Dipengaruhi Oleh Konsentrasi Ion H+?", "id": "Tegangan ISFET." },
  { "en": "Arus Yang Dihasilkan Oleh Detektor Elektrokimia?", "id": "Arus Faraday." },
  { "en": "Tegangan Yang Diatur Pada Elektroda Kerja Detektor?", "id": "Potensial Terapan." },
  { "en": "Arus Yang Mengalir Di Dalam Baterai Cairan (Flow Battery)?", "id": "Arus Ionik Dalam Elektrolit." },
  { "en": "Tegangan Terminal Dari Baterai Cairan?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Digunakan Untuk Menggerakkan Aktuator Magnetostriktif?", "id": "Arus Searah (DC)." },
  { "en": "Tegangan Yang Diberikan Pada Kumparan Aktuator Magnetostriktif?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Dihasilkan Oleh Efek Villari?", "id": "Tidak Ada Arus Langsung." },
  { "en": "Tegangan Yang Diinduksi Oleh Perubahan Magnetisasi Akibat Stres?", "id": "Tegangan Induksi Magnetoelastik." },
  { "en": "Arus Yang Mengalir Pada Dioda Schottky Karbida Silikon?", "id": "Arus Emisi Termionik." },
  { "en": "Tegangan Tembus Yang Sangat Tinggi Pada Dioda Karbida Silikon?", "id": "Tegangan Tembus Tinggi." },
  { "en": "Arus Yang Digunakan Dalam Motor Linier?", "id": "Arus Bolak-Balik Tiga Fasa." },
  { "en": "Tegangan Yang Menciptakan Medan Magnet Bergerak?", "id": "Tegangan Bolak-Balik Tiga Fasa." },
  { "en": "Arus Yang Dihasilkan Dari Efek Fotokonduktif?", "id": "Arus Foto (Photocurrent)." },
  { "en": "Tegangan Bias Untuk Perangkat Fotokonduktif?", "id": "Tegangan Searah (DC)." },
  { "en": "Arus Yang Mengalir Pada Tabung Katoda Dingin?", "id": "Arus Emisi Medan." },
  { "en": "Tegangan Sangat Tinggi Untuk Emisi Elektron Medan?", "id": "Tegangan Ekstraksi." },
  { "en": "Arus Yang Dihasilkan Oleh Generator Kelvin Dropper?", "id": "Arus Induksi Elektrostatik." },
  { "en": "Tegangan Tinggi Yang Dihasilkan Oleh Tetesan Air Jatuh?", "id": "Tegangan Elektrostatik." }




        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
