# IKEA BILRESA – Correspondance des commandes pour Amazon Alexa

[English / README](../README.md)

Le 29 décembre 2026, une télécommande IKEA BILRESA à molette, associée à Alexa via Matter, a été testée. Alexa affichait dix entrées de télécommande numérotées ; neuf ont été identifiées par des essais physiques.

| Groupe sélectionné (LED) | Pression centrale | Sens horaire (haut) | Sens antihoraire (bas) |
| --- | ---: | ---: | ---: |
| 1 | 7 | 5 | 6 |
| 2 | 9 | 1 | 4 |
| 3 | 3 | 10 | 2 |

Les numéros correspondent aux noms ordinaux attribués par Alexa, et non aux identifiants des points de terminaison Matter. Aucune fonction n'a été identifiée pour la huitième entrée. Ne la supprimez pas sur la seule base de ce guide.

## Configurer les routines Alexa

Associez la télécommande via Matter selon la notice IKEA. Sélectionnez un groupe et vérifiez sa LED. Dans Alexa, ouvrez Plus → Routines → + et choisissez l'entrée domotique numérotée correspondante comme déclencheur. Si disponible, sélectionnez un événement de bouton avec pression simple. Utilisez provisoirement une action sans risque, par exemple faire prononcer le numéro par Alexa. Appuyez une fois au centre ou tournez la molette d'un seul cran. Attendez puis répétez pour confirmer. Renommez les entrées avant d'attribuer l'action souhaitée.

Exemple confirmé dans Alexa en italien : 3e télécommande → « Pulsante Sinistra » (bouton gauche) → « Pressione singola » (pression simple), pour le bouton central du groupe 3. Les intitulés précis des huit autres sous-menus n'ont pas été relevés. Les pressions longues, doubles et la variation continue n'ont pas été testées.

Un seul exemplaire et une seule configuration Alexa ont été testés. L'ordre peut varier selon l'installation, la réassociation, le micrologiciel ou la version de l'application (non relevés). Vérifiez votre propre correspondance. Projet indépendant, non affilié à IKEA ou Amazon. Signalez les différences dans les issues, sans codes d'association, numéros de série ni données personnelles.

[GitHub Issues](https://github.com/51m00/ikea-bilresa-alexa-mapping/issues) · [IKEA manual](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf) · [Amazon Alexa routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)
