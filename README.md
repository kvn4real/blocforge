# BlocForge

**Forge tes messages Discord en blocs.**

BlocForge est un éditeur visuel de messages Discord **Components V2** : compose ton message en glissant-déposant des blocs, modifie-le directement dans l'aperçu, envoie-le via un webhook Discord ou exporte-le en code.

## Fonctionnalités

- **Blocs en glisser-déposer** depuis un dock flottant : Container, Text Display, Section, Thumbnail, Media Gallery, Separator, Action Row (boutons), Select menus, File
- **Tout se modifie dans l'aperçu**, sans panneau éditeur latéral : clique sur un texte, une image, un bouton ou la couleur d'accent pour le modifier sur place (markdown Discord rendu en direct), déplace les blocs par leur poignée, et ouvre les réglages avancés de chaque bloc en popover (⚙)
- **Images côte à côte** : Media Gallery de 2 à 10 images en grille
- **Envoi via webhook Discord** : colle ton URL de webhook, BlocForge envoie avec `with_components=true` et affiche les erreurs Discord en détail
- **Envoi via token de bot** : colle le token de ton bot et l'ID du salon visé, teste la connexion (bot/salon/serveur affichés) puis envoie précisément dans ce salon — les boutons à `custom_id` et les Selects partent aussi. Le token ne quitte jamais ton navigateur sauf vers Discord, n'est jamais stocké par défaut (option session explicite) et n'est inclus ni dans les sauvegardes ni dans le code exporté
- **Interface FR / EN** : sélecteur de langue dans la barre supérieure, bascule instantanée, choix mémorisé ; ton contenu n'est jamais traduit
- **Export en code** : JSON du payload, Python (requests + discord.py), JavaScript (fetch + discord.js) et cURL, avec bouton copier
- **Sauvegarde locale** : brouillon automatique restauré au rechargement et bibliothèque « Mes embeds » dans le navigateur
- **Fichiers `.blocforge`** : format propre à BlocForge pour exporter/importer et partager tes compositions (signature, version, somme de contrôle, mot de passe optionnel avec chiffrement AES-GCM). L'URL du webhook n'est jamais incluse dans les fichiers exportés
- **Templates IA illimités** : parcours guidé en 4 étapes sautables (type + phrase libre, ambiance, infos, images) ou mode rapide en une phrase, 3 propositions variées à chaque génération (12 types, 8 styles, 5 tons, FR/EN), raffinements en un tap, graine reproductible. Images au choix : bannière générée instantanément dans le navigateur (jointe en pièce jointe à l'envoi, téléchargeable) ou image IA décrite via Pollinations (gratuit, lent, limites affichées dans l'outil)
- **Tableau de bord** : navigation latérale (Éditeur, Messages enregistrés avec recherche, Outils — timestamps, décodeur d'ID, permissions + lien d'invitation, couleurs, aide markdown), section Serveur via token de bot (serveurs, salons cliquables comme destination, rôles, emojis, sujet/mode lent), récupération/modification/suppression/épinglage de messages existants, messages programmés tant que l'onglet reste ouvert, sticky épinglé, constructeurs de formulaires et de commandes slash avec export de code discord.py/discord.js. Ce qui exige un bot hébergé 24/7 (sticky automatique, collecte des formulaires, réponses aux commandes, programmation onglet fermé) est signalé par un badge et fourni en code prêt à héberger
- Import JSON, validation des limites Discord (40 composants, 4 000 caractères de texte…)
- **Responsive** : utilisable sur mobile, palette de blocs en dock tactile

## Limites Discord à connaître

Un webhook classique ne peut envoyer que des composants **non-interactifs**. Les boutons à `custom_id` et les menus Select exigent un bot/application : BlocForge les marque « Bot uniquement », propose de les retirer pour l'envoi webhook, et les envoie en mode bot ou via l'export code bot. Les boutons lien, eux, passent via webhook. Le bloc File exige l'upload du fichier par un bot : il ne peut pas partir depuis le navigateur, BlocForge le signale au lieu d'échouer.

## Lancer en local

C'est un site statique en un seul fichier, sans build :

```bash
# n'importe quel serveur statique, par exemple :
npx serve .
```

Puis ouvre l'URL affichée dans ton navigateur.

## Déploiement

Le site est déployé sur Vercel depuis ce dépôt : chaque push sur `main` redéploie automatiquement.

## Confidentialité

Tout se passe dans ton navigateur : aucune composition n'est envoyée à un serveur, sauf le message que tu envoies toi-même à ton webhook Discord. Ton URL de webhook est un secret — ne la partage jamais.
