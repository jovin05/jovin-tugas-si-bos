[Uploading deepseek_html_20251208_c66150.html…]()
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulasi Ujian - Modul 3: Aliran dan Transportasi Fluida</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            padding: 20px;
        }
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        header {
            background: linear-gradient(135deg, #2c3e50, #4a6491);
            color: white;
            padding: 25px;
            text-align: center;
        }
        header h1 {
            font-size: 28px;
            margin-bottom: 10px;
        }
        header p {
            opacity: 0.9;
        }
        .exam-info {
            background-color: #e8f4fc;
            padding: 15px;
            border-bottom: 2px dashed #3498db;
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
        }
        .info-item {
            text-align: center;
            margin: 5px 15px;
        }
        .info-item span {
            font-weight: bold;
            color: #2c3e50;
        }
        .question-container {
            padding: 30px;
        }
        .question-number {
            background-color: #3498db;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            font-weight: bold;
            margin: 0 auto 25px;
        }
        .question-text {
            font-size: 20px;
            margin-bottom: 25px;
            color: #2c3e50;
            text-align: center;
            padding: 0 10px;
        }
        .options-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 30px;
        }
        @media (max-width: 768px) {
            .options-container {
                grid-template-columns: 1fr;
            }
        }
        .option {
            background-color: #f8f9fa;
            border: 2px solid #dfe6e9;
            border-radius: 10px;
            padding: 18px 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 17px;
        }
        .option:hover {
            background-color: #e8f4fc;
            border-color: #3498db;
            transform: translateY(-3px);
        }
        .option.selected {
            background-color: #3498db;
            color: white;
            border-color: #2980b9;
        }
        .option.correct {
            background-color: #2ecc71;
            color: white;
            border-color: #27ae60;
        }
        .option.incorrect {
            background-color: #e74c3c;
            color: white;
            border-color: #c0392b;
        }
        .navigation {
            display: flex;
            justify-content: space-between;
            padding: 20px 30px;
            border-top: 1px solid #eee;
        }
        button {
            padding: 14px 30px;
            border: none;
            border-radius: 8px;
            font-size: 17px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        #prev-btn {
            background-color: #95a5a6;
            color: white;
        }
        #prev-btn:hover {
            background-color: #7f8c8d;
        }
        #next-btn {
            background-color: #3498db;
            color: white;
        }
        #next-btn:hover {
            background-color: #2980b9;
        }
        #submit-btn {
            background-color: #2ecc71;
            color: white;
        }
        #submit-btn:hover {
            background-color: #27ae60;
        }
        .explanation-box {
            background-color: #f9f9f9;
            border-left: 5px solid #3498db;
            padding: 20px;
            margin-top: 25px;
            border-radius: 0 10px 10px 0;
            display: none;
        }
        .explanation-title {
            font-weight: bold;
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 18px;
        }
        .explanation-text {
            color: #555;
            font-size: 16px;
        }
        .score-container {
            text-align: center;
            padding: 30px;
            display: none;
        }
        .score-circle {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            background: linear-gradient(135deg, #3498db, #2ecc71);
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            margin: 0 auto 30px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.15);
        }
        .score-value {
            font-size: 48px;
            font-weight: bold;
        }
        .score-label {
            font-size: 20px;
        }
        .review-btn {
            background-color: #9b59b6;
            color: white;
            margin-top: 20px;
        }
        .review-btn:hover {
            background-color: #8e44ad;
        }
        .progress-bar {
            height: 8px;
            background-color: #ecf0f1;
            border-radius: 4px;
            margin: 20px 30px 0;
            overflow: hidden;
        }
        .progress {
            height: 100%;
            background: linear-gradient(to right, #3498db, #2ecc71);
            width: 0%;
            transition: width 0.5s;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>SIMULASI UJIAN MODUL 3</h1>
            <p>Aliran dan Transportasi Fluida - Teknik Pangan</p>
        </header>
        
        <div class="exam-info">
            <div class="info-item">
                Jumlah Soal: <span id="total-questions">50</span>
            </div>
            <div class="info-item">
                Waktu: <span>90 Menit</span>
            </div>
            <div class="info-item">
                Nilai Minimal: <span>70</span>
            </div>
        </div>
        
        <div class="progress-bar">
            <div class="progress" id="progress"></div>
        </div>
        
        <div id="exam-content">
            <!-- Soal akan dimuat di sini melalui JavaScript -->
        </div>
        
        <div class="score-container" id="score-container">
            <h2>Ujian Selesai!</h2>
            <div class="score-circle">
                <div class="score-value" id="final-score">0</div>
                <div class="score-label">Nilai</div>
            </div>
            <p id="score-message"></p>
            <button id="review-btn" class="review-btn">Tinjau Jawaban</button>
        </div>
    </div>

    <script>
        // Data soal ujian (50 soal)
        const examQuestions = [
            {
                question: "Apa yang dimaksud dengan shear stress dalam konteks aliran fluida?",
                options: [
                    "Perubahan kecepatan fluida terhadap jarak",
                    "Gaya per satuan luas yang diberikan pada fluida",
                    "Kekentalan internal fluida",
                    "Laju aliran volumetrik fluida"
                ],
                correct: 1,
                explanation: "Shear stress (τ) didefinisikan sebagai gaya (F) per satuan luas (A) yang diberikan pada fluida, dengan satuan N/m². Jawaban lain salah karena: 'Perubahan kecepatan' adalah shear rate, 'kekentalan' adalah viskositas, dan 'laju aliran' adalah flow rate."
            },
            {
                question: "Satuan untuk viskositas dalam sistem SI adalah...",
                options: [
                    "Poise (P)",
                    "Centipoise (cP)",
                    "Pascal detik (Pa.s)",
                    "Dyne detik/cm²"
                ],
                correct: 2,
                explanation: "Dalam sistem SI, satuan viskositas adalah Pascal detik (Pa.s). Poise dan centipoise adalah satuan dalam sistem CGS, sedangkan dyne detik/cm² setara dengan Poise."
            },
            {
                question: "Fluida yang viskositasnya tidak berubah dengan perubahan shear rate disebut...",
                options: [
                    "Non-Newtonian pseudoplastik",
                    "Non-Newtonian dilatan",
                    "Newtonian",
                    "Bingham plastic"
                ],
                correct: 2,
                explanation: "Fluida Newtonian memiliki viskositas konstan yang tidak bergantung pada shear rate. Non-Newtonian pseudoplastik viskositasnya menurun dengan meningkatnya shear rate, dilatan meningkat, dan Bingham plastic memerlukan yield stress."
            },
            {
                question: "Contoh fluida Newtonian dalam produk pangan adalah...",
                options: [
                    "Saus tomat",
                    "Mayonnaise",
                    "Air",
                    "Santan kental"
                ],
                correct: 2,
                explanation: "Air adalah fluida Newtonian karena viskositasnya konstan. Saus tomat, mayonnaise, dan santan kental umumnya bersifat non-Newtonian (pseudoplastik atau plastis)."
            },
            {
                question: "Pada fluida non-Newtonian pseudoplastik, hubungan antara shear rate dan viskositas adalah...",
                options: [
                    "Viskositas meningkat dengan meningkatnya shear rate",
                    "Viskositas menurun dengan meningkatnya shear rate",
                    "Viskositas konstan tidak peduli shear rate",
                    "Viskositas nol hingga mencapai yield stress"
                ],
                correct: 1,
                explanation: "Pseudoplastik (shear thinning) berarti viskositas menurun ketika shear rate meningkat. Ini membuat fluida terasa lebih 'encer' saat diaduk atau dipompa lebih cepat."
            },
            {
                question: "Yield stress adalah...",
                options: [
                    "Gaya maksimum yang dapat diterima fluida",
                    "Gaya minimal yang diperlukan untuk memulai aliran fluida",
                    "Gaya geser pada kecepatan maksimum",
                    "Gaya inersia pada aliran turbulen"
                ],
                correct: 1,
                explanation: "Yield stress (τ₀) adalah gaya geser minimal yang harus diberikan agar fluida plastis (seperti saus atau mayonnaise) mulai mengalir. Di bawah nilai ini, fluida berperilaku seperti padatan."
            },
            {
                question: "Fluida yang memerlukan yield stress untuk mulai mengalir, kemudian bersifat seperti Newtonian disebut...",
                options: [
                    "Pseudoplastik",
                    "Dilatan",
                    "Bingham plastic",
                    "Casson plastic"
                ],
                correct: 2,
                explanation: "Bingham plastic memerlukan yield stress, setelah itu bersifat linear seperti Newtonian. Casson plastic setelah yield stress bersifat pseudoplastik (kurva melengkung)."
            },
            {
                question: "Aliran laminar terjadi ketika...",
                options: [
                    "Bilangan Reynolds > 4000",
                    "Bilangan Reynolds < 2100",
                    "Bilangan Reynolds antara 2100-4000",
                    "Tidak tergantung bilangan Reynolds"
                ],
                correct: 1,
                explanation: "Berdasarkan kriteria Reynolds: Re < 2100 → aliran laminar, 2100 < Re < 4000 → transisi, Re > 4000 → turbulen."
            },
            {
                question: "Rumus bilangan Reynolds untuk fluida Newtonian adalah...",
                options: [
                    "Re = μDρ/V",
                    "Re = ρDV/μ",
                    "Re = VD/ρμ",
                    "Re = ρμ/DV"
                ],
                correct: 1,
                explanation: "Rumus yang benar: Re = (ρ × D × V) / μ, di mana ρ = densitas, D = diameter pipa, V = kecepatan rata-rata, μ = viskositas."
            },
            {
                question: "Pada aliran laminar dalam pipa, profil kecepatannya berbentuk...",
                options: [
                    "Seragam di seluruh penampang",
                    "Parabola dengan maksimum di tengah",
                    "Acak dan tidak teratur",
                    "Maksimum di dekat dinding pipa"
                ],
                correct: 1,
                explanation: "Pada aliran laminar, kecepatan maksimum terjadi di tengah pipa dan minimum (nol) di dinding pipa, membentuk profil parabola. Pada aliran turbulen lebih seragam."
            },
            {
                question: "Alat yang digunakan untuk mengukur viskositas dengan prinsip rotasi spindle disebut...",
                options: [
                    "Capillary viscometer",
                    "Rotary viscometer",
                    "U-tube manometer",
                    "Pitot tube"
                ],
                correct: 1,
                explanation: "Rotary viscometer mengukur torsi yang diperlukan untuk memutar spindle dalam fluida. Capillary viscometer mengukur tekanan untuk mendorong fluida melalui tabung kapiler."
            },
            {
                question: "Dalam model power law τ = K(γ)ⁿ, jika n < 1, fluida bersifat...",
                options: [
                    "Newtonian",
                    "Dilatan",
                    "Pseudoplastik",
                    "Bingham plastic"
                ],
                correct: 2,
                explanation: "Dalam model power law: n = 1 → Newtonian, n < 1 → pseudoplastik (shear thinning), n > 1 → dilatan (shear thickening)."
            },
            {
                question: "Koefisien kekentalan (K) dalam model power law memiliki satuan...",
                options: [
                    "Pa.s",
                    "Pa.sⁿ",
                    "Tidak bersatuan",
                    "1/s"
                ],
                correct: 1,
                explanation: "K (consistency coefficient) memiliki satuan Pa.sⁿ, yang tergantung nilai n. Untuk Newtonian (n=1), satuan K = Pa.s (sama dengan viskositas)."
            },
            {
                question: "Fluida yang viskositasnya meningkat dengan lama pengadukan disebut...",
                options: [
                    "Thixotropik",
                    "Rheopektik",
                    "Pseudoplastik",
                    "Dilatan"
                ],
                correct: 1,
                explanation: "Thixotropic: viskositas menurun seiring waktu pengadukan (contoh: cat, beberapa saus). Rheopectic: viskositas meningkat seiring waktu pengadukan (jarang pada pangan)."
            },
            {
                question: "Faktor gesekan Fanning (f) untuk aliran laminar fluida Newtonian adalah...",
                options: [
                    "f = 0.046 Re⁻⁰·²",
                    "f = 16/Re",
                    "f = 0.193 Re⁻⁰·³⁵",
                    "f = 64/Re"
                ],
                correct: 1,
                explanation: "Untuk aliran laminar (Re < 2100), f = 16/Re (Fanning friction factor) atau f = 64/Re (Darcy friction factor). Perhatikan perbedaan definisi faktor gesekan."
            },
            {
                question: "Pressure drop (ΔP) pada aliran fluida dalam pipa lurus sebanding dengan...",
                options: [
                    "Kuadrat diameter pipa",
                    "Panjang pipa",
                    "Invers kecepatan aliran",
                    "Kuadrat viskositas"
                ],
                correct: 1,
                explanation: "ΔP sebanding dengan panjang pipa (L) berdasarkan persamaan: ΔP = (2fρV²L)/D. Semakin panjang pipa, semakin besar pressure drop."
            },
            {
                question: "Diameter dalam (ID) sanitary pipe dengan nominal size 1 inci adalah...",
                options: [
                    "1.049 inci",
                    "0.902 inci",
                    "1.315 inci",
                    "0.622 inci"
                ],
                correct: 1,
                explanation: "Berdasarkan tabel pada modul: Sanitary pipe 1 inci nominal memiliki ID = 0.902 inci (0.02291 m) dan OD = 1.00 inci."
            },
            {
                question: "Untuk fluida non-Newtonian, bilangan Reynolds dihitung dengan...",
                options: [
                    "Rumus yang sama dengan Newtonian",
                    "Generalized Reynolds Number",
                    "Tidak perlu bilangan Reynolds",
                    "Menggunakan bilangan Prandtl"
                ],
                correct: 1,
                explanation: "Karena viskositas berubah, digunakan Generalized Reynolds Number (Re_Ge) yang memasukkan parameter n dan K dari model power law."
            },
            {
                question: "Pada aliran turbulent di pipa halus, faktor gesekan Fanning dapat dihitung dengan...",
                options: [
                    "f = 16/Re",
                    "f = 0.193 Re⁻⁰·³⁵ untuk 3000<Re<10000",
                    "f = 0.048 Re⁻⁰·² untuk 10000<Re<100000",
                    "Baik B dan C benar"
                ],
                correct: 3,
                explanation: "Untuk pipa halus dan aliran turbulent: f = 0.193 Re⁻⁰·³⁵ (3000<Re<10000) dan f = 0.048 Re⁻⁰·² (10000<Re<100000). f=16/Re hanya untuk laminar."
            },
            {
                question: "Kontraksi tiba-tiba pada pipa menyebabkan pressure drop karena...",
                options: [
                    "Peningkatan kecepatan aliran",
                    "Penurunan kecepatan aliran",
                    "Pembentukan vortex dan kehilangan energi",
                    "Penurunan densitas fluida"
                ],
                correct: 2,
                explanation: "Pada kontraksi, fluida mengalami percepatan dan pembentukan daerah turbulensi (vena contracta) yang menyebabkan kehilangan energi berupa pressure drop."
            },
            {
                question: "Nilai kf untuk sudden contraction dengan (D₂/D₁)² < 0.715 adalah...",
                options: [
                    "kf = 0.4(1.25 - (D₂/D₁)²)",
                    "kf = 0.75(1 - (D₂/D₁)²)",
                    "kf = 1 - (A₁/A₂)²",
                    "kf = (V₁² - V₂²)/2"
                ],
                correct: 0,
                explanation: "Berdasarkan modul: untuk (D₂/D₁)² < 0.715, kf = 0.4(1.25 - (D₂/D₁)²). Untuk ≥ 0.715, kf = 0.75(1 - (D₂/D₁)²)."
            },
            {
                question: "Equivalent length (L'/D) untuk 90° elbow standar adalah...",
                options: [
                    "15",
                    "35",
                    "70",
                    "290"
                ],
                correct: 1,
                explanation: "Berdasarkan tabel: 90° elbow std = 35, 45° elbow = 15, globe valve terbuka = 290, gate valve terbuka = 10."
            },
            {
                question: "Dalam persamaan Bernoulli untuk aliran fluida, ΔP_f/ρ mewakili...",
                options: [
                    "Energi kinetik",
                    "Energi potensial",
                    "Kerja pompa",
                    "Kehilangan energi akibat gesekan"
                ],
                correct: 3,
                explanation: "ΔP_f/ρ adalah kehilangan energi akibat gesekan (frictional losses) dalam satuan J/kg, yang muncul di sisi kanan persamaan Bernoulli."
            },
            {
                question: "Viskositas apparent adalah...",
                options: [
                    "Viskositas konstan fluida Newtonian",
                    "Viskositas yang diukur pada shear rate tertentu",
                    "Viskositas minimum yang mungkin",
                    "Viskositas pada suhu 20°C"
                ],
                correct: 1,
                explanation: "Viskositas apparent (μₐ) adalah rasio τ/γ pada suatu shear rate tertentu. Untuk non-Newtonian, nilainya berubah dengan shear rate."
            },
            {
                question: "Contoh produk pangan yang bersifat Bingham plastic adalah...",
                options: [
                    "Air",
                    "Saus tomat",
                    "Mayonnaise",
                    "Minyak jagung"
                ],
                correct: 2,
                explanation: "Mayonnaise umumnya memiliki yield stress (perlu digoyang/ditekan untuk mulai mengalir), kemudian dapat mengalir relatif konstan seperti Newtonian."
            },
            {
                question: "Pada rotary viscometer, yang diukur langsung adalah...",
                options: [
                    "Shear stress",
                    "Shear rate",
                    "Torsi (torque)",
                    "Kecepatan rotasi"
                ],
                correct: 2,
                explanation: "Rotary viscometer mengukur torsi yang diperlukan untuk memutar spindle pada kecepatan tertentu, kemudian dikonversi ke shear stress dan shear rate."
            },
            {
                question: "Hubungan antara kecepatan maksimum dan rata-rata pada aliran laminar Newtonian adalah...",
                options: [
                    "V_max = V_avg",
                    "V_max = 1.5 V_avg",
                    "V_max = 2 V_avg",
                    "V_max = 0.5 V_avg"
                ],
                correct: 2,
                explanation: "Untuk aliran laminar Newtonian dalam pipa silinder: V_max = 2 × V_avg. Untuk non-Newtonian tergantung nilai n: V_max = [(3n+1)/(n+1)] × V_avg."
            },
            {
                question: "Faktor yang TIDAK mempengaruhi bilangan Reynolds adalah...",
                options: [
                    "Diameter pipa",
                    "Kecepatan aliran",
                    "Viskositas fluida",
                    "Panjang pipa"
                ],
                correct: 3,
                explanation: "Re = ρDV/μ, tidak termasuk panjang pipa (L). Panjang pipa mempengaruhi pressure drop tetapi tidak menentukan jenis aliran (laminar/turbulen)."
            },
            {
                question: "Untuk meningkatkan laju aliran dalam pipa, cara yang PALING efektif adalah...",
                options: [
                    "Meningkatkan panjang pipa",
                    "Meningkatkan diameter pipa",
                    "Meningkatkan viskositas fluida",
                    "Menurunkan tekanan masuk"
                ],
                correct: 1,
                explanation: "Berdasarkan persamaan Hagen-Poiseuille: Q ∝ D⁴ (untuk laminar) atau Q ∝ D⁵ (untuk turbulent), sehingga perubahan diameter sangat berpengaruh."
            },
            {
                question: "Diagram Moody digunakan untuk menentukan...",
                options: [
                    "Jenis fluida (Newtonian/non-Newtonian)",
                    "Faktor gesekan Fanning (f)",
                    "Bilangan Reynolds",
                    "Pressure drop langsung"
                ],
                correct: 1,
                explanation: "Diagram Moody menghubungkan Re, kekasaran relatif (k/D), dan faktor gesekan (f). Untuk Newtonian digunakan diagram Moody standar, untuk non-Newtonian digunakan diagram khusus."
            },
            {
                question: "Pada pengukuran dengan capillary viscometer, pressure drop berbanding lurus dengan...",
                options: [
                    "Viskositas",
                    "Laju aliran",
                    "Densitas",
                    "Diameter pangkat empat"
                ],
                correct: 0,
                explanation: "Berdasarkan hukum Hagen-Poiseuille: ΔP = (8μLQ)/(πR⁴), sehingga ΔP ∝ μ untuk Q tetap, atau ΔP ∝ Q untuk μ tetap."
            },
            {
                question: "Fluida dengan n > 1 dalam model power law bersifat...",
                options: [
                    "Newtonian",
                    "Pseudoplastik",
                    "Dilatan",
                    "Plastik"
                ],
                correct: 2,
                explanation: "n > 1 → dilatan (shear thickening), viskositas meningkat dengan shear rate. Contoh: suspensi pati pekat, pasir basah."
            },
            {
                question: "Untuk aliran laminar non-Newtonian dalam pipa, kecepatan maksimum...",
                options: [
                    "Selalu 2 kali kecepatan rata-rata",
                    "Tergantung pada nilai n",
                    "Sama dengan kecepatan rata-rata",
                    "Tak terhingga"
                ],
                correct: 1,
                explanation: "V_max = [(3n+1)/(n+1)] × V_avg. Untuk n=1 (Newtonian): V_max = 2V_avg; untuk n<1 (pseudoplastik): 1.33V_avg < V_max < 2V_avg."
            },
            {
                question: "Kekasaran relatif pipa didefinisikan sebagai...",
                options: [
                    "k × D",
                    "k / D",
                    "D / k",
                    "√(kD)"
                ],
                correct: 1,
                explanation: "Kekasaran relatif = k/D, di mana k = tinggi kekasaran permukaan, D = diameter pipa. Nilai ini menentukan faktor gesekan pada aliran turbulent."
            },
            {
                question: "Globe valve yang terbuka penuh memiliki equivalent length...",
                options: [
                    "L'/D = 10",
                    "L'/D = 35",
                    "L'/D = 70",
                    "L'/D = 290"
                ],
                correct: 3,
                explanation: "Berdasarkan tabel: globe valve terbuka penuh memiliki L'/D = 290, artinya memberikan hambatan setara pipa lurus sepanjang 290×diameter."
            },
            {
                question: "Pada sudden enlargement, pressure drop dihitung dengan...",
                options: [
                    "ΔP/ρ = k_f × V₁²/2",
                    "ΔP/ρ = (V₁²/2)(1 - (A₁/A₂)²)",
                    "ΔP/ρ = (V₁² - V₂²)/2",
                    "ΔP/ρ = f × (L/D) × V²/2"
                ],
                correct: 1,
                explanation: "Untuk sudden enlargement: ΔP/ρ = (V₁²/2)(1 - (A₁/A₂)²). Ini berasal dari persamaan momentum dan kontinuitas."
            },
            {
                question: "Viskositas air pada 20°C kira-kira...",
                options: [
                    "0.001 Pa.s",
                    "0.01 Pa.s",
                    "0.1 Pa.s",
                    "1.0 Pa.s"
                ],
                correct: 0,
                explanation: "Viskositas air pada 20°C ≈ 1.0 mPa.s = 0.001 Pa.s. Pada 0°C ≈ 1.8 mPa.s, pada 100°C ≈ 0.3 mPa.s."
            },
            {
                question: "Debit aliran (Q) didefinisikan sebagai...",
                options: [
                    "Kecepatan fluida",
                    "Volume fluida per satuan waktu",
                    "Massa fluida per satuan waktu",
                    "Energi per satuan waktu"
                ],
                correct: 1,
                explanation: "Q = volume/waktu (m³/s atau L/menit). Massa/waktu = ṁ = ρQ. Kecepatan = V = Q/A."
            },
            {
                question: "Prinsip kontinuitas menyatakan bahwa...",
                options: [
                    "Energi kekal dalam aliran",
                    "Massa kekal dalam aliran",
                    "Momentum kekal dalam aliran",
                    "Tekanan kekal dalam aliran"
                ],
                correct: 1,
                explanation: "Prinsip kontinuitas (kekekalan massa): ρ₁A₁V₁ = ρ₂A₂V₂. Untuk fluida inkompresibel (ρ konstan): A₁V₁ = A₂V₂ = Q konstan."
            },
            {
                question: "Untuk fluida non-Newtonian pseudoplastik, nilai n dalam model power law adalah...",
                options: [
                    "n = 0",
                    "0 < n < 1",
                    "n = 1",
                    "n > 1"
                ],
                correct: 1,
                explanation: "Pseudoplastik: 0 < n < 1. Semakin kecil n, semakin pseudoplastik (misal n=0.2 untuk sangat pseudoplastik, n=0.8 untuk mendekati Newtonian)."
            },
            {
                question: "Pressure drop akibat gesekan pada pipa lurus sebanding dengan...",
                options: [
                    "1/Diameter",
                    "Diameter",
                    "Diameter²",
                    "Diameter⁴"
                ],
                correct: 0,
                explanation: "ΔP ∝ 1/D (untuk L, V, f tetap). ΔP = (2fρV²L)/D, sehingga semakin besar diameter, semakin kecil pressure drop."
            },
            {
                question: "Dalam persamaan Bernoulli, W mewakili...",
                options: [
                    "Kehilangan gesekan",
                    "Kerja poros (pompa atau turbin)",
                    "Berat fluida",
                    "Energi internal"
                ],
                correct: 1,
                explanation: "W adalah kerja poros per satuan massa (J/kg). Positif untuk pompa (menambah energi), negatif untuk turbin (mengambil energi)."
            },
            {
                question: "Pada aliran turbulent, profil kecepatan...",
                options: [
                    "Sangat landai di dekat dinding",
                    "Parabola sempurna",
                    "Hampir seragam di penampang",
                    "Maksimum di dinding"
                ],
                correct: 2,
                explanation: "Aliran turbulent memiliki profil kecepatan yang lebih datar (plug flow) karena pencampuran lateral yang intens. Laminar parabola, turbulent hampir seragam kecuali lapisan batas tipis di dinding."
            },
            {
                question: "Untuk menentukan jenis aliran (laminar/turbulen) yang paling akurat adalah menggunakan...",
                options: [
                    "Kecepatan aliran saja",
                    "Diameter pipa saja",
                    "Viskositas saja",
                    "Bilangan Reynolds"
                ],
                correct: 3,
                explanation: "Bilangan Reynolds menggabungkan semua faktor: Re = ρDV/μ. Re < 2100 laminar, Re > 4000 turbulen, 2100-4000 transisi."
            },
            {
                question: "Sambungan pipa yang memberikan hambatan paling besar adalah...",
                options: [
                    "90° elbow",
                    "45° elbow",
                    "Gate valve terbuka",
                    "Globe valve terbuka"
                ],
                correct: 3,
                explanation: "Globe valve memiliki L'/D = 290 (terbesar). 90° elbow = 35, 45° elbow = 15, gate valve = 10. Globe valve dirancang untuk memberikan resistensi besar untuk pengaturan aliran."
            },
            {
                question: "Faktor yang mempengaruhi tekanan uap fluida adalah...",
                options: [
                    "Hanya suhu",
                    "Hanya komposisi",
                    "Suhu dan komposisi",
                    "Tidak ada yang benar"
                ],
                correct: 2,
                explanation: "Tekanan uap tergantung suhu (meningkat dengan suhu) dan komposisi fluida. Air murni pada 100°C memiliki tekanan uap 1 atm, larutan gula lebih rendah."
            },
            {
                question: "Dalam sistem pemompaan, head loss adalah...",
                options: [
                    "Ketinggian pipa",
                    "Kehilangan tekanan dalam bentuk ketinggian ekivalen",
                    "Tekanan pompa maksimum",
                    "Perbedaan ketinggian inlet dan outlet"
                ],
                correct: 1,
                explanation: "Head loss = ΔP_f/(ρg) dalam satuan meter, mewakili kehilangan energi akibat gesekan dalam bentuk ketinggian kolom fluida."
            },
            {
                question: "Untuk mengurangi pressure drop dalam sistem perpipaan, dapat dilakukan dengan...",
                options: [
                    "Mengurangi diameter pipa",
                    "Menambah panjang pipa",
                    "Menambah jumlah belokan",
                    "Memperbesar diameter pipa"
                ],
                correct: 3,
                explanation: "ΔP ∝ 1/D, sehingga memperbesar diameter mengurangi pressure drop secara signifikan. Opsi lain justru meningkatkan pressure drop."
            },
            {
                question: "Viskositas kinematik didefinisikan sebagai...",
                options: [
                    "μ/ρ",
                    "ρ/μ",
                    "μ × ρ",
                    "μ²/ρ"
                ],
                correct: 0,
                explanation: "Viskositas kinematik (ν) = μ/ρ, satuan m²/s. Viskositas dinamik (μ) = τ/γ, satuan Pa.s. ν penting dalam analisis aliran dengan efek gravitasi."
            },
            {
                question: "Pada fluida Casson plastic, setelah yield stress...",
                options: [
                    "Bersifat Newtonian",
                    "Bersifat dilatan",
                    "Bersifat pseudoplastik",
                    "Berhenti mengalir"
                ],
                correct: 2,
                explanation: "Casson plastic: τ = √τ₀ + √(μγ) atau bentuk lain. Setelah yield stress, kurva τ-γ melengkung (pseudoplastik), tidak linear seperti Bingham."
            },
            {
                question: "Rotary viscometer cocok untuk mengukur...",
                options: [
                    "Hanya fluida Newtonian",
                    "Hanya fluida encer",
                    "Berbagai jenis fluida termasuk kental",
                    "Hanya pada suhu tinggi"
                ],
                correct: 2,
                explanation: "Rotary viscometer dapat mengukur berbagai fluida dari encer hingga kental, Newtonian maupun non-Newtonian, dengan pemilihan spindle dan kecepatan yang tepat."
            }
        ];

        // Variabel state ujian
        let currentQuestion = 0;
        let userAnswers = new Array(examQuestions.length).fill(null);
        let examCompleted = false;

        // Elemen DOM
        const examContent = document.getElementById('exam-content');
        const progressBar = document.getElementById('progress');
        const totalQuestionsElem = document.getElementById('total-questions');
        const scoreContainer = document.getElementById('score-container');
        const finalScoreElem = document.getElementById('final-score');
        const scoreMessage = document.getElementById('score-message');
        const reviewBtn = document.getElementById('review-btn');

        // Inisialisasi
        totalQuestionsElem.textContent = examQuestions.length;
        loadQuestion(currentQuestion);

        // Fungsi memuat soal
        function loadQuestion(index) {
            if (examCompleted) return;
            
            const q = examQuestions[index];
            
            // Update progress bar
            const progress = ((index + 1) / examQuestions.length) * 100;
            progressBar.style.width = `${progress}%`;
            
            // Buat HTML untuk soal
            let optionsHTML = '';
            q.options.forEach((option, i) => {
                let optionClass = 'option';
                if (userAnswers[index] === i) {
                    optionClass += ' selected';
                }
                optionsHTML += `<div class="option" data-index="${i}">${String.fromCharCode(65 + i)}. ${option}</div>`;
            });
            
            examContent.innerHTML = `
                <div class="question-container">
                    <div class="question-number">${index + 1}</div>
                    <div class="question-text">${q.question}</div>
                    <div class="options-container">${optionsHTML}</div>
                    
                    <div class="explanation-box" id="explanation-box" style="display: none;">
                        <div class="explanation-title">Penjelasan:</div>
                        <div class="explanation-text" id="explanation-text"></div>
                    </div>
                    
                    <div class="navigation">
                        <button id="prev-btn" ${index === 0 ? 'disabled style="opacity:0.5"' : ''}>← Soal Sebelumnya</button>
                        ${index < examQuestions.length - 1 ? 
                            `<button id="next-btn">Soal Berikutnya →</button>` : 
                            `<button id="submit-btn">Kumpulkan Jawaban</button>`
                        }
                    </div>
                </div>
            `;
            
            // Tambahkan event listeners untuk opsi
            document.querySelectorAll('.option').forEach(option => {
                option.addEventListener('click', function() {
                    if (examCompleted) return;
                    
                    // Hapus seleksi sebelumnya
                    document.querySelectorAll('.option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    
                    // Tandai yang dipilih
                    this.classList.add('selected');
                    userAnswers[index] = parseInt(this.dataset.index);
                    
                    // Tampilkan penjelasan jika sudah ada jawaban sebelumnya
                    showExplanationIfAnswered(index);
                });
            });
            
            // Event listeners untuk navigasi
            if (index > 0) {
                document.getElementById('prev-btn').addEventListener('click', () => {
                    if (currentQuestion > 0) {
                        currentQuestion--;
                        loadQuestion(currentQuestion);
                    }
                });
            }
            
            if (index < examQuestions.length - 1) {
                document.getElementById('next-btn').addEventListener('click', () => {
                    if (currentQuestion < examQuestions.length - 1) {
                        currentQuestion++;
                        loadQuestion(currentQuestion);
                    }
                });
            } else {
                document.getElementById('submit-btn').addEventListener('click', submitExam);
            }
            
            // Tampilkan penjelasan jika sudah dijawab sebelumnya
            showExplanationIfAnswered(index);
        }

        function showExplanationIfAnswered(index) {
            if (userAnswers[index] !== null) {
                const q = examQuestions[index];
                const explanationBox = document.getElementById('explanation-box');
                const explanationText = document.getElementById('explanation-text');
                
                // Tandai opsi yang benar dan salah
                document.querySelectorAll('.option').forEach((opt, i) => {
                    if (i === q.correct) {
                        opt.classList.add('correct');
                    } else if (i === userAnswers[index] && i !== q.correct) {
                        opt.classList.add('incorrect');
                    }
                });
                
                // Tampilkan penjelasan
                explanationText.textContent = q.explanation;
                explanationBox.style.display = 'block';
            }
        }

        function submitExam() {
            examCompleted = true;
            
            // Hitung skor
            let correctCount = 0;
            examQuestions.forEach((q, index) => {
                if (userAnswers[index] === q.correct) {
                    correctCount++;
                }
            });
            
            const score = Math.round((correctCount / examQuestions.length) * 100);
            
            // Tampilkan hasil
            examContent.style.display = 'none';
            scoreContainer.style.display = 'block';
            finalScoreElem.textContent = score;
            
            // Pesan berdasarkan skor
            if (score >= 90) {
                scoreMessage.textContent = "Sangat luar biasa! Penguasaan materi Anda sangat baik.";
                scoreMessage.style.color = "#27ae60";
            } else if (score >= 80) {
                scoreMessage.textContent = "Bagus sekali! Anda sudah menguasai materi dengan baik.";
                scoreMessage.style.color = "#2ecc71";
            } else if (score >= 70) {
                scoreMessage.textContent = "Cukup baik. Tinjau kembali materi yang masih kurang.";
                scoreMessage.style.color = "#f39c12";
            } else if (score >= 60) {
                scoreMessage.textContent = "Perlu belajar lebih giat lagi. Fokus pada konsep dasar.";
                scoreMessage.style.color = "#e67e22";
            } else {
                scoreMessage.textContent = "Anda perlu mempelajari kembali modul ini dengan seksama.";
                scoreMessage.style.color = "#e74c3c";
            }
            
            // Tombol tinjau ulang
            reviewBtn.addEventListener('click', () => {
                scoreContainer.style.display = 'none';
                examContent.style.display = 'block';
                
                // Tampilkan semua soal dengan jawaban dan penjelasan
                let reviewHTML = '<div class="question-container">';
                reviewHTML += '<h2 style="text-align:center; margin-bottom:30px; color:#2c3e50;">Tinjauan Jawaban</h2>';
                
                examQuestions.forEach((q, index) => {
                    const userAnswer = userAnswers[index];
                    const isCorrect = userAnswer === q.correct;
                    
                    reviewHTML += `
                        <div style="margin-bottom: 40px; padding-bottom: 25px; border-bottom: 1px solid #eee;">
                            <div style="font-weight: bold; color: #2c3e50; margin-bottom: 10px;">
                                Soal ${index + 1}: ${q.question}
                            </div>
                            <div style="margin-left: 20px;">
                    `;
                    
                    q.options.forEach((option, i) => {
                        let optionStyle = '';
                        if (i === q.correct) {
                            optionStyle = 'color: #27ae60; font-weight: bold;';
                        } else if (i === userAnswer && !isCorrect) {
                            optionStyle = 'color: #e74c3c; text-decoration: line-through;';
                        }
                        
                        reviewHTML += `<div style="margin-bottom: 8px; ${optionStyle}">
                            ${String.fromCharCode(65 + i)}. ${option}
                        </div>`;
                    });
                    
                    reviewHTML += `
                            </div>
                            <div style="margin-top: 15px; padding: 15px; background-color: #f8f9fa; border-radius: 8px; border-left: 4px solid #3498db;">
                                <div style="font-weight: bold; color: #2c3e50; margin-bottom: 5px;">
                                    Penjelasan:
                                </div>
                                <div>${q.explanation}</div>
                                <div style="margin-top: 10px; color: ${isCorrect ? '#27ae60' : '#e74c3c'}; font-weight: bold;">
                                    ${isCorrect ? '✓ Jawaban Anda Benar' : '✗ Jawaban Anda Salah'}
                                </div>
                            </div>
                        </div>
                    `;
                });
                
                reviewHTML += `
                    <div style="text-align: center; margin-top: 30px;">
                        <button id="back-to-exam" style="padding: 12px 30px; background-color: #3498db; color: white; border: none; border-radius: 8px; font-size: 16px; cursor: pointer;">
                            Kembali ke Ujian
                        </button>
                    </div>
                </div>`;
                
                examContent.innerHTML = reviewHTML;
                
                document.getElementById('back-to-exam').addEventListener('click', () => {
                    currentQuestion = 0;
                    loadQuestion(currentQuestion);
                });
            });
        }

        // Navigasi dengan keyboard
        document.addEventListener('keydown', (e) => {
            if (examCompleted) return;
            
            if (e.key === 'ArrowLeft' && currentQuestion > 0) {
                currentQuestion--;
                loadQuestion(currentQuestion);
            } else if (e.key === 'ArrowRight' && currentQuestion < examQuestions.length - 1) {
                currentQuestion++;
                loadQuestion(currentQuestion);
            } else if (e.key >= '1' && e.key <= '4') {
                const optionIndex = parseInt(e.key) - 1;
                if (optionIndex >= 0 && optionIndex < 4) {
                    userAnswers[currentQuestion] = optionIndex;
                    loadQuestion(currentQuestion);
                }
            } else if (e.key === 'Enter' && currentQuestion === examQuestions.length - 1) {
                submitExam();
            }
        });
    </script>
</body>
</html>
