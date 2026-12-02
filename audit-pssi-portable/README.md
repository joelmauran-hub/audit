# Audit PSSI — Application portable

Application 100 % hors-ligne, en un seul fichier (`index.html`), basée sur le
référentiel ISO 27002 du classeur de référence (13 sections, 53 sous-sections,
144 questions/exigences, niveaux de prise en charge 0 % → 100 %, priorités
P1–P5, risques R0–R5). Toutes les références au client de test ont été
retirées (remplacées par « [l'entité] » ou supprimées).

## Utilisation

Ouvrir `index.html` dans n'importe quel navigateur (double-clic, clé USB, poste
sans réseau). Aucune installation, aucun serveur, aucune dépendance.

## Fonctionnalités

- **Deux modes d'audit** : complet (144 questions) ou light (49 questions
  essentielles : première question de chaque sous-section + socle minimal).
- **Fiche entité auditée** : raison sociale, adresse, date, auditeurs,
  participants.
- **Questionnaire** : niveau de prise en charge par question (Hors contexte,
  0 % → 100 %) + commentaire/preuves, sauvegarde automatique (localStorage).
- **Scores** : conformité globale (score / score max) et détail par section.
- **PSSI résultante** : document généré à partir des éléments de PSSI associés
  aux questions répondues ; impression / export PDF ou export HTML autonome.
- **Portabilité des sessions** : exporter/importer la session en fichier JSON.
