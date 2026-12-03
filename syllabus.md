# Syllabus — La sécurité des applications et des protocoles réseau par l'attaque

> **Nature :** syllabus du cours · **Référentiel :** RNCP (Répertoire national des certifications professionnelles) 40573 · **Durée :** 3 jours · **Modalité :** autoformation

Ce syllabus présente le cours *La sécurité des applications et des protocoles
réseau par l'attaque*, dernier module du parcours Sécurité EISI (Expert en
informatique et systèmes d'information). Il reprend les objectifs, le programme
des trois journées, les travaux pratiques et les modalités d'évaluation. Les
chapitres du cours font foi ; les approfondissements « Pour aller plus loin »
restent facultatifs et ne sont pas comptés dans les durées.

## Identité du cours

| Élément | Contenu |
| --- | --- |
| Intitulé | La sécurité des applications et des protocoles réseau par l'attaque |
| Certification | **RNCP40573** — Expert en informatique et systèmes d'information |
| Bloc de compétences | **RNCP40573BC03** — Concevoir et développer une application informatique |
| Compétence visée | **C25** — Développer des applications métiers en appliquant des pratiques de sécurité rigoureuses, afin de protéger les données et les systèmes tout en améliorant la visibilité et l'efficacité des développeurs dans leurs tâches |
| Durée | 3 jours : J7, J8 et J9 |
| Modalité | Autoformation : les supports sont livrés en une fois, chacun avance à son rythme |
| Public | Adultes en formation continue, en autoformation |
| Prérequis | Avoir suivi les modules J1 à J6 du parcours Sécurité EISI, ou disposer des connaissances équivalentes ; pratiquer le développement d'applications web et d'API (Application Programming Interface) ; savoir utiliser Git, la ligne de commande et Docker |
| Évaluation | QCM (questionnaire à choix multiple) évaluatif, seule note du bulletin ; TP (travail pratique) intégrateur facultatif et non noté ; exercices et QCM formatifs |

## Objectifs pédagogiques

À l'issue de ce cours, l'apprenant est capable de :

- **Appliquer** les principes du secure coding — écrire simple, donner le moins
  possible, superposer les barrières — à un code existant.
- **Corriger** les injections dans un code applicatif : requêtes SQL (Structured
  Query Language) paramétrées, validation des entrées, échappement des sorties.
- **Neutraliser** les attaques par injection de script XSS (Cross-Site
  Scripting) par un échappement en sortie maîtrisé et une politique de sécurité
  du contenu CSP (Content Security Policy).
- **Implémenter** une gestion des erreurs et une journalisation qui n'exposent
  aucune information sensible.
- **Auditer** une API au regard de l'OWASP
  (Open Web Application Security Project) API Security Top 10, puis la durcir :
  authentification, limitation de débit, validation de schéma.
- **Protéger** les données sensibles : classification, minimisation, masquage,
  pseudonymisation, chiffrement.
- **Appliquer** les exigences du RGPD (Règlement général sur la protection des
  données) à un flux de données : finalité, durée de conservation, droits des
  personnes, notification de violation.
- **Analyser** les failles des protocoles courants — HTTP/S (HyperText Transfer
  Protocol Secure), DNS (Domain Name System), SMTP (Simple Mail Transfer
  Protocol) et SSH (Secure Shell) — et durcir l'architecture qui les porte :
  segmentation, DMZ (zone démilitarisée), approche zero trust (confiance zéro).
- **Intégrer** des contrôles de sécurité automatisés au cycle de développement :
  analyse statique de code, inventaire des dépendances, tests de sécurité.
- **Concevoir** un plan de réponse à incident et **évaluer** la maturité
  sécurité d'un projet data.

## Programme

Le cours compte dix-huit chapitres répartis en trois journées. Les durées
indiquées sont celles du contenu obligatoire, hors approfondissements
facultatifs.

### Jour 7 — Sécurité du code applicatif (chapitres 01 à 06)

| # | Chapitre | Durée |
| --- | --- | --- |
| 01 | Principes du secure coding — écrire pour que ça ne casse pas | 40 min |
| 02 | Validation et injections — séparer les données des instructions | 50 min |
| 03 | XSS et sorties — que le texte reste du texte | 45 min |
| 04 | Erreurs et logging — ne rien exposer, tout tracer | 45 min |
| 05 | Dépendances et configuration — ce qui tourne autour du code | 50 min |
| 06 | Revue de code sécurité — chercher les patterns, pas relire tout | 45 min |

**Contenu obligatoire : 4 h 35.** La journée corrige les failles dans le code :
moindre privilège, defense in depth (défense en profondeur), fail-closed,
requêtes paramétrées, validation des entrées, échappement des sorties, gestion
des erreurs, journalisation, dépendances et revue de code.

### Jour 8 — Sécurité des API et des données (chapitres 07 à 12)

| # | Chapitre | Durée |
| --- | --- | --- |
| 07 | Sécurité des API — la porte d'entrée des applications modernes | 45 min |
| 08 | Auth et limitation d'API — qui appelle, et à quelle vitesse | 45 min |
| 09 | Données sensibles — classer, minimiser, masquer | 40 min |
| 10 | RGPD appliqué — la donnée personnelle a une date de péremption | 40 min |
| 11 | Pipelines de données — sécuriser chaque étape du flux | 45 min |
| 12 | Partage et tiers — quand la donnée sort du système | 40 min |

**Contenu obligatoire : 4 h 15.** La journée sécurise la surface d'attaque des
API, l'authentification et la limitation de débit, puis traite les données
personnelles : classification, minimisation, masquage, pseudonymisation, bases
légales, durées de conservation, droits des personnes, pipelines de données et
transferts vers des tiers.

### Jour 9 — Réseaux, protocoles et cycle de vie sécurisé (chapitres 13 à 18)

| # | Chapitre | Durée |
| --- | --- | --- |
| 13 | Protocoles réseau — ce que le réseau chiffre, et ce qu'il laisse ouvert | 60 min |
| 14 | Architecture réseau — segmenter, cloisonner, ne rien croire sur parole | 70 min |
| 15 | DevSecOps et traçabilité des dépendances — sécuriser la chaîne, pas seulement le code | 55 min |
| 16 | Tests de sécurité — empêcher la faille corrigée de revenir | 55 min |
| 17 | Réponse à incident — le jour où ça casse | 55 min |
| 18 | Maturité et perspectives — la sécurité est une trajectoire | 45 min |

**Contenu obligatoire : 5 h 40.** La journée analyse les protocoles courants et
l'architecture réseau, puis intègre la sécurité au cycle de vie : chaîne
d'intégration continue, inventaire des composants, tests de sécurité, réponse à
incident et feuille de route de maturité. Le DevSecOps (développement,
sécurité et exploitation) désigne l'intégration de ces contrôles à la chaîne de
livraison.

## Travaux pratiques

Les quatorze exercices sont intégrés aux chapitres, à la fin de la partie qui
enseigne la notion ; leur correction se déplie sous les questions. Niveaux :
🟢 découverte · 🟡 application · 🔵 intégration · 🔴 défi facultatif.

| Jour | Chapitre | Exercice | Niveau | Durée |
| --- | --- | --- | --- | --- |
| J7 | 01 | Appliquer les principes du secure coding | 🟢 | 25 min |
| J7 | 02 | Corriger une injection dans une recherche | 🟢 | 25 min |
| J7 | 03 | Échapper les sorties d'un livre d'or | 🟢 | 20 min |
| J7 | 04 | Durcir un endpoint de réservation | 🟡 | 50 min |
| J7 | 05 | Traiter une CVE (Common Vulnerabilities and Exposures) sur son propre projet — facultatif | 🔵 | 40 min |
| J7 | 06 | Auditer un module de gestion des adhésions — facultatif | 🔵 | 55 min |
| J8 | 07 | Auditer l'API d'un service de mobilité | 🟢 | 25 min |
| J8 | 09 | Sécuriser un endpoint qui en dit trop | 🟡 | 50 min |
| J8 | 11 | Analyser les risques d'un pipeline de données | 🔵 | 55 min |
| J8 | 12 | Brouillon de registre des traitements | 🔴 | libre |
| J9 | 13 | Durcir le réseau d'une petite entreprise | 🟢 | 25 min |
| J9 | 15 | Intégrer la sécurité dans une intégration continue | 🟡 | 50 min |
| J9 | 17 | Rédiger un mini-plan de réponse à incident | 🔵 | 55 min |
| J9 | 18 | Construire sa feuille de route de sécurité | 🔴 | non chronométré |

Le **TP intégrateur « Marché des Cévennes »** reprend l'ensemble du cours
(J7-J9) : sécuriser de bout en bout une place de marché et son pipeline de
données, dans un dossier unique. Il dure 4 h, reste **facultatif et non noté** :
c'est un travail pour pousser la compréhension, il ne compte pas au bulletin.

## Évaluation

| Élément | Nature | Modalité |
| --- | --- | --- |
| Exercices intégrés aux chapitres | Formative | Correction publique dépliable ; auto-évaluation |
| QCM formatif | Formative | 24 questions, 30 min, tentatives illimitées |
| QCM évaluatif AppSec et réseau (J7-J9) | Sommative | 20 questions, 30 min, seuil de réussite 0,7, tentative unique ; **seule note du bulletin** |
| TP intégrateur « Marché des Cévennes » | Facultative | 4 h, dossier unique ; non noté |

Chaque journée se termine par un checkpoint d'auto-évaluation : lectures,
exercices 🟢 et 🟡 au minimum, QCM formatif, capacité à expliquer les idées
principales et à les appliquer à un cas simple. En cas de doute, revenir au
concept concerné et refaire l'exercice avant d'avancer.

## Correspondance avec le référentiel RNCP

| Jour | Chapitres | Contribution à la compétence C25 |
| --- | --- | --- |
| J7 | 01 à 06 | Corriger les failles dans le code applicatif : principes, entrées, sorties, erreurs, dépendances, revue de code |
| J8 | 07 à 12 | Protéger les API et les données personnelles : surface d'attaque, authentification, limitation, RGPD, pipelines, tiers |
| J9 | 13 à 18 | Opérer la sécurité : protocoles, architecture réseau, intégration continue, tests, réponse à incident, maturité |

La compétence C25 est évaluée par le QCM évaluatif, seule note du bulletin. Le
TP intégrateur contribue à la compréhension du cours mais n'est pas noté.

## Moyens et ressources

- **Lab Docker DIGICHEESE** — services `vulnerable` (port 8080), `secure`
  (port 8081) et `db` (port 3306), partagés entre les cours du parcours :
  <https://github.com/DiginamicAcademy/lab-securite>. Les exercices s'appuient
  sur ce lab pour comparer un code vulnérable et sa correction.
- **Glossaire et ressources** — un glossaire des acronymes et des termes
  techniques, avec les références du cours.
- **Références externes** — OWASP Top 10 et OWASP API Security Top 10 ;
  ANSSI (Agence nationale de la sécurité des systèmes d'information), *Guide
  d'hygiène informatique* ; CNIL (Commission nationale de l'informatique et des
  libertés), pages consacrées au RGPD.

## Rythme et accessibilité

Le cours est conçu pour l'autoformation : une journée de contenu doit rester
instructive et agréable à suivre, ni trop chargée ni trop molle. Les durées
données sont des repères de lecture, pas un budget à tenir. Chaque chapitre
propose des approfondissements facultatifs, jamais exigés pour terminer la
journée ni cocher le checkpoint.
