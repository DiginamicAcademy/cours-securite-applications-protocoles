# Syllabus : La sécurité des applications et des protocoles réseau par l'attaque

## Fiche signalétique

| Élément | Contenu |
| --- | --- |
| Intitulé | La sécurité des applications et des protocoles réseau par l'attaque |
| Certification | RNCP40573, Expert en informatique et systèmes d'information (EISI), niveau 7, certificateur 3W ACADEMY |
| Bloc de compétences | RNCP40573BC03, Concevoir et développer une application informatique |
| Durée | 3 journées, soit 21 heures (7 heures par journée) |
| Modalité | Mixte : présentiel, distanciel ou mode mixte selon la session |
| Encadrement | Animée par un formateur ou une formatrice, sur place ou à distance selon le mode de la session |
| Langue | Français |
| Évaluation | QCM évaluatif de 20 questions, seuil de réussite 0,7, tentative unique, seule note du bulletin ; TP intégrateur facultatif et non noté |

## Public visé

Ce module s'adresse aux apprenants du titre RNCP40573, Expert en informatique et systèmes d'information (EISI), qui préparent le bloc de compétences RNCP40573BC03, Concevoir et développer une application informatique.

## Prérequis

- Avoir suivi les journées précédentes du parcours sur les vulnérabilités web, notamment les injections et les attaques XSS, et connaître la notion de chiffrement, les notions de pare-feu et les principes de réponse à incident.
- Pratiquer le développement d'applications web et d'API.
- Connaître les bases du SQL et de l'ETL (Extract, Transform, Load).
- Connaître les bases des tests automatisés et de l'intégration continue.
- Savoir utiliser Git, la ligne de commande et Docker, nécessaires au lab et aux exercices.

## Objectifs pédagogiques

À l'issue de ce cours, l'apprenant est capable de :

- **O1. Appliquer** les principes du secure coding (écrire simple, donner le moins possible, superposer les barrières) à un code existant.
- **O2. Corriger** les injections dans un code applicatif : requêtes SQL paramétrées, validation des entrées, échappement des sorties.
- **O3. Neutraliser** les attaques par injection de script XSS (Cross-Site Scripting) par un échappement en sortie maîtrisé et une politique de sécurité du contenu CSP (Content Security Policy).
- **O4. Implémenter** une gestion des erreurs et une journalisation qui n'exposent aucune information sensible.
- **O5. Auditer** une API au regard de l'OWASP (Open Web Application Security Project) API Security Top 10, puis la durcir : authentification, limitation de débit, validation de schéma.
- **O6. Protéger** les données sensibles : classification, minimisation, masquage, pseudonymisation, chiffrement.
- **O7. Appliquer** les exigences du RGPD (Règlement général sur la protection des données) à un flux de données : finalité, durée de conservation, droits des personnes, notification de violation.
- **O8. Analyser** les failles des protocoles courants (HTTP/S, DNS, SMTP, SSH) et durcir l'architecture qui les porte : segmentation, DMZ (zone démilitarisée), approche zero trust (confiance zéro).
- **O9. Intégrer** des contrôles de sécurité automatisés au cycle de développement : analyse statique de code, inventaire des dépendances, tests de sécurité.
- **O10. Concevoir** un plan de réponse à incident et **évaluer** la maturité sécurité d'un projet data.

## Contribution au bloc RNCP40573BC03

Le cours travaille les deux compétences suivantes du bloc déclaré :

- **Développer des applications métier avec des pratiques de sécurité rigoureuses.**
- **Rédiger et exécuter des scénarios de test pour détecter et corriger les erreurs.**

| Journée | Chapitres | Contribution |
| --- | --- | --- |
| J7 | 01 à 06 | Corriger les failles dans le code applicatif : principes du secure coding, entrées, sorties, erreurs, dépendances et revue de code |
| J8 | 07 à 12 | Protéger les API et les données personnelles : surface d'attaque, authentification, limitation, RGPD, pipelines de données et tiers |
| J9 | 13 à 18 | Analyser les protocoles et l'architecture réseau, automatiser les contrôles, écrire des tests de sécurité et préparer la réponse à incident |

La compétence de développement sécurisé est travaillée tout au long des trois journées. Celle de rédaction et d'exécution des tests l'est particulièrement en J8, avec les tests de données, et en J9, avec les tests de sécurité et leur intégration dans la chaîne d'intégration continue.

## Programme

Le cours compte dix-huit chapitres, quatorze exercices intégrés et un TP intégrateur facultatif. Les durées de lecture indiquées sont celles du cours et couvrent le contenu obligatoire, hors approfondissements facultatifs. Les séances s'inscrivent dans les horaires 9h00 à 12h30 et 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les horaires sont indicatifs et peuvent varier de quelques minutes selon les échanges. Le travail personnel indiqué après chaque journée complète les séances.

### Journée 1 (J7) : Sécurité du code applicatif (chapitres 01 à 06)

| Horaire | Phase | Contenu | Durée |
| --- | --- | --- | --- |
| 9h00-10h00 | Lecture et exercice | Chapitre 01, Principes du secure coding : écrire pour que ça ne casse pas (40 min), puis exercice 1 (20 min) | 1 h |
| 10h00-11h10 | Lecture et exercice | Chapitre 02, Validation et injections : séparer les données des instructions (50 min), puis exercice 1 (20 min) | 1 h 10 |
| 11h10-11h25 | Pause | | 15 min |
| 11h25-12h25 | Lecture et exercice | Chapitre 03, XSS et sorties : que le texte reste du texte (45 min), puis exercice 1 (15 min) | 1 h |
| 12h25-12h30 | Transition | | 5 min |
| 12h30-13h30 | Pause déjeuner | | 1 h |
| 13h30-14h45 | Lecture et exercice | Chapitre 04, Erreurs et logging : ne rien exposer, tout tracer (45 min), puis exercice 1 (30 min) | 1 h 15 |
| 14h45-15h35 | Lecture | Chapitre 05, Dépendances et configuration : ce qui tourne autour du code | 50 min |
| 15h35-16h20 | Lecture | Chapitre 06, Revue de code sécurité : chercher les patterns, pas relire tout | 45 min |
| 16h20-16h50 | Évaluation formative | QCM formatif (partie de la journée) et checkpoint de fin de journée | 30 min |
| 16h50-17h00 | Bilan | Questions et clôture | 10 min |

**Travail personnel J7.** Les exercices 05 et 06, facultatifs, durent respectivement 25 min et 35 min ; ils se font après la séance. Le TP intégrateur peut être commencé.

### Journée 2 (J8) : Sécurité des API et des données (chapitres 07 à 12)

| Horaire | Phase | Contenu | Durée |
| --- | --- | --- | --- |
| 9h00-10h10 | Lecture et exercice | Chapitre 07, Sécurité des API : la porte d'entrée des applications modernes (45 min), puis exercice 1 (25 min) | 1 h 10 |
| 10h10-10h55 | Lecture | Chapitre 08, Auth et limitation d'API : qui appelle, et à quelle vitesse | 45 min |
| 10h55-11h10 | Pause | | 15 min |
| 11h10-12h20 | Lecture et exercice | Chapitre 09, Données sensibles : classer, minimiser, masquer (40 min), puis exercice 1 (30 min) | 1 h 10 |
| 12h20-12h30 | Transition | | 10 min |
| 12h30-13h30 | Pause déjeuner | | 1 h |
| 13h30-14h10 | Lecture | Chapitre 10, RGPD appliqué : la donnée personnelle a une date de péremption | 40 min |
| 14h10-15h30 | Lecture et exercice | Chapitre 11, Pipelines de données : sécuriser chaque étape du flux (45 min), puis exercice 1 (35 min) | 1 h 20 |
| 15h30-15h45 | Pause | | 15 min |
| 15h45-16h25 | Lecture | Chapitre 12, Partage et tiers : quand la donnée sort du système | 40 min |
| 16h25-16h55 | Évaluation formative | QCM formatif (partie de la journée) et checkpoint de fin de journée | 30 min |
| 16h55-17h00 | Bilan | Questions et clôture | 5 min |

**Travail personnel J8.** L'exercice 12, facultatif et de durée libre, propose un brouillon de registre des traitements. Le TP intégrateur peut être poursuivi.

### Journée 3 (J9) : Réseaux, protocoles et cycle de vie sécurisé (chapitres 13 à 18)

| Horaire | Phase | Contenu | Durée |
| --- | --- | --- | --- |
| 9h00-10h00 | Lecture | Chapitre 13, Protocoles réseau : ce que le réseau chiffre, et ce qu'il laisse ouvert | 60 min |
| 10h00-11h10 | Lecture | Chapitre 14, Architecture réseau : segmenter, cloisonner, ne rien croire sur parole | 70 min |
| 11h10-11h25 | Pause | | 15 min |
| 11h25-12h20 | Lecture | Chapitre 15, DevSecOps et traçabilité des dépendances : sécuriser la chaîne, pas seulement le code | 55 min |
| 12h20-12h30 | Transition | | 10 min |
| 12h30-13h30 | Pause déjeuner | | 1 h |
| 13h30-14h05 | Exercice | Exercice 1 du chapitre 15 : intégrer la sécurité dans une intégration continue | 35 min |
| 14h05-15h00 | Lecture | Chapitre 16, Tests de sécurité : empêcher la faille corrigée de revenir | 55 min |
| 15h00-15h55 | Lecture | Chapitre 17, Réponse à incident : le jour où ça casse | 55 min |
| 15h55-16h10 | Pause | | 15 min |
| 16h10-16h25 | Checkpoint | Checkpoint de fin de séquence | 15 min |
| 16h25-16h55 | Évaluation sommative | QCM évaluatif AppSec et réseau | 30 min |
| 16h55-17h00 | Clôture | Questions et bilan du parcours | 5 min |

**Travail personnel J9.** La lecture du chapitre 18, Maturité et perspectives : la sécurité est une trajectoire, dure 45 min et se fait avant le QCM. L'exercice 13, Durcir le réseau d'une petite entreprise, dure 20 min ; l'exercice 17, Rédiger un mini-plan de réponse à incident, dure 40 min. L'exercice 18, Construire sa feuille de route de sécurité, est facultatif et non chronométré. Le TP intégrateur, facultatif, dure 4 h.

## Travaux pratiques

Les quatorze exercices sont intégrés aux chapitres, à la fin de la partie qui enseigne la notion, et leur correction se déplie sous les questions. Les niveaux suivent la progression suivante : 🟢 découverte, 🟡 application, 🔵 intégration, 🔴 défi facultatif.

| Journée | Chapitre | Exercice | Niveau | Durée |
| --- | --- | --- | --- | --- |
| J7 | 01 | Appliquer les principes du secure coding | 🟢 | 20 min |
| J7 | 02 | Corriger une injection dans une recherche | 🟢 | 20 min |
| J7 | 03 | Échapper les sorties d'un livre d'or | 🟢 | 15 min |
| J7 | 04 | Durcir un endpoint de réservation | 🟡 | 30 min |
| J7 | 05 | Traiter une CVE sur son propre projet, facultatif | 🔵 | 25 min |
| J7 | 06 | Auditer un module de gestion des adhésions, facultatif | 🔵 | 35 min |
| J8 | 07 | Auditer l'API d'un service de mobilité | 🟢 | 25 min |
| J8 | 09 | Sécuriser un endpoint qui en dit trop | 🟡 | 30 min |
| J8 | 11 | Analyser les risques d'un pipeline de données | 🔵 | 35 min |
| J8 | 12 | Brouillon de registre des traitements, facultatif | 🔴 | libre |
| J9 | 13 | Durcir le réseau d'une petite entreprise | 🟢 | 20 min |
| J9 | 15 | Intégrer la sécurité dans une intégration continue | 🟡 | 35 min |
| J9 | 17 | Rédiger un mini-plan de réponse à incident | 🔵 | 40 min |
| J9 | 18 | Construire sa feuille de route de sécurité, facultatif | 🔴 | non chronométré |

Le TP intégrateur, Sécuriser de bout en bout une place de marché et son pipeline de données, reprend l'ensemble du cours (J7 à J9) dans un dossier unique de huit à dix pages. Il dure 4 h, reste facultatif et n'est pas noté. Le module à auditer est le service Marché des Cévennes, fourni avec le cours.

## Méthodes pédagogiques

Le module est animé par un formateur ou une formatrice, en présentiel, à distance ou en mode mixte selon la session. La progression part de l'attaque : chaque mécanisme défensif est introduit par la menace qu'il contrarie, puis appliqué au code, à la configuration ou à un flux de données. Les chapitres se lisent dans l'ordre et chaque notion est pratiquée par l'exercice intégré lorsqu'il existe, dont la correction se déplie sous les questions. Le formateur ou la formatrice anime les échanges, répond aux questions et adapte le rythme ; les checkpoints de fin de journée permettent de revenir sur les notions fragiles avant d'avancer. Les manipulations se font sur des conteneurs locaux et des données fictives.

## Moyens

- **Lab Docker DIGICHEESE** : services vulnerable (port 8080), secure (port 8081) et db (port 3306), partagés entre les cours du parcours : https://github.com/DiginamicAcademy/lab-securite. Les exercices s'appuient sur ce lab pour comparer un code vulnérable et sa correction.
- **Module Marché des Cévennes** : application de gestion des commandes fournie pour les étapes 1 à 3 du TP intégrateur.
- **Supports de cours** : dix-huit chapitres, un glossaire et des ressources externes.
- **Encadrement** : un formateur ou une formatrice anime la session, sur place ou à distance selon le mode retenu.
- **Outil d'évaluation en ligne / LMS** : utilisé pour les QCM formatif et évaluatif.
- **Modalité mixte** : selon la session, la formation se déroule en présentiel, à distance ou en mode mixte ; les supports et l'outil d'évaluation en ligne sont accessibles dans tous les cas.

## Modalités d'évaluation

| Élément | Nature | Modalité |
| --- | --- | --- |
| Exercices intégrés aux chapitres | Formative | Correction publique dépliable ; auto-évaluation |
| QCM formatif | Formative | 24 questions, 30 min, tentatives illimitées |
| QCM évaluatif AppSec et réseau | Sommative | 20 questions, 30 min (durée indicative), seuil de réussite 0,7, tentative unique ; seule note du bulletin |
| TP intégrateur | Facultative | 4 h, dossier unique ; non noté |

Le QCM évaluatif se passe en fin de J9. Il porte sur le noyau obligatoire des dix-huit chapitres. Le TP intégrateur ne compte pas dans la note : il sert à pousser la compréhension et à mettre en pratique l'ensemble du cours.

## Accessibilité

Le module peut se dérouler en présentiel, à distance ou en mode mixte. Les supports sont consultables en ligne et les corrections des exercices sont dépliables, ce qui permet de revenir sur une notion à son rythme. Les durées indiquées sont des repères et le formateur ou la formatrice peut les adapter. Les personnes qui ont besoin d'un aménagement peuvent en faire la demande à l'organisme de formation.

## Ressources

Les chapitres ci-dessous sont cités par leur titre. Chaque résumé est suivi de sa portée pédagogique, reliée aux objectifs numérotés de la section Objectifs pédagogiques.

- **Chapitre 01, Principes du secure coding : écrire pour que ça ne casse pas.** Le chapitre expose trois principes (écrire simple, donner le moins possible, superposer les barrières) et les applique au moindre privilège, à la défense en profondeur et au comportement fail-closed. L'exercice intégré demande d'auditer un script et de proposer un comportement durci. Portée pédagogique : O1, car le chapitre fournit la grille de lecture (moindre privilège, défense en profondeur, fail-closed) que les chapitres suivants appliquent ; il prépare O2 et O4.
- **Chapitre 02, Validation et injections : séparer les données des instructions.** Le chapitre traite les requêtes paramétrées, la validation d'entrée (type, format, longueur maximale) et l'arbitrage avec l'ORM pour empêcher qu'une saisie change le sens d'une instruction. L'exercice corrige une recherche SQL injectable. Portée pédagogique : O2, en montrant comment séparer les données des instructions ; il mobilise aussi O1 par la règle du moindre privilège.
- **Chapitre 03, XSS et sorties : que le texte reste du texte.** Le chapitre explique l'échappement selon le contexte d'insertion, la politique de sécurité du contenu et les moteurs de gabarit qui échappent par défaut. L'exercice fait échapper les sorties d'un livre d'or. Portée pédagogique : O3, en traitant l'échappement contextuel et la CSP qui empêchent l'exécution d'un script injecté.
- **Chapitre 04, Erreurs et logging : ne rien exposer, tout tracer.** Le chapitre sépare le message renvoyé à l'utilisateur du détail journalisé, choisit ce qui mérite d'être tracé et pendant combien de temps, et retire les secrets des journaux. L'exercice durcit un endpoint de réservation. Portée pédagogique : O4, en séparant le message utilisateur du détail journalisé et en retirant les secrets des journaux.
- **Chapitre 05, Dépendances et configuration : ce qui tourne autour du code.** Le chapitre apprend à lire un avis de sécurité, à évaluer l'exposition réelle, à corriger et à vérifier, puis à durcir la configuration (en-têtes, mode debug, secrets). L'exercice, facultatif, traite une CVE sur un projet. Portée pédagogique : O9 pour l'inventaire et le traitement des dépendances, et O1 et O4 pour la configuration durcie et les secrets.
- **Chapitre 06, Revue de code sécurité : chercher les patterns, pas relire tout.** Le chapitre propose une revue en trois passes (entrées, sorties, appels système), la lecture d'un diff et la rédaction d'un rapport qui priorise. L'exercice, facultatif, audite un module de gestion des adhésions. Portée pédagogique : O1, O2 et O4, car la revue en trois passes vérifie les entrées, les sorties et les appels système ; elle prépare O5 par la méthode d'audit.
- **Chapitre 07, Sécurité des API : la porte d'entrée des applications modernes.** Le chapitre décrit la surface d'attaque d'une API, l'OWASP API Security Top 10, l'autorisation au niveau objet (BOLA), la limitation de ressources, l'injection de masse et le versioning. L'exercice audite l'API d'un service de mobilité. Portée pédagogique : O5, en fournissant la grille OWASP API Security Top 10 et les contrôles d'autorisation et de limitation.
- **Chapitre 08, Auth et limitation d'API : qui appelle, et à quelle vitesse.** Le chapitre distingue authentification et autorisation, scopes et rôles, puis traite le rate limiting, les quotas et la validation de schéma qui refuse par défaut. Il n'a pas d'exercice dédié : les notions sont pratiquées dans l'exercice du chapitre 07 et dans le TP intégrateur. Portée pédagogique : O5, en approfondissant l'authentification, l'autorisation, le rate limiting et la validation de schéma.
- **Chapitre 09, Données sensibles : classer, minimiser, masquer.** Le chapitre classe les données en quatre niveaux, minimise les réponses, masque ou pseudonymise et arbitre entre lisibilité métier et exposition. L'exercice sécurise un endpoint qui en dit trop. Portée pédagogique : O6, en apprenant à classer, minimiser et masquer les données exposées.
- **Chapitre 10, RGPD appliqué : la donnée personnelle a une date de péremption.** Le chapitre rattache chaque traitement à une base légale, définit les durées de conservation et l'effacement, met en œuvre les droits des personnes et prépare la notification de violation dans les 72 heures. Il n'a pas d'exercice dédié : les notions sont reprises dans le TP intégrateur. Portée pédagogique : O7, en traduisant les bases légales, les durées, les droits et la notification en contraintes applicatives.
- **Chapitre 11, Pipelines de données : sécuriser chaque étape du flux.** Le chapitre sécurise les flux ETL (TLS, comptes de service, secrets), teste la fraîcheur, la complétude et la validité, cloisonne les accès et détecte les échecs silencieux. L'exercice analyse les risques d'un pipeline de données. Portée pédagogique : O6 et O7 pour la protection des flux et des données, et préparation de O10 par l'analyse des risques d'un pipeline.
- **Chapitre 12, Partage et tiers : quand la donnée sort du système.** Le chapitre encadre un transfert vers un tiers (contrat, traçabilité, minimisation), distingue anonymisation et pseudonymisation, évalue la ré-identification et relie éco-conception et réduction du risque. L'exercice bonus, facultatif, ébauche un registre des traitements. Portée pédagogique : O6 et O7, en encadrant les transferts et en distinguant anonymisation et pseudonymisation.
- **Chapitre 13, Protocoles réseau : ce que le réseau chiffre, et ce qu'il laisse ouvert.** Le chapitre décrit ce que HTTPS, DNS, SMTP et SSH chiffrent réellement, les failles héritées (interception, dégradation forcée, usurpation de nom) et les gestes de durcissement (HSTS, DNSSEC, clés SSH). L'exercice durcit le réseau d'une petite entreprise. Portée pédagogique : O8, en décrivant les failles des protocoles et les gestes de durcissement.
- **Chapitre 14, Architecture réseau : segmenter, cloisonner, ne rien croire sur parole.** Le chapitre traite la segmentation en zones de confiance, la DMZ, le zero trust et l'API Gateway comme point d'entrée unique. Il n'a pas d'exercice dédié : les notions sont appliquées dans le TP intégrateur. Portée pédagogique : O8, en appliquant la segmentation, la DMZ, le zero trust et l'API Gateway à une architecture.
- **Chapitre 15, DevSecOps et traçabilité des dépendances : sécuriser la chaîne, pas seulement le code.** Le chapitre présente les trois familles de contrôles automatisés (SAST, SCA, recherche de secrets), les gates qui bloquent ou avertissent, la gestion des secrets et le SBOM. L'exercice écrit un pipeline d'intégration continue avec des contrôles de sécurité. Portée pédagogique : O9, en outillant l'analyse statique, l'inventaire des dépendances, la recherche de secrets et les gates.
- **Chapitre 16, Tests de sécurité : empêcher la faille corrigée de revenir.** Le chapitre traite les smoke tests qui rejouent un payload, les tests de non-régression, le fuzzing léger borné et rejouable, et le choix des tests qui entrent dans la suite permanente. Il n'a pas d'exercice dédié : les notions sont appliquées dans le TP intégrateur. Portée pédagogique : O9, en transformant les failles corrigées en tests de non-régression et en fuzzing borné.
- **Chapitre 17, Réponse à incident : le jour où ça casse.** Le chapitre découpe la réponse en cinq temps (détecter, contenir, éradiquer, restaurer, capitaliser), nomme les rôles, traite la communication et les obligations de notification, puis conduit un retour d'expérience sans coupable. L'exercice rédige un mini-plan de réponse à incident. Portée pédagogique : O10, en structurant la réponse, la communication et le retour d'expérience.
- **Chapitre 18, Maturité et perspectives : la sécurité est une trajectoire.** Le chapitre propose une grille de maturité en cinq domaines, une feuille de route priorisée par le risque, une veille continue mesurée par un délai de réaction et une réflexion sur l'effet de l'IA. L'exercice bonus, facultatif, construit une feuille de route. Portée pédagogique : O10, en fournissant une grille de maturité, une feuille de route et une méthode de veille.
- **Glossaire et ressources.** Le glossaire rassemble les acronymes, les termes techniques et les références du cours. Portée pédagogique : il soutient tous les objectifs, en particulier O1 et O8 pour le vocabulaire technique et les références.
- **TP intégrateur, Sécuriser de bout en bout une place de marché et son pipeline de données.** Le TP demande un dossier unique de huit à dix pages qui reprend les dix étapes du cours sur le service Marché des Cévennes : état des lieux, corrections, API, données personnelles, pipeline, réseau, DevSecOps, réponse à incident et feuille de route. Facultatif et non noté, il dure 4 h. Portée pédagogique : il mobilise l'ensemble des objectifs O1 à O10 dans une démarche d'intégration, avec un dossier qui relie code, API, données, pipeline, réseau, chaîne DevSecOps et réponse à incident.

Ressources externes :

- OWASP Top 10 : https://owasp.org/www-project-top-ten/
- OWASP API Security Top 10 : https://owasp.org/www-project-api-security/
- OWASP Cheat Sheet Series : https://cheatsheetseries.owasp.org/
- ANSSI, Guide d'hygiène informatique : https://messervices.cyber.gouv.fr/guides/guide-dhygiene-informatique
- CNIL, le RGPD : https://www.cnil.fr/fr/reglement-europeen-protection-donnees
- Texte officiel du RGPD : https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Lab Docker DIGICHEESE : https://github.com/DiginamicAcademy/lab-securite

## Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.0.9.
- Référentiel RNCP consulté le 7 décembre 2026 : RNCP40573, https://www.francecompetences.fr/recherche/rncp/40573/.
