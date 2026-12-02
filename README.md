# leprouzeloi.github.io 
Comparateur interactif de pièces détachées de PC portables avec scoring multicritère, aide au diagnostic matériel et module d'extraction d'annonces par IA.

# 🔧 TechPart Compare — Comparateur Intelligent de Pièces Détachées PC

**TechPart Compare** est une application web interactive conçue pour comparer objectivement les pièces détachées d'ordinateurs portables selon leur rapport qualité/prix, leur authenticité (OEM vs Compatible) et leur complexité de réparation.

Ce projet a été développé dans une approche de **prototypage rapide assisté par IA (AI-Assisted Development)** à partir d'un cas d'usage réel : le diagnostic et l'évaluation des coûts de réparation d'un **Dell XPS 15 9530 (FHD+ Non-Tactile)**.

---

## ✨ Fonctionnalités clés

- **Algorithme de Scoring Multicritère :** Calcule automatiquement une note sur 100 pondérant le prix total (pièce + livraison), le statut constructeur (OEM d'origine vs Générique), la durée de garantie et le niveau de difficulté d'installation.
- **Simulateur d'Extraction par IA (Parsing NLP) :** Permet de coller le texte brut d'une annonce fournisseur (eBay, AliExpress, revendeurs spécialisés) pour en extraire automatiquement le prix, la référence, la garantie et l'intégrer au comparatif.
- **Module d'Aide au Diagnostic Matériel :** Guide technique intégré pour identifier la source d'une panne d'affichage (ex. : faux contact câble eDP vs remplacement d'assemblage complet HUD `169WD`).
- **Filtrage & Tri Dynamique :** Recherche instantanée par référence constructeur (DP/N), modèle de PC, catégorie ou type de pièce, avec export des données au format **CSV**.
- **Architecture Zéro-Dépendance :** Application autonome en un seul fichier (`HTML5 / CSS3 / Vanilla JS`), rapide, responsive et déployable instantanément sur GitHub Pages.

---

## 🛠️ Compétences démontrées (Contexte Portfolio / CV)

- **Ingénierie de Prompt & Pilotage IA :** Conception du cahier des charges, définition de la logique métier et itérations avec un LLM pour générer et affiner le code.
- **Structuration de Données :** Normalisation des attributs techniques (références OEM, compatibilité matérielle, coûts cachés) et export CSV.
- **UX / UI Design :** Interface épurée, lisibilité des indicateurs de décision (badges OEM, indices de réparabilité) et modales interactives.

---

## 🚀 Déploiement et Utilisation

Aucune installation requise :
1. Téléchargez le fichier `index.html` (ou `comparateur_pieces_pc.html`).
2. Ouvrez-le directement dans n'importe quel navigateur web moderne.
3. *(Optionnel)* Activez **GitHub Pages** dans les paramètres du dépôt (`Settings > Pages`) pour obtenir une URL publique partageable.
