# Dashboards animés pour Home Assistant (HTML) : détection Zendure et Izypower / Isypower

64 dashboards animés au format HTML (plus les vues du fichier Eco), avec le « Tout en un 182 » : on glisse le doigt pour passer d'un dashboard à l'autre. Les batteries **Zendure** ou **Izypower / Isypower** sont détectées automatiquement.

> **Version de test.** Cette version est partagée telle quelle : elle fonctionne sur mes installations, mais je n'ai pas pu la tester dans tous les cas. Ce n'est pas une carte : il n'y a ni éditeur visuel ni installation par le Marketplace. Les pages se copient dans le dossier `www` de Home Assistant.

**Création des dashboards et du « Tout en un » : tazzdel.**
**Détection Izypower / Isypower : Damien (Biwaire).**

## Ce qui a changé par rapport aux fichiers d'origine

Les pages sont celles de tazzdel, avec les mêmes noms de fichiers. La seule modification est la détection automatique des batteries **Izypower / Isypower** (capteurs `…_pile_average` et `…_ac_input_power` / `…_ac_output_power`), en plus de la détection Zendure d'origine. Le « Tout en un 182 » est celui de tazzdel, avec un commentaire de crédits en tête et trois changements : si le réglage « Fichier Eco » enregistré dans le navigateur est vide, il reprend le nom par défaut ; les dashboards sans fichier dans `www` sont masqués au lieu d'être grisés ; et il cherche les dashboards dans son propre dossier, ce qui permet de tout ranger dans un sous-dossier.

« Eco zendure 109 » n'est pas modifiée, car son moteur est différent. « Bilan nuit » a un moteur différent aussi : elle reconnaît les capteurs `…_ac_input_and_output` des Izypower / Isypower pour la puissance des batteries.

Les pages fonctionnent donc avec une installation Zendure, comme avant, ou Izypower / Isypower.

Chaque page modifiée porte en tête un commentaire avec les crédits (création : tazzdel · détection Izypower / Isypower : Damien (Biwaire) · licence CC BY-NC-SA 4.0). Le « Tout en un 182 » et « Eco zendure 109 » sont ceux de tazzdel, avec seulement un commentaire de crédits et de licence en tête (création : tazzdel · licence CC BY-NC-SA 4.0).

## Aperçu

Le menu du Tout en un : touche un dashboard pour l'ouvrir, puis glisse le doigt pour passer au suivant.

![Menu du Tout en un](images/menu-tout-en-un.jpg)

Quelques dashboards (les valeurs affichées dépendent de tes capteurs) :

![La Cité des Elfes](images/cite-des-elfes.jpg)
![La Centrale souterraine](images/centrale-souterraine.jpg)
![La Salle Énergie](images/salle-energie.jpg)
![Les 4 saisons](images/quatre-saisons.jpg)
![Les Chutes géantes](images/chutes-geantes.jpg)

## Télécharger

Pas besoin de compte GitHub. Deux possibilités :

**1. Le zip de la release (le plus simple).** Sur la page du dépôt, dans la colonne de droite, clique sur **Releases**, puis sur la dernière version. Dans la section **Assets**, télécharge `tazzdel-biwaire-dashboards-html-release.zip`. Il contient uniquement le dossier `www` (les 66 fichiers). Décompresse-le sur ton PC : tu copieras ensuite les fichiers dans Home Assistant (voir *Installation*).

**2. Tout le dépôt.** Clique sur le bouton vert **Code**, puis sur **Download ZIP**. Tu récupères le README, la licence et le dossier `www`.

Le zip pèse environ 80 Mo (environ 115 Mo une fois décompressé).

![Où télécharger le zip sur GitHub](images/telecharger-zip.png)

## Installation

1. Télécharge les fichiers (voir *Télécharger* ci-dessus) et décompresse le zip.
2. Copie les fichiers de ton choix dans `/config/www/` de Home Assistant (add-on *File editor*, dossier `www`, bouton *Upload*). Garde le nom exact des fichiers. Home Assistant refuse les fichiers de plus de 16 Mo : ici, le plus gros fichier (Eco zendure 109) pèse 7,6 Mo.
3. Ajoute une carte **Page web** (`iframe`) dans ton dashboard :

```yaml
type: iframe
url: /local/Zendure%20Tout%20en%20un%20182%20partage.html?v=182
aspect_ratio: '16:9'
```

Les espaces du nom de fichier s'écrivent `%20`. Pour une page seule, remplace le nom, par exemple :

```yaml
type: iframe
url: /local/Voyage%20dans%20le%20temps%20Zendure%205%20partage.html?v=1
aspect_ratio: '16:9'
```

Le « Tout en un » n'affiche que les dashboards que tu as copiés dans `www`.

Tu peux aussi tout ranger dans un sous-dossier de `www` (par exemple `www/tout-en-un/`) : le « Tout en un » cherche les dashboards dans son propre dossier. Dans ce cas, l'adresse devient `/local/tout-en-un/Zendure%20Tout%20en%20un%20182%20partage.html?v=182`.

## Premier lancement

1. Les batteries, le solaire et le réseau sont détectés automatiquement.
2. Sinon, ouvre le menu (les trois traits) et choisis tes capteurs une fois.
3. Dans le « Tout en un » : bouton carré, puis **Copier les capteurs vers tous les autres**.

## Mise à jour

Remplace les fichiers dans `www`, puis vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant. Tu peux aussi augmenter le `?v=1` de l'URL.

## Les dashboards

Arbre de vie, Arbre des Nuages, Atelier Horloger, Atelier de Firmin, Bilan nuit, Camelot, Centrale, Centrale hydro, Centrale sous-marine, Centrale en coupe, Centrale souterraine, Centre de contrôle, Cerveau, Chutes géantes, Circuit, Circuit miniature, Circuit imprimé, Cité des Elfes, Cœur de l'Étoile, Compteurs, Eco zendure, Équilibriste, Flux d'énergie Pro, Grand Salon Art Déco, Île autonome, Jackpot, Jardin japonais, L'Enchanteur, L'Épée dans le rocher, L'Observatoire, L'Œil du Gardien, La Dame du Lac, La Ferme, La Ruche, Laboratoire, Le Cockpit, Le Kraken des Abysses, Le Moulin, Le Musée des Mondes, Le Temple perdu, Le Tournoi des Balais, Le Village des Pompouilles, Les 4 saisons, Les Pionniers du Cosmos, Les Pompouilles, Maison, Nexus Étincelles, Nexus Stellaire, Pixel Aventure, Plan holographique, Port autonome, Robot, STEP, Salle énergie, Station, Station orbitale, Supervision sous-marine, Tableau, Train électrique, Usine, Village des Collines, Village des Orques, Village pétrifié, Ville Éco, Voyage dans le temps.

Le « Tout en un » masque automatiquement les dashboards dont le fichier n'est pas dans `www` (ni tuile grisée, ni message) : ils apparaissent tout seuls dès que tu copies leur fichier.

## Les cartes

Certains de ces dashboards existent aussi en **carte Home Assistant**, avec éditeur visuel, installable par le Marketplace. Voir mes autres dépôts.

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

L'aide est donnée uniquement pour la version officielle, non modifiée, de ce dépôt.

Ne partage jamais ton token ni ta clé Zendure.
