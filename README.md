# Projet PFE - Extraction OCR pour Documents d'Assurance

## 📋 Description
Interface intelligente d'extraction d'informations à partir de documents d'assurance via OCR.

**Durée :** 4 mois  
**Entreprise :** Assurance Lloyd  
**Étudiante :** Mariem KHEMIRI

---

## 🛠️ Technologies utilisées

### Backend
- **Python 3.10**
- **Django 5.2.11**
- **PostgreSQL 18.1**

### OCR & Traitement d'images
- **Tesseract OCR 5.5.0**
- **Pillow** (manipulation d'images)
- **OpenCV** (traitement d'images)
- **pdf2image** (conversion PDF)

### Intelligence Artificielle (prévue)
- SpaCy / Transformers (extraction d'entités)

---

## 📁 Structure du projet
```
projet-pfe-ocr/
├── config/              # Configuration Django
├── documents/           # Application principale OCR
├── media/               # Fichiers uploadés
├── static/              # Fichiers CSS/JS
├── templates/           # Templates HTML
├── venv/                # Environnement virtuel
├── manage.py
└── requirements.txt
```

---

## 🚀 Installation

### Prérequis
- Python 3.10+
- PostgreSQL 18+
- Tesseract OCR 5.5+

### 1. Cloner ou télécharger le projet

### 2. Créer et activer l'environnement virtuel

**Windows :**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac :**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 4. Configurer PostgreSQL

Créer une base de données :
```sql
CREATE DATABASE ocr_assurance_db;
```

### 5. Configurer les variables d'environnement

Dans `config/settings.py`, modifier :
```python
DATABASES = {
    'default': {
        'NAME': 'ocr_assurance_db',
        'USER': 'postgres',
        'PASSWORD': 'votre_mot_de_passe',  # À changer
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### 6. Migrer la base de données
```bash
python manage.py migrate
```

### 7. Créer un superuser
```bash
python manage.py createsuperuser
```

### 8. Lancer le serveur
```bash
python manage.py runserver
```

Accéder à : http://127.0.0.1:8000/

---

## 🔧 Configuration Tesseract OCR

### Windows
Installer Tesseract depuis : https://github.com/UB-Mannheim/tesseract/wiki

Ajouter au PATH : `C:\Program Files\Tesseract-OCR`

### Langues installées
- Français (fra)
- Anglais (eng)
- Arabe (ara)

---

## 📊 Fonctionnalités prévues

### Phase 1 (Mois 1-2) - Base
- [ ] Upload de documents (PDF, images)
- [ ] Extraction de texte via OCR
- [ ] Affichage des résultats bruts

### Phase 2 (Mois 2-3) - Intelligence
- [ ] Identification automatique du type de document
- [ ] Extraction d'entités (noms, dates, montants)
- [ ] Structuration des données extraites

### Phase 3 (Mois 3-4) - Interface
- [ ] Interface utilisateur intuitive
- [ ] Validation et correction manuelle
- [ ] Export des données (Excel, JSON)
- [ ] Historique des traitements

---

## 👤 Auteure

**Mariem KHEMIRI**  
PFE 2026 - ESB

---

## 📝 Licence

Projet académique - PFE