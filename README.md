# LAB-11-Bypass-de-la-D-tection-de-Root-Android-avec-Frida-Hooks-Java-Natif-
Étape 1 — Démarrage et repérage du package : 
Étape 1 consiste à préparer l’environnement et identifier l’application cible. On commence par connecter l’appareil en USB avec le débogage activé et lancer frida-server sur l’émulateur ou le téléphone. Ensuite, on utilise frida-ps -Uai pour lister les applications installées afin de repérer le package de l’application cible. Un filtre PowerShell comme Select-String -Pattern root,beer,checker peut être utilisé en option pour rechercher des applications liées à des tests de sécurité, mais ce n’est pas obligatoire
<img width="1919" height="534" alt="image" src="https://github.com/user-attachments/assets/1ceb9db9-602f-4c7a-8afc-f779a7ee9232" />

Étape 2 — Script Frida (bypass Java) prêt à l’emploi : 
Cette étape consiste à créer un script Frida (bypass_root.js) sur votre PC afin de contourner les vérifications de root effectuées au niveau Java. Le script intercepte plusieurs méthodes sensibles comme Build.TAGS, File.exists, Runtime.exec et les vérifications de la bibliothèque RootBeer. Il modifie leur comportement pour masquer la présence de root et empêcher les détections basiques.
Une fois le script créé, il est injecté dans l’application cible avec Frida au moment de son lancement. L’objectif est de neutraliser les contrôles de sécurité côté Java pour permettre à l’application de s’exécuter normalement sans détecter le root.
<img width="433" height="56" alt="image" src="https://github.com/user-attachments/assets/fb77954e-1248-4861-94f4-8bfd4fee2eee" />
<img width="1108" height="296" alt="image" src="https://github.com/user-attachments/assets/be7b0df8-99c2-4987-888e-f60326ddfe5c" />

Étape 3 — Ajouter des hooks natifs (si la détection passe par du code C/C++) :
Cette étape consiste à contourner les vérifications de root effectuées au niveau natif (NDK), où l’application utilise directement des appels système comme open, openat, access, stat ou lstat pour détecter des fichiers sensibles liés au root.
Le script bypass_native.js intercepte ces fonctions au niveau système et bloque leur exécution lorsqu’elles concernent des chemins suspects comme /system/bin/su, busybox ou les fichiers /proc/mounts. Lorsqu’un chemin dangereux est détecté, le hook empêche l’accès en modifiant la valeur de retour, ce qui fait croire à l’application que le fichier n’existe pas.
<img width="237" height="40" alt="image" src="https://github.com/user-attachments/assets/f55489d7-b154-4c35-a0f3-97980776c576" />
<img width="1065" height="290" alt="image" src="https://github.com/user-attachments/assets/65bed132-a9e5-49a8-b5b5-4f96d544b586" />

Étape 5 — Méthodes de lancement et conseils pratiques: 
L’étape 5 consiste à utiliser différentes méthodes avec Frida pour analyser une application Android. On peut soit lancer l’application directement sous Frida avec l’option -f afin d’injecter le script dès le démarrage et intercepter toutes les protections, soit attacher Frida à une application déjà ouverte avec -n, ce qui est utile lorsque les vérifications de sécurité se font très tôt. On peut aussi utiliser frida-trace pour suivre les appels système et fonctions natives comme open, access, read ou fopen, afin de comprendre comment l’application interagit avec le système. L’objectif global est d’observer et analyser le comportement de l’application au niveau Java et natif.








