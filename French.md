# Comment demander le retrait de ses données

[Guides dans les autres langues](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides) · [Documentation complète en anglais](https://github.com/gary23w/f-ck_data_brokers#use-it-without-ai)

Commencez par une fiche qui vous concerne ou un message commercial dont vous connaissez l’expéditeur. Vérifiez la procédure sur le site officiel de l’entreprise. Pour une demande simple, vous pouvez adapter ce modèle.

> Je vous demande de cesser d’utiliser mes données à des fins de prospection et de les communiquer à des tiers à cette fin. Pour retrouver ma fiche, vous pouvez utiliser [le lien vers la fiche ou une adresse que vous connaissez déjà]. Je souhaite conserver mon compte. Merci de préciser les mesures prises et de m’indiquer si ma fiche reste visible pour vos clients.

## Consulter la liste sur votre ordinateur

1. [Téléchargez le projet](https://github.com/gary23w/f-ck_data_brokers/archive/refs/heads/main.zip), décompressez le fichier et ouvrez un terminal dans le dossier contenant `fuck_data_brokers.py`. Il faut Python 3.8 ou une version ultérieure. Sur certains appareils, la commande est `python3`.
2. Lancez `python fuck_data_brokers.py setup`. Saisissez votre nom et votre adresse courriel. Choisissez votre lieu de résidence. Le Québec, le reste du Canada et l’Union européenne ont des options distinctes. Si votre lieu de résidence ne figure pas dans la liste, **Anywhere else** utilise la politique de confidentialité de l’entreprise.
3. Lancez `python fuck_data_brokers.py brokers`, puis `python fuck_data_brokers.py find "Nom"`. Remplacez `Nom` par le nom du courtier. Vérifiez son activité dans votre région. En dehors de la Chine continentale, de Hong Kong, de Macao et de Taïwan, la liste peut comprendre des sociétés dont la couverture locale reste à vérifier.
4. Pour préparer un courriel, utilisez `python fuck_data_brokers.py letters --match "Nom complet"`. Pour un courtier qui propose uniquement un formulaire, utilisez `python fuck_data_brokers.py forms --match "Nom complet"`. Le filtre accepte des noms partiels. Vérifiez chaque destinataire et le contenu avant tout envoi.

Ce guide est en français. Le terminal et les brouillons automatiques peuvent être en anglais. Vous soumettez vous-même les formulaires. Après un envoi manuel, consignez la référence du brouillon avec `python fuck_data_brokers.py sent REF` en remplaçant `REF` par le code indiqué.

Conservez l’accusé de réception et vérifiez séparément l’arrêt de la prospection, le retrait de la fiche et l’effacement des données. Évitez de transmettre des pièces d’identité ou des codes de connexion par courriel. Pour [signaler un problème](https://github.com/gary23w/f-ck_data_brokers/issues), utilisez des exemples fictifs.
