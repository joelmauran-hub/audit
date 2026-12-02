# Audit PSSI — Application portable

Application 100 % hors-ligne, en un seul fichier (`index.html`), basée sur le
référentiel ISO 27002 du classeur fourni (12 sections, 47 sous-sections, 128
questions/exigences, 16 questions « essentielles » pour le mode light).

## Utilisation

Ouvrir `index.html` dans n'importe quel navigateur (double-clic, clé USB, poste
sans réseau). Aucune installation, aucun serveur, aucune dépendance.

## Fonctionnalités

- **Deux modes d'audit** : complet (128 questions) ou light (16 questions
  essentielles : socle minimal, priorités hautes, points clés de gouvernance).
- **Fiche entité auditée** : raison sociale, adresse, date, auditeurs,
  participants.
- **Questionnaire** : niveau de maturité par question (0 % → 100 %, hors
  contexte) + commentaire/preuves, sauvegarde automatique (localStorage).
- **Scores** : conformité globale (score / score max, ex. 545/580 = 93,9 %)
  et détail par section.
- **PSSI résultante** : document généré à partir des éléments de PSSI associés
  aux questions répondues ; impression / export PDF ou export HTML autonome.
- **Portabilité des sessions** : exporter/importer la session en fichier JSON.
