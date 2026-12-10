# sonde-acces-exterieur

Une seule chose ici : une sonde planifiée qui vérifie toutes les 30 minutes, depuis
un serveur de GitHub, qu'une adresse publique répond.

Le fichier `.github/workflows/external-funnel-reach.yml` est une copie. Sa
référence, ses tests et son mode d'emploi vivent dans un autre dépôt : ne pas le
modifier ici directement.

GitHub coupe une ligne planifiée après 60 jours sans activité sur le dépôt : la
réactiver dans l'onglet Actions (« Enable workflow »).
