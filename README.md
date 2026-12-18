# Agent de pré-devis — Les Ateliers Michel

## Installer l'agent (jury, testeurs)

**[⬇ Télécharger le kit d'installation](https://ineslmdi-dotcom.github.io/ateliers-michel/kit-jury-ateliers-michel-v6.zip)**

1. Dézippez le fichier téléchargé.
2. Ouvrez **`1-INSTALLER.html`** dans votre navigateur (double-clic) et suivez la page : aucune commande, aucun code.

Durée : environ 30 minutes, dont 15 pour créer des comptes gratuits (n8n, Google AI Studio, OpenRouteService, Airtable, PDF.co). Toutes les données sont fictives.

L'installeur fabrique **trois workflows n8n** :

| Workflow | Rôle |
|---|---|
| Agent de pré-devis (V1.2) | Relevé de chantier → fiche « prêt-à-saisir » validée par le commercial par e-mail → devis Airtable → PDF et brouillon d'e-mail. |
| Rappels agenda (suivi RDV) | 8 h 30 et 18 h en semaine : liste des visites chantier passées sans devis, avec boutons « Faire le relevé » (formulaire pré-rempli) et « Pas de devis à faire ». |
| API formulaire | Sert le formulaire en 6 étapes : catalogue, trajet, lecture du mémo et des photos, fiche, création du devis. |

## Formulaire de devis

6 étapes : **Relevé → Ouvrages → Logistique → Fiche → Options → Devis**.

- Prix en direct depuis le catalogue Airtable ; aucun prix n'est calculé par l'IA.
- Le bouton « Analyser » repère les cotes dans les notes ; Gemini transcrit le mémo vocal et lit les cotes des croquis. Tout ce qu'il propose est signalé « à vérifier ».
- Trajet calculé depuis l'atelier (OpenRouteService), adresse reconnue par la Base Adresse Nationale.
- La fiche est calculée par n8n, puis le devis est créé dans Airtable et le bouton « Générer le PDF » prépare le PDF et le brouillon d'e-mail.

| Page | Envoie vers |
|---|---|
| https://ineslmdi-dotcom.github.io/ateliers-michel/ | L'instance n8n de l'équipe (ineselmadini.app.n8n.cloud). |
| https://ineslmdi-dotcom.github.io/ateliers-michel/releve-chantier.html?n8n=https://votre-espace.app.n8n.cloud | Votre propre n8n (installation jury). Utilisé par les rappels agenda. |

Les deux pages se pré-remplissent depuis les paramètres d'URL envoyés par le rappel (`nom`, `prenom`, `tel`, `email`, `adresse`, `event_id`, `rdv_date`, `titre`).

## Rappels agenda

- **Convention dans Google Agenda** : un agenda dédié « Visites chantier » (conseillé), des rendez-vous titrés `Visite chantier — Prénom Nom`, l'adresse du chantier dans « Lieu », le téléphone et l'e-mail du client dans la description.
- **Lien exact** : « Faire le relevé » ouvre le formulaire avec l'identifiant du rendez-vous. Le devis créé dans Airtable le garde (champs `ID événement agenda` et `Date RDV`), et la table `Suivi RDV` note « Relevé reçu », « Fiche rejetée » ou « Pas de devis à faire ».
- **États dans le rappel** : 🔴 aucun relevé · 🟠 relevé reçu, fiche à valider · 🟡 devis créé, pas encore envoyé. Les devis envoyés, signés ou refusés n'apparaissent plus.
- L'agent n'écrit qu'au commercial, jamais au client. Le classement des rendez-vous est fait par du code, sans IA.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Formulaire de l'équipe. |
| `releve-chantier.html` | Formulaire pour une installation jury (adresse n8n passée dans l'URL). |
| `kit-jury-ateliers-michel-v6.zip` | Kit d'installation. |
| `n8n/3-api-formulaire-ateliers-michel_v3.json` | Copie du workflow « API formulaire » publié sur l'instance de l'équipe. |
