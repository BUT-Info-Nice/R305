# R305 — Réviser pour les trois parties du contrôle

Support : CM1 à CM5 et TD1 à TD6 présents dans ce dépôt. Les exercices ci-dessous sont des entraînements construits à partir de leurs thèmes, pas des sujets annoncés du contrôle.

**Objectif : reconnaître, expliquer et choisir une méthode.** Il ne s'agit pas d'apprendre à réciter des programmes complets. Le code de cette fiche sert uniquement à entraîner la lecture ; les résolutions de problèmes sont formulées sans code.

## 1. Ce qu'il faut savoir expliquer pour le QCM

### Processus et Linux — CM1, TD1

- Un système d'exploitation abstrait le matériel, protège et partage les ressources : processeur, mémoire, périphériques, fichiers.
- Le noyau fonctionne en mode privilégié. Un programme utilisateur demande des services au noyau par des appels système.
- Linux est un noyau initié par Linus Torvalds en 1991 ; le projet GNU est initié par Richard Stallman en 1983. POSIX définit des interfaces favorisant la portabilité entre systèmes de type Unix.
- L'ordonnanceur choisit les tâches exécutées. En ordonnancement préemptif, le système peut retirer le processeur à une tâche ; concurrence ne signifie pas forcément exécution simultanée.
- PID : identifiant du processus ; PPID : identifiant de son père. UID/GID : identifiants d'utilisateur/groupe.
- `fork` : crée un fils ; retour 0 dans le fils, PID du fils dans le père, −1 en cas d'échec. Les deux continuent après l'appel.
- Après `fork`, les variables ordinaires du père et du fils sont indépendantes, même si Linux utilise initialement le copy-on-write. Les descripteurs hérités peuvent en revanche référencer les mêmes ouvertures de fichiers et partager leur position.
- `exec` : remplace le programme du processus, sans créer de processus et sans changer son PID. Un `exec` réussi ne revient pas dans l'ancien code ; en cas d'échec, il retourne −1.
- `wait` / `waitpid` : attendent et récupèrent l'état des fils. Un seul `wait` ne récupère pas nécessairement tous les fils.
- Zombie : fils terminé dont le père n'a pas encore récupéré l'état. Orphelin : processus vivant dont le père s'est terminé ; il est adopté par un sous-récolteur ou, à défaut, par le processus d'initialisation.
- États à reconnaître : R = exécutable/en cours d'exécution ; S = sommeil interruptible ; D = attente non interruptible ; T = stoppé ; Z = zombie.
- `ps`, `top`, `jobs`, `fg`, `bg`, `&` : observation et contrôle des tâches. `jobs` concerne les travaux du shell courant.

### Mémoire et signaux — CM2, TD2

- Mémoire virtuelle ≠ RAM utilisée. La MMU traduit les adresses virtuelles et contribue à la protection ; pages virtuelles et cadres physiques sont à distinguer.
- Régions : text = code ; data = données globales/statiques initialisées non nulles, en général ; bss = globales/statiques à zéro ; heap/tas = allocations dynamiques ; stack/pile = appels de fonctions et variables locales, généralement.
- `malloc` réserve un bloc, sans initialiser son contenu ; `calloc` fournit un bloc initialisé à zéro. **Ni l'un ni l'autre ne garantit que toute la mémoire est immédiatement matérialisée en RAM.**
- Vérifier l'échec d'allocation, les tailles, les limites et la durée de vie ; conserver l'adresse de base à transmettre à `free`.
- Pour une chaîne de longueur n, prévoir n + 1 octets avec le caractère nul final.
- Un accès hors limites est un comportement indéfini : il ne provoque pas obligatoirement un crash immédiat. `SIGSEGV` peut signaler une violation mémoire.
- `kill` envoie un signal ; il ne signifie pas toujours « tuer ». `SIGTERM` demande une terminaison, `SIGSTOP` stoppe, `SIGCONT` reprend, `SIGKILL` impose la terminaison.
- **SIGKILL et SIGSTOP ne peuvent être ni interceptés, ni ignorés, ni bloqués. SIGCONT peut avoir un gestionnaire.**
- Ctrl+C envoie normalement SIGINT ; Ctrl+Z envoie normalement SIGTSTP au groupe de processus au premier plan.
- `sigaction` installe une disposition ; `sigprocmask` modifie le masque des signaux bloqués. Un signal bloqué n'est pas la même chose qu'un signal ignoré.
- `alarm` programme un SIGALRM ; `pause` attend un signal. Un `sleep` n'est pas une synchronisation fiable entre tâches.
- Un fils hérite des dispositions et du masque des signaux au `fork`. Lors d'un `exec`, les gestionnaires installés sont réinitialisés ; les signaux ignorés restent généralement ignorés.
- Un gestionnaire de signal doit rester minimal : beaucoup de fonctions usuelles, dont `printf`, ne sont pas async-signal-safe. On peut notamment poser un drapeau de type `volatile sig_atomic_t` pour un traitement ultérieur.

### Threads et synchronisation — CM3, TD3

- Les threads d'un processus partagent notamment globales, tas et descripteurs ; chacun possède notamment sa pile et son contexte d'exécution.
- `pthread_create` crée un thread ; `pthread_join` attend sa terminaison et peut récupérer son résultat.
- Le retour de `main` ou un appel à `exit` termine le processus entier. `pthread_exit` termine seulement le thread appelant.
- Une incrémentation ordinaire n'est pas une opération atomique. Des accès concurrents conflictuels sans synchronisation constituent une data race : comportement indéfini en C.
- Mutex = exclusion mutuelle autour d'une section critique. Protéger tous les accès concernés, pas seulement les écritures.
- Sémaphore = compteur d'autorisations : attente/acquisition avec `sem_wait`, restitution/signalement avec `sem_post`. Il peut limiter l'accès à plusieurs ressources identiques.
- Variable de condition = attente d'un état partagé, sous mutex. Tester la condition dans une boucle ; l'attente libère le mutex puis le reprend avant de revenir.
- Une attente circulaire de verrous peut créer un interblocage. Fixer un ordre d'acquisition commun aide à l'éviter.
- La valeur nice la plus basse favorise la tâche : plage usuelle Linux de −20 à 19. Cela ne garantit pas un ordre précis d'exécution.

### Fichiers, IPC et réseau — CM4–CM5, TD4–TD5

- Descripteurs standards : 0 = entrée, 1 = sortie, 2 = erreur.
- `open` retourne un descripteur ou −1 ; `read` retourne le nombre d'octets lus, 0 en fin de flux, −1 en cas d'erreur ; `write` peut écrire moins d'octets que demandé.
- `read` ne rajoute pas de caractère nul : un bloc lu n'est pas automatiquement une chaîne C.
- `lseek` change la position dans un fichier compatible avec cette opération.
- `>` remplace le contenu du fichier cible, `>>` ajoute ; `2>` redirige stderr ; `|` relie stdout d'une commande à stdin de la suivante.
- `dup2(source, destination)` fait référencer à destination la même ouverture que source. Rediriger stdout vers un tube signifie que les écritures vers stdout alimentent ce tube.
- Tube anonyme : `pipe` fournit une lecture en [0] et une écriture en [1]. Le créer avant `fork` pour hériter des extrémités. Deux tubes pour un aller-retour.
- Tube vide avec au moins un écrivain encore ouvert : la lecture bloquante attend. Tube vidé et toutes les écritures fermées : lecture à 0, donc EOF.
- Fermer les extrémités inutiles est indispensable, notamment pour permettre la détection d'EOF.
- FIFO : tube nommé accessible par un chemin ; adapté aussi à des processus sans parenté.
- `mmap` projette un fichier ou une zone mémoire ; erreur = `MAP_FAILED`, pas NULL. `MAP_SHARED` et `MAP_PRIVATE` n'ont pas les mêmes effets sur le partage des modifications. `munmap` retire la projection.
- Files POSIX : `mq_open`, `mq_send`, `mq_receive`, `mq_close`, `mq_unlink`. Les messages sont distincts et les priorités les plus élevées sont reçues d'abord, FIFO entre messages de même priorité.
- TCP : flux d'octets fiable, ordonné, connecté, sans frontières de messages applicatifs. UDP : datagrammes, sans garantie de livraison ni d'ordre.
- Serveur TCP : socket → bind → listen → accept → échanges → fermeture. `accept` fournit une nouvelle socket de dialogue ; la socket d'écoute reste disponible.
- Client TCP : socket → connect → échanges → fermeture. Un bind explicite côté client n'est généralement pas nécessaire.
- UDP non connecté : socket, bind côté récepteur, sendto/recvfrom ; pas de listen/accept.
- Ports 0–1023 : ports privilégiés sous Linux dans la configuration usuelle. L'ordre réseau des entiers multioctets est big-endian ; `htons`/`htonl` convertissent vers cet ordre.

### Sécurité — TD6

- Buffer overflow : accès au-delà d'un tampon ; peut corrompre des données, provoquer un crash ou compromettre le programme.
- Corriger la cause : contrôler les tailles avant copie, réserver le caractère nul, refuser ou gérer explicitement la troncature. Une fonction dite bornée n'est sûre que si ses paramètres le sont.
- AddressSanitizer : outil de test instrumentant le programme pour détecter de nombreuses erreurs mémoire, sur pile et tas notamment. Il ne détecte pas tout, en particulier tous les débordements entre champs d'une même structure.
- Stack protector : canari pour détecter certaines corruptions de pile avant le retour ; pas une protection générale du tas ni une correction des débordements.
- ASLR : randomisation des adresses ; PIE rend l'exécutable relogeable et permet de randomiser son code avec ASLR.
- FORTIFY : renforcement de certaines fonctions de bibliothèque lorsque les tailles sont déterminables ; portée liée au compilateur, au niveau et à l'optimisation. Ce n'est pas exclusivement une protection de pile.
- Valgrind aide notamment à repérer accès invalides, libérations invalides et fuites. GDB aide à inspecter l'exécution et les états ; RIP est le pointeur d'instruction sur x86-64.
- OWASP SAMM : modèle d'amélioration de la maturité de la sécurité logicielle. Relier une mesure concrète à un objectif : règles de développement, contrôles dans la chaîne de compilation, tests, suivi des corrections.

> Attention aux raccourcis des supports : les tailles de pile, la séparation 3 Go/1 Go et les plages de signaux dépendent du système/architecture. Ne pas les présenter comme des constantes universelles.

## 2. Mini-QCM — une seule bonne réponse par question

À faire avant de regarder le corrigé.

1. `fork` retourne dans le fils : A. son PID · B. 0 · C. le PID du père.
2. Un `exec` réussi : A. crée un fils · B. change le PID · C. remplace le programme courant.
3. Un zombie est : A. terminé mais non récupéré · B. en sommeil · C. un processus sans père vivant.
4. Quels signaux sont non interceptables ? A. SIGTERM/SIGINT · B. SIGKILL/SIGCONT · C. SIGKILL/SIGSTOP.
5. Après `fork`, une globale ordinaire modifiée par le fils : A. modifie celle du père · B. ne modifie pas celle du père · C. est forcément partagée.
6. Entre threads d'un même processus, les globales sont : A. partagées · B. toujours copiées · C. toujours protégées.
7. `pthread_join` : A. crée un thread · B. attend un thread · C. incrémente un sémaphore.
8. Un mutex sert principalement à : A. transporter des données · B. tuer une tâche · C. protéger une section critique.
9. `read` retourne 0 sur un tube vidé lorsque : A. tous les écrivains sont fermés · B. le père dort · C. le tube vient d'être créé.
10. `pipe(p)` donne l'écriture sur : A. p[0] · B. p[1] · C. les deux indistinctement.
11. `accept` retourne : A. la taille du message · B. le PID du client · C. une nouvelle socket de dialogue.
12. En TCP, un `write` côté émetteur correspond nécessairement à un `read` côté récepteur : A. vrai · B. faux · C. seulement sur localhost.
13. Une lecture de fichier fournit automatiquement une chaîne terminée par zéro : A. vrai · B. faux · C. seulement avec open.
14. `calloc` garantit : A. toute la RAM immédiatement attribuée · B. une pile plus grande · C. des octets initialisés à zéro dans le bloc fourni.
15. ASLR sert à : A. rendre certaines adresses moins prévisibles · B. vérifier toutes les copies · C. supprimer tous les débordements.
16. Le stack protector : A. remplace la validation des entrées · B. détecte certaines corruptions de pile · C. protège tous les objets du tas.

### Corrigé du QCM

1 B ; 2 C ; 3 A ; 4 C ; 5 B ; 6 A ; 7 B ; 8 C ; 9 A ; 10 B ; 11 C ; 12 B ; 13 B ; 14 C ; 15 A ; 16 B.

Pour chaque erreur, réexpliquer la notion avec ses propres mots plutôt que retenir seulement la lettre.

## 3. Lire du code : une méthode systématique

1. **Identifier les acteurs** : processus, threads, père, fils, client, serveur.
2. **Tracer les créations** : arbre des fork, threads créés, branche exécutée par chacun. Compter seulement les créations réellement atteintes.
3. **Classer les ressources** : mémoire privée ou partagée ? Quel descripteur référence quel fichier, tube ou socket ?
4. **Repérer les blocages et contraintes d'ordre** : wait, join, read, accept, mutex, sémaphore. Un sleep ne garantit pas l'ordre.
5. **Séparer certain et possible** : ordre local à chaque tâche, ordre imposé par synchronisation, puis entrelacements possibles. Ne pas inventer d'ordre global.
6. **Vérifier les erreurs** : retours, tailles, caractère nul, accès concurrents, fermetures et libérations.
7. **Conclure** : résultat garanti ou non, terminaison, zombies, EOF, fuite, interblocage, comportement indéfini.

Les fragments ci-dessous supposent les en-têtes nécessaires présents et les appels système réussis, sauf discussion contraire.

### Lecture A — mémoire après fork

```c
int x = 5;
pid_t p = fork();
if (p == 0) {
    x += 3;
    printf("F %d\n", x);
} else {
    waitpid(p, NULL, 0);
    printf("P %d\n", x);
}
```

**Questions :** combien de processus ? Quelles valeurs ? Quel ordre ?

**Corrigé :** deux processus au total. Le fils affiche F 8 ; le père P 5 car sa variable n'est pas modifiée par le fils. L'attente impose la fin du fils avant l'affichage du père : F 8 puis P 5.

### Lecture B — compter les fork

```c
for (int i = 0; i < 3; i++) {
    fork();
}
printf("Bonjour\n");
```

**Questions :** combien de processus au total ? De nouvelles créations ? D'affichages ?

**Corrigé :** 1 → 2 → 4 → 8 processus, donc 7 créations et 8 affichages. Tous les processus continuent la boucle. Si chaque fils sortait de la boucle immédiatement après sa création et que seul le père poursuivait les créations, on aurait 1 père + 3 fils. L'ordre des huit affichages n'est pas imposé.

### Lecture C — exécution et attente

```c
pid_t p = fork();
if (p == 0) {
    execlp("echo", "echo", "Salut", (char *)NULL);
    puts("Echec exec");
    _exit(1);
}
waitpid(p, NULL, 0);
puts("Fin pere");
```

**Questions :** « Echec exec » est-il affiché ? Le PID change-t-il ? Quand le père affiche-t-il ?

**Corrigé :** si exec réussit, le fils devient le programme echo avec le même PID et affiche Salut ; il n'exécute pas puts. Le père affiche Fin pere après sa terminaison. En cas d'échec d'exec, le code suivant est atteint. Attention : avec `_exit`, un texte écrit via la bibliothèque tamponnée n'est pas nécessairement vidé ; un diagnostic robuste d'échec utilise par exemple stderr et une fonction adaptée.

### Lecture D — partage entre threads

```c
int compteur = 0;
void *travail(void *arg) {
    for (int i = 0; i < 100000; i++) {
        compteur++;
    }
    return NULL;
}
/* main crée deux threads exécutant travail,
   fait un join sur chacun, puis affiche compteur. */
```

**Questions :** compteur est-il partagé ? 200000 est-il garanti ? Les join suffisent-ils ?

**Corrigé :** la globale est partagée. Les incréments concurrents non protégés créent une data race ; en C le comportement est indéfini. On ne peut pas garantir un résultat, ni même une plage numérique. Les join attendent la fin mais ne protègent pas les incréments entre eux. Protéger les accès par mutex ou utiliser une opération atomique adaptée. Après correction, 200000 est garanti si les deux boucles se terminent normalement.

### Lecture E — tube et EOF

```c
int p[2];
pipe(p);
if (fork() == 0) {
    close(p[0]);
    write(p[1], "OK", 2);
    close(p[1]);
    _exit(0);
}
/* le père a oublié close(p[1]); */
char buf[8];
ssize_t n;
while ((n = read(p[0], buf, sizeof buf)) > 0) {
    write(STDOUT_FILENO, buf, n);
}
```

**Questions :** qui écrit ? Pourquoi le père peut-il rester bloqué après OK ?

**Corrigé :** le fils écrit ; le père lit et affiche les octets. Mais le père conserve lui-même une extrémité d'écriture ouverte : une fois le tube vide, sa lecture suivante peut attendre indéfiniment au lieu de recevoir EOF. Fermer l'écriture inutilisée dans le père, fermer la lecture après usage, puis récupérer le fils avec waitpid. Ne pas attendre d'abord la terminaison d'un écrivain qui pourrait remplir un gros tube : cela peut aussi bloquer les deux processus.

### Lecture F — erreur mémoire

```c
char *p = malloc(strlen(argv[1]));
strcpy(p, argv[1]);
free(p);
printf("%s\n", p);
```

**Questions :** quels défauts ? Le programme doit-il forcément planter ?

**Corrigé :** argument non vérifié ; retour de malloc non vérifié ; un octet manque pour le caractère nul ; lecture après libération. Les deux derniers défauts sont des comportements indéfinis, pas des crashs obligatoires. Valider l'argument, réserver la bonne taille, contrôler l'allocation et ne plus utiliser le bloc après free.

### Piège directement présent dans le TD4

Un fichier est ouvert **avant fork**, puis père et fils font des read sur le descripteur hérité : ils partagent la position dans l'ouverture du fichier. Ils ne relisent donc pas automatiquement chacun depuis le début. Si le tampon lu n'est pas terminé par zéro, l'afficher avec `%s` est en plus incorrect. Les sleep du TD suggèrent un scénario, mais ne démontrent pas un ordre garanti.

## 4. Résoudre un problème SANS code

### Structure d'une bonne réponse

**Besoin → mécanisme choisi et justification → création/initialisation → rôle de chaque acteur → synchronisation et échanges → erreurs et nettoyage.**

Nommer une fonction est utile, mais ne suffit pas. Il faut expliquer qui l'utilise, sur quelle ressource et dans quel ordre.

### Problème 1 — lancer un programme et attendre son résultat

**Méthode : fork + exec + waitpid.**

1. Le père crée un fils par fork et vérifie l'échec éventuel.
2. Le fils remplace son programme par la commande voulue avec exec, en fournissant les arguments.
3. Si exec échoue, le fils signale l'erreur puis termine avec un code d'échec.
4. Le père attend précisément ce fils avec waitpid.
5. Il distingue une terminaison normale d'une terminaison par signal. Il extrait le code avec WEXITSTATUS seulement si WIFEXITED est vrai.

**À justifier :** exec seul remplacerait le programme du père ; fork permet au père de continuer à exister et de récupérer le résultat.

### Problème 2 — le père envoie deux nombres, le fils renvoie leur somme

**Méthode : deux tubes anonymes créés avant fork.**

1. Créer un tube père → fils et un tube fils → père, puis créer le fils.
2. Chaque processus ferme les deux extrémités qu'il n'utilise pas.
3. Le père envoie les deux nombres ; le fils les lit et calcule.
4. Le fils renvoie la somme sur l'autre tube ; le père la lit et l'affiche.
5. Définir le format et la taille des données ; gérer lectures/écritures incomplètes et erreurs.
6. Fermer les extrémités utilisées ; le père récupère la terminaison du fils.

**À justifier :** un tube donne un seul sens de communication. Éviter que les deux acteurs commencent chacun par attendre une donnée que l'autre n'a pas envoyée.

### Problème 3 — plusieurs threads mettent à jour un compteur

**Méthode : threads + mutex.**

1. Initialiser le compteur partagé et un mutex avant de lancer les threads.
2. Donner à chaque thread des arguments stables pendant son utilisation : ne pas leur transmettre sans précaution l'adresse d'une même variable de boucle modifiée en parallèle.
3. Verrouiller avant les accès conflictuels au compteur, effectuer la section critique, puis déverrouiller sur tous les chemins.
4. Laisser hors du verrou les calculs indépendants pour conserver du parallélisme.
5. Le thread principal attend tous les threads par join, puis exploite le résultat et détruit le mutex.

**À justifier :** join assure l'attente finale ; le mutex assure l'exclusion pendant les mises à jour. Ce ne sont pas des mécanismes interchangeables.

### Problème 4 — producteur et consommateur avec stockage limité

**Méthode : tampon partagé + mutex + deux sémaphores.**

1. Initialiser le nombre de places libres à la capacité du tampon et le nombre d'éléments disponibles à zéro.
2. Le producteur attend une place libre, verrouille le tampon, ajoute l'élément, déverrouille, puis signale un élément disponible.
3. Le consommateur attend un élément disponible, verrouille, retire l'élément, déverrouille, puis signale une place libre.
4. Prévoir la fin des échanges afin qu'aucun acteur ne reste bloqué à l'arrêt.

**Piège :** ne pas conserver le mutex pendant l'attente sur un sémaphore si cela empêche l'autre acteur de faire progresser l'état attendu.

### Problème 5 — serveur TCP qui traite plusieurs clients

**Méthode : socket d'écoute + boucle accept + un fils ou un thread par client.**

1. Créer la socket, lui associer l'adresse et le port avec bind, puis activer l'écoute avec listen.
2. Dans une boucle, accepter un client ; accept fournit sa socket de dialogue.
3. Confier cette socket à un fils ou un thread ; le serveur principal revient accepter d'autres connexions.
4. L'acteur de traitement reçoit la requête, la traite, répond puis ferme la connexion.
5. Définir les limites des messages : longueur annoncée, séparateur ou taille fixe, car TCP transporte un flux.
6. Avec fork, fermer la socket de dialogue dans le père et la socket d'écoute dans le fils ; récupérer les fils terminés pour éviter les zombies.
7. Avec des threads, ne pas fermer la socket de dialogue depuis le thread principal avant la fin du traitement : les descripteurs sont partagés. Protéger les données communes et gérer la récupération des threads.

**À justifier :** la socket d'écoute reçoit les nouvelles connexions ; les échanges utilisent les sockets retournées par accept. Le backlog n'est pas un nombre total maximal de clients traités pendant la vie du serveur.

### Problème 6 — reproduire un pipeline entre deux commandes

**Méthode : tube + deux fils + dup2 + exec.**

1. Le père crée le tube avant les deux fils.
2. Le premier fils redirige stdout vers l'écriture du tube, ferme les descripteurs devenus inutiles, puis lance la première commande avec exec.
3. Le second redirige stdin vers la lecture du tube, ferme les descripteurs inutiles, puis lance la deuxième commande.
4. Le père ferme ses deux extrémités et récupère les deux fils.

**À justifier :** les commandes utilisent leurs flux standards sans connaître le tube. Une écriture laissée ouverte peut empêcher la deuxième commande de voir EOF.

### Problème 7 — arrêter, reprendre ou terminer un fils

**Méthode : conserver son PID et lui envoyer des signaux.**

1. Le père crée le fils et conserve son PID.
2. Selon la commande utilisateur, il envoie SIGSTOP pour stopper, SIGCONT pour reprendre, SIGTERM pour demander une terminaison propre.
3. Installer au besoin les dispositions de signaux avec sigaction. Pour un fils stoppé, prévoir sa reprise si la terminaison dépend de l'exécution de son gestionnaire.
4. Prévoir un délai et SIGKILL en dernier recours si le fils ne termine pas.
5. Récupérer son état avec waitpid et fermer les ressources.

**À justifier :** stoppé n'est pas terminé. Un signal peut notifier un événement ; il ne remplace pas un canal pour transmettre de gros volumes de données.

### Problème 8 — partager ou transmettre des données entre programmes

Choisir en fonction du besoin, puis détailler la mise en place :

- **Échanges de messages distincts entre programmes locaux :** file POSIX nommée ; convenir du nom, des tailles et priorités, ouvrir, envoyer/recevoir, fermer, puis supprimer le nom quand approprié.
- **Flux local entre programmes sans parenté :** FIFO ; créer le chemin, organiser les ouvertures pour éviter les blocages, lire/écrire, fermer et supprimer le chemin.
- **Données partagées en mémoire :** objet partagé ou fichier mappé en MAP_SHARED ; convenir de la taille/structure, mapper dans les processus, protéger les accès par une synchronisation interprocessus adaptée, puis démonter et nettoyer.
- **Machines différentes :** sockets ; définir le protocole et les limites des messages, traiter les déconnexions et les erreurs.

**À justifier :** partager la mémoire ne synchronise pas automatiquement les accès ; les variables ordinaires après fork ne constituent pas un tel partage.

### Problème 9 — rendre robuste une copie d'entrée utilisateur

**Méthode : validation + copie maîtrisée + défenses complémentaires.**

1. Déterminer la capacité réelle du tampon et réserver la place du caractère nul.
2. Vérifier la longueur et choisir explicitement entre rejet d'une entrée trop longue et troncature acceptable.
3. Copier avec une taille correcte, vérifier le résultat, puis n'utiliser que des données correctement terminées et valides.
4. Tester les cas vide, limite, trop long et les erreurs d'allocation ; utiliser les avertissements, ASan et/ou Valgrind.
5. Compléter avec stack protector, PIE/ASLR et FORTIFY selon l'environnement.

**À justifier :** les protections limitent ou détectent certains effets, mais la correction de la cause reste nécessaire. Une absence de crash n'est pas une preuve de sûreté.

### Problème 10 — proposer une démarche de sécurité logicielle (TD6, SAMM)

**Méthode : objectif de sécurité → actions concrètes → vérification → amélioration.**

Par exemple, pour sécuriser la construction du logiciel : définir les options de compilation de référence, les appliquer automatiquement dans la CI, ajouter des tests mémoire et une analyse statique, identifier les responsables du traitement des alertes et vérifier que les défauts sont corrigés. Pour montrer une progression de maturité, expliquer comment on passe d'actions ponctuelles à une pratique documentée, reproductible et suivie. Pour répondre à un niveau SAMM précis, rattacher les propositions aux objectifs de la pratique et du stream demandés dans l'énoncé.

## 5. Checklist de fin de révision

Je sais, sans regarder :

- [ ] Distinguer processus/thread, zombie/orphelin, mémoire virtuelle/RAM.
- [ ] Donner les trois retours de fork et expliquer exec/wait.
- [ ] Tracer les processus et distinguer affichage certain/ordre possible.
- [ ] Repérer un accès hors limites, un oubli du caractère nul et un use-after-free.
- [ ] Expliquer une data race et les rôles différents de mutex/join/sémaphore.
- [ ] Dessiner un ou deux tubes et indiquer toutes les fermetures nécessaires.
- [ ] Expliquer les conditions d'EOF et les causes de blocage.
- [ ] Décrire les étapes serveur/client TCP et distinguer TCP/UDP.
- [ ] Choisir une IPC en justifiant mon choix.
- [ ] Présenter une solution sans code, avec acteurs, ordre, erreurs et nettoyage.
- [ ] Expliquer les protections du TD6 sans prétendre qu'elles corrigent toutes les erreurs.

**Conseil de travail :** pour chaque notion, faire successivement une question de définition, une lecture de code et un problème à expliquer à voix haute. Si le temps est limité, commencer par fork/exec/wait, threads/mutex, tubes/dup2, sockets TCP et erreurs mémoire ; c'est un ordre de travail transversal, pas une prédiction du barème.
