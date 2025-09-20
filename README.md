# Analyse et Segmentation des Clients d'une Campagne Marketing

Ce projet applique une démarche scientifique pour répondre à la question métier : **"Quels sont les segments de clients les plus rentables en fonction de leurs interactions avec des campagnes ?"**

Nous utilisons des techniques de clustering (K-Means) pour identifier des segments de clients distincts, nous analysons leurs profils, et nous formulons des recommandations marketing actionnables basées sur les données.

## Problématique

L'objectif est de passer d'une approche marketing de masse ("one-size-fits-all") à une stratégie ciblée et personnalisée. Pour cela, nous devons comprendre :
- Qui sont nos différents types de clients ? (Segmentation)
- Quel est leur comportement d'achat et leur réceptivité aux offres ? (Profiling)
- Comment allouer le budget marketing de manière optimale ? (Recommandations)

## Structure du Projet

-   `/data/raw/`: Contient le jeu de données brut `marketing_campaign.csv`.
-   `/data/processed/`: Contiendra le jeu de données nettoyé.
-   `/notebooks/`: Contient le notebook Jupyter avec l'analyse complète.
-   `README.md`: Ce fichier.
-   `requirements.txt`: Les dépendances Python nécessaires pour exécuter le projet.

## Comment Lancer le Projet

1.  **Clonez le dépôt :**
    ```bash
    git clone https://github.com/pythonesque13/marketing_campaign.git
    cd marketing_campaign
    ```

2.  **Créez un environnement virtuel et installez les dépendances :**
    ```bash
    python -m venv env
    source env/bin/activate  # Sur Linux/macOS
    # .\env\Scripts\activate # Sur Windows
    pip install -r requirements.txt
    ```

3.  **Lancez Jupyter Notebook :**
    ```bash
    jupyter notebook
    ```
    Naviguez ensuite vers le dossier `/notebooks` et ouvrez le fichier `01_EDA_marketing.ipynb`.

## Résultats Clés

L'analyse a permis d'identifier **4 segments de clients distincts**, avec des profils de rentabilité et d'engagement très différents, menant à des stratégies marketing ciblées pour chacun.

---