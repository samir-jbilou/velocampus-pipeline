# Convention de Chemins — Couche Bronze

Pour organiser les données des trajets dans le bucket `bronze`, nous retenons le chemin partitionné suivant :
`bronze/trajets/jour=2026-10-01/trajets_2026-10-01.parquet` (ou `.csv` avant conversion).

**Pourquoi faire apparaître la date dans le chemin (Partitionnement Hive) ?**
1. **Élagage de partitions (Partition Pruning) :** Les moteurs analytiques (DuckDB, Spark, Trino) exploitent directement la structure `cle=valeur` des préfixes. Une requête filtrant sur une journée ou une semaine ne lit que les sous-dossiers concernés sans scanner l'intégralité du bucket.
2. **Idempotence des pipelines :** Lorsqu'un flux d'ingestion quotidien (Apache NiFi) est relancé pour une date donnée suite à un incident, il écrase proprement uniquement la partition cible (`jour=2026-10-01/`) sans affecter le reste de l'historique.
3. **Lisibilité et cycle de vie :** Cette arborescence sépare clairement chaque source (`trajets/`, `stations/`, `meteo/`) et permet d'appliquer facilement des politiques d'archivage ou de rétention par date.
