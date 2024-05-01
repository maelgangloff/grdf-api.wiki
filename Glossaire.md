> [!NOTE]
> La source principale de ces définitions est le site internet officiel du gestionnaire de réseau GRDF.

## Le compteur


### Compteur Gazpar
*Gazpar* est le nom donné au compteur communiquant (télérelevé) de GRDF. Son déploiement débute en 2015.


### PCE
Le Point de Comptage et d'Estimation (PCE) est un numéro unique qui permet d'identifier un lieu de livraison de gaz naturel.
Le numéro PCE n'est pas attribué par le fournisseur d'énergie.

### Numéro de série
Le numéro de série du compteur est unique et identifie l'équipement matériel rattaché au PCE.
La nomenclature de ce numéro est de la forme `1234A123456789` ou `GI 123456`.

### Numéro de matricule
Pour faciliter l'identification *in situ* du compteur sur son lieu de livraison, un numéro de matricule est apposé sur une bague d'identification fixée au compteur.
En cas d'incident de gaz, le numéro de matricule peut s'avérer utile pour repérer efficacement le compteur de gaz associé au logement.


### Fréquence de relève
Il existe plusieurs fréquences de relève pour les compteurs :
- **6M** : Relevé semestriel par un technicien GRDF
- **1M** : Relevé mensuel
- **MM** : Relevé mensuel des clients « haut de portefeuille »
- **JJ** : Relevé journalier des plus gros clients « haut de portefeuille »


### Le profil type de consommation
Le Profil Type (est attribué par le Distributeur) caractérise la répartition de la [CAR](#consommation-annuelle-de-référence-car) d’un PCE tout au long de l’année.
Il est notamment utilisé entre deux relevés pour estimer les quantités journalières d'un PCE.
Ce dernier est déterminé automatiquement par le système d’informations de GRDF à partir de la CAR saisie par le fournisseur (puis chaque année à partir de la CAR recalculée par GRDF).
La part hiver correspond à la consommation du 1er novembre au 31 mars dans la consommation annuelle.

Dix profils types permettent de définir les usages de consommations du gaz naturel :
- **P000** : Client PCE forfait cuisine
- **P011** : Client Gazpar 1M ou 6M avec une CAR inférieure à 6000 kWh/an
- **P012** : Client Gazpar 1M ou 6M avec une CAR supérieure ou égale à 6000 kWh/an
- **P013** : Client MM ou JJ avec une part hiver corrigée moyenne inférieure ou égale à 39%
- **P014** : Client MM ou JJ avec une part hiver corrigée moyenne entre 39% et 50%
- **P015** : Client MM ou JJ avec une part hiver corrigée moyenne entre 50% et 58%
- **P016** : Client MM ou JJ avec une part hiver corrigée moyenne entre 58% et 69%
- **P017** : Client MM ou JJ avec une part hiver corrigée moyenne entre 69% et 75%
- **P018** : Client MM ou JJ avec une part hiver corrigée moyenne entre 75% et 81%
- **P019** : Client MM ou JJ avec une part hiver corrigée moyenne strictement supérieure à 81%

Le Profil Type d’une année N s’appliquent du 1er avril de l’année N au 31 mars de l’année N+1.
Il est mis à jour de manière systématique par le Gestionnaire de Réseau de Distribution (GRD), une fois par an à date fixe, sauf en cas d'évènement spécifique :
- Premières Mise En Service (MES)
- Changement de fournisseur avec changement de tarif ou de fréquence de relevé
- Changement de données tarifaires
- Corrections d’une erreur manifeste (CAR et/ou profil aberrant)


### Capacité Journalière d'Acheminement (CJA)
La Capacité Journalière d'Acheminement (CJA) est la quantité maximale d’énergie que le distributeur s'engage à acheminer chaque jour en un point de livraison.
Elle se compose d’une souscription annuelle à laquelle peut s’ajouter une souscription mensuelle supplémentaire et/ou une souscription journalière supplémentaire. Ce type de donnée est applicable seulement aux compteurs JJ et pour les clients de tarif T4 ou TP (Tarif de Proximité).

Son unité est le $[\text{kWh}]$.


### Consommation Annuelle de Référence (CAR)
La Consommation Annuelle de Référence (CAR) est la quantité de gaz estimée consommée sur une année, dans des conditions climatiques moyennes.
La CAR d’une année N s’appliquent du 1er avril de l’année N au 31 mars de l’année N+1. Elle est mise à jour de manière systématique par le Gestionnaire de Réseau de Distribution (GRD).

Son unité est le $[\text{kWh}]$.


### Tarif d'acheminement
Ce Tarif d'acheminement gaz du titulaire est choisi par le fournisseur en fonction d'une estimation du volume de gaz consommé.
Il représente le tarif d’utilisation du réseau public de distribution du gaz naturel.

Les tarifs d’acheminement comprennent plusieurs options tarifaires pour les particuliers et professionnels selon leur volume de consommation :
- **T1** : Consommation inférieure à 6000 kWh / an.
- **T2** : Consommation entre 6000 kWh / an et 300 MWh / an.
- **T3** : Consommation entre 300 MWh / an et 5 GWh / an (essentiellement des entreprises tertiaires ou industrielles de taille moyenne).
- **T4** : Consommation supérieure à 5 GWh / an (grands sites industriels directement rattachés au réseau de distribution de gaz naturel).
- **TP** : Tarif de Proximité, il s’agit d’une option tarifaire concernant des clients finaux ayant la possibilité règlementaire de se raccorder au réseau de transport.
- **TB** : Tarif Biométhane, il s'agit d'une option tarifaire concernant les producteurs de biométhane


### Point d'Interface Transport Distribution (PITD)
Les Point d'interface transport distribution correspond à un point de maillage entre les réseaux de transport et de distribution du gaz naturel.
La quantité d'énergie est répartie entre chacun des fournisseurs de gaz naturel au niveau de ces PITD.

La [liste des PITD](https://concertation.cre.fr) est mise à disposition par la Comission de Régulation de l'Énergie (CRE).

A chaque commune correspond un seul et unique PITD, sauf pour Calais, Villereau et Wattrelos, en raison de la présence de deux gaz différents, et de Saint-Maximin et Vouneuil sous Biard, en raison de la configuration particulière du réseau.

## Le gaz
Le terme *gaz* désigne le fluide acheminé jusqu'au client via le réseau de distribution.


### Nature du gaz
En France, tous les foyers ne sont pas alimentés par le même gaz. La composition du gaz peut varier en fonction de son origine.
On distingue deux types de gaz en fonction de leur composition :
* **Gaz de type H** : Il s'agit d'un gaz à Haut pouvoir calorifique qui provient de Mer du Nord, de Russie et d’Algérie. Il représente environ 90% de la consommation nationale.
* **Gaz de type B** : Il s'agit d'un gaz à Bas pouvoir calorifique qui provient principalement de la région de Groningue dans le Nord des Pays-Bas. Il contient un plus fort taux d’azote. Il alimente le Nord de la France et représente environ 10% de la consommation française de gaz (CRE, Consultation publique n°2018-011).


### Energie consommée
La facturation du client est liée à sa consommation d'énergie en $[\text{kWh}]$.

L'unité est directement proportionnelle à celle du système international (le Joule) :
```math
1 \text{ kWh} = 3.6\text{ MJ} = 3.6 \cdot 10^6 \text{ J}
```
L'énergie consommé peut être calculé comme suit :

```math
\text{E} = \text{V} \times \text{PCS} \times \text{PTA}
```

Les grandeurs sont :
- **E** : L'énergie consommée en $[\text{kWh}]$
- **V** : Le volume brut consommé en $[\text{m}^3]$
- **PCS** : Le Pouvoir Calorifique Supérieur du Gaz en $[\text{kWh}/\text{m}^3]$
- **PTA** : Le coefficient Pression Température Altitude, sans unité


### Pouvoir Calorifique Supérieur du Gaz (PCS)
Il s'agit de la « quantité d'énergie dégagée par la combustion complète d'une unité de combustible (1 mètre cube). La vapeur d'eau étant supposée condensée et la chaleur récupérée ». C'est le dégagement maximal théorique de la chaleur lors de la combustion en tenant compte de la chaleur de condensation de la vapeur d'eau produite lors de la combustion.

Le pouvoir calorifique d'un combustible est la quantité de chaleur exprimée en $[\text{kWh}/\text{m}^3]$, dégagée par la combustion complète de 1 mètre cube normal de gaz sec dans l'air à une pression absolue constante et égale à 1,01325 bar, le gaz et l'air étant à une température initiale de zéro degré Celsius, tous les produits de combustion étant ramenés à la température de zéro degré Celsius (0 °C et sous une pression de 1 013 mbar).

Ce coefficient s'appuie sur les propriétés intrasèques de la composition chimique du gaz acheminé jusqu'au client.
Dans certains rares cas, les variations de ce coefficient peuvent atteindre 10 %. Nous comprenons alors qu'il est essentiel que les caractéristiques chimiques du gaz soient pris en compte au moment de la facturation du client.


### Coefficient Pression Température Altitude (PTA)
Coefficient décrivant les conditions de température, pression et altitude au moment du relevé. A la différence du PCS, ce coefficient permet de modéliser thermodynamiquement les conditions extérieures à la fourniture du gaz. Ce coefficient n'est pas une propriété intrasèque du gaz, il est lié à la localisation du compteur.

Il permet de convertir un volume brut en volume normé (converti), c’est à dire le volume occupé par la même quantité de gaz à 0 °C et à une pression de 1 bar. Le coefficient est sans unité. Pour calculer ce coefficient, il est possible d'utiliser la [Loi des gaz parfaits](https://fr.wikipedia.org/wiki/Loi_des_gaz_parfaits). La démonstration est donnée ci-dessous :

On cherche une expression de $\text{PTA}=\frac{V_0}{V}$ permettant d'exprimer le volume hypothétique de gaz s'il était à $T_0=0 °C = 273.15 \text{ K}$ et $P_0 = 1 \text{ atm} = 1.01325 \cdot 10^5 \text{ Pa}$.
```math
\displaylines{
PV = n RT \Leftrightarrow n = \frac{PV}{RT}
\\
n=n_0
\Leftrightarrow \frac{PV}{RT} = \frac{P_0 V_0}{R T_0}
\Leftrightarrow V_0 = V \frac{P}{T} \frac{T_0}{P_0}
}
```
On définit alors :
```math
\text{PTA} := \frac{P}{T} \frac{T_0}{P_0}
```
Connaissant la pression absolue et la température du lieu de fourniture de gaz il est alors possible de normaliser le volume à une quantité de matière distribuée au point de livraison.



### Coefficient de conversion
Ce coefficient est le produit du [PTA](#coefficient-pression-température-altitude-pta) et du [PCS](#pouvoir-calorifique-supérieur-du-gaz-pcs), calculé suivant la valeur moyenne sur la période de consommation. Son unité est le $[\text{kWh}/\text{m}^3]$.

```math
\text{C} := \text{PTA} \times \text{PCS}
```
Le site internet de GRDF permet de [trouver le coefficient de conversion](https://www.grdf.fr/particuliers/logement-gaz/premiers-pas/coefficient-conversion-commune) d'une commune.


## Le Fournisseur de gaz
Le fournisseur de gaz est l'entreprise avec laquelle le client a signé un contrat de fourniture.
C'est le fournisseur qui facture l'énergie consommé.


## Le Distributeur de gaz
Le distributeur de gaz, réalise l'acheminement du gaz, le raccordement entre le réseau de distribution et le compteur de la maison ou du bâtiment, la gestion des compteur de gaz, l'entretien et la sécurité du réseau.
En France, la majorité du réseau est distribuée par la société GRDF (Gaz Réseau Distribution France).


## Le client
Le client est le titulaire d'un contrat de fourniture de gaz.
