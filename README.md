# AI Expense & Budget Analyst

Agent IA d'analyse des dépenses et du budget, construit avec **n8n** et un modèle local **Ollama (llama3.2)**.

Mini-projet Agentic AI, sujet 04 · ENSET Mohammedia · Master TNPEIC (S10, 2026–2027)
Réalisé par Abdessamad Bouysfi, Achraf Geunouni et Yassine Laouzi.

> Toutes les données sont **fictives** (Atlas Distribution SARL, PME fictive de Casablanca, montants en MAD). Aucune donnée réelle, aucun mot de passe ni clé API.

## Objectif

Chaque mois, le responsable financier doit savoir où est parti l'argent et si le budget est respecté. Il pose une question en langage courant dans le chat n8n, par exemple « Donne le budget vs réalisé de novembre ». Le workflow :

1. lit le journal des dépenses et le budget mensuel (fichiers CSV) ;
2. catégorise avec l'IA les dépenses qui n'ont pas de catégorie ;
3. calcule, par catégorie, le budget, le réalisé, l'écart et le taux ;
4. signale les dépassements, les alertes et les anomalies (doublon probable, montant négatif) ;
5. répond avec une synthèse, un tableau chiffré et la liste des contrôles effectués.

Principe directeur : **l'IA propose, le code contrôle**. Le modèle de langage sert à comprendre un libellé et à rédiger la synthèse ; tout ce qui doit être exact (filtres, sommes, statuts) est calculé par du code déterministe.

## Architecture : les 4 zones du workflow

| Zone | Nœuds n8n | Rôle |
|---|---|---|
| **1. Entrée et lecture** | Message du responsable financier (Chat Trigger), Lire depenses.csv + Extraire les dépenses, Lire budget_mensuel.csv + Extraire le budget | Reçoit la question et charge les deux CSV (1 ligne = 1 item). |
| **2. Contrôle et décision** | Contrôler les données (Code), Le mois a-t-il un budget ? (IF), Réponse : mois sans budget | Trouve le mois demandé (par défaut le dernier mois du journal), filtre les dépenses, détecte doublons et montants négatifs. Si le mois n'a pas de budget, répond « Analyse impossible… » sans inventer de chiffre. |
| **3. Catégorisation et calcul** | Une dépense par item (Split Out), Catégoriser la dépense (chaîne LLM + Ollama llama3.2, température 0), Calculer le budget vs réalisé (Code) | Un appel au modèle par dépense sans catégorie. Une réponse hors des 6 catégories devient `À_VALIDER` et est exclue du calcul. |
| **4. Synthèse et réponse** | Agent analyste budgétaire + Ollama llama3.2 + Calculator, Vérifier et répondre (Code) | L'agent rédige la synthèse et utilise l'outil Calculator. Le code final lit ses étapes intermédiaires pour vérifier les appels réels à Calculator et que chaque dépassement est cité. |

**Règle de statut** : `DÉPASSEMENT` si réalisé > budget ; `ALERTE` si 90 % ≤ taux < 100 % ; sinon `OK`.
Taux = réalisé ÷ budget × 100 ; écart = réalisé − budget.

Les 6 catégories : Loyer, Fournitures de bureau, Informatique & logiciels, Transport & carburant, Déplacements & missions, Marketing & communication.

## Contenu du dépôt

```
.
├── README.md
├── data/
│   ├── depenses.csv          # 26 dépenses (octobre et novembre 2026), dont 8 sans catégorie
│   └── budget_mensuel.csv    # 6 catégories × 2 mois = 12 lignes
└── workflow/
    └── AI_Expense_Budget.json  # export du workflow n8n
```

Colonnes :
- `depenses.csv` : `id_transaction,date,libelle,beneficiaire,montant,categorie`
- `budget_mensuel.csv` : `mois,categorie,budget_mad`

Les données contiennent volontairement des pièges : 8 dépenses sans catégorie, un doublon probable (DEP-018 / DEP-019), un avoir négatif (DEP-023), 3 dépassements et 1 alerte sur les deux mois.

## Prérequis

- **n8n** (auto-hébergé, par exemple avec Docker), avec les nœuds LangChain (inclus dans les versions récentes).
- **Ollama** installé et démarré, avec le modèle **llama3.2** :
  ```bash
  ollama pull llama3.2
  ```
- n8n doit pouvoir joindre Ollama (par défaut `http://localhost:11434` ; depuis un conteneur Docker, souvent `http://host.docker.internal:11434`).

## Installation

1. **Copier les fichiers CSV** dans le dossier lu par le workflow :
   ```
   /home/node/.n8n-files/filescsv_finance_pme/depenses.csv
   /home/node/.n8n-files/filescsv_finance_pme/budget_mensuel.csv
   ```
   Avec Docker, par exemple :
   ```bash
   docker exec -it n8n mkdir -p /home/node/.n8n-files/filescsv_finance_pme
   docker cp data/depenses.csv n8n:/home/node/.n8n-files/filescsv_finance_pme/
   docker cp data/budget_mensuel.csv n8n:/home/node/.n8n-files/filescsv_finance_pme/
   ```
   Si vous utilisez un autre dossier, modifiez le chemin dans les nœuds « Lire depenses.csv » et « Lire budget_mensuel.csv ».

2. **Importer le workflow** : dans n8n, *Workflows* → *Import from File* → choisir `workflow/AI_Expense_Budget.json`.

3. **Configurer Ollama** : ouvrir les nœuds « Ollama llama3.2 (catégorisation) » et « Ollama llama3.2 (agent) », créer ou sélectionner un identifiant *Ollama API* avec l'URL de votre serveur Ollama, et vérifier que le modèle est `llama3.2:latest`.

4. **Enregistrer** le workflow puis cliquer sur **Open chat** (le Chat Trigger).

## Exemples de questions

| Question dans le chat | Résultat attendu |
|---|---|
| `réalisé vs budget novembre` | 2 dépassements : Informatique & logiciels (13 450 / 10 000 MAD, 134,5 %) et Déplacements & missions (6 290 / 5 000 MAD, 125,8 %) ; anomalies : doublon DEP-018/DEP-019 et avoir DEP-023. |
| `Analyse octobre.` | 1 dépassement : Marketing & communication (14 600 / 12 000 MAD, 121,67 %) ; 1 alerte : Transport & carburant (5 580 / 6 000 MAD, 93 %). |
| `et pour décembre ?` | « ⚠️ Analyse impossible pour 2026-12 … Aucun chiffre n'a été inventé. Mois disponibles : 2026-10, 2026-11 » |

La réponse contient la synthèse de l'agent, le tableau calculé par le code (qui fait foi), les catégories proposées par l'IA et une section « Contrôles ».

## Limites connues

- llama3.2 (3B) classe bien les libellés mais, en tant qu'agent, peut mal poser un calcul ou sauter un appel à Calculator : seuls les chiffres du tableau (calculés par le code) font foi.
- Le mois est lu par mots-clés (« novembre », « 2026-11 ») ; « le mois dernier » n'est pas compris.
- La détection de doublons (même date, même bénéficiaire, même montant) est une alerte, pas une correction.
