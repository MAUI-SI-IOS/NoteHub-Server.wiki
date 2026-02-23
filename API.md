# Le Processus de Transformation

1. Réception : Le client MAUI envoie une note brute.

2. Persistance : Spring Boot sauvegarde la note dans la table Notes.

3. Événement (Observer) : Une fois sauvegardée, un événement "NoteCreated" est lancé.

4. Tokenisation (Strategy) : Un service récupère la note et choisit la stratégie de découpage :

    - StandardTokenizer : Sépare par espaces et retire la ponctuation.

    - CodeTokenizer : Ignore les mots réservés (if, else, public) et extrait les noms de variables.

    - LanguageTokenizer : Utilise des bibliothèques (comme Lucene ou OpenNLP) pour retirer les "stop words" (le, la, de, and).

# Gestion de la Tokenisation (Le Workflow)

Voici comment gérer le flux de données techniquement :

## Étape A : Le Pipeline (Chain of Responsibility)

Avant de tokeniser, passe la note dans une chaîne de nettoyage :

- Lien 1 : Nettoyage HTML/Markdown.

- Lien 2 : Mise en minuscule (Lowercasing).

- Lien 3 : Suppression des caractères spéciaux.

## Étape B : Stockage des Tokens

### Creation

En cas de creation d'une nouvelle note :

1. Calculer les tokens present dans la note et leur frequence.

2. Ajouter les Tokens dans la base de donnee avec les frequences dans la note.

### Modification

Pour ne pas surcharger la base de données à chaque modification :

1. Calcule les nouveaux tokens et leur frequence.

2. Compare avec les anciens tokens de la note. 

3. Fais un "diff" pour ne mettre à jour que ce qui a changé.