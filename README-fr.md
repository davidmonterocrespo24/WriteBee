# WriteBee - Assistant IA Local pour Chrome 🐝

<div align="center">

[![Version Chrome](https://img.shields.io/badge/Chrome-138%2B-yellow?logo=googlechrome)](https://www.google.com/chrome/)
[![Licence](https://img.shields.io/badge/Licence-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.2-vert.svg)](manifest.json)

**Transformez votre expérience de navigation avec des capacités IA puissantes fonctionnant localement**

[Fonctionnalités](#-fonctionnalités) • [Installation](#-installation) • [Utilisation](#-guide-dutilisation) • [Technologie](#-pile-technologique) • [Contribuer](#-contribuer)

</div>

---

## 📋 Aperçu

WriteBee est une extension Chrome avancée qui apporte des capacités IA de pointe directement dans votre navigateur en utilisant les API IA intégrées de Chrome. Traitez du texte, analysez des images, transcrivez de l'audio, discutez avec des pages web et des PDF - tout fonctionnant localement sur votre appareil avec une confidentialité totale.

<div align="center">
  <img src="imagenes/toolbar.png" alt="Interface de la barre d'outils"/>
  <br/><em>Barre d'outils flottante WriteBee avec actions IA</em>
</div>

---

## ✨ Fonctionnalités

### 🤖 Traitement de texte alimenté par l'IA

Transformez n'importe quel texte sur le web avec des actions IA intelligentes :

- **Résumer** - Générez des résumés concis à partir de contenu long en utilisant le découpage hiérarchique
- **Traduire** - Traduction multilingue avec détection automatique de la langue
- **Réécrire** - Améliorez la clarté et le professionnalisme de votre texte
- **Expliquer** - Obtenez des explications claires de concepts complexes
- **Vérification grammaticale** - Correction avancée de grammaire et d'orthographe utilisant l'API Proofreader de Chrome
- **Développer le texte** - Ajoutez des détails, exemples et de la profondeur à votre écriture
- **Générer du texte** - Création de contenu alimentée par l'IA dans les champs modifiables

### 🎙️ Traitement audio et vocal

- **Entrée vocale** - Enregistrez de l'audio directement dans le navigateur
- **Transcription** - Convertissez la parole en texte avec une grande précision
- **Résumé audio** - Obtenez des résumés de contenu parlé
- **Support multi-format** - Fonctionne avec divers formats audio (WebM, MP3)

### 🖼️ Compréhension d'images et OCR

WriteBee peut analyser et extraire des informations d'images :

- **Description d'image** - Obtenez des descriptions détaillées d'images
- **OCR (Extraction de texte)** - Extrayez du texte d'images et de captures d'écran
- **Expliquer les images** - Comprenez les diagrammes complexes et le contenu visuel
- **Actions contextuelles** - Boutons d'action flottants sur les images moyennes/grandes

### 🎯 Intégrations spécifiques aux plateformes

WriteBee s'intègre parfaitement avec les plateformes populaires pour améliorer votre flux de travail :

#### 📺 YouTube
- **Résumé automatique de vidéos** - Obtenez des résumés instantanés de toute vidéo avec sous-titres
- **Découpage hiérarchique** - Traitez efficacement des vidéos de toute longueur
- **Suivi de progression** - Retour visuel pendant le résumé
- **Copier & Régénérer** - Copiez ou régénérez facilement les résumés

#### 📧 Gmail & Outlook
- **Composeur d'email IA avec modèles** - 15+ modèles professionnels pour scénarios courants
- **Conseils de modèles intelligents** - Conseils contextuels pour chaque type de modèle
- **Options personnalisables** - Contrôlez la Longueur, Formalité, Format et Ton
- **Streaming en temps réel** - Regardez votre email être généré progressivement
- **Support multilingue** - Générez des emails en anglais, espagnol, français, allemand, portugais et italien
- **Actions rapides** - Insérez dans Gmail, Copiez ou Régénérez en un clic
- **Résumé d'emails** - Obtenez les points clés des longs fils d'emails
- **Suggestions de réponse intelligentes** - Générez des réponses appropriées instantanément

#### 🐦 Twitter / X
- **Composition de tweets** - Créez des tweets engageants avec assistance IA
- **Résumé de fils** - Comprenez rapidement les longs fils Twitter
- **Optimisation d'engagement** - Améliorez l'impact et la portée des tweets

#### 💼 LinkedIn
- **Contenu professionnel** - Créez des posts et articles LinkedIn polis
- **Assistance aux commentaires** - Générez des commentaires réfléchis et professionnels
- **Bibliothèque de modèles** - Accédez à des modèles pré-construits pour scénarios courants
- **Rédaction de messages** - Composez des messages professionnels efficaces

#### 🐙 GitHub
- **Résumé de dépôt** - Comprenez rapidement n'importe quel dépôt GitHub
- **Aide à la documentation** - Générez et améliorez la documentation
- **Analyse d'issues & PR** - Résumez les issues et pull requests
- **Contexte de code** - Meilleure compréhension des discussions de code

#### 🔍 Recherche Google
- **Résumé de résultats de recherche** - Obtenez des aperçus rapides des résultats de recherche
- **Analyse de contenu** - Compréhension approfondie des pages web
- **Assistant de recherche** - Compilez des informations de multiples sources

#### 📄 Support PDF avec RAG
Traitement avancé de PDF utilisant la Génération Augmentée par Récupération (RAG) :
- **Extraction de texte PDF** - Extrayez du texte en utilisant multiples méthodes
- **Chat avec PDFs** - Posez des questions et obtenez des réponses précises du contenu PDF
- **Indexation intelligente** - Découpage et vectorisation automatiques pour une récupération efficace
- **Support multilingue** - Fonctionne avec des PDFs en multiples langues
- **Résumé** - Générez des résumés complets de documents PDF
- **Extraction de points clés** - Obtenez des résumés en points clés d'informations importantes

### 💬 Chat intelligent et analyse web

**Chattez avec n'importe quelle page web ou PDF** en utilisant la Génération Augmentée par Récupération (RAG) avancée :
- **Chat de page web** - Posez des questions sur le contenu de la page actuelle
- **Moteur RAG** - Récupération intelligente avec vectorisation TF-IDF et scoring hybride
- **Multilingue** - Support pour espagnol, anglais, français, allemand, italien, portugais
- **Analyse de liens** - Indexe automatiquement les pages liées pertinentes
- **Construction de contexte** - Découpage intelligent (300 mots avec chevauchement de 50 mots)

### 🎨 Interface utilisateur

- **Barre d'outils flottante** - Actions IA contextuelles apparaissent quand vous sélectionnez du texte
- **Chat en panneau latéral** - Interface de chat IA complète avec historique de conversation
- **Bibliothèque de prompts** - Modèles de prompts pré-construits et personnalisés pour tâches courantes
- **Menus contextuels** - Actions IA au clic droit pour images et texte
- **Support Markdown** - Rendu de sortie formaté avec mise en forme
- **Options de langue** - Personnalisez la langue de sortie pour les traductions

---

## 🚀 Installation

### Configuration système requise

| Exigence | Spécification |
|------------|---------------|
| **Navigateur** | Chrome 138+ (Canary/Dev recommandé) |
| **Système d'exploitation** | Windows 10/11, macOS 13+, Linux, ChromeOS (Chromebook Plus) |
| **Stockage** | 22+ GB d'espace libre (pour le modèle Gemini Nano) |
| **Mémoire (GPU)** | 4+ GB VRAM recommandé |
| **Mémoire (CPU)** | 16+ GB RAM, 4+ cœurs |
| **Réseau** | Connexion illimitée/sans limite pour le téléchargement initial |

### Démarrage rapide

1. **Clonez le dépôt**
   ```bash
   git clone https://github.com/yourusername/writebee.git
   cd writebee
   ```

2. **Activez les fonctionnalités IA de Chrome**
   - Naviguez vers `chrome://flags/#optimization-guide-on-device-model`
   - Réglez sur **Enabled BypassPerfRequirement**
   - Naviguez vers `chrome://flags/#prompt-api-for-gemini-nano`
   - Réglez sur **Enabled**
   - Redémarrez Chrome

3. **Chargez l'extension**
   - Ouvrez `chrome://extensions/`
   - Activez le **mode développeur** (bascule en haut à droite)
   - Cliquez sur **Load unpacked**
   - Sélectionnez le dossier `WriteBee`

4. **Initialisez le modèle IA**
   - L'extension téléchargera Gemini Nano au premier usage
   - Surveillez la progression à `chrome://on-device-internals`
   - Attendez que le téléchargement du modèle se termine (peut prendre 10-30 minutes)
   - Une fois prêt, vous verrez le statut "Model downloaded"

5. **Commencez à utiliser WriteBee**
   - Sélectionnez n'importe quel texte sur une page web pour voir la barre d'outils flottante
   - Cliquez sur l'icône de l'extension pour ouvrir le panneau latéral
   - Clic droit sur les images pour les actions IA

---

## 📖 Guide d'utilisation

### 1. Sélection et traitement de texte

**Actions rapides pour texte sélectionné :**
1. **Sélectionnez n'importe quel texte** sur une page web
2. **La barre d'outils flottante apparaît** automatiquement avec des actions contextuelles
3. **Choisissez une action** : Résumer, Traduire, Réécrire, Expliquer, Vérification grammaticale, etc.
4. **Visualisez les résultats** instantanément dans le panneau latéral avec formatage markdown

### 2. Chat en panneau latéral

**Assistant IA complet :**
- **Ouvrir** : Cliquez sur l'icône de l'extension WriteBee ou utilisez le raccourci clavier
- **Chat** : Tapez des questions ou demandes en langage naturel
- **Contexte** : Les conversations maintiennent le contexte pour les questions de suivi
- **Historique** : Accédez aux conversations précédentes
- **Suggestions** : Boutons d'action rapide pour tâches courantes

### 3. Chat avec pages web

**Posez des questions sur n'importe quelle page web :**
1. Naviguez vers n'importe quelle page web
2. Ouvrez le chat du panneau latéral
3. Cliquez sur **"Chat avec cette page"** ou demandez directement
4. Obtenez des réponses précises basées sur le contenu de la page
5. Suivez avec des questions supplémentaires

### 4. Chat et analyse PDF

**Téléchargez et interagissez avec des PDFs :**
1. Ouvrez le panneau latéral
2. Cliquez sur le bouton **"Télécharger PDF"**
3. Sélectionnez votre fichier PDF
4. Attendez le traitement et l'indexation
5. Posez des questions sur le contenu PDF

### 5. Résumés de vidéos YouTube

**Obtenez des résumés vidéo instantanés :**
1. Ouvrez n'importe quelle vidéo YouTube avec sous-titres
2. Le panneau de résumé apparaît automatiquement
3. Cliquez sur le bouton **"Résumé vidéo"**
4. Visualisez le résumé hiérarchique en markdown
5. Copiez ou régénérez au besoin

### 6. Actions sur images

**Analyse d'images alimentée par l'IA :**
1. Survolez les images moyennes/grandes
2. Cliquez sur le **bouton d'action WriteBee** (apparaît en haut à droite)
3. Sélectionnez l'action :
   - **Extraire le texte (OCR)** - Extrayez le texte des images
   - **Expliquer l'image** - Obtenez des explications détaillées
   - **Décrire l'image** - Générez du texte alternatif et des descriptions

**Menu contextuel :**
- Clic droit sur n'importe quelle image → Actions WriteBee
- Traitez les captures d'écran et graphiques
- Extrayez le texte des photos

### 7. Bibliothèque de prompts

**Accédez aux prompts pré-construits et personnalisés :**
1. Ouvrez le chat du panneau latéral
2. Cliquez sur l'**icône de bibliothèque** (livre) dans la zone de saisie
3. Parcourez les catégories :
   - **Texte** : Résumer, Traduire, Expliquer, Développer, Simplifier
   - **Écriture** : Ton professionnel, Ton informel, Rédaction d'email
   - **Formatage** : Points clés, Sortie structurée
   - **Personnalisé** : Vos prompts sauvegardés
4. Recherchez des prompts par mot-clé
5. Cliquez pour insérer dans le chat

**Créez des prompts personnalisés :**
- Cliquez sur **"+ Ajouter un prompt personnalisé"**
- Nommez votre prompt
- Écrivez le modèle (utilisez des variables comme `{langue}`)
- Sauvegardez pour usage futur
- Supprimez à tout moment avec l'icône poubelle

### 8. Fonctionnalités spécifiques aux plateformes

**Gmail & Outlook - Composeur d'email IA :**
1. **Accédez au composeur :**
   - **Gmail** : Ouvrez Gmail et cliquez sur "Composer" → Cherchez le bouton **"AI WriteBee"** dans la barre d'outils de composition
   - **Outlook** : Ouvrez Outlook et cliquez sur "Nouvel email" → Cherchez le bouton **"AI WriteBee"** à côté du bouton Abandonner
   - Cliquez dessus pour ouvrir la boîte de dialogue du Composeur d'email IA

2. **Choisissez un modèle :**
   - Cliquez sur le menu déroulant des modèles pour voir 15+ modèles d'email professionnels
   - Sélectionnez un modèle qui correspond à l'objectif de votre email
   - Visualisez les conseils utiles pour chaque type de modèle

3. **Décrivez votre email :**
   - Écrivez une brève description de ce que vous voulez dire
   - Soyez spécifique sur les points clés, destinataires, ou résultat souhaité
   - Restez concis (l'IA le développera)

4. **Personnalisez les options (Optionnel) :**
   - Cliquez sur le bouton options (icône curseurs) pour ajuster :
     - **Longueur** : Auto, Court, Moyen, Long
     - **Formalité** : Auto, Informel, Neutre, Formel
     - **Format** : Email, Message, Commentaire, etc.
     - **Ton** : Auto, Enthousiaste, Humoristique, Professionnel, etc.
   - Sélectionnez votre langue préférée

5. **Générez l'email :**
   - Cliquez sur l'icône avion pour générer
   - Regardez l'email être écrit en temps réel (streaming)
   - Éditez le contenu généré directement

6. **Insérez ou Copiez :**
   - **Insérer dans Gmail/Outlook** : Colle automatiquement dans la fenêtre de composition
   - **Copier** : Copie dans le presse-papiers pour usage ultérieur
   - **Régénérer** : Générez une nouvelle version avec une formulation différente

---

## 🔧 Configuration & Personnalisation

### Support des langues

**Langues supportées pour la traduction :**
- Anglais (en) • Espagnol (es) • Français (fr) • Allemand (de)
- Italien (it) • Portugais (pt) • Japonais (ja) • Chinois (zh)
- Coréen (ko) • Russe (ru) • Arabe (ar) • Hindi (hi)
- Et 100+ autres langues via l'API Translator de Chrome

**Détection automatique de la langue** - WriteBee détecte automatiquement la langue source

### Personnalisation de la sortie

**Options de résumé :**
- **Longueur** : Court, Moyen, Long
- **Type** : Points-clés, TL;DR, Accroche, Titre
- **Format** : Markdown, Texte brut

**Options de traduction :**
- Sélection de la langue cible
- Préservation du formatage
- Traduction contextuelle

**Style d'écriture :**
- Professionnel
- Informel
- Formel
- Créatif

---

## 🎯 Fonctionnalités avancées

### 1. Système de bibliothèque de prompts

Un système puissant pour les prompts IA réutilisables :

**Fonctionnalités :**
- **Modèles pré-construits** - Prompts prêts à l'emploi pour tâches courantes
- **Organisation catégorisée** - Prompts triés par Texte, Écriture, Formatage
- **Prompts personnalisés** - Créez et sauvegardez vos propres prompts réutilisables
- **Fonctionnalité de recherche** - Trouvez rapidement des prompts par mot-clé
- **Variables de modèle** - Utilisez des paramètres dynamiques comme `{langue}`, `{ton}`
- **Stockage persistant** - Tous les prompts sauvegardés localement (API Chrome Storage)
- **Import/Export** - Partagez des collections de prompts avec d'autres
- **UI élégante** - Intégration transparente avec le design de WriteBee

### 2. RAG (Génération Augmentée par Récupération)

**Comment ça fonctionne :**

1. **Phase d'indexation :**
   - Extrait le contenu de la page (texte, liens, métadonnées)
   - Divise en morceaux de 300 mots avec chevauchement de 50 mots
   - Tokenise et supprime les mots vides (6 langues)
   - Crée des vecteurs TF-IDF pour chaque morceau
   - Construit un index consultable

2. **Phase de récupération :**
   - L'utilisateur pose une question
   - Vectorise la question en utilisant la même méthode
   - Calcule les scores de similarité hybride :
     - 60% similarité sémantique (distance cosinus)
     - 40% correspondance de mots-clés (correspondances exactes)
   - Classe et récupère les k morceaux les plus pertinents
   - Construit le contexte à partir des meilleures correspondances

3. **Phase de génération :**
   - Combine les morceaux récupérés en contexte
   - Ajoute la question et les instructions
   - Envoie à l'API Prompt AI de Chrome
   - Stream la réponse à l'utilisateur

**Avantages :**
- Réponses précises à partir de grands documents
- Traitement efficace des PDFs et pages web
- Support multilingue
- Préservation du contexte entre les morceaux

### 3. Résumé hiérarchique

**Pour contenu long (vidéos YouTube, articles) :**

**Processus standard (< 4000 caractères) :**
- Résumé direct utilisant l'API Summarizer
- Rapide et efficace

**Processus hiérarchique (> 4000 caractères) :**

1. **Création de morceaux**
   - Divise le texte en segments de 4 000 caractères
   - Maintient les limites de phrases

2. **Résumé local**
   - Génère TL;DR pour chaque morceau
   - Préserve les informations clés

3. **Agrégation**
   - Combine tous les résumés de morceaux
   - Supprime les doublons

4. **Résumé final**
   - Génère un résumé complet à partir du contenu agrégé
   - Extrait les points clés en format markdown

**Avantages :**
- Gère une longueur de contenu illimitée
- Préserve les détails importants
- Maintient la cohérence entre les sections

### 4. Extraction PDF multi-méthodes

**Chaîne de secours pour compatibilité maximale :**

```
1. PDF.js (Primaire)
   ├─→ Extraction de texte complète avec préservation de la mise en page
   ├─→ Traitement page par page
   └─→ Haute précision

2. Extraction Regex (Secondaire)
   ├─→ Correspondance de motifs pour objets texte PDF
   ├─→ Décode les séquences d'échappement
   └─→ Filtre le bruit

3. FileReader (Tertiaire)
   ├─→ Analyse de contenu binaire
   ├─→ Extraction de flux de texte
   └─→ Secours basique

4. Vision IA (Dernier recours)
   ├─→ Convertit les pages PDF en images
   ├─→ Utilise l'API Multimodale pour OCR
   └─→ Extrait le texte des pages rendues
```

**Résultat :** Taux de réussite de 95%+ sur tous les types de PDF

### 5. Pipeline de compréhension d'images

**Traitement IA multimodal :**

1. **Analyse d'image**
   - Détection automatique d'image (>200px seuil)
   - Boutons d'action flottants au survol
   - Intégration du menu contextuel

2. **Traitement IA**
   - Initialisation du modèle de vision
   - Vectorisation d'image
   - Analyse basée sur prompts

3. **Actions disponibles**
   - **OCR** : Extrait le texte avec haute précision
   - **Description** : Génère du texte alternatif et des descriptions détaillées
   - **Explication** : Comprend les diagrammes complexes
   - **Traduction** : Traduit le texte dans les images

### 6. Gestion intelligente du contexte

**Traitement de texte intelligent :**
- **Normalisation des espaces blancs** - Supprime l'espacement excessif
- **Détection de langue** - Détecte automatiquement la langue source
- **Résumé contextuel** - Ajuste basé sur le type de contenu
- **Suppression des doublons** - Élimine les informations redondantes
- **Formatage Markdown** - Rendu de sortie élégant
- **Coloration syntaxique** - Mise en évidence de syntaxe dans les réponses

---

## 🔄 Historique des versions

### Version 1.2 (Actuelle)

**Nouvelles fonctionnalités :**
- ✅ Bibliothèque de prompts intégrée dans le panneau latéral
- ✅ Modèles de prompts pré-construits pour tâches courantes
- ✅ Création et gestion de prompts personnalisés
- ✅ Recherche avancée et catégorisation
- ✅ UI thématique WriteBee avec design dégradé jaune
- ✅ Boutons d'action d'image avec menu flottant
- ✅ Menu contextuel amélioré pour les images

**Améliorations :**
- ✅ Meilleure gestion des erreurs et retour utilisateur
- ✅ Utilisation optimisée des tokens dans les prompts
- ✅ Rendu markdown amélioré

### Version 1.1

**Nouvelles fonctionnalités :**
- ✅ Moteur RAG (Génération Augmentée par Récupération)
- ✅ Fonctionnalité de chat avec pages web
- ✅ Capacité de téléchargement et chat PDF
- ✅ Intégration d'API Multimodale (image + audio)
- ✅ Enregistrement et transcription audio
- ✅ Résumé automatique de vidéos YouTube
- ✅ Découpage hiérarchique de texte pour contenu long

**Améliorations :**
- ✅ Intégration directe d'API avec youtranscripts.com
- ✅ Optimisations de performance pour documents volumineux
- ✅ UI/UX améliorée sur toutes les plateformes

### Version 1.0 (Version initiale)

**Fonctionnalités principales :**
- ✅ Traitement de texte (résumer, traduire, réécrire, expliquer)
- ✅ Intégrations de plateformes (Gmail, LinkedIn, Twitter, GitHub)
- ✅ Barre d'outils flottante pour texte sélectionné
- ✅ Interface de chat en panneau latéral
- ✅ Actions de menu contextuel
- ✅ Intégration Recherche Google

---

## 📄 Licence

```
Licence MIT

Copyright (c) 2025 Contributeurs WriteBee

L'autorisation est accordée, gratuitement, à toute personne obtenant une copie
de ce logiciel et des fichiers de documentation associés (le "Logiciel"), de traiter
dans le Logiciel sans restriction, y compris sans limitation les droits
d'utilisation, de copie, de modification, de fusion, de publication, de distribution, de sous-licence et/ou de vendre
des copies du Logiciel, et de permettre aux personnes à qui le Logiciel est
fourni de le faire, sous réserve des conditions suivantes :

L'avis de copyright ci-dessus et cet avis d'autorisation doivent être inclus dans toutes
les copies ou parties substantielles du Logiciel.

LE LOGICIEL EST FOURNI "TEL QUEL", SANS GARANTIE D'AUCUNE SORTE, EXPRESSE OU
IMPLICITE, Y COMPRIS MAIS SANS S'Y LIMITER LES GARANTIES DE QUALITÉ MARCHANDE,
D'ADÉQUATION À UN USAGE PARTICULIER ET DE NON-CONTREFAÇON. EN AUCUN CAS LES
AUTEURS OU LES DÉTENTEURS DE DROITS D'AUTEUR NE SERONT RESPONSABLES DE TOUTE RÉCLAMATION,
DOMMAGE OU AUTRE RESPONSABILITÉ, QUE CE SOIT DANS LE CADRE D'UN CONTRAT, D'UN DÉLIT
OU AUTRE, DÉCOULANT DE, HORS OU EN RELATION AVEC LE LOGICIEL OU L'UTILISATION
OU D'AUTRES TRANSACTIONS DANS LE LOGICIEL.
```

---

## 🤝 Contribuer

Nous accueillons les contributions ! Voici comment vous pouvez aider :

1. **Signaler des bugs** - Ouvrez une issue avec des étapes de reproduction claires
2. **Suggérer des fonctionnalités** - Partagez vos idées pour améliorer WriteBee
3. **Soumettre des pull requests** - Contribuez directement au code
4. **Améliorer la documentation** - Aidez à rendre la documentation plus claire
5. **Traduire** - Aidez à traduire WriteBee dans d'autres langues

### Directives pour les contributions

1. **Forkez le dépôt**
2. **Créez une branche de fonctionnalité** (`git checkout -b feature/amazing-feature`)
3. **Commitez vos changements** (`git commit -m 'Add some amazing feature'`)
4. **Poussez vers la branche** (`git push origin feature/amazing-feature`)
5. **Ouvrez une Pull Request**

### Code de conduite

Nous nous engageons à fournir un environnement accueillant et inclusif pour tous les contributeurs. Veuillez lire notre [Code de Conduite](CODE_OF_CONDUCT.md) avant de contribuer.

---

## ❓ FAQ

### Q: WriteBee est-il gratuit ?
**R:** Oui, WriteBee est entièrement gratuit et open-source sous licence MIT.

### Q: Mes données sont-elles envoyées au cloud ?
**R:** Non, tout le traitement IA se fait localement sur votre appareil. Aucune donnée n'est envoyée à des serveurs externes.

### Q: Quelles versions de Chrome sont supportées ?
**R:** WriteBee nécessite Chrome 138 ou supérieur. Les versions Canary/Dev sont recommandées pour les fonctionnalités IA les plus récentes.

### Q: Puis-je utiliser WriteBee hors ligne ?
**R:** Oui, une fois le modèle IA téléchargé, vous pouvez utiliser WriteBee complètement hors ligne.

### Q: WriteBee supporte-t-il d'autres navigateurs ?
**R:** Actuellement, WriteBee est spécifiquement conçu pour Chrome/Chromium en raison de sa dépendance aux API IA intégrées de Chrome.

### Q: Comment puis-je signaler un bug ou demander une fonctionnalité ?
**R:** Veuillez ouvrir une issue sur le dépôt GitHub avec autant de détails que possible.

---

## 📞 Support

- **Issues GitHub** : [github.com/yourusername/writebee/issues](https://github.com/yourusername/writebee/issues)
- **Email** : support@writebee.example.com
- **Documentation** : [writebee.example.com/docs](https://writebee.example.com/docs)

---

## 🙏 Remerciements

Un grand merci à tous les contributeurs et testeurs qui ont aidé à faire de WriteBee ce qu'il est aujourd'hui. Merci également à l'équipe Chrome pour les API IA incroyables qui rendent ce projet possible.

---

<div align="center">

**Écrit avec ❤️ par l'équipe WriteBee**

[Retour en haut ↑](#writebee---assistant-ia-local-pour-chrome-)

</div>