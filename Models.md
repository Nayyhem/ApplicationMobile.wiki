# 🗄️ Modèles & Base de Données

---

## 👤 User

| Champ | Type | Description |
|------|------|-------------|
| id | String | Identifiant utilisateur |
| nom | String | Nom de l'utilisateur |
| prenom | String | prenom de l'utilisateur |
| email | String | Email pour connexion |
| username | String | Nom d’utilisateur |
| hashpassword | String | Mot de passe hashé (Argon2)|
| createdAt | DateTime | Date de création |

---

## 🏋️ Exercise

| Champ | Type | Description |
|------|------|-------------|
| id | String | ID exercice |
| name | String | Nom |
| muscleGroup | String | Groupe musculaire |
| description | String | Notes / Instructions |
| videoUrl | String ? | lien vidéo |

---

## 📅 Program

| Champ | Type | Description |
|------|------|-------------|
| id | String | ID programme |
| name | String | Nom du programme |
| exercises | List<Exercise> | Exercices inclus |
| userId | String | Associé au compte |

---

## 📊 Activity (Historique)

| Champ | Type |
|------|------|
| id | String |
| programId | String |
| date | DateTime |
| duration | int |
| volume | int (charge totale) |

---

## 🧱 Stockage

**SQLite**