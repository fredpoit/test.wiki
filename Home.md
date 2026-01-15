<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Réveil Podcast : Vrai ou Faux</title>
    <style>
        :root { --primary: #6c5ce7; --success: #00b894; --bg: #f9f9fb; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: var(--bg); display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
        .card { background: white; padding: 2rem; border-radius: 20px; box-shadow: 0 15px 35px rgba(0,0,0,0.1); text-align: center; width: 350px; border: 1px solid #eee; }
        h2 { color: #2d3436; margin-bottom: 0.5rem; }
        .filter-tag { font-size: 0.8rem; background: #dfe6e9; padding: 3px 10px; border-radius: 10px; color: #636e72; }
        input[type="time"] { font-size: 2.5rem; padding: 10px; margin: 20px 0; border: 2px solid var(--primary); border-radius: 12px; color: #2d3436; outline: none; width: 80%; text-align: center; }
        button { background: var(--primary); color: white; border: none; padding: 15px 30px; border-radius: 12px; cursor: pointer; font-size: 1.1rem; font-weight: bold; width: 100%; transition: all 0.3s; }
        button:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(108, 92, 231, 0.4); }
        button.armed { background: var(--success); box-shadow: 0 5px 15px rgba(0, 184, 148, 0.4); }
        #status { margin-top: 20px; font-size: 0.9rem; color: #636e72; min-height: 1.2rem; line-height: 1.4; }
        #current-track { margin-top: 15px; font-weight: 600; color: var(--primary); font-size: 0.9rem; }
        audio { width: 100%; margin-top: 20px; }
    </style>
</head>
<body>

<div class="card">
    <h2>Réveil Podcast</h2>
    <span class="filter-tag">Filtre : "vrai ou faux"</span>
    <br>
    <input type="time" id="alarmTime" value="08:00">
    <br>
    <button id="activateBtn">🔔 Armer le réveil</button>
    <div id="status">Connexion au flux RSS...</div>
    <div id="current-track"></div>
    <audio id="audioPlayer" controls style="display:none;"></audio>
</div>

<script>
    const rssUrl = "https://feeds.audiomeans.fr/feed/9a12cead-cae4-4450-806a-ec7ebfbd14af.xml";
    const filterKeyword = "vrai ou faux";
    let episodes = [];
    let isArmed = false;

    // 1. Charger et filtrer les épisodes avec Solution 1 (corsproxy.io)
    async function loadPodcasts() {
        const statusEl = document.getElementById('status');
        // corsproxy.io est une alternative robuste à allorigins
        const proxyUrl = "https://corsproxy.io/?" + encodeURIComponent(rssUrl);

        try {
            const response = await fetch(proxyUrl);
            if (!response.ok) throw new Error('Réponse réseau non valide');
            
            const xmlText = await response.text();
            const parser = new DOMParser();
            const xml = parser.parseFromString(xmlText, "text/xml");
            const items = xml.querySelectorAll("item");
            
            episodes = [];
            items.forEach(item => {
                const title = item.querySelector("title").textContent;
                const enclosure = item.querySelector("enclosure");
                
                if (enclosure && title.toLowerCase().includes(filterKeyword.toLowerCase())) {
                    episodes.push({
                        title: title,
                        url: enclosure.getAttribute("url")
                    });
                }
            });

            if (episodes.length > 0) {
                statusEl.innerHTML = `✅ Flux chargé.<br><strong>${episodes.length}</strong> épisodes filtrés prêts.`;
            } else {
                statusEl.innerText = "❌ Aucun épisode trouvé avec ce titre.";
            }
        } catch (error) {
            statusEl.innerText = "⚠️ Erreur de chargement. Vérifiez votre connexion ou essayez de désactiver vos extensions de blocage.";
            console.error("Erreur détaillée:", error);
        }
    }

    // 2. Armer le réveil
    const activateBtn = document.getElementById('activateBtn');
    activateBtn.addEventListener('click', () => {
        if (episodes.length === 0) {
            alert("Veuillez attendre la fin du chargement des épisodes.");
            return;
        }
        
        isArmed = true;
        activateBtn.innerText = "⌛ Réveil programmé";
        activateBtn.classList.add('armed');
        document.getElementById('status').innerText = "L'onglet doit rester ouvert. Le son est déverrouillé.";
        
        // Déverrouillage sonore obligatoire pour le navigateur
        const player = document.getElementById('audioPlayer');
        player.src = ""; // Vide au début
        player.play().catch(() => {}); 
        player.pause();
    });

    // 3. Boucle de vérification (toutes les secondes)
    setInterval(() => {
        if (!isArmed || episodes.length === 0) return;

        const now = new Date();
        const currentTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
        const targetTime = document.getElementById('alarmTime').value;

        // On déclenche quand l'heure et la minute correspondent (à la seconde 0)
        if (currentTime === targetTime && now.getSeconds() === 0) {
            playRandom();
        }
    }, 1000);

    function playRandom() {
        const player = document.getElementById('audioPlayer');
        const trackInfo = document.getElementById('current-track');
        
        // Sélection aléatoire
        const randomEpisode = episodes[Math.floor(Math.random() * episodes.length)];

        player.src = randomEpisode.url;
        player.style.display = "block";
        trackInfo.innerText = "🔊 " + randomEpisode.title;
        
        player.play().catch(err => {
            document.getElementById('status').innerText = "Erreur de lecture. Cliquez sur la page.";
            console.error(err);
        });

        isArmed = false; // Désarmé pour éviter de relancer pendant la même minute
        activateBtn.innerText = "🔔 Ré-armer le réveil";
        activateBtn.classList.remove('armed');
    }

    // Lancement au chargement de la page
    loadPodcasts();
</script>

</body>
</html>