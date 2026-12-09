TP3 — Réponses

Mohamed Hammami 

Partie 1 — Pyramide des tests
Q1. Pour chacun des dossiers, indiquez le niveau de la pyramide, l'outil utilisé et si Docker doit tourner.
Dossier	Niveau	Outil	Stack Docker nécessaire
tests/unit	Tests unitaires	Vitest	Non
tests/component	Tests de composants	Vitest + React Testing Library + jsdom	Non
tests/integration	Tests d'intégration	Vitest / outil HTTP du projet	Oui, notamment Strapi
tests/e2e	Tests de bout en bout	Playwright	Oui, application et services nécessaires
Q2. Pourquoi la pyramide est-elle large à la base et étroite au sommet ?

La pyramide est large à la base et étroite au sommet pour deux raisons principales :

Le coût d'exécution : les tests unitaires sont rapides et peu coûteux, tandis que les tests E2E sont plus longs et nécessitent un environnement complet.
La fiabilité et la maintenance : les tests unitaires sont généralement plus simples et moins instables. Les tests E2E dépendent de plusieurs composants et peuvent être sensibles à l'environnement.

Il est donc préférable d'avoir beaucoup de tests unitaires, moins de tests d'intégration et encore moins de tests E2E.

Partie 2 — Tests unitaires
Q3. Combien de tests sont exécutés et combien échouent ?
Nombre de tests exécutés : [À compléter]
Nombre de tests échoués : [À compléter]

Message d'échec :

text
[Recopier ici le message exact de Vitest]


Expected représente la valeur attendue par le test.

Received représente la valeur réellement retournée par la fonction.

La différence entre les deux indique que le résultat obtenu ne correspond pas au comportement attendu.

Q4. Quelle était la cause du bug dans formatDuration ?

Le bug provenait d'une mauvaise gestion du calcul et du formatage de la durée, notamment lorsqu'il fallait traiter les valeurs limites ou les secondes restantes.

La correction fournie permet de calculer correctement les minutes et les secondes et de produire le format attendu.

Elle évite ainsi les résultats incorrects pour les durées concernées par le bug.

Q5. Couverture avant l'ajout des tests
Indicateur	Couverture
Lignes	[À compléter] %
Branches	[À compléter] %
Fonctions	[À compléter] %

D'après le rapport HTML, les lignes et branches non couvertes sont celles qui correspondent aux chemins d'exécution non parcourus par les tests existants.

Lignes non couvertes : [À compléter].

Branches non couvertes : [À compléter].

Q6. Couverture après l'ajout des deux tests
Indicateur	Nouvelle couverture
Lignes	[À compléter] %
Branches	[À compléter] %
Fonctions	[À compléter] %

Les deux nouveaux tests permettent d'exécuter des chemins supplémentaires qui n'étaient pas couverts auparavant.

Ils vérifient notamment les cas particuliers de formatDuration concernés par la correction.

Il peut rester des lignes ou branches non couvertes si certains cas ne sont pas testés ou si certaines conditions ne peuvent pas être atteintes avec les scénarios actuels.

Q7. Différence entre couverture de lignes et couverture de branches

La couverture de lignes mesure la proportion de lignes exécutées pendant les tests.

La couverture de branches mesure la proportion de chemins possibles dans les conditions exécutés.

Un code couvert à 100 % n'est pas forcément sans bug.

Par exemple, un test peut exécuter une ligne de calcul de durée sans vérifier tous les cas limites. Le code est alors couvert, mais un résultat incorrect peut toujours exister.

Partie 3 — Tests de composant
Q8. Que vérifie CoursCard.test.tsx ?

CoursCard.test.tsx vérifie le comportement du composant React dans son ensemble : affichage des informations, présence des éléments attendus et interaction avec l'interface.

Un test unitaire de formatDuration vérifie uniquement le résultat d'une fonction.

L'outil qui simule le navigateur est jsdom.

Il est généralement configuré dans le fichier de configuration Vitest, par exemple vitest.config.ts ou vite.config.ts, selon le projet.

Q9. Pourquoi rechercher les éléments par rôle ou par texte ?

Les recherches par rôle ou par texte permettent de tester l'interface du point de vue de l'utilisateur.

Elles sont plus robustes que les sélecteurs CSS, car une modification du style ou des classes CSS ne devrait pas casser les tests.

Elles améliorent également l'accessibilité en vérifiant que les éléments sont correctement identifiables.

Q10. Pourquoi ne pas tester app/page.tsx comme un composant ?

app/page.tsx représente la page complète de l'application.

Son fonctionnement dépend de plusieurs éléments : composants, API, navigation et services externes.

Il est donc préférable de la vérifier au niveau E2E avec Playwright, qui teste l'application dans un navigateur réel.

Partie 4 — Tests d'intégration
Q11. Que vérifient les tests d'intégration ?

Les tests d'intégration vérifient que plusieurs parties de l'application fonctionnent correctement ensemble.

Ils permettent notamment de contrôler la communication entre le frontend ou le backend et Strapi, les requêtes HTTP, les réponses de l'API et le format des données.

Ces comportements ne sont pas entièrement vérifiés par les tests unitaires ou les tests de composants.

Q12. Strapi arrêté : quel résultat obtient-on ?

Lorsque Strapi est arrêté, les tests d'intégration qui nécessitent son API échouent généralement.

Le message attendu indique une erreur de connexion ou une impossibilité de joindre le serveur.

Les tests unitaires continuent de passer parce qu'ils testent des fonctions isolées et ne dépendent pas de Strapi.

L'option --no-deps permet de démarrer un service Docker sans démarrer automatiquement ses dépendances définies dans Compose.

Elle est utile pour contrôler séparément les services nécessaires aux tests.

Q13. Un test d'intégration en échec signale-t-il forcément un bug ?

Non. Deux autres causes possibles sont :

Un service externe indisponible, comme Strapi ou une base de données.
Une mauvaise configuration de l'environnement : variables d'environnement, ports, réseau Docker ou données de test incorrectes.
Partie 5 — Tests de bout en bout
Q14. Quel scénario échoue ?

Le scénario qui échoue est celui qui utilise le comportement incorrect de formatDuration dans l'interface utilisateur.

La capture d'écran montre le résultat incorrect affiché dans le navigateur.

La trace Playwright permet de retrouver les actions effectuées, les assertions et l'état de la page au moment de l'échec.

Le lien avec Q3 est que les deux tests détectent le même problème : le résultat incorrect du formatage de la durée.

Le scénario E2E échoue parce que la correction de la partie 2 n'a pas nécessairement été appliquée à la version réellement utilisée par l'application ou parce que le code utilisé par le parcours E2E est différent.

À vérifier dans le TP : identifier si le scénario utilise encore une ancienne version du code, un autre chemin de formatage ou une application non reconstruite.

Q15. Quel test permet de trouver la cause le plus vite ?

Le test unitaire permet généralement de trouver la cause plus rapidement, car il isole directement la fonction concernée.

Le test E2E prouve que le problème touche réellement le parcours de l'utilisateur dans l'application.

Les deux niveaux sont donc complémentaires.

Q16. Tableau des mesures
Niveau	Nombre de tests	Durée d'exécution	Besoin de la stack ?
Unitaire + composant	[À compléter]	[À compléter]	Non
Intégration	[À compléter]	[À compléter]	Oui
E2E	[À compléter]	[À compléter]	Oui
Q17. Qu'est-ce qu'un test flaky ?

Un test flaky est un test instable qui peut réussir ou échouer sans modification du code.

Cela peut être provoqué par des problèmes de timing, de réseau ou de disponibilité des services.

Playwright réduit ce risque grâce à :

L'attente automatique des éléments avant les interactions.
Les assertions comme expect(...).toHaveCount().
Les attentes conditionnelles.
La vérification de l'état réel de la page plutôt que l'utilisation de délais fixes.
Partie 6 — SonarQube
Q18. Configuration sonar-project.properties

Voici un exemple de configuration à adapter aux valeurs réellement utilisées dans le projet :

properties
sonar.projectKey=tp3
sonar.projectName=TP3
sonar.sources=lib
sonar.tests=tests
sonar.test.inclusions=**/*.test.ts,**/*.test.tsx
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.exclusions=app/**,lib/api.ts
sonar.qualitygate.wait=true


Explication :

sonar.projectKey : identifiant unique du projet.
sonar.projectName : nom affiché dans SonarQube.
sonar.sources : dossier contenant le code source analysé.
sonar.tests : dossier contenant les tests.
sonar.test.inclusions : fichiers considérés comme des tests.
sonar.javascript.lcov.reportPaths : emplacement du rapport de couverture LCOV.
sonar.exclusions : fichiers exclus de l'analyse ou des mesures concernées selon la configuration.
sonar.qualitygate.wait=true : demande au scanner d'attendre le résultat du Quality Gate.

On exclut app/** et lib/api.ts du calcul de couverture parce que ces éléments dépendent notamment de l'environnement applicatif et des services externes. Ils ne sont pas directement couverts par les tests unitaires classiques.

Q19. Analyse du Quality Gate TP3
Indicateur	Résultat
Quality Gate	FAILED
Conditions en échec	[À compléter]
Bugs	[À compléter]
Vulnérabilités	[À compléter]
Security Hotspots	[À compléter]
Code Smells	[À compléter]
Couverture	[À compléter] %
Duplication	[À compléter] %

Le Quality Gate est rouge lorsque les conditions configurées ne sont pas respectées.

Q20. Différence entre les problèmes SonarQube
Bug : erreur dans le code pouvant provoquer un comportement incorrect.
Vulnérabilité : problème de sécurité exploitable pouvant compromettre l'application.
Security Hotspot : partie du code nécessitant une vérification humaine pour déterminer si elle présente réellement un risque.
Code Smell : problème de qualité qui rend le code plus difficile à comprendre, maintenir ou faire évoluer.

Exemples possibles dans ce TP : un calcul de durée incorrect pour un bug, un secret intégré au code pour une vulnérabilité et une complexité inutile pour un code smell.

Q21. Analyse de la vulnérabilité

La vulnérabilité concerne l'utilisation d'un mot de passe directement intégré dans le code source.

La correction fournie consiste à récupérer le mot de passe depuis une variable d'environnement plutôt que de le conserver dans le dépôt.

Le chemin devient :

Le secret est configuré dans l'environnement.
L'application récupère sa valeur depuis la variable d'environnement.
Le code utilise cette valeur pour effectuer l'opération nécessaire.

Un secret présent dans le code est dangereux, même dans un dépôt privé, car il peut être exposé dans les commits, les sauvegardes, les logs ou les copies du dépôt.

Q22. Code smells corrigés dans CoursList.tsx

La correction améliore la qualité et la lisibilité du composant.

Les code smells peuvent concerner :

La complexité excessive : simplification de la logique.
La duplication : réutilisation de portions de code.
Les variables inutiles : suppression des déclarations inutilisées.
Les expressions difficiles à lire : simplification des conditions.

Les règles exactes, leurs sévérités et les changements correspondants doivent être relevés dans l'onglet Issues de votre rapport SonarQube.

Q23. Où se trouve le code dupliqué ?

Le code dupliqué se trouve dans les fichiers signalés par SonarQube dans la section Duplications.

Pour le supprimer, on pourrait extraire les portions identiques dans une fonction ou un composant réutilisable.

Cela permettrait de réduire la répétition et de faciliter la maintenance.

La modification n'est pas effectuée conformément à la consigne du TP.

Q24. Qu'est-ce que la dette technique ?

La dette technique représente l'effort estimé nécessaire pour corriger les problèmes de maintenabilité du code.

SonarQube l'exprime généralement sous forme de durée estimée, par exemple en minutes, heures ou jours.

État	Dette technique
Avant corrections	[À compléter]
Après corrections	[À compléter]

Une dette technique élevée indique que davantage de travail sera nécessaire pour améliorer la qualité du code.

Q25. Que signifie New Code ?

New Code représente le code ajouté ou modifié pendant une période ou une comparaison définie dans SonarQube.

Le Quality Gate TP3 peut notamment contrôler :

La couverture du nouveau code.
Les duplications du nouveau code.
Les bugs et vulnérabilités introduits.
Les code smells introduits.

SonarQube recommande de juger le nouveau code pour éviter de bloquer continuellement les évolutions à cause d'anciens problèmes.

L'objectif est d'éviter d'introduire de nouveaux défauts et d'améliorer progressivement la qualité globale.

Q26. Que fait le scanner avec sonar.qualitygate.wait=true ?

Lorsque le Quality Gate est rouge, le scanner attend le résultat de l'analyse puis termine avec une erreur.

Le message affiché est :

text
QUALITY GATE STATUS: FAILED


Ce comportement est utile dans un pipeline CI, car il permet de détecter automatiquement les problèmes de qualité.

Le pipeline peut alors empêcher la fusion d'une Pull Request si les conditions du Quality Gate ne sont pas respectées.

Partie 7 — Synthèse
Q27. Proposer l'ordre des étapes d'un pipeline CI

L'ordre proposé est :

Installation des dépendances : préparer l'environnement.
Build : vérifier que l'application peut être compilée.
Tests unitaires : vérifier les fonctions isolées.
Tests de composants : vérifier le comportement des composants React.
Démarrage de la stack Docker : préparer Strapi et les services nécessaires.
Tests d'intégration : vérifier les communications entre les services.
Tests E2E : vérifier les parcours utilisateurs avec Playwright.
Analyse SonarQube : analyser les bugs, vulnérabilités, code smells, couverture et duplications.
Vérification du Quality Gate : bloquer le pipeline si les conditions ne sont pas respectées.

Les étapes qui doivent bloquer le merge d'une Pull Request sont :

L'échec du build.
L'échec des tests unitaires.
L'échec des tests de composants.
L'échec des tests d'intégration.
L'échec des tests E2E critiques.
L'échec du Quality Gate SonarQube.

Cette organisation permet de détecter les erreurs simples rapidement, puis de vérifier progressivement le fonctionnement global de l'application avant son intégration dans la branche principale.

Conclusion générale

Ce TP montre l'importance des différents niveaux de tests dans un projet logiciel.

Les tests unitaires permettent de détecter rapidement les erreurs dans les fonctions. Les tests de composants vérifient le comportement de l'interface. Les tests d'intégration vérifient la communication entre les services et les tests E2E valident les parcours réels des utilisateurs.

Enfin, SonarQube complète les tests en analysant la qualité, la maintenabilité et la sécurité du code.

L'intégration de ces outils dans un pipeline CI permet d'automatiser les vérifications et d'éviter l'intégration de code présentant des défauts importants.