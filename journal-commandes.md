&#x09;		

|        #|  commande |   ce qu'elle fait |  ce que j'ai observé|
|-|-|-|-|
|        1|   pwd| Affiche le dossier courant |  /home/karim|
|        2|ls -lah|liste les fichiers, avec tailles lisibles    |total 32K ; 7 éléments dont .bashrc, .profile, .ssh, .cache et .bash\_history (les noms commençant par un point sont cachés) ; les dossiers commencent par d (drwx), les fichiers par - |
|        3|ls|Liste les fichiers du dossier|rien ne s'affiche|
|        4|cd /etc|entre dans le dossier de configuration|karim@srv-ubuntu-cotonou:/etc$|
|        5 |cat hostname |Affiche le contenu d'un fichier |srv-ubuntu-cotonou|
|        6|cd ..|Remonte d'un dossier|karim@srv-ubuntu-cotonou:/$|
|        7|cd var| Entre dans le dossier var (données variables) |karim@srv-ubuntu-cotonou:/var$|
|        8|cd log|Entre dans le dossier log (les journaux)|karim@srv-ubuntu-cotonou:/var/log$|
|        9|pwd|Affiche où je me trouve|/var/log|
|        10|ls|Liste les journaux |Syslog,kern.log,dpkg.log|
|        11|sudo tail -n 20 syslog|Affiche les 20 dernières lignes du journal système, en administrateur|Dec 2 07:54:25 srv-ubuntu-cotonou fwupdmgr\[994]: Successfully downloaded new metadata:0 local devices supported |
|        12|sudo grep -i error syslog|Cherche le mot error dans le journal, sans tenir compte des majuscules|RAS: Correctable Errors collector initialized", "\[drm:vmw\_host\_printf \[vmwgfx]] \*ERROR\* Failed to send host log message", "Process error reports when automatic reporting is enabled being skipped".|
|        13 |cd ..| Remonte d'un dossier|karim@srv-ubuntu-cotonou:/home$|
|        14|cd ..| Remonte a la racine|karim@srv-ubuntu-cotonou:/$|
|        15|cd etc| Entre dans le dossier de configuration|karim@srv-ubuntu-cotonou:/etc$|
|        16|ls|Liste les fichiers a la racine|4 ou 5 dossiers vus (etc, var, home...|
|        17|sudo find . -name "\*.conf" \| wc -l|Cherche les fichiers .conf ici et compte combien il y en a|115 fichiers .conf trouvés|
|        18|cd \~ |Retourne au dossier personnel |karim@srv-ubuntu-cotonou:\~$ |
|        19|mkdir sprint-01 |Crée un dossier|sprint-01|
|        20|touch test.txt|Crée un fichier vide|rien ne s'affiche |
|        21|cp test.txt copie.txt|Copie un fichier|copie.txt sprint-01 test.txt |
|        22|mv copie.txt renomme.txt|Renomme un fichier |renomme.txt sprint-01 test.txt|
|        23|rm test.txt| Supprime un fichier, sans retour possible|renomme.txt sprint-01|
|        24|sudo mkdir -p opt/sonagri/scripts|Crée toute l'arborescence, en administrateur|rien ne s'affiche|
|        25|ls /opt/sonagri|liste le contenu du dossier|scripts|
|        26|sudo less syslog|ouvre un long fichier page par page.|long texte, quitté avec q|
|        27|free -h|Affiche la mémoire (RAM) utilisée et disponible|Mem : 1,9 Gi au total, 188 Mi utilisés, 1,6 Gi disponibles|
|        28|df -h /| Affiche l'espace disque de la partition racine|12 G au total, 5,3 G utilisés (50 %)|



&#x09;		

&#x09;		

&#x09;		



