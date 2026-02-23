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

##  Entity Relationship Diagram

<img width="795" height="603" alt="Screenshot 2026-02-23 at 17 04 00" src="https://github.com/user-attachments/assets/d839ac17-3ecd-4a16-9a5e-e713b3c219c5" />

---

##  Video du Résultat


https://github.com/user-attachments/assets/19484c34-d81a-41da-8043-d60754ceb967

---


