# CETTE PAGE N'EST PLUS D'ACTUALITE, VOIR ISSUES

# TODO
/!\ Pour tous les formulaires, pensez à les mettre à jour avec les nouveaux champs introduits par les migrations
- [x] Changer le titre de la collection sur la page d'accueil  --> A voir si on peut faire mieux quand on déplacera la timeline dans CollectionItemController (utiliser le controller de ItemCollection plutot que cherche l'itemCollection du premier CD)
- [x] ajouter description dans la timeline
- [x] ajouter un bouton + sur la page d'accueil

- [ ] Vue login
  - [ ] vue
  - [ ] validation + msg d'erreurs
  - [ ] testé et validé par tous les membres de l'équipe

- [ ] Vue inscription
  - [ ] vue
  - [ ] validation + msg d'erreurs
  - [ ] testé et validé par tous les membres de l'équipe

- [ ] Vue 1 CD
  - [ ] lien entre pistes et CD
  - [ ] suppression en cascade
  - [ ] ajout d'une piste sans changer de page (AJAX)
  - [ ] validation + msg d'erreurs
  - [ ] testé et validé par tous les membres de l'équipe

- [ ] Vue edit CD
  - [ ] vue
  - [ ] date d'achat > date du jour --> pas possible
  - [ ] validation + msg d'erreurs
  - [ ] testé et validé par tous les membres de l'équipe


- [ ] Supprimer les routes invalides
  - [ ] tracks TOUTES
  - [ ] CD index()
  - [ ] item_collection, on garde seulement show()
  - [ ] testé et validé par tous les membres de l'équipe

- [ ] Notion de collection privée/publique

- [ ] Covers/pochettes des CD
  - [ ] upload des images
  - [ ] liaison des images (BDD <-> Blobstore)

- [ ] filtres
  - [ ] privé/public
  - [ ] logged (voir son compte, voir sa collection,...)
  - [ ] guest (se connecter, se déconnecter,...)