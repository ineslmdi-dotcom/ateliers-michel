# Agent de pré-devis — Les Ateliers Michel

## Installer l'agent (jury, testeurs)

**[⬇ Télécharger le kit d'installation v6](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v6.zip)**

1. Dézippez le fichier téléchargé.
2. Ouvrez **`1-INSTALLER.html`** dans votre navigateur (double-clic) et suivez la page : aucune commande, aucun code.

Durée : environ 30 minutes, dont 15 pour créer des comptes gratuits (n8n, Google AI Studio, OpenRouteService, Airtable, PDF.co). Toutes les données sont fictives.

L'installeur fabrique **deux workflows n8n** :

| Workflow | Rôle |
|---|---|
| Agent de pré-devis (V1.1) | Relevé de chantier → fiche « prêt-à-saisir » validée par le commercial → devis Airtable → PDF et brouillon d'e-mail. |
| Rappels agenda (suivi RDV) | 8 h 30 et 18 h en semaine : liste des visites chantier passées sans devis, avec bouton « Faire le relevé » (formulaire pré-rempli) et « Pas de devis à faire ». |

## Rappels agenda (nouveau, V1.1)

Après le déploiement, c'est l'agenda qui déclenche l'action : le commercial n'a pas à penser à ouvrir l'outil.

- **Convention dans Google Agenda** : un agenda dédié « Visites chantier » (conseillé), des rendez-vous titrés `Visite chantier — Prénom Nom`, l'adresse du chantier dans « Lieu », le téléphone et l'e-mail du client dans la description.
- **Lien exact** : le bouton « Faire le relevé » ouvre le formulaire avec l'identifiant du rendez-vous. Le devis créé dans Airtable le garde (champs `ID événement agenda` et `Date RDV`), et la table `Suivi RDV` note « Relevé reçu », « Fiche rejetée » ou « Pas de devis à faire ».
- **États dans le rappel** : 🔴 aucun relevé · 🟠 relevé reçu, fiche à valider · 🟡 devis créé, pas encore envoyé. Les devis envoyés, signés ou refusés n'apparaissent plus.
- L'agent n'écrit qu'au commercial, jamais au client. Le classement des rendez-vous est fait par du code, sans IA.

## Formulaires de relevé de chantier

| Page | Envoie vers |
|---|---|
| https://ineslmdi-dotcom.github.io/ateliers-michel/ | L'instance n8n de l'équipe (ineselmadini.app.n8n.cloud). |
| https://ineslmdi-dotcom.github.io/ateliers-michel/releve-chantier.html?n8n=https://votre-espace.app.n8n.cloud | Votre propre n8n (installation jury). Utilisé par les rappels agenda. |

Les deux formulaires se pré-remplissent depuis les paramètres d'URL envoyés par le rappel (`nom`, `prenom`, `tel`, `email`, `adresse`, `event_id`, `rdv_date`, `titre`).

## Versions du kit

| Kit | Contenu |
|---|---|
| [v6](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v6.zip) (17/12/2026) | Formulaire en 6 étapes identique à la maquette (prix en direct, fiche n8n, options, création du devis dans Airtable), 3e workflow « API formulaire », nouvelle adresse OpenRouteService (api.heigit.org) et géocodage par la Base Adresse Nationale. |
| [v5](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v5.zip) (17/12/2026) | Agent V1.2 : mémo vocal transcrit et photos lues par Gemini (ajoutés aux notes, signalés « à vérifier »). Formulaire en 4 étapes (dictée, import audio, repérage des cotes, fournisseur et finition par ouvrage, pose/dépose, brouillon). |
| [v4](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v4.zip) (15/12/2026) | Agent V1.1 + rappels agenda, formulaire pré-rempli, table `Suivi RDV`. |
| [v3](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v3.zip) (20/11/2026) | Agent V1 seul. |

## Mémo vocal et photos (V1.2)

Le formulaire envoie le mémo (converti en WAV mono 16 kHz dans le navigateur) et jusqu'à 3 photos au webhook. Dans n8n, 4 nœuds placés entre « Saisie terrain (webhook) » et « Préparer le dossier » les font analyser par Gemini, puis ajoutent la transcription, les cotes lues et les observations en tête des notes. Le nœud « Calculer la fiche » affiche chaque élément dans l'encadré « À vérifier ».

Pour mettre à jour une instance existante sans réimporter tout le workflow : `n8n/noeuds-memo-photos-a-coller.json` (copier le contenu, coller dans le canevas n8n), puis suivre les étapes de la pull request.
