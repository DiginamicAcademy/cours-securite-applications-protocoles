# Syllabus : La sécurité des applications et des protocoles réseau par l'attaque

> **Nature :** syllabus du module · **Certification :** RNCP40573 · **Bloc :** RNCP40573BC03 · **Durée :** 3 jours · **Modalité :** autoformation

## Fiche signalétique

| Élément | Contenu |
| --- | --- |
| Intitulé | La sécurité des applications et des protocoles réseau par l'attaque |
| Certification | RNCP40573, Expert en informatique et systèmes d'information (EISI) |
| Bloc de compétences | RNCP40573BC03, Concevoir et développer une application informatique |
| Durée | 3 journées : J7, J8 et J9 |
| Volume de lecture obligatoire | 14 h 30, hors exercices et approfondissements facultatifs |
| Modalité | Autoformation |
| Langue | Français |
| Évaluation | QCM évaluatif AppSec et réseau (J7-J9), seule note du bulletin ; TP intégrateur facultatif et non noté |

## Public visé

Ce module s'adresse aux apprenants du titre RNCP40573, Expert en informatique et systèmes d'information (EISI), qui préparent le bloc de compétences RNCP40573BC03, Concevoir et développer une application informatique.

## Prérequis

- Avoir suivi les journées précédentes du parcours : vulnérabilités web, injections, XSS, chiffrement, pare-feu et réponse à incident.
- Pratiquer le développement d'applications web et d'API.
- Connaître les bases du SQL et de l'ETL.
- Connaître les bases des tests automatisés et de l'intégration continue.
- Savoir utiliser Git, la ligne de commande et Docker, nécessaires au lab et aux exercices.

## Objectifs pédagogiques

À l'issue de ce cours, l'apprenant est capable de :

- **Appliquer** les principes du secure coding (écrire simple, donner le moins possible, superposer les barrières) à un code existant.
- **Corriger** les injections dans un code applicatif : requêtes SQL paramétrées, validation des entrées, échappement des sorties.
- **Neutraliser** les attaques XSS (Cross-Site Scripting) par un échappement en sortie maîtrisé et une politique de sécurité du contenu CSP (Content Security Policy).
- **Implémenter** une gestion des erreurs et une journalisation qui n'exposent aucune information sensible.
- **Auditer** une API au regard de l'OWASP (Open Web Application Security Project) API Security Top 10, puis la durcir : authentification, limitation de débit, validation de schéma.
- **Protéger** les données sensibles : classification, minimisation, masquage, pseudonymisation, chiffrement.
- **Appliquer** les exigences du RGPD (Règlement général sur la protection des données) à un flux de données : finalité, durée de conservation, droits des personnes, notification de violation.
- **Analyser** les failles des protocoles courants (HTTP/S, DNS, SMTP, SSH) et durcir l'architecture qui les porte : segmentation, DMZ (zone démilitarisée), approche zero trust (confiance zéro).
- **Intégrer** des contrôles de sécurité automatisés au cycle de développement : analyse statique de code, inventaire des dépendances, tests de sécurité.
- **Concevoir** un plan de réponse à incident et **évaluer** la maturité sécurité d'un projet data.

## Contribution au bloc RNCP40573BC03

Le cours travaille les compétences suivantes du bloc déclaré :

- **Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses**, afin de protéger les données et les systèmes tout en améliorant la visibilité et l'efficacité des développeurs dans leurs tâches.
- **Rédiger les scénarios de tests et les exécuter** en suivant les procédures de test définies, afin de détecter les erreurs et les corriger pour garantir le bon fonctionnement et la qualité de l'application.

| Jour | Chapitres | Contribution |
| --- | --- | --- |
| J7 | 01 à 06 | Corriger les failles dans le code applicatif : principes, entrées, sorties, erreurs, dépendances, revue de code |
| J8 | 07 à 12 | Protéger les API et les données personnelles : surface d'attaque, authentification, limitation, RGPD, pipelines, tiers |
| J9 | 13 à 18 | Écrire et exécuter des tests de sécurité, automatiser les contrôles, analyser les protocoles et l'architecture réseau, préparer la réponse à incident |

La compétence de développement sécurisé est travaillée tout au long des trois journées. Celle de rédaction et d'exécution des tests l'est particulièrement en J8, avec les tests de données, et en J9, avec les tests de sécurité.

## Programme

Le cours compte dix-huit chapitres répartis en trois journées. Les durées de lecture couvrent le contenu obligatoire, hors approfondissements facultatifs. Les exercices intégrés sont chronométrés séparément.

### Jour 7 : Sécurité du code applicatif (chapitres 01 à 06)

| # | Chapitre | Lecture | Exercice |
| --- | --- | --- | --- |
| 01 | [Principes du secure coding : écrire pour que ça ne casse pas](01-principes-secure-coding.md) | 40 min | 20 min |
| 02 | [Validation et injections : séparer les données des instructions](02-validation-et-injections.md) | 50 min | 20 min |
| 03 | [XSS et sorties : que le texte reste du texte](03-xss-et-sorties.md) | 45 min | 15 min |
| 04 | [Erreurs et logging : ne rien exposer, tout tracer](04-erreurs-et-logging.md) | 45 min | 30 min |
| 05 | [Dépendances et configuration : ce qui tourne autour du code](05-dependances-et-configuration.md) | 50 min | 25 min (facultatif) |
| 06 | [Revue de code sécurité : chercher les patterns, pas relire tout](06-revue-de-code-securite.md) | 45 min | 35 min (facultatif) |

**Lecture obligatoire : 4 h 35. Exercices chronométrés : 1 h 25.**

La journée corrige les failles dans le code : moindre privilège, défense en profondeur, fail-closed, requêtes paramétrées, validation des entrées, échappement des sorties, gestion des erreurs, journalisation, dépendances et revue de code.

### Jour 8 : Sécurité des API et des données (chapitres 07 à 12)

| # | Chapitre | Lecture | Exercice |
| --- | --- | --- | --- |
| 07 | [Sécurité des API : la porte d'entrée des applications modernes](07-securite-api.md) | 45 min | 25 min |
| 08 | [Auth et limitation d'API : qui appelle, et à quelle vitesse](08-auth-et-limitation-api.md) | 45 min | aucune |
| 09 | [Données sensibles : classer, minimiser, masquer](09-donnees-sensibles.md) | 40 min | 30 min |
| 10 | [RGPD appliqué : la donnée personnelle a une date de péremption](10-rgpd-applique.md) | 40 min | aucune |
| 11 | [Pipelines de données : sécuriser chaque étape du flux](11-pipelines-data.md) | 45 min | 35 min |
| 12 | [Partage et tiers : quand la donnée sort du système](12-partage-et-tiers.md) | 40 min | libre (facultatif) |

**Lecture obligatoire : 4 h 15. Exercices chronométrés : 1 h 30.**

La journée sécurise la surface d'attaque des API, l'authentification et la limitation de débit, puis traite les données personnelles : classification, minimisation, masquage, pseudonymisation, bases légales, durées de conservation, droits des personnes, pipelines de données et transferts vers des tiers.

### Jour 9 : Réseaux, protocoles et cycle de vie sécurisé (chapitres 13 à 18)

| # | Chapitre | Lecture | Exercice |
| --- | --- | --- | --- |
| 13 | [Protocoles réseau : ce que le réseau chiffre, et ce qu'il laisse ouvert](13-protocoles-reseau.md) | 60 min | 20 min |
| 14 | [Architecture réseau : segmenter, cloisonner, ne rien croire sur parole](14-architecture-reseau.md) | 70 min | aucune |
| 15 | [DevSecOps et traçabilité des dépendances : sécuriser la chaîne, pas seulement le code](15-devsecops.md) | 55 min | 35 min |
| 16 | [Tests de sécurité : empêcher la faille corrigée de revenir](16-tests-securite.md) | 55 min | aucune |
| 17 | [Réponse à incident : le jour où ça casse](17-reponse-incident.md) | 55 min | 40 min |
| 18 | [Maturité et perspectives : la sécurité est une trajectoire](18-maturite-et-perspectives.md) | 45 min | non chronométré (facultatif) |

**Lecture obligatoire : 5 h 40. Exercices chronométrés : 1 h 35.**

La journée analyse les protocoles courants et l'architecture réseau, puis intègre la sécurité au cycle de vie : chaîne d'intégration continue, inventaire des composants, tests de sécurité, réponse à incident et feuille de route de maturité.

## Travaux pratiques

Les quatorze exercices sont intégrés aux chapitres, à la fin de la partie qui enseigne la notion. Leur correction se déplie sous les questions. Niveaux : 🟢 découverte, 🟡 application, 🔵 intégration, 🔴 défi facultatif.

| Jour | Chapitre | Exercice | Niveau | Durée |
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

Le **TP intégrateur "Marché des Cévennes"** reprend l'ensemble du cours (J7-J9) : sécuriser de bout en bout une place de marché et son pipeline de données, dans un dossier unique. Il dure 4 h et reste **facultatif et non noté**. Le module à auditer est fourni dans le dossier `tp/marche-cevennes/`. Le corrigé du TP n'est pas publié.

## Méthodes pédagogiques

Le cours est conçu en autoformation et suit une progression par l'attaque : chaque mécanisme défensif est introduit par la menace qu'il contrarie, puis appliqué au code, à la configuration ou à un flux de données. Les chapitres se lisent dans l'ordre, avec un checkpoint à la fin de chaque journée. Les exercices sont intégrés au chapitre qui enseigne la notion et leur correction se déplie sous les questions. Les approfondissements "Pour aller plus loin" restent facultatifs. Les manipulations se font sur des conteneurs locaux et des données fictives.

## Moyens

- **Lab Docker DIGICHEESE** : services `vulnerable` (port 8080), `secure` (port 8081) et `db` (port 3306), partagés entre les cours du parcours : <https://github.com/DiginamicAcademy/lab-securite>. Les exercices s'appuient sur ce lab pour comparer un code vulnérable et sa correction.
- **Module Marché des Cévennes** : application de gestion des commandes fournie pour les étapes 1 à 3 du TP intégrateur.
- **Supports de cours** : dix-huit chapitres, un glossaire et des ressources externes.

## Modalités d'évaluation

| Élément | Nature | Modalité |
| --- | --- | --- |
| Exercices intégrés aux chapitres | Formative | Correction publique dépliable ; auto-évaluation |
| QCM formatif | Formative | 24 questions, 30 min, tentatives illimitées |
| QCM évaluatif AppSec et réseau (J7-J9) | Sommative | 20 questions, 30 min, seuil de réussite 0,7, tentative unique ; seule note du bulletin |
| TP intégrateur "Marché des Cévennes" | Facultative | 4 h, dossier unique ; non noté |

Chaque journée se termine par un checkpoint d'auto-évaluation : lectures, exercices 🟢 et 🟡 au minimum, QCM formatif, capacité à expliquer les idées principales et à les appliquer à un cas simple. En cas de doute, revenir au concept concerné et refaire l'exercice avant d'avancer.

## Accessibilité

Le cours est conçu pour l'autoformation. Les durées indiquées sont des repères de lecture, pas un budget à tenir. Chaque chapitre propose des approfondissements facultatifs, jamais exigés pour terminer la journée ni cocher le checkpoint. Les corrections des exercices sont dépliables et publiques, ce qui permet de revenir sur une notion à son rythme.

## Ressources

- [Glossaire et ressources](A-Glossaire-et-ressources.md) : acronymes, termes techniques et références du cours.
- **OWASP Top 10** : <https://owasp.org/www-project-top-ten/>
- **OWASP API Security Top 10** : <https://owasp.org/www-project-api-security/>
- **OWASP Cheat Sheet Series** : <https://cheatsheetseries.owasp.org/>
- **ANSSI, Guide d'hygiène informatique** : <https://messervices.cyber.gouv.fr/guides/guide-dhygiene-informatique>
- **CNIL, le RGPD** : <https://www.cnil.fr/fr/reglement-europeen-protection-donnees>
- **Texte officiel du RGPD** : <https://eur-lex.europa.eu/eli/reg/2016/679/oj>

## Mise à jour

- Dernière mise à jour du syllabus : 4 décembre 2026.
- Version du cours : v1.0.7.
- Référentiel RNCP consulté le 4 décembre 2026 : [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
