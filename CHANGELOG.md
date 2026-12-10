# Journal des versions

## 1.7.1
- La liste des produits suivis est reconstruite automatiquement chaque nuit (vers 2 h à 5 h, heure variable selon le site) à partir du contenu des articles : un produit retiré d'un article sort tout seul du suivi, des relevés Amazon et de la liste « sans offre ».
- Garde-fous : la reconstruction automatique ne modifie rien si aucun produit n'est trouvé ou si plus de la moitié de la liste disparaîtrait (le motif est conservé dans l'état du site). Le bouton « Reconstruire la liste des ASIN » reste disponible et indique le nombre de produits retirés.
- Les dates d'enregistrement et les prix de référence des produits conservés sont gardés ; les photos (`[photo]`) restent prises en compte comme avant.

## 1.7.0
- Recherche de produits par mots-clés : page Réglages > Recherche Amazon (marque, prix min et max, page) et route réservée aux administrateurs `mcm-prix/v1/search`.
- Aucune note ni nombre d'avis n'est demandé à l'API.

## 1.6.0
- Photos produit : shortcode `[photo asin="..."]`, désactivé par défaut (réglage « Photos produit »).
- Image servie par Amazon, retirée après 23 h sans actualisation (côté serveur et côté navigateur), jamais dans les flux RSS.
- Adresse de contrôle et bilan du lundi : nombre de photos affichables, expirées ou sans image.

## 1.5.1
- Les écarts de prix ne sont plus envoyés par e-mail : ni dans le bilan du lundi, ni dans la synthèse « produits à surveiller », ni dans les alertes. Seuls les produits sans offre y figurent.
- Les écarts de prix restent visibles dans les réglages (bloc « À surveiller ») et dans le tableau « Prix suivis », avec la case et le seuil habituels.

## 1.5.0
- Nouveau réglage « Décalage de démarrage » (0 à 55 minutes, 0 par défaut) : étale les actualisations des sites dans le temps pour éviter qu'ils interrogent Amazon au même moment (limites de débit, erreurs 429). Pris en compte dès l'enregistrement : la tâche est replanifiée.

## 1.4.1
- E-mails d'alerte plus lisibles : nom du produit devant son code, titre complet de l'article et lien pour le modifier sur des lignes séparées.
- Correction : le lien de modification de l'article était vide dans les e-mails envoyés par tâche planifiée ; il est désormais toujours présent.
- Correction : les apostrophes des titres s'affichaient « &rsquo; ».

## 1.4.0
- Alerte quotidienne centralisée : le site pilote lit tous les sites et envoie UN SEUL e-mail par jour au plus pour l'ensemble des sites (seulement s'il y a un nouveau problème). La première lecture mémorise l'existant sans rien envoyer.
- Sur le site pilote, l'alerte par site est remplacée par cette alerte unique ; sur les autres sites, la case « Alerte de nouveaux problèmes » est à décocher.
- L'adresse de contrôle expose le détail des produits sans offre et des écarts de prix (lecture seule, protégée par la clé).

## 1.3.6
- E-mails : pastilles de couleur (🔴 produit sans offre ou problème grave, 🟠 écart de prix ou point à relire, 🟢 site en ordre) dans la synthèse, l'alerte quotidienne et le bilan des sites.

## 1.3.5
- Tableau « Prix suivis » : tout produit sans offre est en rouge (ligne teintée et pastille « Problème »), même quand il ne l'est que depuis quelques heures.

## 1.3.4
- Réglages séparés : « E-mail de synthèse » (lundi) et « Alerte de nouveaux problèmes » (quotidienne, au plus un e-mail par jour). Décocher l'un ne coupe plus l'autre.

## 1.3.3
- Case « Signaler les prix qui s'écartent de la référence » : décochée, plus aucune alerte d'écart de prix (page de réglages, e-mails, bilan). Les produits sans offre restent signalés.

## 1.3.2
- Correction du bilan des sites : le site pilote lisait mal son propre état (ligne « ? : v, 0 produits suivis »).

## 1.3.1
- Alerte quotidienne : dès qu'un produit passe le seuil (sans offre ou écart de prix), un e-mail le signale, une seule fois par produit et au plus un e-mail par jour. Les produits déjà signalés ne reviennent que dans la synthèse du lundi.

## 1.3.0
- Alerte quand l'actualisation ne s'exécute plus du tout (WP-Cron bloqué) : contrôle à la fin des visites du site, au plus un e-mail par jour, après 3 heures.
- Site pilote : un seul bilan hebdomadaire (lundi) des 6 sites, même sans alerte (version, état, cron, produits à surveiller), à partir des adresses de contrôle. Bouton « Envoyer le bilan des sites maintenant ».

## 1.2.5
- Adresse de contrôle (lecture seule, protégée par une clé propre à chaque site) : version du plugin, dernière actualisation, retard du cron, produits à surveiller, dernier e-mail de synthèse. Visible dans les réglages, avec un bouton pour changer la clé.

## 1.2.4
- Intervalle d'actualisation des prix réglable (10, 15, 20, 30, 45 ou 55 minutes ; 30 par défaut). Le changement replanifie la tâche automatiquement.

## 1.2.3
- Bouton « Envoyer la synthèse maintenant » : envoi immédiat à l'adresse d'alerte, même sans alerte, pour tester la réception.
- Le résultat de l'envoi (accepté ou refusé par le serveur d'envoi, destinataire, motif) est enregistré et affiché dans l'état du plugin.

## 1.2.2
- Tableau « Prix suivis » : l'icône vers l'article en ligne reste visible même quand le titre est tronqué ; la date de relevé tient sur une seule ligne.

## 1.2.1
- Tableau « Prix suivis » : code couleur par état (vert à jour, orange à surveiller, rouge problème, gris pas encore relevé), pastilles de filtre avec compteurs, filtre par article, recherche par produit ou ASIN, tri par clic sur les en-têtes. Les problèmes s'affichent en premier.
- La cellule « Écart » est colorée quand l'écart atteint le seuil réglé ; l'état de la ligne n'en dépend pas.

## 1.2.0
- Tableau « Prix suivis » : nouvelle colonne « Produit » (nom lu dans l'image du lien Amazon de l'article), titres d'articles raccourcis (coupés au premier « : »), lien vers l'éditeur et lien vers l'article en ligne, « +N autres » quand un produit est dans plus de 2 articles.

## 1.1.1
- Version de contrôle du mécanisme de mise à jour automatique (aucun changement fonctionnel).

## 1.1.0
- Mises à jour automatiques depuis GitHub, avec contrôle d'empreinte SHA-256 avant installation.
- Textes réglables : texte de repli (« Voir l’offre » par défaut), libellé du lien d'avis, avis en bas de page.
- Produits à surveiller : produits sans offre depuis N jours, avec les articles concernés.
- Alerte d'écart de prix par rapport au prix de référence (premier prix relevé).
- E-mail de synthèse hebdomadaire (seulement s'il y a quelque chose à signaler) et adresse d'alerte réglable.
- Contrôle de santé : cron en retard ou désactivé, requêtes API du jour sur le quota, version et mise à jour disponible.
- Conseil de sécurité quand le secret est enregistré en base (identifiants possibles dans wp-config.php).

## 1.0.1
- Texte de repli « Voir l’offre » (au lieu de « Voir le prix sur Amazon »).

## 1.0.0
- Première version : shortcode [prix asin="..."], actualisation toutes les 30 minutes, repli automatique.
