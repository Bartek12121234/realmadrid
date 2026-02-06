<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>Real Madrid & Manchester United – Fan Zone</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    transition: background-color 1.2s ease-in-out;
    background-color: #0b8f2f;
}
body.real-mode { background-color: #0b8f2f; }
body.united-mode { background-color: #8b0000; }

#logo {
    width: 120px;
    height: 120px;
    margin: 20px auto 10px auto;
    display: block;
    transition: transform 1s ease, filter 1s ease;
}
body.real-mode #logo {
    content: url('https://upload.wikimedia.org/wikipedia/en/5/56/Real_Madrid_CF.svg');
    transform: rotate(0deg);
    filter: drop-shadow(0 0 10px white);
}
body.united-mode #logo {
    content: url('https://upload.wikimedia.org/wikipedia/en/7/7a/Manchester_United_FC_crest.svg');
    transform: rotate(360deg);
    filter: drop-shadow(0 0 10px yellow);
}

nav {
    display: flex;
    flex-wrap: wrap;
    background: rgba(0,0,0,0.7);
    padding: 10px;
    gap: 10px;
}
nav button {
    background: white;
    color: black;
    padding: 8px 16px;
    border: none;
    cursor: pointer;
    font-weight: bold;
    border-radius: 5px;
}

.section {
    display: none;
    padding: 20px;
    background: rgba(0,0,0,0.6);
    margin: 20px;
    border-radius: 10px;
}

#pitch {
    width: 100%;
    height: 500px;
    background: #0a7a29;
    border: 2px solid white;
    border-radius: 10px;
    position: relative;
    margin-bottom: 10px;
}
#bench {
    width: 100%;
    min-height: 120px;
    background: rgba(0,0,0,0.5);
    border: 2px dashed white;
    border-radius: 10px;
    position: relative;
    padding-top: 20px;
}
#bench-label {
    position: absolute;
    top: 0;
    left: 10px;
    font-size: 14px;
    font-weight: bold;
}

.player {
    width: 100px;
    padding: 5px;
    background: rgba(255,255,255,0.85);
    color: black;
    border-radius: 10px;
    position: absolute;
    cursor: grab;
    text-align: center;
    font-weight: bold;
    box-shadow: 0 0 5px black;
}

table {
    width: 100%;
    border-collapse: collapse;
    color: white;
}
table td, table th {
    border: 1px solid white;
    padding: 8px;
}

#stats-container {
    display: flex;
    gap: 20px;
}
#stats-list {
    width: 40%;
    max-height: 400px;
    overflow-y: auto;
    border-right: 1px solid white;
    padding-right: 10px;
}
#stats-details {
    width: 60%;
}
.stats-player {
    padding: 6px;
    margin-bottom: 4px;
    background: rgba(255,255,255,0.1);
    cursor: pointer;
    border-radius: 5px;
}
.stats-player:hover {
    background: rgba(255,255,255,0.25);
}

/* ukrywanie przycisków zależnie od trybu */
.real-nav { display: inline-block; }
.united-nav { display: none; }
body.united-mode .real-nav { display: none; }
body.united-mode .united-nav { display: inline-block; }
body.real-mode .united-nav { display: none; }
</style>
</head>

<body class="real-mode">

<img id="logo">

<nav>
    <!-- przyciski Real -->
    <button class="real-nav" onclick="showSection('home-real')">Strona główna Real</button>
    <button class="real-nav" onclick="showSection('squad')">Ustawianie składu</button>
    <button class="real-nav" onclick="showSection('calendar')">Kalendarz</button>
    <button class="real-nav" onclick="showSection('trophies-real')">Puchary Realu</button>
    <button class="real-nav" onclick="showSection('stats')">Panel statystyk</button>

    <!-- przyciski United -->
    <button class="united-nav" onclick="showSection('home-united')">Strona główna United</button>
    <button class="united-nav" onclick="showSection('trophies-united')">Puchary United</button>

    <!-- przełączniki trybów -->
    <button onclick="setRealMode()">Tryb Real Madrid</button>
    <button onclick="setUnitedMode()">Tryb Manchester United</button>
</nav>

<!-- STRONA GŁÓWNA REAL -->
<div id="home-real" class="section" style="display:block;">
    <h1>Real Madrid Club de Fútbol</h1>
    <p style="font-size:18px; line-height:1.6;">
        Real Madrid to jeden z najbardziej utytułowanych klubów w historii futbolu, symbol zwycięstwa,
        elegancji i mentalności „nigdy się nie poddawaj”. Klub z Santiago Bernabéu zdobył rekordową liczbę
        Pucharów Europy i od dekad przyciąga największe gwiazdy piłki nożnej...
    </p>
</div>

<!-- SKŁAD REAL -->
<div id="squad" class="section">
    <h2>Ustawianie składu – sezon 2025/26</h2>
    <label>Formacja:</label>
    <select id="formation">
        <option value="4-3-3">4-3-3</option>
        <option value="4-4-2">4-4-2</option>
        <option value="4-2-3-1">4-2-3-1</option>
    </select>
    <button onclick="applyFormation()">Ustaw formację</button>

    <div id="pitch"></div>
    <div id="bench">
        <div id="bench-label">Ławka rezerwowych – przeciągaj piłkarzy na boisko</div>
    </div>
</div>

<!-- KALENDARZ REAL -->
<div id="calendar" class="section">
    <h2>Kalendarz meczów 2025/26</h2>
    <table>
        <tr><th>Miesiąc</th><th>Mecze</th></tr>
        <tr><td>Sierpień</td><td>17 Mallorca (A), 24 Osasuna (H), 31 Getafe (A)</td></tr>
        <tr><td>Wrzesień</td><td>14 Betis (H), 21 Girona (A), 28 Las Palmas (H)</td></tr>
        <tr><td>Październik</td><td>5 Valencia (A), 19 Barcelona (H), 26 Almeria (A)</td></tr>
        <tr><td>Listopad</td><td>2 Villarreal (H), 9 Celta (A), 23 Sevilla (H), 30 Real Sociedad (A)</td></tr>
        <tr><td>Grudzień</td><td>7 Celta (H), 14 Alaves (A), 21 Sevilla (A)</td></tr>
        <tr><td>Styczeń</td><td>4 Betis (A), 11 Atletico Club (H), 18 Osasuna (A), 25 Rayo Vallecano (H)</td></tr>
        <tr><td>Luty</td><td>1 Girona (H), 8 Real Sociedad (H), 15 Getafe (H), 22 Celta (A)</td></tr>
        <tr><td>Marzec</td><td>1 Mallorca (H), 8 Elche (A), 15 Atletico (A)</td></tr>
        <tr><td>Kwiecień</td><td>5 Barcelona (A), 12 Almeria (H), 19 Valencia (H), 26 Las Palmas (A)</td></tr>
        <tr><td>Maj</td><td>3 Villarreal (A), 10 Elche (H), 17 Rayo Vallecano (A), 24 Atletico Club (A)</td></tr>
    </table>
</div>

<!-- PUCHARY REAL -->
<div id="trophies-real" class="section">
    <h2>Puchary Realu Madryt</h2>
    <table>
        <tr><th>Puchar</th><th>Liczba</th><th>Ostatnia wygrana</th></tr>
        <tr><td>Liga Mistrzów</td><td>15</td><td>2024</td></tr>
        <tr><td>La Liga</td><td>36</td><td>2023</td></tr>
        <tr><td>Puchar Króla</td><td>20</td><td>2023</td></tr>
        <tr><td>Superpuchar Europy</td><td>5</td><td>2022</td></tr>
        <tr><td>Klubowe MŚ</td><td>8</td><td>2023</td></tr>
    </table>
</div>

<!-- PANEL STATYSTYK REAL -->
<div id="stats" class="section">
    <h2>Panel statystyk – Real Madrid</h2>
    <div id="stats-container">
        <div id="stats-list"></div>
        <div id="stats-details">
            <h3>Szczegóły zawodnika</h3>
            <div id="stats-content">Wybierz piłkarza z listy po lewej.</div>
        </div>
    </div>
</div>

<!-- STRONA GŁÓWNA MANCHESTER UNITED -->
<div id="home-united" class="section">
    <h1>Manchester United Football Club</h1>
    <p style="font-size:18px; line-height:1.6;">

        Manchester United to jeden z najbardziej legendarnych, wpływowych i rozpoznawalnych klubów piłkarskich w historii sportu. 
        Jego początki sięgają roku 1878, kiedy powstał jako Newton Heath LYR Football Club – drużyna pracowników kolei Lancashire and Yorkshire Railway. 
        Klub przez wiele lat zmagał się z problemami finansowymi i organizacyjnymi, aż w 1902 roku został przejęty przez nowych właścicieli, 
        zmienił nazwę na Manchester United i rozpoczął drogę ku wielkości. Już w 1908 roku zdobył pierwsze mistrzostwo Anglii, 
        a rok później pierwszy Puchar Anglii, co zapoczątkowało budowę jego sportowej tożsamości.

        Prawdziwa transformacja klubu nastąpiła jednak po II wojnie światowej, kiedy stery objął legendarny Matt Busby. 
        Jego wizja opierała się na odważnym, ofensywnym futbolu oraz wychowywaniu młodych talentów. 
        To właśnie Busby stworzył słynnych „Busby Babes” – drużynę pełną młodych, genialnych piłkarzy, 
        którzy zachwycali Anglię i Europę. Niestety, ich historia została tragicznie przerwana katastrofą lotniczą w Monachium w 1958 roku, 
        w której zginęło ośmiu zawodników United. Był to jeden z najczarniejszych dni w historii futbolu, 
        ale jednocześnie moment, który ukształtował niezwykłą tożsamość klubu – ducha walki, odbudowy i nieustępliwości.

        Matt Busby, mimo osobistej tragedii i ogromnych strat, zdecydował się odbudować drużynę niemal od zera. 
        Jego wysiłki zostały nagrodzone w 1968 roku, kiedy Manchester United jako pierwszy angielski klub w historii zdobył Puchar Europy, 
        pokonując w finale Benficę 4:1 na Wembley. W tamtej drużynie błyszczeli George Best, Bobby Charlton i Denis Law – 
        trójka, która do dziś uważana jest za jedną z najlepszych w historii futbolu. 
        Ten triumf był nie tylko sukcesem sportowym, ale także symbolicznym domknięciem rany po tragedii monachijskiej.

        Po odejściu Busby’ego klub przechodził trudniejsze lata, aż w 1986 roku zatrudniono Alexa Fergusona. 
        To właśnie on stworzył najbardziej dominującą drużynę w historii angielskiej piłki. 
        Pod jego wodzą Manchester United zdobył 13 tytułów mistrza Anglii, 5 Pucharów Anglii, 4 Puchary Ligi, 
        2 Ligi Mistrzów oraz wiele innych trofeów. Ferguson zbudował kilka wielkich drużyn – od zespołu z Cantona na początku lat 90., 
        przez słynną „Class of ’92” z Ryanem Giggsem, Paulem Scholesem, Davidem Beckhamem, Nicky’m Buttem i braćmi Neville, 
        aż po drużynę z Cristiano Ronaldo, Waynem Rooneyem i Rio Ferdinandem, która w 2008 roku zdobyła Ligę Mistrzów.

        Manchester United stał się w tym czasie globalną marką, symbolem ofensywnego futbolu, spektakularnych remontad i goli w doliczonym czasie gry. 
        Finał Ligi Mistrzów z 1999 roku, wygrany 2:1 z Bayernem Monachium po dwóch bramkach w doliczonym czasie, 
        jest jednym z najbardziej pamiętnych meczów w historii futbolu i idealnie oddaje charakter klubu – „do końca, walczymy do końca”.

        Po odejściu Fergusona w 2013 roku klub wszedł w okres przebudowy. 
        Kolejni menedżerowie – David Moyes, Louis van Gaal, José Mourinho, Ole Gunnar Solskjær i inni – próbowali przywrócić dawną świetność, 
        z różnym skutkiem. Mimo braku dominacji w lidze, Manchester United nadal pozostaje jednym z największych klubów świata, 
        z ogromną bazą kibiców na wszystkich kontynentach, potężną historią i stadionem Old Trafford, nazywanym „Teatrem Marzeń”.

        Historia Manchesteru United to opowieść o wzlotach i upadkach, tragediach i triumfach, legendach i nowych pokoleniach. 
        To klub, który nie tylko wygrywał trofea, ale też kształtował kulturę futbolu, wychowywał ikony sportu i inspirował miliony ludzi. 
        Niezależnie od aktualnej formy, Manchester United pozostaje symbolem pasji, lojalności i wiary w to, że nawet po najcięższym upadku można się podnieść i wrócić na szczyt.
    </p>
</div>

<!-- PUCHARY UNITED -->
<div id="trophies-united" class="section">
    <h2>Puchary Manchester United</h2>
    <table>
        <tr><th>Puchar</th><th>Liczba</th><th>Ostatnia wygrana</th></tr>
        <tr><td>Liga Mistrzów</td><td>3</td><td>2008</td></tr>
        <tr><td>Premier League</td><td>20</td><td>2013</td></tr>
        <tr><td>FA Cup</td><td>13</td><td>2024</td></tr>
        <tr><td>League Cup</td><td>6</td><td>2023</td></tr>
        <tr><td>Europa League</td><td>1</td><td>2017</td></tr>
        <tr><td>Klubowe MŚ</td><td>2</td><td>2008</td></tr>
    </table>
</div>

<script>
function showSection(id) {
    document.querySelectorAll('.section').forEach(s => s.style.display = 'none');
    document.getElementById(id).style.display = 'block';
}

function setRealMode() {
    document.body.classList.remove("united-mode");
    document.body.classList.add("real-mode");

    showSection('home-real');
}

function setUnitedMode() {
    document.body.classList.remove("real-mode");
    document.body.classList.add("united-mode");

    showSection('home-united');
}

const players = [
    { name: "Thibaut Courtois", img: "https://upload.wikimedia.org/wikipedia/commons/7/7c/Thibaut_Courtois_2021.jpg", pos: "GK" },
    { name: "Andriy Lunin", img: "https://upload.wikimedia.org/wikipedia/commons/4/4b/Andriy_Lunin_2023.jpg", pos: "GK" },

    { name: "Éder Militão", img: "https://upload.wikimedia.org/wikipedia/commons/4/4e/Eder_Militao_2021.jpg", pos: "DEF" },
    { name: "Antonio Rüdiger", img: "https://upload.wikimedia.org/wikipedia/commons/3/3f/Antonio_R%C3%BCdiger_2022.jpg", pos: "DEF" },
    { name: "David Alaba", img: "https://upload.wikimedia.org/wikipedia/commons/4/4e/David_Alaba_2018.jpg", pos: "DEF" },
    { name: "Ferland Mendy", img: "https://upload.wikimedia.org/wikipedia/commons/3/3a/Ferland_Mendy_2021.jpg", pos: "DEF" },
    { name: "Dani Carvajal", img: "https://upload.wikimedia.org/wikipedia/commons/9/9d/Dani_Carvajal_2018.jpg", pos: "DEF" },
    { name: "Fran García", img: "https://upload.wikimedia.org/wikipedia/commons/4/4f/Fran_Garc%C3%ADa_2023.jpg", pos: "DEF" },
    { name: "Trent Alexander-Arnold", img: "https://upload.wikimedia.org/wikipedia/commons/6/6e/Trent_Alexander-Arnold_2021.jpg", pos: "DEF" },
    { name: "Pablo Ramón Huijsen", img: "https://upload.wikimedia.org/wikipedia/commons/1/1c/Dean_Huijsen_2023.jpg", pos: "DEF" },
    { name: "Marc Carreras", img: "https://upload.wikimedia.org/wikipedia/commons/8/8f/Marc_Carreras_2024.jpg", pos: "DEF" },

    { name: "Aurélien Tchouaméni", img: "https://upload.wikimedia.org/wikipedia/commons/3/3e/Aur%C3%A9lien_Tchouam%C3%A9ni_2022.jpg", pos: "MID" },
    { name: "Federico Valverde", img: "https://upload.wikimedia.org/wikipedia/commons/3/3e/Federico_Valverde_2021.jpg", pos: "MID" },
    { name: "Eduardo Camavinga", img: "https://upload.wikimedia.org/wikipedia/commons/4/4f/Eduardo_Camavinga_2021.jpg", pos: "MID" },
    { name: "Jude Bellingham", img: "https://upload.wikimedia.org/wikipedia/commons/4/4e/Jude_Bellingham_2023.jpg", pos: "MID" },
    { name: "Arda Güler", img: "https://upload.wikimedia.org/wikipedia/commons/5/5f/Arda_G%C3%BCler_2023.jpg", pos: "MID" },
    { name: "Brahim Díaz", img: "https://upload.wikimedia.org/wikipedia/commons/3/3a/Brahim_Diaz_2023.jpg", pos: "MID" },
    { name: "Franco Mastantuono", img: "https://upload.wikimedia.org/wikipedia/commons/4/4a/Franco_Mastantuono_2024.jpg", pos: "MID" },

    { name: "Vinícius Júnior", img: "https://upload.wikimedia.org/wikipedia/commons/5/5e/Vinicius_Junior_2022.jpg", pos: "ATT" },
    { name: "Rodrygo", img: "https://upload.wikimedia.org/wikipedia/commons/4/4e/Rodrygo_2022.jpg", pos: "ATT" },
    { name: "Kylian Mbappé", img: "https://upload.wikimedia.org/wikipedia/commons/a/a8/Kylian_Mbapp%C3%A9_2022.jpg", pos: "ATT" }
];

const pitch = document.getElementById("pitch");
const bench = document.getElementById("bench");

function makeDraggable(div) {
    div.onmousedown = function(e) {
        const el = this;
        function move(ev) {
            el.style.left = ev.pageX - 60 + "px";
            el.style.top = ev.pageY - 40 + "px";
        }
        document.addEventListener("mousemove", move);
        document.addEventListener("mouseup", () => {
            document.removeEventListener("mousemove", move);
        }, { once: true });
    };
}

function initPlayers() {
    players.forEach((p, i) => {
        const div = document.createElement("div");
        div.className = "player";
        div.dataset.name = p.name;
        div.dataset.pos = p.pos;
        div.style.top = (30 + (i % 3) * 90) + "px";
        div.style.left = (10 + Math.floor(i / 3) * 110) + "px";
        div.innerHTML = `
            <img src="${p.img}" style="width:60px;height:60px;border-radius:50%;border:2px solid black;">
            <div style="font-size:11px;margin-top:5px;">${p.name}</div>
        `;
        makeDraggable(div);
        bench.appendChild(div);
    });
}

function applyFormation() {
    const formation = document.getElementById("formation").value;
    const pitchRect = pitch.getBoundingClientRect();
    const allDivs = Array.from(document.querySelectorAll('.player'));

    const gk = players.filter(p => p.pos === "GK");
    const def = players.filter(p => p.pos === "DEF");
    const mid = players.filter(p => p.pos === "MID");
    const att = players.filter(p => p.pos === "ATT");

    allDivs.forEach(d => {
        if (d.parentElement === pitch) pitch.removeChild(d);
    });

    function placeLine(list, yPercent) {
        const y = pitchRect.height * yPercent;
        const step = pitchRect.width / (list.length + 1);
        list.forEach((p, i) => {
            const div = allDivs.find(d => d.dataset.name === p.name);
            if (!div) return;
            pitch.appendChild(div);
            div.style.top = (pitch.offsetTop + y - 40) + "px";
            div.style.left = (step * (i + 1) - 50) + "px";
        });
    }

    if (gk[0]) placeLine([gk[0]], 0.1);

    if (formation === "4-3-3") {
        placeLine(def.slice(0,4), 0.3);
        placeLine(mid.slice(0,3), 0.5);
        placeLine(att.slice(0,3), 0.7);
    } else if (formation === "4-4-2") {
        placeLine(def.slice(0,4), 0.3);
        placeLine(mid.slice(0,4), 0.5);
        placeLine(att.slice(0,2), 0.7);
    } else if (formation === "4-2-3-1") {
        placeLine(def.slice(0,4), 0.3);
        placeLine(mid.slice(0,2), 0.45);
        placeLine(mid.slice(2,5), 0.6);
        placeLine(att.slice(0,1), 0.75);
    }
}

function initStatsPanel() {
    const list = document.getElementById("stats-list");
    const content = document.getElementById("stats-content");
    players.forEach(p => {
        const div = document.createElement("div");
        div.className = "stats-player";
        div.textContent = p.name + " (" + p.pos + ")";
        div.onclick = () => {
            content.innerHTML = `
                <h4>${p.name}</h4>
                <p><b>Pozycja:</b> ${p.pos}</p>
                <p><b>Przykładowe statystyki (fikcyjne):</b></p>
                <ul>
                    <li>Występy: 34</li>
                    <li>Bramki/asysty: 12 / 9</li>
                    <li>Średnia ocena: 7.8</li>
                    <li>Kluczowe podania: 2.3 na mecz</li>
                </ul>
            `;
        };
        list.appendChild(div);
    });
}

initPlayers();
initStatsPanel();
</script>

</body>
</html>
