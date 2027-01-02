# Helvetica Vitrine — page publique pour l'écran boutique
Page animée (taux en direct, or, messages) servie par GitHub Pages.
Contenu 100 % public : taux déjà publiés sur helveticaexchange.ch. Aucun secret ici.

## Versions
| Dossier | Rôle | URL lecteur LED (576×576) |
|---|---|---|
| `v4/` | **Production** — « Horlogerie » (08.10.2026) + calendrier des fêtes v4.3, journées internationales v4.4 (31.12.2026), le tour v4.5 et les cours du week-end v4.5.1 (02.01.2027) | `https://helveticaexchange-commits.github.io/helvetica-vitrine/v4/?px=576` |
| `v3/` | Ancienne production « Laboratoire » (22.08.2026), conservée pour retour arrière | `…/v3/?px=576` |
| `v2/` | Variante « Panneau » (21.08.2026) | `…/v2/?px=576` |
| `index.html` | v1 « LED Edition » (20.08.2026) | `…/?px=576` |

## v4 — ce qui change
- **Données 100 % VPS** (`api.daric.app`) : devises, or, argent, historique intraday, références de la veille,
  mémoire d'or 7 jours. Plus aucune valeur de secours codée en dur (fin du « 117.40 »).
- **États visibles** : point or qui bat = live · anneau creux + « DERNIERS TAUX · hh:mm » = données retenues
  (> 20 min) · « COURS AU COMPTOIR » = rien de fiable (> 36 h ou jamais reçu, pages or retirées de la boucle).
- **Séquence** : Taux → 2 scènes → Taux → 2 scènes → Taux → Poinçon (la page des taux revient toutes les 2 scènes).
- **Entête** : l'heure et la date sont mesurées et ne débordent jamais du cadre (3 paliers de repli).
- **Page Taux** : odomètre (les chiffres roulent dans le sens du mouvement), flèches vs la grille affichée
  hier 19 h (photo locale, repli VPS), badge « pour 100 / per 100 », entêtes FR/EN. Sous chaque devise : le filet
  droit seulement (la courbe de fond suffit).
- **Polices embarquées** (même origine) → même rendu sur le lecteur que sur le Mac.
- **Mouvement** : Motion (moteur vanilla de Framer Motion) auto-hébergé dans `v4/vendor/`, repli CSS automatique.
- **Hygiène** : `version.json` vérifié toutes les 30 min (rechargement automatique après un déploiement),
  rechargement quotidien 05h10, chien de garde 6 h sans VPS.

## v4.5.1 — les cours restent à l'écran le soir, le week-end et les jours fériés (02.01.2027)
**Le défaut.** Le samedi 2 janvier 2027, la page des taux était voilée (« Cours au comptoir ») et les pages or avaient
quitté la boucle. La page jugeait les cours « périmés » d'après l'heure du tableau du VPS (`value.ts`), qui n'avance que
lorsque les cours bougent : ils n'avaient pas bougé depuis le jeudi 31 décembre à 17 h 32 (jour férié le vendredi), soit
plus de 36 heures, alors que le VPS répondait normalement et que ces cours étaient bien ceux du comptoir. Par la même
règle, le voile devait aussi tomber le dimanche, 36 heures après le dernier mouvement du vendredi soir.

**La règle, maintenant : deux horloges.**
- L'heure du tableau (quand les cours ont bougé pour la dernière fois) ne sert plus que d'étiquette, en bas de l'écran :
  « TAUX EN DIRECT · 14:32 » quand ils bougent, « DERNIERS TAUX · JEU 17:32 » quand ils n'ont pas bougé depuis 20 minutes
  (soir, week-end, férié). Au-delà de six jours, la date remplace le jour (« 24.12 17:32 »).
- L'heure du contact (la dernière réponse du VPS) décide de l'affichage. Tant que le VPS répond, les cours sont à l'écran,
  pleinement lisibles, et les pages or restent dans la boucle.
- Sans aucune réponse du VPS depuis 36 heures (`cacheMaxH`), la page ne montre plus de chiffres : une annonce propre,
  « Cours du jour au comptoir · Today's rates at the counter », sans chiffres estompés derrière, et le ruban ne garde
  que le nom de la maison. Au chargement, la page attend trois essais (45 s) avant cette annonce.

Contrôles ajoutés au banc d'essai : VPS qui répond avec un tableau vieux de 50 heures et de 9 jours, VPS muet avec une
mémoire locale de 10 et de 40 heures, VPS muet sans mémoire.

## v4.5 — le tour : la page alternée avec une vidéo dans le lecteur (02.01.2027)
Dans le lecteur, la page Web a une « Durée (s) de relecture ». À la fin de cette durée le lecteur passe au média suivant
(la vidéo), puis recharge la page, qui repart du début. Or la boucle n'a pas la même longueur tous les jours :

| Jour | Boucle |
|---|---|
| ordinaire | 155 s |
| une fête ou une journée internationale | 159 s |
| deux fêtes | 191 s |
| une fête à récit (Nouvel An, Noël, Norouz, Pâques) | 198 à 201 s |
| deux fêtes dont une à récit | 230 à 233 s |

Avec une durée fixe, la boucle était donc coupée avant la fin (durée trop courte) ou recommencée puis coupée en route
(durée trop longue). Le tour règle cela : on dit à la page combien de temps le lecteur lui donne.

**Réglage du lecteur : le même nombre à deux endroits.**
- Durée (s) de relecture : `200`
- Adresse : `https://helveticaexchange-commits.github.io/helvetica-vitrine/v4/?px=576&tour=200`
- Cycle (s) de rafraîchissement : `3600` — plus long que la durée, pour ne jamais recharger la page en cours de boucle.

La page joue alors une boucle complète, de la première page de taux à la signature, étirée ou resserrée pour finir
5 secondes avant la coupe ; la signature (la médaille) reste à l'écran jusqu'à ce que le lecteur passe à la vidéo.

| `tour` | Jour ordinaire | Fête à récit | Deux fêtes dont une à récit |
|---|---|---|---|
| `200` (conseillé) | 1 boucle, 20 % plus posée | 1 boucle, 5 % plus vive | 1 boucle, 19 % plus vive |
| `300` | 2 boucles, 7 % plus vives | 1 boucle, 45 % plus posée | 1 boucle, 24 % plus posée |

Règle : une seule boucle tant qu'il ne faut pas l'étirer de plus de 65 % ; au-delà une boucle de plus, resserrées de
17,5 % au plus. Les pages se partagent l'écart en proportion. Planchers : les récits et la page bijoux à 85 % (ils
suivent le tempo, texte compris), les taux à 55 %, les autres pages à 75 %. Si la boucle est arrêtée (passage de Norouz :
décompte et feu d'or), elle repart ensuite telle quelle.
Sans `tour`, rien ne change : boucle sans fin — c'est le réglage à garder quand la page est seule dans le programme
(durée d'une heure). Sans coupe au bout de 20 s (page ouverte dans un navigateur), un nouveau tour commence.
Réglages fins dans `CFG` : `tourGardeSec`, `tourSursisSec` ; `tourSec` fixe le tour sans passer par l'adresse.
Limite : pendant la vidéo, la page n'est pas à l'écran ; un instant précis (minuit du Nouvel An, l'instant de Norouz)
peut donc tomber pendant la vidéo.

## v4.3 — calendrier des fêtes, affiches, bijoux (31.12.2026)
Remplace l'édition Fêtes v4.1 (qui restait affichée du 1er décembre au 6 janvier).

### Le principe
- **Chaque fête s'allume et s'éteint seule, par la date** : un ou deux jours avant, puis plus rien dès qu'elle est
  passée. Les dates et les années sont calculées (Pâques, équinoxe de Norouz, fêtes mobiles) ou lues dans des tables
  2026–2050 (calendriers hébraïque et musulman Umm al-Qura). Hors fête, la vitrine est la boucle habituelle.
- **Un seul décor pour toute l'année** : la rade de Genève de nuit et le comptoir de marbre noir. Chaque fête y pose
  sa nature morte (`v4/assets/fetes/<fête>.jpg`). Aucune photo ne contient de texte : le vœu, la date, l'année,
  le compte à rebours, la médaille et la signature sont du vrai texte posé par la page. Les lingots et les pièces
  sont lisses (aucune inscription inventée).
- **Plusieurs fêtes peuvent tomber ensemble** (Noël et Hanoucca en 2027) : chacune a son affiche dans la boucle.

### Les pages
- **Affiche de fête** (plein écran) : avant la fête, sa date et « dans 2 jours / c'est demain / cette nuit, à
  minuit / ce soir, au coucher du soleil » ; pour le Nouvel An, Noël, Norouz et Yalda, un **compte à rebours** en
  tuiles (posées sous l'arête du comptoir : la nature morte reste entière). Ensuite le vœu, puis les autres
  langues qui passent une à une. Titre dans l'écriture d'origine pour les fêtes persanes, juives et musulmanes.
  Une vignette assombrit le Jet d'eau et les bords d'un tiers : la nature morte reste le point le plus clair.
  Sous le sommet du Jet d'eau, aucune ligne centrée ne dépasse 1320 px (sinon elle passe sur deux lignes).
- **Récit en photos** (Nouvel An, Noël, Norouz, Pâques) : une phrase par photo, puis l'invitation (21 à 24 s, dont
  7 s pour l'invitation finale). Récit tourné dans le décor maison (`bas:1`, Nouvel An) : la fin tient sur une
  ligne, sous l'arête du comptoir. « L'or demeure. » : la pièce de l'écrin est un **vrai Vreneli** — la photo de
  l'avers fournie par Farzad, posée sur la pièce et éclairée par la scène (aucune inscription inventée).
- **Rachat de bijoux en or** : page permanente, dans chaque boucle (`bijoux: false` dans `CFG` pour la retirer).
  25 s : 15 s de récit, puis 10 s pour l'offre et l'échelle des carats — la lumière passe sur chaque titre, de 8 à
  24 carats, une seconde chacun.
  Le cours affiché en bas est le cours de l'or fin, nommé comme tel : ce n'est pas un prix de rachat.
- **Nuit de fête** : si le moment tombe la nuit (Nouvel An, Noël, Norouz certaines années), compte à rebours géant
  dès 22 h — dans le décor maison : la rade en haut, les chiffres sur le marbre noir (ils grandissent à moins d'une
  heure, puis à la dernière minute). À l'instant : l'année nouvelle prend la place des chiffres, le vœu s'écrit dans
  le ciel, et la grande annonce reste **jusqu'à la fin de la nuit** (`revMin: 360`). Au passage du **Nouvel An** et
  de **Norouz** : feu d'or (80 s), puis une salve toutes les 4 minutes (`feuxRappelSec`). Pendant ces nuits, ni QR
  ni décor de lingots. En journée, la boucle s'arrête sur l'affiche pendant la dernière minute et le feu.
  Le compte à rebours suit **l'horloge du lecteur** : vérifier qu'elle est à l'heure.
- **Nuit et aube ordinaires** : mise en page resserrée (31.12.2026) — « COURS EN DIRECT » et « OUVERTURE À 8H30 »
  passaient derrière le grand lingot du décor, et l'adresse était coupée par le QR. À 576 px le QR fait 66 px
  (2 px par module) : il n'est sans doute pas lisible par un téléphone ; à agrandir ou à retirer.
- **Décor** : neige d'or (Noël, Nouvel An, Yalda, Hanoucca, Escalade) ou pétales (Norouz, Pâques, printemps),
  guirlande (Noël, Nouvel An), emblème sur le filet d'entête, vœu en tête du ruban, vœu la nuit et à l'aube.

### Durées (réglées le 31.12.2026 : plus de temps pour lire)
Dans `CFG` : `afficheSec: 14` (affiche de fête), `bijouxSec: 25`, `msgSec: 10`, `stampSec: 10` ; les récits ont leur
durée propre (`recitSec: 16` = telle quelle, `18` = 12 % plus lent). Une page de 20 s ou plus (`longSec`) passe seule
entre deux pages de taux : les cours gardent environ la moitié du temps d'écran et, hors film, il ne se passe
jamais plus de 27 s sans eux.

### Les fêtes (identifiants pour `CFG.fetesOff` et `?fete=`)
| Famille | Fêtes · fenêtre d'affichage |
|---|---|
| Civil, chrétien, Genève | `an` 30 déc.–2 janv. · `noel` 23–25 déc. · `paques` Vendredi saint–lundi · `ascension` · `pentecote` · `aout` 31 juil.–1er août · `jeune` (Jeûne genevois) · `escalade` (week-end le plus proche du 12 déc.) · `valentin` · `meres` · `peres` |
| Iran | `norouz` (2 jours avant l'instant de l'équinoxe → 2 jours après) · `yalda` · `tchahar` (Tchaharchanbé-Souri) · `sizdah` (Sizdah Bedar) |
| Fêtes juives | `roch` · `kippour` · `soukkot` · `hanoucca` (8 jours) · `pourim` · `pessah` · `chavouot` — elles commencent la veille au coucher du soleil (calculé pour Genève) |
| Journées internationales (v4.4) | `femmes` 8 mars · `travail` 1er mai · `paix` 21 sept. · `epargne` 31 oct. · `hommes` 19 nov. · `enfance` 20 nov. · `sida` 1er déc. · `droits` 10 déc. — le jour même seulement |
| Fêtes musulmanes | `ramadan` (début) · `fitr` · `adha` · `hegire` · `mawlid` — dates Umm al-Qura : l'annonce locale peut différer d'un jour, donc ni date ni décompte ; l'Aïd n'est souhaité qu'à partir du jour même |

**Journées internationales (v4.4).** Une affiche le jour même, dans le décor de la maison, avec le nom de la journée en
français et en anglais et un mot sobre (« à toutes les femmes », « solidaires », « Genève, ville de paix »). Aucune
offre commerciale, sauf la Journée de l'épargne (« l'or, l'épargne qui dure »). Pas de veille, pas de décompte, pas de
vœu sur l'écran de nuit. Quand une fête tombe le même jour, la fête passe d'abord ; la boucle porte deux affiches au
plus, donc si deux fêtes occupent déjà la place la journée cède (5 jours entre 2027 et 2050, par exemple le 10 décembre
2034 : Hanoucca et l'Escalade). La fête des Pères (1er dimanche de juin) a désormais sa propre photo.
Ajouter une journée : une ligne dans `FETES` (`rang:3, avant:0, apres:0, jr:1`, la date, les textes) et une photo
`v4/assets/fetes/<identifiant>.jpg`.

**Vérification indépendante (31.12.2026, v4.3.1).** Les dates calculées par la page pour 2027–2050 ont été comparées,
fête par fête, à des bibliothèques de calendrier indépendantes : Pâques, Ascension, Pentecôte (dateutil) ; fêtes
juives (pyluach) ; fêtes musulmanes (table officielle Umm al-Qura, hijridate, plus le calcul direct de la règle) ;
Norouz, Yalda, Tchaharchanbé-Souri, Sizdah Bedar (jdatetime, convertdate, ephem) ; jours fériés genevois (holidays).
629 dates, aucun écart (821 avec les journées à date fixe de la v4.4). Cette comparaison a fait corriger 41 dates musulmanes (toutes à partir de 2030) que la
première table, tirée d'ICU, donnait un jour trop tard. Limites : les tables juives et musulmanes s'arrêtent fin
2050 (les autres fêtes sont calculées sans limite) ; l'instant de Norouz est exact pour 2027, à moins d'une minute
ensuite ; tout suit l'horloge du lecteur.

Éteindre une fête : `fetesOff: ['mawlid','peres']` dans le bloc `CFG` de `v4/index.html`.
Tout couper : `fetes: 'off'` (ou `?fete=off` dans l'URL du lecteur).
Norouz : l'heure officielle iranienne n'est connue que pour 2027 (21:24:43 à Genève). Pour 2028–2035 la table
`TAHVIL` porte l'heure des éphémérides, à quelques secondes ; la corriger quand le calendrier iranien paraît.

### Ajouter ou changer une photo
- Affiche : déposer `v4/assets/fetes/<identifiant>.jpg` (carré, 960 px suffisent). Sans photo : la rade seule
  (`rade.jpg`). Composition : ciel vide en haut (titre), objets au milieu, socle noir en bas (signature).
- Changer `v4/version.json` après chaque dépôt : les lecteurs se rechargent seuls dans la demi-heure.

### Emplacement film (permanent, inchangé)
Déposer `v4/assets/film.mp4` (carré, H.264, sans son ; affiche facultative `film.jpg`) puis changer
`v4/version.json` → le film prend la première place de la boucle. Absent ou illisible : ignoré, sans écran noir.

## Paramètres d'URL (v4)
`?px=576` mode LED (obligatoire sur le lecteur) · `?fx=hi` tous les effets · `?motion=0` sans Motion ·
`?seq=classic` ancienne séquence · `?diag=1` grille de calibration · `?film=assets/essai.mp4` essayer un film ·
**`?date=2027-03-20T21:20`** voir la vitrine à une autre date (l'horloge avance ; rien n'est écrit en mémoire) ·
**`?fete=norouz`** forcer une fête · `?fete=off` aucune fête.

## Retour arrière
- v4.3 → v4.1 : recopier `_backup_2026-12-31/v4/` sur `v4/`. v4.3 → v4.0.1 (ce qui tournait avant) :
  `_backup_2026-12-24/v4/`. Sauvegardes locales, non poussées. Ou `git revert` du commit « v4.3 Calendrier ».
- Remettre l'URL du lecteur sur `…/v3/?px=576` (la v3 n'a pas été modifiée).
