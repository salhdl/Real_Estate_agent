# 🏡 AI-Powered Real Estate Multi-Agent System

Une application **Streamlit** utilisant des **agents IA multi-rôles** pour rechercher, analyser et évaluer des biens immobiliers aux États-Unis (Zillow, Realtor.com, Trulia, Homes.com).  
Elle combine **Google Gemini** pour l'analyse et **Firecrawl** pour l'extraction structurée des annonces.

---

## 🚀 Fonctionnalités

- 🔍 **Recherche multi-sites** : Zillow, Realtor.com, Trulia, Homes.com.
- 🤖 **Multi-agents IA** :
  - **Property Search Agent** : filtre et structure les annonces.
  - **Market Analysis Agent** : tendances du marché & insights régionaux.
  - **Property Valuation Agent** : évaluation du potentiel et recommandations.
- 📊 **Visualisation claire** :
  - Liste des biens trouvés
  - Analyse de marché synthétique
  - Évaluations par bien avec recommandation finale
- ⚡ **Pipeline séquentiel automatisé** : recherche → analyse → évaluation.

---

## 🛠️ Technologies

- **Python 3.10+**
- [Streamlit](https://streamlit.io/) — Interface utilisateur
- [Google Gemini API](https://ai.google.dev/) — Analyse IA
- [Firecrawl API](https://www.firecrawl.dev/) — Extraction structurée
- [Pydantic](https://docs.pydantic.dev/) — Validation et typage des données
- [dotenv](https://pypi.org/project/python-dotenv/) — Gestion des clés API

---

## 📦 Installation

1. **Cloner le projet**
```bash
git clone https://github.com/TON_COMPTE/real-estate-multiagent.git
cd real-estate-multiagent
Créer un environnement virtuel

bash
Copier
Modifier
python -m venv venv
source venv/bin/activate  # macOS / Linux
venv\Scripts\activate     # Windows
Installer les dépendances

bash
Copier
Modifier
pip install -r requirements.txt
Configurer les variables d'environnement
Créer un fichier .env à la racine :

env
Copier
Modifier
GOOGLE_API_KEY=ta_cle_google_gemini
FIRECRAWL_API_KEY=ta_cle_firecrawl
▶️ Utilisation
Lancer l'application Streamlit :

bash
Copier
Modifier
streamlit run app.py
L’interface permet de :

Choisir les sites immobiliers à interroger.

Définir vos critères de recherche (ville, état, budget, etc.).

Lancer la recherche et consulter :

Les biens trouvés

L’analyse du marché

Les évaluations IA par bien
