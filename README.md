# Mon premier RAG est médical, francophone et … local

## C'est quoi le RAG
Le RAG (Retrieval-Augmented Generation) est une technique avancée qui combine la génération de texte par IA avec la récupération d'informations depuis une base de connaissances. Contrairement aux modèles de langage classiques qui s'appuient uniquement sur leurs connaissances pré-entraînées, le RAG permet d'enrichir les réponses avec des données contextuelles récentes et spécifiques.
Dans cd projet il s,agit d'un système Q&A sur documents internes (prise en charge du paludisme pour le Cameroun et pourl'OMS).
Le RAG permet d'améliorer les performances des llm (Large Lanage Model) en leur permettant d'acceder à des informations extérieures (informations récentes voire personnalisées, réduction d'hallucinations, tracabilité des sources de données)

## Le fonctionnement du RAG
Trois étapes composent le fonctionnement du RAG
    1. Les documents extérieurs sont découpés morceaux (chunks) et transformés par embedding en vecteurs numériques. ces derniers sont stockés dans une base de donnée vectorielle.
    2. L'utilisateur envoie une requete. Le système le transforme en vecteurs, recherche et récupère les chunls les plus similaires de la base de données.
    3. Le llm génère une réponse à la requête en utilisant les chunks récupérés comme contexte et les informations qui ont été pré-entrainés.

## Les packages utilisés (voir le fichier requirements.txt)
    - language utilisé: python
    - chromadb
    - sentence-transformers
    - llama-cpp-python
    - langchain==1.2.10
    - langchain-classic
    - langchain-community
    - cssselect
    - protobuf==3.20.3
    - langchain_huggingface
    -xhuggingface-hub
    - langchain-text-splitters
    - pypdf

## Structuration du projet
    - RAG_project
        - medical_rag.ipynb
        - documents
            - paludisme
                - doc1_malaria_cameroon.pdf
                - doc2_malaria_who.pdf
            - vaccination
                - normes_standards_pev
        - chroma_dbs
            - paludisme
                - chroma.sqlite3
            - vaccination
        - models
            - modèles_llama.gguf


## Plusieurs observations lors de la construction de mon premier RAG :

### 1.	Un parfait combo des différents packages (modèles) ainsi que leur versions.

    - Un llm open source local dont mon laptop supporterait (cpu). L’idéal serait un modèle pré-entrainé avec un grand nombre nombre de paramètres.
    - Un modèle d’embedding francophone. Le must serait un modèle dont la sémantique s’adapte bien au médical francophone. Ce modèle détecterait par exemple une similarité entre «angine de poitrine » et « crise cardiaque ».
    - Une base de donnée vectorielle en l’occurrence chroma idéale en developpement.

### 2.	Des surprises au niveau du code
-	J’ai été surpris de recevoir (retrieval) dans le contexte des chunks sensés être différents, parfaitement identiques. Ceci a été corrigé par une optimisation du chunking (valeur du chunk_size et chunk_overlap).
-	Un modèle de llm sous format gguf qui ne fonctionnait lorsqu’on l’appelait. Probablement corrompu lors du téléchargement

## Les améliorations possibles
- Le modèle peut être enrichi d'autres thématiques (vaccination par exemple)
- On peut utilisé un RAG multimodal dont les images présentes dans les documents sont aussi vectorisées par embedding
- Des modéles de llm et d'embedding plus efficaces (beaucoup plus de paramétres) 
- Le RAG peut être combiné avec les agents IA.
- D'autres bases de données vectorielles peuvent être utilisées.
- Le RAG peut servir d'agent conversationnel