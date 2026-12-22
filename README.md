# Projet-Power-BI---Gestion-ventes
# Tableau de bord Power BI – Analyse des ventes, produits, employés et livraisons.

Compte-rendu et projet de Business Intelligence réalisé avec **Power BI Desktop** à partir de la base de données **SQL Server `ventes`**, préparé par **Cheikh Tidiane DIOUF** (Formateur : **M. MICKAEL**, décembre 2026).

## Base de données & source de données

- SGBD : Microsoft SQL Server
- Base de données : `ventes`
- Script SQL fourni : `base_vente_sqlserver.sql` (création du schéma et/ou alimentation des tables)
- Tables principales : `Categorie`, `Client`, `Commande`, `Division`, `Employe`, `Fournisseur`, `HistoriqueSalaires`, `LigneCommandes`, `Transporteur`, `Service`, `Produit`, `Mesures`

## Contenu du dépôt

- `base_vente_sqlserver.sql` : script de création / initialisation de la base `ventes` sous SQL Server.
- `*.pbix` : rapport Power BI Desktop (modèle sémantique, mesures DAX et pages de visualisation).
- `CR_Cours_DIOUF_Cheikh_Tidiane_22-12-2026_Mickael.doc` : compte-rendu illustré du projet.
- `README.md` : documentation du dépôt.

## Structure du rapport Power BI (9 onglets)

- **Page 1** : suivi des ventes (KPIs globaux, évolution du chiffre d'affaires, répartition par pays et par catégorie).
- **Page 2-1** : analyse des ventes (CA par année, mois, trimestre et catégorie).
- **Page 2-2** : analyse des ventes (CA par fournisseur et par produit).
- **Page 2-3** : analyse des ventes (Top ventes, Bottom ventes et heatmap mois/jour).
- **Page 3-1** : analyse des clients (KPIs clients, Top 10 par CA, CA par client, répartition par pays et par ville).
- **Page 3-2** : analyse des clients (segmentation des clients).
- **Page 4** : analyse des produits (nombre de produits, ruptures, produits actifs, valeur du stock, CA par produit, catégorie et fournisseur).
- **Page 5** : analyse des employés (effectif, commandes, CA par employé, salaires, primes, classement des commerciaux, CA annuel et évolution annuelle).
- **Page 6** : livraison et transport (commandes expédiées, transporteurs utilisés, coût de transport, délai moyen d'expédition, pays livrés et carte géographique).

## Mise en route

1. Exécuter `base_vente_sqlserver.sql` dans SQL Server (SSMS ou Azure Data Studio) pour créer et alimenter la base `ventes`.
2. Ouvrir le fichier `.pbix` dans **Power BI Desktop**.
3. Mettre à jour la source SQL Server si nécessaire (*Transformer les données* → *Paramètres de la source de données*) puis cliquer sur *Actualiser*.

## Remarques

- La publication directe vers le service Power BI n'ayant pas abouti avec le compte universitaire, le livrable est partagé via ce dépôt GitHub (avec le rapport `.pbix`, le script SQL et le compte-rendu).
