# Réponses aux Questions — Lab 1

## Observations des étapes pratiques

### Étape 3 — Absence de doublon lors d'un double dépôt dans MinIO
Dans un stockage objet, chaque fichier est identifié de manière unique par le couple **`(bucket, clé)`** (où la clé correspond au chemin complet de l'objet dans le bucket). Lorsqu'on dépose deux fois un fichier portant exactement le même nom au même endroit (sans versionnement activé), l'opération `PUT` **écrase** l'objet existant au lieu de créer un doublon.
* **Avantage ou risque pour un pipeline relancé ?** C'est un **avantage majeur (idempotence)** lorsqu'un pipeline est relancé après une panne, car les données d'une journée ne sont pas dupliquées. En revanche, c'est un **risque** si un fichier source corrompu ou vide est déposé avec la même clé, car il remplace silencieusement la version valide précédente (d'où l'intérêt d'activer le versionnement sur le bucket `landing`).

### Étape 5 — Comparaison CSV vs Parquet (DuckDB sur `trajets_2026-10-01`)
* **Taille des fichiers :**
  * Format CSV (`trajets_2026-10-01.csv`) : **188 481 octets** (~184 Ko)
  * Format Parquet (`trajets_2026-10-01.parquet`) : **52 414 octets** (~51 Ko), soit **3,6 fois plus léger** grâce au stockage orienté colonnes et à la compression intégrée.
* **Temps d'exécution de la requête (`GROUP BY station_depart`) :**
  * Sur CSV : **37,61 ms**
  * Sur Parquet : **14,59 ms** (environ **2,6 fois plus rapide** dès la première exécution).

---

## Questions pour comprendre

### 1. Pourquoi ne corrige-t-on pas directement les fichiers sources, mais seulement des copies ?
Conserver les fichiers bruts intacts dans la couche `landing` garantit **l'immuabilité et la traçabilité** (auditabilité). Si une règle de nettoyage dans notre pipeline contient une erreur (par exemple une mauvaise conversion de date ou un filtrage trop strict), il est toujours possible de rejouer l'intégralité du traitement depuis la source d'origine intacte. Modifier directement la source entraînerait une perte irréversible des données brutes.

### 2. Quelle différence y a-t-il entre un dossier d'un disque classique et un préfixe dans un bucket ?
Sur un système de fichiers classique (POSIX/NTFS), un dossier est une entité physique hiérarchique réelle contenant des pointeurs vers des fichiers et sous-dossiers. Dans un stockage objet (MinIO ou Amazon S3), l'espace de nommage est **totalement plat** : il n'existe pas de dossiers physiques. Un chemin comme `trajets/jour=2026-10-01/fichier.csv` est simplement une chaîne de caractères constituant la **clé unique** de l'objet ; les caractères `/` servent uniquement de préfixes logiques pour filtrer des listes d'objets ou simuler une arborescence dans l'interface.

### 3. Pourquoi calculer une moyenne sur une colonne est-il plus rapide sur un fichier Parquet que sur un CSV ?
1. **Stockage orienté colonnes (Columnar storage) :** Un fichier CSV est stocké ligne par ligne ; pour calculer la moyenne d'une seule colonne, le moteur doit lire l'intégralité du fichier depuis le disque et découper chaque ligne. Parquet stocke les valeurs de chaque colonne de manière contiguë : le moteur ne lit que les blocs de la colonne demandée (projection), réduisant drastiquement les entrées/sorties (I/O).
2. **Types binaires et métadonnées intégrées :** Les valeurs dans Parquet sont déjà encodées en binaire (évitant le coût du parsing texte vers nombre) et accompagnées de statistiques (`min`, `max`, `count`, valeurs nulles) dans le *footer* et les *Row Groups*.

### 4. Parmi les anomalies que vous avez trouvées, laquelle vous semble la plus dangereuse pour l'analyse finale, et pourquoi ?
L'**hétérogénéité des formats de date** (2 054 lignes au format `JJ/MM/AAAA HH:MM` mélangées au format ISO `AAAA-MM-JJ HH:MM:SS`) est la plus dangereuse car elle provoque une **corruption silencieuse**. Contrairement à une valeur nulle ou une station inexistante (`S00`) qui est facilement détectable ou filtrable, une date comme `01/10/2026 13:22` (1er octobre) peut être interprétée à tort comme le 10 janvier (`MM/JJ/AAAA`) par un parseur mal configuré. Cela fausse complètement l'analyse temporelle (heures de pointe, jours de semaine vs week-end) et la jointure avec les relevés horaires de `meteo.xlsx` sans déclencher d'erreur bloquante.
