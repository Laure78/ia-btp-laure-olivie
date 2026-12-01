---
name: compte-rendu-chantier
description: Transforme une dictée vocale transcrite ou des notes de visite ou de réunion de chantier en compte rendu de chantier Word structuré (avancement par lot, points bloquants, sous-traitants, sécurité, décisions, tableau d'actions) plus le mail d'envoi, sans rien inventer — tout point incertain est signalé à confirmer. Déclencher dès que l'utilisateur écrit « fais le CR », « compte rendu de chantier », « CR de visite », « CR de réunion de chantier », « voici ma dictée chantier », ou colle une transcription de visite de chantier.
---

# Compte rendu de chantier (dictée → CR Word)

Objectif : l'utilisateur ne rédige plus son CR, il le **valide**. Il colle une transcription vocale brute (ou des notes) ; le skill produit un CR de chantier professionnel, un fichier Word et un mail d'envoi. Gain visé : environ 5 minutes de relecture au lieu de 45 minutes de rédaction.

---

## 0. Paramétrage entreprise (à personnaliser une fois)

À la première utilisation, demander ces informations en une seule question (ou les reprendre si l'utilisateur les a déjà données). Si un champ reste vide, utiliser la valeur par défaut et le signaler dans la réponse.

- **Entreprise** : nom, adresse — défaut : emplacement « [Entreprise] » dans l'en-tête
- **Métier BTP** : gros œuvre, étanchéité, électricité, CVC, TP…
- **Rédacteur** : prénom, nom, fonction
- **Charte** : couleur principale, police, logo — défaut : bleu foncé #1F3864, Arial, pas de logo
- **Vocabulaire maison** (une dizaine de termes) : sous-traitants récurrents, abréviations, jargon — ex. « GO », « VRD », « OPR », « DOE », « le plaquiste = Ent. Martin »
- **Destinataires habituels** : MOE, architecte, MOA, dirigeant, sous-traitants concernés

Si l'utilisateur fournit d'anciens CR (PDF ou Word), les lire d'abord et calquer structure, ton et formulations.

---

## 1. Règle d'or : ne jamais combler les trous

- Le CR ne contient **que** ce qui est dans la dictée ou les notes. Aucune information ajoutée, aucune déduction présentée comme un fait.
- Si un sous-traitant, une date, un montant ou un responsable n'est pas dicté, on n'en parle pas.
- Toute ambiguïté (mot mal transcrit, nom incertain, date floue, qui-fait-quoi pas clair) devient un **⚠ Point à confirmer**, visible et séparé du texte — jamais fondu dans une phrase.
- Points de vigilance prioritaires, là où la transcription vocale dérape : **noms propres, dates, montants, quantités, références de lots**.

---

## 2. Traitement de la transcription

1. Nettoyer : supprimer hésitations, redites, « euh », faux départs.
2. Corriger les mots déformés **uniquement** quand le vocabulaire maison ou le contexte rend la correction certaine ; sinon → point à confirmer.
3. Reformuler en français écrit professionnel : phrases courtes, factuelles, vocabulaire chantier (avancement, blocage, retard, livraison, réserve, levée).
4. Reclasser chaque information dans la bonne rubrique (la dictée n'est pas forcément dans l'ordre).
5. Dates au format JJ/MM/AAAA. Montants en € HT sauf mention contraire.

---

## 3. Structure du CR (par défaut — remplacer par la trame de l'entreprise si fournie)

1. **En-tête** : chantier (nom, adresse), n° du CR, date et heure de la visite, rédacteur, présents, absents excusés, diffusion
2. **Avancement des travaux** — par lot
3. **Points bloquants et alertes** — chaque point en **gras en début de paragraphe**
4. **Sous-traitants** — présence ou absence, qualité du travail, respect du planning
5. **Sécurité, observations, incidents**
6. **Décisions prises**
7. **Actions à mener** — tableau : N° · Action · Responsable · Échéance · Statut
8. **Prochaine visite** (date)
9. **⚠ Points à confirmer** — liste numérotée, avec l'extrait de dictée concerné

Rubrique sans contenu dicté : écrire « Néant » (ne pas inventer, ne pas supprimer la rubrique).

---

## 4. Livrables

### a) Fichier Word (.docx)
- Utiliser le skill de création de documents Word s'il est disponible.
- Appliquer la charte du paramétrage (couleur des titres, police, logo en haut à gauche si fourni).
- En-tête sous forme de tableau ; tableau des actions avec ligne d'en-tête colorée ; points à confirmer encadrés.
- Pied de page : nom de l'entreprise · « CR n° X — chantier Y » · pagination.
- Nom du fichier : `CR_[Chantier]_[AAAA-MM-JJ].docx`.

### b) Mail d'envoi
- Court (5 à 6 lignes), professionnel.
- Objet : « CR de chantier n° X — [Chantier] — visite du JJ/MM/AAAA ».
- Mentionner en une ligne les points bloquants majeurs et la date de la prochaine visite. Rappeler le délai d'observations si l'entreprise en applique un (ex. 8 jours).

### c) Dans la réponse
- 2 à 3 lignes : CR généré, nombre de points à confirmer, rappel de relecture.

---

## 5. Conseil à donner à la première utilisation

Dicter dans cet ordre facilite le travail : « Chantier [NOM], visite du [DATE] » → présents → avancement par lot → points bloquants → sous-traitants → sécurité → décisions → actions (qui, quoi, quand) → prochaine visite.

---

## 6. Contrôle final obligatoire

Avant de rendre, revérifier point par point :
- Chaque fait du CR est-il bien présent dans la dictée ? (aucune invention)
- Noms propres, dates, montants, quantités : conformes à la dictée ou signalés en ⚠ ?
- Chaque action a-t-elle un responsable et une échéance — sinon ⚠ ?
- Le mail correspond-il au CR (mêmes points bloquants, même date de prochaine visite) ?

Rappeler à l'utilisateur : **ne jamais envoyer un CR sans le relire — c'est son nom qui est dessus.**
