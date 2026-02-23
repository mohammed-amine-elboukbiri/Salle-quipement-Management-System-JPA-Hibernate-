#  TP JPA/Hibernate – Système de Réservation de Salles

##  Description du Projet

Ce projet est une application Java réalisée avec **JPA/Hibernate** permettant de gérer un système de réservation de salles avec des équipements associés.

Le projet met en pratique plusieurs concepts avancés de la persistance de données :

* Relation **ManyToMany** entre `Salle` et `Equipement`
* Gestion des **réservations** avec `Utilisateur`
* Configuration des **cascades**
* Utilisation de **orphanRemoval**
* Modélisation des entités avec Hibernate

---

##  Structure du Projet

```
src/
 └── main/
     └── java/com/example/
         ├── model/
         │   ├── Equipement.java
         │   ├── Reservation.java
         │   ├── Salle.java
         │   └── Utilisateur.java
         └── App.java

resources/
 └── META-INF/
     └── persistence.xml
```

---

##  Technologies Utilisées

* **Java**
* **Hibernate / JPA**
* **Maven**
* **H2** 
* **IntelliJ IDEA**

---

##  Objectifs du TP

✔ Créer un système de réservation de salles avec relations entre entités
✔ Implémenter une relation **ManyToMany** entre Salle et Équipement
✔ Tester différentes stratégies de **cascade**
✔ Expérimenter la suppression orpheline (**orphanRemoval**)
✔ Comprendre la modélisation de données avec **JPA/Hibernate**


---

##  Video du Résultat


https://github.com/user-attachments/assets/19484c34-d81a-41da-8043-d60754ceb967

---

