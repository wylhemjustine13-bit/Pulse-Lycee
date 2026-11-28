# Hiera Sociale

Hiera Sociale est un projet de réseau social pensé pour la communauté scolaire et destiné à évoluer dans l'écosystème Hiera.

## Prototype disponible

L'interface actuelle est une démonstration web responsive, utilisable sur téléphone et ordinateur.

- Fil d'actualité : créer des publications locales et réagir avec « J'aime ».
- Groupes : consulter des exemples et créer des groupes de démonstration.
- Messages : essayer une conversation locale de démonstration.
- Notifications : voir les notifications de démonstration.
- Profil : choisir un pseudonyme local.
- Navigation mobile adaptée avec barre inférieure.

## Tester

Ouvre `index.html` dans un navigateur, ou active GitHub Pages dans les paramètres du dépôt. Le workflow `.github/workflows/pages.yml` tente de publier automatiquement le site à chaque push sur `main`.

Adresse GitHub Pages prévue : https://wylhemjustine13-bit.github.io/Pulse-Lycee/

## Limites importantes

Cette version est un prototype front-end. Les données sont stockées dans le navigateur sur l'appareil utilisé. Elles ne sont pas synchronisées entre utilisateurs ou appareils.

- Le pseudonyme n'est pas un vrai compte.
- Les messages et groupes ne sont pas partagés avec d'autres personnes.
- Les publications et réactions ne sont pas envoyées à un serveur.
- Les signalements ne sont pas transmis à une équipe de modération.
- Aucun appel audio ou vidéo n'est activé.

Ne saisis pas de mot de passe ni d'information personnelle dans cette démonstration.

## Prochaines étapes avant une vraie ouverture

1. Créer un backend et une base de données hébergés.
2. Mettre en place une authentification sécurisée et des invitations contrôlées.
3. Synchroniser publications, réactions, groupes et conversations.
4. Ajouter blocage, signalement, modération et outils de gestion.
5. Définir les règles communautaires et la politique de confidentialité avec l'établissement.
6. Tester la sécurité et les parcours avec des comptes fictifs avant toute utilisation réelle.

Comme le service est destiné à un public scolaire pouvant inclure des mineurs, la collecte de données doit rester minimale et le lancement réel doit être encadré par l'établissement et les responsables compétents.

Voir aussi : [SECURITY.md](SECURITY.md) et [AUTH_PLAN.md](AUTH_PLAN.md).
