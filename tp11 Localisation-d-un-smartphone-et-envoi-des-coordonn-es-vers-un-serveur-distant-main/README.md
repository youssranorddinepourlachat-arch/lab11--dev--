# Localisation d'un smartphone avec Android, PHP et MySQL

## Présentation
Analyste : Youssra Norddine

Ce projet présente une application Android qui récupère la position géographique d'un smartphone et l'envoie à un serveur PHP distant. Le serveur traite la requête et stocke les informations dans une base de données MySQL.

Le flux de données est le suivant :

Android → HTTP POST (Volley) → PHP → MySQL

---

## Architecture du projet

### Côté serveur

- Base de données MySQL
- Backend PHP
- Architecture DAO (Position, Service, Connexion)

### Côté mobile

- Application Android (Java)
- Récupération de la position GPS
- Communication HTTP via Volley

---

## Configuration de la base de données

```sql
CREATE DATABASE IF NOT EXISTS localisation
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE localisation;

CREATE TABLE position (
    id INT AUTO_INCREMENT PRIMARY KEY,
    latitude DOUBLE NOT NULL,
    longitude DOUBLE NOT NULL,
    date_position DATETIME NOT NULL,
    imei VARCHAR(50) NOT NULL
);
```

---

## Structure du projet PHP

```text
localisation/
├── classe/
│   └── Position.php
├── connexion/
│   └── Connexion.php
├── dao/
│   └── IDao.php
├── service/
│   └── PositionService.php
└── createPosition.php
```

---

## Point d'entrée PHP principal

`createPosition.php` reçoit les données en POST et les insère dans la base.

Paramètres POST attendus :

- latitude
- longitude
- date_position
- imei

---

## Test avec Postman (IMPORTANT)

### Requête

- Méthode : POST
- URL :

```text
http://localhost/localisation/createPosition.php
```

### Body → x-www-form-urlencoded

```text
latitude=33.5
longitude=-7.6
date_position=2026-04-27 18:00:00
imei=123456
```
<img width="954" height="1030" alt="Screenshot 2026-04-27 202108" src="https://github.com/user-attachments/assets/4ef65073-b84a-4b1f-9fd6-d1683ce2943d" />

### Réponse attendue

```text
Position enregistrée avec succès
```

### Erreurs courantes

- "Paramètres manquants" → clés incorrectes (ex. latitude_ au lieu de latitude)
- 404 → URL ou emplacement du fichier incorrect
- POST vide → mauvais format du body

---

## Configuration Android

### Permissions (AndroidManifest.xml)

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>
```

Dans la balise `<application>` :

```xml
android:usesCleartextTraffic="true"
```

---

## Dépendances

```gradle
implementation("com.android.volley:volley:1.2.1")
```

---

## Configuration de l'URL du serveur

### Émulateur

```java
http://10.0.2.2/localisation/createPosition.php
```

### Appareil réel

```java
http://YOUR_PC_IP/localisation/createPosition.php
```

---

## Fonctionnalités Android

- Récupération de la position GPS via `LocationManager`
- Affichage de la latitude et de la longitude
- Envoi des données par HTTP POST (Volley)
- Données envoyées :

  - latitude
  - longitude
  - date
  - imei

---

## Tests sur l'émulateur

1. Lancer l'application
2. Accepter les permissions
3. Ouvrir les contrôles de l'émulateur :

```text
Trois points (...) → Location
```
<img width="515" height="860" alt="Screenshot 2026-04-27 205827" src="https://github.com/user-attachments/assets/21304445-a9a2-4bcc-9989-00b46fd169b6" />

4. Entrer des coordonnées :

```text
Latitude: 33.5731
Longitude: -7.5898
```

5. Cliquer sur Envoyer

---

## Vérification

Ouvrir phpMyAdmin :

```text
Base : localisation
Table : position
```

Vous devriez voir des lignes insérées contenant :

- latitude
- longitude
- date_position
- imei

---

## Résultat final

L'application permet de :

- détecter la position du smartphone
- l'afficher à l'écran
- envoyer les données au serveur PHP
- les stocker dans la base MySQL
