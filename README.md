<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MT Cosse | Motormechanica</title>

<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">

<style>

:root{
    --bg:#0d0d0d;
    --bg-secondary:#181818;
    --card:#202020;
    --accent:#ff7a00;
    --text:#f4f4f4;
    --text-secondary:#bfbfbf;
    --border:#303030;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    font-family:'Roboto',sans-serif;
    background:var(--bg);
    color:var(--text);
    line-height:1.6;
}

.container{
    width:90%;
    max-width:1200px;
    margin:auto;
}

header{
    position:fixed;
    width:100%;
    top:0;
    z-index:1000;
    background:rgba(10,10,10,0.95);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--border);
}

.navbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 0;
}

.logo{
    display:flex;
    align-items:center;
}

.logo img{
    width:230px;
    height:auto;
    max-height:85px;
    object-fit:contain;
    border-radius:0;
}

nav ul{
    display:flex;
    list-style:none;
    gap:25px;
}

nav a{
    text-decoration:none;
    color:white;
    transition:0.3s;
}

nav a:hover{
    color:var(--accent);
}

.hero{
    min-height:100vh;
    background:
    linear-gradient(rgba(0,0,0,0.75),rgba(0,0,0,0.75)),
    url("https://images.unsplash.com/photo-1517846693594-1567da72af75?q=80&w=1920");
    background-size:cover;
    background-position:center;
    display:flex;
    align-items:center;
    text-align:center;
}

.hero-content{
    max-width:850px;
    margin:auto;
}

.hero h2{
    font-size:3.5rem;
    margin-bottom:20px;
}

.hero p{
    font-size:1.2rem;
    color:var(--text-secondary);
    margin-bottom:35px;
}

.btn{
    display:inline-block;
    background:var(--accent);
    color:white;
    text-decoration:none;
    padding:15px 35px;
    border-radius:6px;
    font-weight:700;
    transition:0.3s;
}

.btn:hover{
    background:#ff9333;
}

section{
    padding:90px 0;
}

.section-title{
    text-align:center;
    color:var(--accent);
    margin-bottom:50px;
    font-size:2.3rem;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:25px;
}

.card{
    background:var(--card);
    border:1px solid var(--border);
    border-radius:12px;
    padding:30px;
}

.card h3{
    color:var(--accent);
    margin-bottom:15px;
}

.about{
    background:var(--bg-secondary);
}

.about p{
    max-width:900px;
    margin:auto;
    text-align:center;
    font-size:1.1rem;
}

.brands{
    margin-top:40px;
    text-align:center;
}

.brands span{
    display:inline-block;
    background:#252525;
    margin:5px;
    padding:10px 18px;
    border-radius:6px;
}

.before-after-grid{
    display:grid;
    gap:25px;
    grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
}

.before-after{
    background:var(--card);
    border-radius:12px;
    border:1px solid var(--border);
    padding:25px;
}

.before-after h3{
    color:var(--accent);
    margin-bottom:15px;
}

.status{
    margin:12px 0;
}

.status strong{
    color:var(--accent);
}

.appointment{
    background:var(--bg-secondary);
}

form{
    max-width:700px;
    margin:auto;
    display:grid;
    gap:15px;
}

input,
select,
textarea{
    background:#111;
    border:1px solid var(--border);
    color:white;
    padding:15px;
    border-radius:8px;
    font-size:1rem;
}

button{
    border:none;
    background:var(--accent);
    color:white;
    padding:16px;
    border-radius:8px;
    font-size:1rem;
    font-weight:bold;
    cursor:pointer;
}

button:hover{
    background:#ff9333;
}

.contact-box{
    background:var(--card);
    border:1px solid var(--border);
    border-radius:12px;
    text-align:center;
    max-width:700px;
    margin:auto;
    padding:30px;
}

.contact-box p{
    margin-bottom:15px;
}

footer{
    border-top:1px solid var(--border);
    text-align:center;
    padding:30px;
    color:#999;
}

.mobile-note{
    display:none;
}

@media (max-width:768px){

    .navbar{
        flex-direction:column;
        gap:12px;
        padding:10px 0;
    }

    .logo img{
        width:160px;
        max-height:65px;
    }

    nav ul{
        gap:12px;
        font-size:0.9rem;
        flex-wrap:wrap;
        justify-content:center;
    }

    .hero h2{
        font-size:2.3rem;
    }

    .hero p{
        font-size:1rem;
    }

    section{
        padding:70px 0;
    }

    .mobile-note{
        display:block;
    }
}

</style>
</head>

<body>

<header>

<div class="container navbar">

<div class="logo">
    <img src="images/mt-cosse-logo.png" alt="MT Cosse - Motormechanica">
</div>

<nav>
<ul>
<li><a href="#diensten">Diensten</a></li>
<li><a href="#over">Over</a></li>
<li><a href="#voorna">Voor & Na</a></li>
<li><a href="#afspraak">Afspraak</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

</div>

</header>

<section class="hero">

<div class="container hero-content">

<h2>Motormechanica met passie en vakkennis</h2>

<p>
Onderhoud, herstellingen, diagnoses en technische ondersteuning
voor motorliefhebbers die hun machine aan een vakman willen
toevertrouwen.
<br><br>
Specialisatie in oudere Japanse motoren,
maar ook Europese en moderne motoren zijn van harte welkom.
</p>

<a href="#afspraak" class="btn">
Maak een afspraak
</a>

</div>

</section>

<section id="diensten">

<div class="container">

<h2 class="section-title">Onze Diensten</h2>

<div class="services">

<div class="card">
<h3>Onderhoud</h3>
<p>Klein en groot onderhoud volgens de behoeften van jouw motor.</p>
</div>

<div class="card">
<h3>Herstellingen</h3>
<p>
Van eenvoudige reparaties tot complexe mechanische problemen.
Wij zorgen ervoor dat alles correct wordt opgelost.
</p>
</div>

<div class="card">
<h3>Bandenservice</h3>
<p>
Bandenvervanging, montage en nauwkeurig uitbalanceren
voor een veilige rit.
</p>
</div>

<div class="card">
<h3>Diagnose & Advies</h3>
<p>
Heb je vragen of een technisch probleem?
Neem gerust contact op.
</p>
</div>

</div>

</div>

</section>

<section id="over" class="about">

<div class="container">

<h2 class="section-title">Over MT Cosse</h2>

<p>
Ik ben een technieker/mechanieker die met de nodige zorg,
interesse en professioneel te werk gaat aan je geliefde motor.

<br><br>

Of het nu onderhoud, herstellingen of diagnoses zijn,
hier is geen werk te groot of te klein.

<br><br>

Wij bieden een goede service aan tegen betaalbare prijzen.
</p>

<div class="brands">

<span>Honda</span>
<span>Yamaha</span>
<span>Suzuki</span>
<span>Kawasaki</span>
<span>BMW</span>
<span>Triumph</span>
<span>Ducati</span>
<span>KTM</span>
<span>Moto Guzzi</span>

</div>

</div>

</section>

<section id="voorna">

<div class="container">

<h2 class="section-title">Voor & Na</h2>

<div class="before-after-grid">

<div class="before-after">

<h3>Honda CB750 Carburatorrevisie</h3>

<div class="status">
<strong>Voor:</strong>
Slechte stationairloop, vervuilde carburatoren en vermogensverlies.
</div>

<div class="status">
<strong>Na:</strong>
Ultrasoon gereinigd, nieuwe dichtingen geplaatst en gesynchroniseerd.
</div>

</div>

<div class="before-after">

<h3>Yamaha XJ900 Voorvork</h3>

<div class="status">
<strong>Voor:</strong>
Olielekken en slechte demping.
</div>

<div class="status">
<strong>Na:</strong>
Nieuwe keerringen geplaatst en vorkolie vervangen.
</div>

</div>

<div class="before-after">

<h3>Suzuki Bandit Bandenservice</h3>

<div class="status">
<strong>Voor:</strong>
Versleten banden met onregelmatige slijtage.
</div>

<div class="status">
<strong>Na:</strong>
Nieuwe banden gemonteerd en professioneel uitgebalanceerd.
</div>

</div>

</div>

</div>

</section>

<section id="afspraak" class="appointment">

<div class="container">

<h2 class="section-title">Maak een Afspraak</h2>

<form action="https://formsubmit.co/Mtcosse@gmail.com" method="POST">

    <input type="hidden" name="_next" value="https://mtcosse.be/bedankt.html">

    <!-- FormSubmit instellingen -->
    <input type="hidden" name="_subject" value="Nieuwe afspraakaanvraag via MT Cosse">
    <input type="hidden" name="_next" value="bedankt.html">
    <input type="hidden" name="_captcha" value="false">

    <input type="text" name="_honey" style="display:none">

    <!-- Gegevens klant -->
    <input
        type="text"
        name="naam"
        placeholder="Naam"
        required
    >

    <input
        type="email"
        name="email"
        placeholder="E-mailadres"
        required
    >

    <input
        type="tel"
        name="telefoon"
        placeholder="Telefoonnummer"
        required
    >

    <input
        type="text"
        name="motor"
        placeholder="Merk en model motor"
        required
    >

    <!-- Dienst -->
    <select name="dienst" required>
        <option value="">Kies een dienst</option>
        <option value="Onderhoud">Onderhoud</option>
        <option value="Herstelling">Herstelling</option>
        <option value="Bandenservice">Bandenservice</option>
        <option value="Diagnose">Diagnose</option>
        <option value="Andere vraag">Andere vraag</option>
    </select>

    <!-- Gewenste datum -->
    <input
        type="date"
        name="datum"
        required
    >

    <!-- Omschrijving -->
    <textarea
        name="bericht"
        rows="5"
        placeholder="Omschrijf kort je vraag of probleem"
    ></textarea>

    <button type="submit">
        Afspraak aanvragen
    </button>

</form>




<form onsubmit="window.location.href='bedankt.html'; return false;">

    <input type="hidden" name="_next" value="https://mtcosse.be/bedankt.html">

    <input type="text" name="naam" placeholder="Naam" required>

    <input type="email" name="email" placeholder="E-mailadres" required>

    <input type="tel" name="telefoon" placeholder="Telefoonnummer" required>

    <button type="submit">
        Afspraak aanvragen
    </button>

</form>

</div>

</section>

<section id="contact">

<div class="container">

<h2 class="section-title">Contact</h2>

<div class="contact-box">

<p><strong>MT COSSE</strong></p>

<p>
Motorstraat 27<br>
1500 Testgem<br>
België
</p>

<p>
📧 levicosijns@gmail.com
</p>

<p>
📞 +32xxxxxxx
</p>

</div>

</div>

</section>

<footer>

© 2026 MT Cosse | Motormechanica - Onderhoud - Herstellingen - Diagnoses

</footer>

</body>
</html>