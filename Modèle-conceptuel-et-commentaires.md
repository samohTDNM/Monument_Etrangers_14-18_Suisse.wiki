* Personne

L'entité personne constitue l'unité d'analyse prosopographique. Elle se rapporte à une correspondance établie et regroupe les informations standardisés relatives aux soldats commémorés (voir catalogue des informations). Les données concernant la résidence en Suisse sont accompagnées d’un champ indiquant leur source, afin de distinguer clairement les données établies des éléments documentaires qui les fondent.


* Inscription

L'entité inscription constitue la position centrale du modèle puisque reliée aux monuments et aux soldats. Elle permet de conserver les formes telles qu’elles apparaissent sur les monuments (noms et prénoms bruts, statuts affichés, texte total). Plusieurs inscriptions peuvent donc être reliées à la même personne et dans plusieurs cas, n'avoir aucune correspondance. 


* Monument

L'entité monument constitue en quelque sorte la source matérielle physique du travail. Elle comprend notamment le type de monument ainsi que son emplacement précis. Un monument peut avoir plusieurs inscriptions ou même aucune. 


* Evenement et evenement_source

L’entité Événement permet de replacer les monuments dans leur temporalité et leur contexte de production. Dans l'état actuel, elle n'inclut que les inaugurations. Etant donné que des centaines d'articles de presse ont été mobilisés dans ce travail, une entité Source d’événement a été créée pour garantir une contextualisation rapide des informations.


* personne_reference

Dans le modèle actuel, la base de données a été séparée dans une table distincte. Dans les faits, cette information a été intégrée dans la table personne. 