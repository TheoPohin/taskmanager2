# Task Manager – API & Frontend léger

Un petit **gestionnaire de tâches** composé d’une **API backend en Python (FastAPI)** et d’un **frontend statique minimal**, idéal pour tester une API REST, manipuler des requêtes HTTP et comprendre les bases d’un CRUD.

---

## Fonctionnalités

- Création de tâches  
- Consultation de la liste des tâches  
- Mise à jour du statut d’une tâche  
- Suppression d’une tâche  
- API REST simple et rapide  
- Frontend accessible via un serveur HTTP local  

---

## 🛠️ Stack technique

### Backend
- Python 3  
- FastAPI  
- Uvicorn  

### Frontend
- HTML / JavaScript statique  
- Serveur HTTP Python  
---

## 🚀 Installation & démarrage

### 1️⃣ Backend (API)

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
# taskmanager2
