# Lignée Gingras - Arbre généalogique

Interface HTML autonome pour consulter et gérer la lignée familiale Gingras à partir d'un arbre généalogique interactif.

## Aperçu

L'application permet notamment :

- de parcourir les membres par génération ;
- de rechercher un membre ou une information biographique ;
- de filtrer l'arbre par génération, période ou statut ;
- d'afficher une timeline et des statistiques ;
- d'ajouter, modifier ou supprimer des membres ;
- d'importer et d'exporter les données au format JSON ;
- d'imprimer ou de comparer des membres.

## Utilisation

Ouvrez directement [`LignéeGingrasArbreGénéalogique.html`](LignéeGingrasArbreGénéalogique.html) dans un navigateur moderne.

Pour un aperçu via un serveur local :

```bash
python3 -m http.server 8000
```

Puis consultez `http://localhost:8000/LignéeGingrasArbreGénéalogique.html`.

Les données modifiées sont conservées uniquement dans la mémoire de la page pendant la session. Utilisez les fonctions d'import/export JSON pour sauvegarder ou restaurer l'arbre.
