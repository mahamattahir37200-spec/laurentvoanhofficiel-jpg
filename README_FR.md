# laurentvoanhofficiel-jpg — copie de Mahamat

## À quoi correspond ce code
Dépôt vitrine de Laurent Voanh, pas un outil unique : `readme.md` est un catalogue qui présente et relie ses outils HTML autonomes de génération d'images et de vidéos IA (studios cinéma, stylisation, actualités RSS, portraits), et les 3 fichiers HTML sont des versions de **Style Forge v2**, un générateur d'images en série.

Ce que produit Style Forge v2 : des lots de 20, 40, 60 ou 80 images à partir de tirages combinant artistes/univers, personnages femme et/ou homme (ethnies, cheveux, description personnalisée), format, résolution, texte sur vêtement, bannière ou chapeau, avec historique « Toutes mes images », sessions et panneau d'administration (workers par clé, intervalle entre requêtes). On s'en sert ainsi : 1) ouvrir `style-forge-v2-studio-réalisateur (5).html` (version la plus complète des trois) dans le navigateur ; 2) coller ses clés Agnes, une par ligne ; 3) régler taille de série, format et personnages ; 4) cliquer « Forge une série », puis « Continuer — série suivante » pour enchaîner.

Clés API : Agnes uniquement dans le code lu (`apihub.agnes-ai.com/v1`, modèles `agnes-2.5-flash` pour le texte/prompts et `agnes-image-2.1-flash` pour l'image). Limites visibles : trois versions proches du même outil cohabitent sans indication de laquelle est la référence, résultats dépendants des quotas Agnes, et le catalogue `readme.md` pointe vers les dépôts d'origine de Laurent, pas vers les copies de Mahamat.

Utilité pour Mahamat : le catalogue sert de carte pour retrouver un outil Laurent ; Style Forge peut produire des visuels en masse pour Vitrine IA (fonds, affiches commerces) ou des miniatures manettes, mais ce n'est pas prioritaire tant que les outils film et portrait ci-dessous ne sont pas testés.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/laurentvoanhofficiel-jpg
- Lien source : https://github.com/laurentvoanhofficiel-jpg/laurentvoanhofficiel-jpg
- Copie prévue : https://github.com/mahamattahir37200-spec/laurentvoanhofficiel-jpg
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Brique à tester puis intégrer si elle sert vitrine ia, les vidéos ou les agents.
