# Les jeux d'histoire de M. Ménard

Jeux éducatifs en HTML pour les cours d'histoire (secondaire 2 et 4).

Site : https://monsieurmenard.github.io/histoire/

## Contenu

- `index.html` : page d'accueil, avec une section par niveau (Secondaire 2, Secondaire 4)
- `ciel-des-humanistes/` : Le Ciel des humanistes (sec. 2, chapitre 1, Renaissance et humanisme)
- `six-vies/` : Six vies, 1840-1896 (sec. 4, chapitre 1), version bêta, ouverte à tous depuis le 17 décembre 2026 (plus de mot de passe). Lien direct : https://monsieurmenard.github.io/histoire/six-vies/

- `carte-repeinte/` : La Carte repeinte, le scribe de Tlatelolco (sec. 2, chapitre 2, colonialisme européen), version bêta, avec l'extension « Les archives de Tlaxcala » débloquée à la fin du jeu. Lien direct : https://monsieurmenard.github.io/histoire/carte-repeinte/

- `lumieres-et-ombres/` : Lumières et ombres (sec. 2, chapitre 3, révolutions américaine et française), en construction, fichier chiffré, sortie prévue en février 2027.

Pastilles « Bientôt » : Lumières et ombres (sec. 2, chapitre 3, février 2027) et Rat des villes, rat des usines (sec. 2, chapitre 4, avril 2027).

## Protéger un jeu par mot de passe

Lumières et ombres (`lumieres-et-ombres/`) et Rat des villes, rat des usines (`chapitre-4/`) sont en construction : leur fichier est chiffré (AES-256) et s'ouvre seulement avec le code de M. Ménard, qui ne doit jamais être écrit dans ce dépôt public. Pour protéger un autre jeu, demande à Claude de chiffrer son fichier, et ajoute `verrou: true` à son bloc dans la liste `JEUX` (carte « Accès réservé »).

## Note sur l'utilisation de l'IA

La page `ia.html` présente la déclaration de M. Ménard sur l'utilisation de l'IA. Elle est liée dans le pied de la page d'accueil et à l'écran titre de chaque jeu (« Conçu avec l'aide de l'IA · Note sur l'utilisation de l'IA », lien vers https://monsieurmenard.github.io/histoire/ia.html).

⚠️ Chaque nouveau jeu, et chaque nouvelle version d'un jeu, doit garder ce lien à son écran titre.

## Liens directs par niveau

Pour envoyer un lien à un groupe (Teams, courriel) qui arrive directement à sa section :

- Secondaire 2 : https://monsieurmenard.github.io/histoire/#sec2
- Secondaire 4 : https://monsieurmenard.github.io/histoire/#sec4

## Ajouter un jeu

1. Crée un dossier au nom du jeu (sans accents ni espaces, ex. `revolution-industrielle/`) et mets-y le jeu sous le nom `index.html`.
2. Dans `index.html` (la page d'accueil), ajoute un bloc dans la liste `JEUX`. Le champ `niveau` (`"Secondaire 2"` ou `"Secondaire 4"`) décide dans quelle section le jeu apparaît. Pour un nouveau niveau, ajoute-le dans la liste `NIVEAUX`.
3. Enregistre (« Commit changes »). Le site se met à jour en une ou deux minutes.

## Corriger un jeu

Remplace le fichier `index.html` du dossier du jeu. Les élèves auront la nouvelle version au même lien.
