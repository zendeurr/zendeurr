<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Zendeurr — systèmes de données temps réel · Paris">
</div>

Étudiant en informatique à Paris. Je construis des **systèmes de données temps réel appliqués aux marchés crypto** : collecte on-chain, détection de signaux, backtest.

Des projets personnels, pas des exercices d'école — ils tournent sur VPS, ils écrivent en base, et je les juge sur des chiffres plutôt que sur des captures d'écran.

**Je cherche une alternance en développement / ingénierie de données pour la rentrée 2027.**

---

## `01` Stack

```
LANGAGES    Python 3.14 · TypeScript · SQL · GLSL
BACKEND     FastAPI · asyncio · WebSockets · SQLAlchemy 2.0 (async) · Flask
DONNÉES     PostgreSQL · SQLite · schémas append-only · analyse SQL
FRONT       React · Next.js · Tailwind · Three.js / React Three Fiber · Recharts
ON-CHAIN    Solana — logsSubscribe, décodage d'events pump.fun · API Hyperliquid
INFRA       Docker · Docker Compose · VPS Linux · Git
```

---

## `02` Projets

<sub>Ces dépôts sont privés — ce sont des outils en cours d'exploitation. Accès en lecture sur demande dans le cadre d'un entretien.</sub>

### mach1ne — détection de memecoins sur Solana

`Python 3.14` `asyncio` `PostgreSQL` `Docker` `WebSocket` — *étage 1 déployé sur VPS*

- Funnel à 3 étages : firehose pump.fun → pré-filtre → tracking intensif. L'étage 1 encaisse **129 859 notifications en 240 s, 0 drop mesuré**.
- Le livrable n'est pas « le service tourne » mais un chiffre auquel on peut se fier : sessions horodatées, gaps de slot et compteurs de perte bornent explicitement ce qui a été raté — sans ça, le seuil de l'étage 2 se calibrerait sur du bruit.
- Coût maîtrisé par la mesure : le flux brut représentait **24× le volume réellement exploité**, d'où une source primaire gratuite et un échantillonnage déterministe `sha256(mint) % 10000`, reproductible après coup.

### Générateur de sites à identité visuelle générative

`React Three Fiber` `WebGL / WebGPU` `GLSL` `FastAPI` `PostgreSQL` — *en conception*

- Un Q&A conversationnel qui produit un site à identité visuelle générative — de vrais shaders, pour les créatifs que les templates Wix/Framer plafonnent.
- Le cœur technique n'est pas l'appel au LLM mais le **génératif contraint** : le moteur ne propose que des options déjà valides (contraste WCAG ≥ 4.5:1, règles de pairing typographique), filtrées avant affichage et jamais rattrapées après coup.
- L'affinage en langage naturel passe par du function calling strict (`update_shader_param`), jamais par de la génération de code libre : c'est ce qui rend chaque modification réversible. 2 familles de shaders sur 4 prototypées.

### Whale Tracker — détection de pumps sur futures crypto

`Python asyncio` `aiohttp` `SQLite` `Flask` `Telegram Bot API`

- Scan continu des futures Binance : spike de volume + variation 1 min → alerte, puis suivi automatique à +1/+5/+15/+30 min avec capture du drawdown et du runup max.
- **658 alertes et 3 920 relevés post-alerte** en base : assez pour mesurer au lieu de supposer — sur l'échantillon analysé, les spikes ≥ 500 % rendent −0,6 % à 15 min, donc aucun edge en continuation pure.
- Le signal utile n'était pas là où je le cherchais : c'est le ratio d'épuisement `change_1m / change_1h` qui sépare les pumps qui continuent de ceux qui se retournent.

### HyperTracker — copy-trading analytique sur Hyperliquid

`FastAPI` `SQLAlchemy async` `WebSockets` `React` `Recharts`

- Leaderboard des wallets re-scoré à partir des fills réels — matching FIFO → win rate, durée de détention, style, quality score — plutôt que sur le PnL brut affiché par la plateforme.
- Un seul WebSocket sortant vers Hyperliquid, relayé en interne avec ref-counting et cache de snapshot : N clients navigateur = 1 connexion upstream.
- Moteur de backtest CPU pur (réplication d'exposition nette, PnL en VWAP, courbe d'equity) pour simuler le copy-trading d'un wallet avant d'engager un euro.

---

## `03` Méthode

- **Je mesure avant de conclure.** Un seuil posé au doigt mouillé est marqué comme tel dans le code, puis recalibré sur les données collectées.
- **Les tests tournent sur des payloads réels capturés en mainnet**, pas sur des fixtures fabriquées : le décodage binaire est l'endroit où une erreur ne lève rien et écrit des chiffres faux pendant des jours.
- **Les limites assumées sont écrites à côté du code.** Ce qui n'est pas vérifié est dit non vérifié.

---

## `04` Télémétrie

<div align="center">
  <img src="./assets/metrics.svg" width="100%" alt="129 859 notifications en 240 s · 0 drop mesuré · 658 alertes analysées · 3 920 relevés post-alerte">
</div>

<!-- Cartes github-readme-stats : leur instance publique est régulièrement hors service
     (503 DEPLOYMENT_PAUSED). Décommente ce bloc uniquement après avoir vérifié que les
     deux URL répondent bien en 200, sinon la page affiche deux images cassées.

<div align="center">
  <img height="158" alt="Statistiques GitHub de Zendeurr" src="https://github-readme-stats.vercel.app/api?username=zendeurr&show_icons=true&rank_icon=github&bg_color=0B0E14&title_color=2BD98A&text_color=8B98A6&icon_color=2BD98A&border_color=1C2430&border_radius=10">
  <img height="158" alt="Langages les plus utilisés" src="https://github-readme-stats.vercel.app/api/top-langs/?username=zendeurr&layout=compact&langs_count=6&bg_color=0B0E14&title_color=2BD98A&text_color=8B98A6&border_color=1C2430&border_radius=10">
</div>
-->

<div align="center">

<sub>Mesures relevées sur mes propres runs, pas des compteurs d'activité GitHub — l'essentiel du code vit dans des dépôts privés.</sub>

</div>

---

## `05` Contact

<div align="center">

[**zendeurr.me**](https://zendeurr.me) &nbsp;·&nbsp; [zendeurr.contact@gmail.com](mailto:zendeurr.contact@gmail.com) &nbsp;·&nbsp; Paris, France

<!-- Ajoute ton LinkedIn ici quand il est prêt :
&nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/TON-PROFIL)
-->

</div>

<br>

<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Mesuré, pas supposé">
</div>
