La base de donnée contiendra les notes, les tokens existant dans les notes, ainsi quune relation entre les deux qui garde en memoire leur frequence.

![Diagramme MRD](https://github.com/MAUI-SI-IOS/NoteHub-Server/raw/refs/heads/main/doc/MRD.drawio.svg)

# Les Tables

## Les Entites

### Les Notes

Chaque note aura un titre, qui peut être vide, et un contenu en texte.  
La table `Notes` stoquera le titre de la note et son contenu de facon non formatter et de facon formatter, avec les liens, les titres, etc.

### Les Tokens

Les tokens represente des mots contenu dans les notes. L'element le plus petit de la note qui reste identientifiable.  
La table `Tokens` contiendra tout les mot disponible dans les notes. Par definition, chaque mot devrait etre unique dans la table.

## Les Relations

### La Relation [Note](#les-notes) et [Token](#les-tokens)

Une table `note_token` existe pour creer une relation entre les notes et les mots disponible dans son contenu.  
La table stockera aussi la frequence de chaque mot dans le contenu de la note. Cette frequence permettra d'identifier les themes recurent dans la note.


