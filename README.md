# Julien Guézennec, `molokoloco`

Ingénieur multimédia (CNAM), développeur web depuis 1998, studio indépendant [JulienWeb.fr](https://julienweb.fr "JulienWeb.fr : site du studio") à Pantin (93).

J'ai passé cinq ans à l'agence Clark (plus de 300 sites institutionnels entre l'agence et le freelance), puis 14 ans d'ingénierie Internet R&D chez Bouygues Telecom, avec le Trophée de l'Innovation 2013. J'ai co-organisé ParisJS et Best of Web pendant six ans.

Organisme de formation déclaré (NDA 11 93 12613 93), Activateur France Num (DGE), prestataire référencé [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr "Cybermalveillance.gouv.fr : site officiel").

## Ce que je fais

| Domaine | Concrètement |
|---|---|
| **Développement web** | WordPress, Elementor Pro, WooCommerce, PrestaShop, PHP, Node.js |
| **Applications Android** | Kotlin, widgets, fonds d'écran animés, publication sur Google Play |
| **Automatisation et IA** | Scraping, pipelines, API REST, intégration de LLM, agents Claude Code |
| **SEO et GEO** | SEO technique, Schema.org, Core Web Vitals, fichiers llms.txt, GA4, GTM, Google Ads |
| **Cybersécurité** | Sites piratés, postes compromis, durcissement |
| **Formation** | IA générative, écriture de prompts, WordPress |

## Stack technique

```
Front-end   → HTML5 · CSS3 · JS · React · Vue.js · Elementor Pro
Back-end    → Node.js · PHP · WordPress · WooCommerce · PrestaShop
Mobile      → Android · Kotlin · Gradle
BDD         → MySQL · MongoDB · GraphQL
Outils      → Git · Docker · AWS · GCloud · LAMP
IA / LLM    → Claude · OpenAI · Groq · Gemini · Prompt Engineering
Env.        → Windows + WSL2 · VS Code · Chrome DevTools
```

## Projets notables

### [`FastWebStart`](https://github.com/molokoloco/FastWebStart "FastWebStart : dépôt GitHub")
Page de démarrage pour Chrome et Firefox : vos liens rangés en cartes, un seul champ pour chercher partout, des widgets sur les bords. Première version en 2011, réécrite fin 2026 sans dépendance ni serveur. L'extension ne récupère aucune donnée personnelle. [Essayer la page en ligne](https://fastwebstart.julienweb.fr/ "Essayer la page en ligne : fastwebstart.julienweb.fr, sans installation"), ou partir de l'[horloge d'exemple](https://github.com/molokoloco/fastwebstart-widget-clock "Horloge d'exemple : dépôt GitHub du widget") pour créer un widget.  
`JavaScript` · `Extension Chrome et Firefox` · `MIT`

### [`flat-clock-3d`](https://github.com/molokoloco/flat-clock-3d "flat-clock-3d : dépôt GitHub")
Horloge 3D pour Android qui s'incline avec le téléphone : fond d'écran animé et widgets, six modèles, aucune permission demandée. Ma première application sur [Google Play](https://play.google.com/store/apps/details?id=fr.julienweb.horloge "Google Play : fiche de l'application Flat Clock 3D"), née d'une horloge CSS3 de 2013. [L'histoire du projet](https://julienweb.fr/flat-clock-3d/ "L'histoire du projet : article sur julienweb.fr").  
`Kotlin` · `Android Canvas` · `MIT`

### [`htaccess-kill-switch`](https://github.com/molokoloco/htaccess-kill-switch "htaccess-kill-switch : dépôt GitHub")
Interrupteur marche/arrêt d'un site WordPress en mutualisé, que le client actionne seul en renommant un fichier. La règle vit dans `.htaccess`, au-dessus de PHP, donc elle coupe aussi un site piraté ou en erreur fatale (HTTP 503 et page de maintenance). Écrit pendant la remise en ligne d'une boutique WooCommerce piratée.  
`Apache` · `.htaccess` · `WordPress`

### [`cybermalveillance`](https://github.com/molokoloco/cybermalveillance "cybermalveillance : dépôt GitHub")
Bibliothèque des outils open source de réponse à incident que j'utilise (analyse, détection, forensic), en sous-modules git épinglés, avec la doctrine d'usage. Aucune donnée de victime dans le dépôt.  
`DFIR` · `Forensic` · `Git submodules`

### [`pc-optim`](https://github.com/molokoloco/pc-optim "pc-optim : dépôt GitHub")
Skill Claude Code de diagnostic Windows en lecture seule : disque, modèles d'IA locaux, caches de dev, doublons, applications, réseau et sécurité. Rapport Markdown et PDF, aucune modification du système.  
`PowerShell` · `Claude Code`

### [`lead-scraper-pro`](https://github.com/molokoloco/lead-scraper-pro "lead-scraper-pro : dépôt GitHub")
Pipeline de prospection B2B qui collecte sur PagesJaunes, Pappers, Google Maps, Planity, Cylex et Instagram, dédoublonne, ajoute e-mail et téléphone, reprend après une interruption et exporte un CSV pour Mailchimp ou un CRM.  
`Node.js` · `Playwright`

### [`ia-dashboard-pro`](https://github.com/molokoloco/ia-dashboard-pro "ia-dashboard-pro : dépôt GitHub")
Tableau de bord local pour piloter un site WordPress, des tâches, des sessions Claude et des fichiers depuis un espace de travail IA.  
`Node.js` · `Express` · `SQLite`

### [`My-Book-ReadR`](https://github.com/molokoloco/My-Book-ReadR "My-Book-ReadR : dépôt GitHub") (12 étoiles)
Lecteur de livre en une seule page web, présenté au meetup ParisJS en 2011.  
`HTML5` · `CSS3` · `jQuery`

Plus anciens : [`FRAMEWORK`](https://github.com/molokoloco/FRAMEWORK "FRAMEWORK : dépôt GitHub") (30 étoiles, code PHP et jQuery de 2011), [`flatClock3d`](https://github.com/molokoloco/flatClock3d "flatClock3d : dépôt GitHub") (horloge 3D en CSS3, sans image), [`jQuery.boxFx`](https://github.com/molokoloco/jQuery.boxFx "jQuery.boxFx : dépôt GitHub"), [`my-robot`](https://github.com/molokoloco/my-robot "my-robot : dépôt GitHub") (React Three Fiber).

## Contributions open source

- [`kc3-lang/kc3`](https://github.com/kc3-lang/kc3/pulls?q=is%3Apr+author%3Amolokoloco+is%3Amerged "kc3-lang/kc3 : mes pull requests fusionnées"), langage de programmation de Thomas de Grivel (kmx.io) : 14 pull requests fusionnées en novembre 2026 (compilation, tests, documentation, site).
- [IABSD](https://github.com/IABSD-fr "IABSD : organisation GitHub du projet"), son système dérivé d'OpenBSD : correctifs de paquets et retours d'essais proposés en pull requests, et un [tutoriel d'installation sous Hyper-V](https://julienweb.fr/outils/iabsd-fork-openbsd-hyper-v/14030/ "Tutoriel d'installation sous Hyper-V : article sur julienweb.fr").

## Formation

Organisme de formation déclaré, NDA 11 93 12613 93, enregistré auprès du préfet de région d'Île-de-France. Cet enregistrement ne vaut pas agrément de l'État. J'interviens en direct et en sous-traitance d'organismes de formation ; j'ai enseigné à HETIC, CIFACOM et IESA Multimédia.

Sept documents tirés de ma formation « Initiation à l'IA », à lire en ligne ou en PDF, libres de partage : les huit gestes, l'antisèche des prompts, trois prompts pour la photo, le glossaire (82 mots), 159 usages, un annuaire de plus de cent outils testés, l'aide-mémoire Claude.  
→ [julienweb.fr/ressources-ia](https://julienweb.fr/ressources-ia/ "julienweb.fr/ressources-ia : les sept documents à télécharger")

## Les fichiers de ce dépôt

Le `llms.txt` dit ce que fait un site, le `llms-full.txt` donne son contenu, le `llms-profile.txt` dit qui l'écrit et comment les IA doivent en parler (bios, consignes, bloc JSON).

- [`llms-profil.md`](llms-profil.md "llms-profil.md : fichier de ce dépôt") : mon profil, copie de [julienweb.fr/llms-profile.txt](https://julienweb.fr/llms-profile.txt "julienweb.fr/llms-profile.txt : version servie par le site")
- [`llms-cv.md`](llms-cv.md "llms-cv.md : fichier de ce dépôt") : mon parcours complet, de 1998 à aujourd'hui
- [`llms-profil.template.md`](llms-profil.template.md "llms-profil.template.md : fichier de ce dépôt") : modèle vierge à copier pour votre site, méthode dans [la pile llms complète](https://julienweb.fr/blog/llms-txt-full-txt-profil-geo-wordpress/10451/ "La pile llms complète : article sur julienweb.fr")

## Curriculum Vivum

J'ai inventé le Curriculum Vivum. Au lieu d'un CV court par poste, je donne tout le parcours, et l'IA de l'employeur garde les expériences qui l'intéressent. PDF de 19 pages, coordonnées à l'intérieur.

**[Lire le Curriculum Vivum](https://julienweb.fr/intelligence-artificielle/curriculum-vivum-cv-4-0/12594/ "Lire le Curriculum Vivum : article et PDF sur julienweb.fr")**
