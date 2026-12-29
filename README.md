# BlocForge

**Forge tes messages Discord en blocs.**

BlocForge est un éditeur visuel de messages Discord **Components V2** : compose ton message en glissant-déposant des blocs, modifie-le directement dans l'aperçu, envoie-le via un webhook Discord ou exporte-le en code.

## Fonctionnalités

- **Blocs en glisser-déposer** depuis un dock flottant : Container, Text Display, Section, Thumbnail, Media Gallery, Separator, Action Row (boutons), Select menus, File
- **Tout se modifie dans l'aperçu**, sans panneau éditeur latéral : clique sur un texte, une image, un bouton ou la couleur d'accent pour le modifier sur place (markdown Discord rendu en direct), déplace les blocs par leur poignée, et ouvre les réglages avancés de chaque bloc en popover (⚙)
- **Images côte à côte** : Media Gallery de 2 à 10 images en grille
- **Envoi via webhook Discord** : colle ton URL de webhook, BlocForge envoie avec `with_components=true` et affiche les erreurs Discord en détail
- **Export en code** : JSON du payload, Python (requests + discord.py), JavaScript (fetch + discord.js) et cURL, avec bouton copier
- **Sauvegarde locale** : brouillon automatique restauré au rechargement et bibliothèque « Mes embeds » dans le navigateur
- **Fichiers `.blocforge`** : format propre à BlocForge pour exporter/importer et partager tes compositions (signature, version, somme de contrôle, mot de passe optionnel avec chiffrement AES-GCM). L'URL du webhook n'est jamais incluse dans les fichiers exportés
- **Modèles prêts à l'emploi**, import JSON, validation des limites Discord (40 composants, 4 000 caractères de texte…)
- **Responsive** : utilisable sur mobile, palette de blocs en dock tactile

## Limites Discord à connaître

Un webhook classique ne peut envoyer que des composants **non-interactifs**. Les boutons à `custom_id`, les menus Select et le bloc File exigent un bot/application : BlocForge les marque « Bot uniquement », propose de les retirer pour l'envoi webhook, et les inclut dans l'export code bot. Les boutons lien, eux, passent via webhook.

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
