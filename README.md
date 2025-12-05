# 🎮 WLED Game Suite

Suite d'applications web interactives pour matrices LED contrôlées par WLED.

![WLED](https://img.shields.io/badge/WLED-Compatible-00ff88?style=for-the-badge)
![WebSocket](https://img.shields.io/badge/WebSocket-Real--time-blue?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange?style=for-the-badge)

## 📋 Table des matières

- [Fonctionnalités](#-fonctionnalités)
- [Applications](#-applications)
- [Installation](#-installation)
- [Configuration](#️-configuration)
- [Utilisation](#-utilisation)
- [Architecture Technique](#-architecture-technique)
- [Compatibilité](#-compatibilité)
- [Dépannage](#-dépannage)

## ✨ Fonctionnalités

### 🎯 Principales

- **Communication temps réel** via WebSocket avec WLED
- **Optimisation des messages** : envoi uniquement des pixels modifiés (format sparse)
- **Configuration flexible** : support de toutes les configurations de matrices LED
- **Interface responsive** : fonctionne sur desktop et mobile
- **Gamepad virtuel** : contrôles tactiles pour appareils mobiles
- **Détection automatique** : scan du réseau pour trouver WLED

### ⚡ Performance

- Mise à jour à **50 FPS** via WebSocket
- Messages ultra-compacts (2-6 pixels au lieu de 256)
- Déduplication des updates avec Map
- Throttling intelligent des envois

## 🎨 Applications

### 1. 🎮 Casse-Briques (game.html)

Jeu de casse-briques classique optimisé pour matrices LED.

**Contrôles :**
- 🖱️ **Souris** : déplacer la raquette
- ⌨️ **Clavier** : flèches ← et →
- 📱 **Gamepad virtuel** : boutons tactiles (mobile)

**Fonctionnalités :**
- Système de vies (3 vies)
- Niveaux progressifs avec augmentation de vitesse
- Motion blur sur la balle (traînée visuelle)
- Pause après perte de vie
- Affichage score/vies/niveau

**Optimisations :**
- Trail effect 3 frames sur la balle
- Update uniquement des zones modifiées
- Restauration automatique des briques sous la balle

### 2. 🎨 Pixel Art (pixelart.html)

Éditeur de pixel art en temps réel pour matrices LED.

**Fonctionnalités :**
- Palette de couleurs prédéfinies
- Outil pinceau pixel par pixel
- Effacement (gomme)
- Remplissage (bucket fill)
- Effacer tout
- Enregistrement/chargement de dessins

**Outils :**
- 🖌️ Pinceau
- 🪣 Remplissage
- 🧹 Gomme
- 🗑️ Tout effacer

### 3. ⚙️ Paramètres (settings.html)

Configuration centralisée pour toutes les applications.

**Sections :**

#### 🌐 Connexion WLED
- Adresse IP/hostname
- Détection automatique du réseau
- Test de connexion
- Ouverture interface WLED

#### 🔲 Configuration Matrice LED
- Dimensions (largeur × hauteur)
- Position première LED (4 coins)
- Orientation (horizontal/vertical)
- Mode serpentine (zigzag on/off)

#### ⚡ Performance
- Intervalle de rafraîchissement (16-500ms)
- Luminosité par défaut (1-255)

#### 🔧 Avancé
- Connexion automatique
- Mode debug
- Timeout API

## 🚀 Installation

### Prérequis

1. **Contrôleur WLED** configuré sur votre réseau local
2. **Matrice LED** connectée (16×16 recommandé)
3. **Navigateur web moderne** (Chrome, Firefox, Edge, Safari)

### Option 1 : Directement sur votre appareil WLED (Recommandé)

La méthode la plus simple pour héberger les applications directement sur votre contrôleur WLED. Les fichiers sont accessibles via l'interface web de WLED sans serveur externe.

#### Étapes d'installation :

1. **Télécharger les fichiers** :
   - `game.html` (Casse-briques)
   - `pixelart.html` (Pixel Art)
   - `settings.html` (Configuration)

2. **Accéder à l'éditeur de fichiers WLED** :
   ```
   http://[votre.ip.wled]/edit
   ```
   Exemple : `http://192.168.1.100/edit` ou `http://wled.local/edit`

3. **Upload des fichiers** :
   - Cliquer sur "Choose File" ou faire glisser les fichiers
   - Uploader `game.html`, `pixelart.html` et `settings.html`
   - Attendre la confirmation de l'upload

4. **Accéder aux applications** :
   - **Jeu** : `http://[votre.ip.wled]/game.htm`
   - **Pixel Art** : `http://[votre.ip.wled]/pixelart.htm`
   - **Paramètres** : `http://[votre.ip.wled]/settings.htm`

> **Note** : WLED convertit automatiquement les extensions `.html` en `.htm`

#### Avantages :
- ✅ Pas besoin de serveur externe
- ✅ Accessible depuis n'importe quel appareil sur le réseau
- ✅ Utilise la puissance de votre navigateur, pas du contrôleur WLED
- ✅ Connexion automatique (même origine)
- ✅ Fonctionne hors-ligne (réseau local uniquement)

#### Limitations :
- ⚠️ Espace de stockage limité sur ESP8266/ESP32
- ⚠️ Fichiers volumineux peuvent nécessiter une compression
- ⚠️ Maximum ~1-2 MB de fichiers totaux selon le modèle

### Option 2 : Installation locale (Développement)

Pour tester ou modifier les applications sur votre ordinateur.

1. **Cloner ou télécharger** le projet :
```bash
git clone https://github.com/julienrat/videomaton_html.git
cd wled_game
```

2. **Ouvrir dans un navigateur** :
```bash
# Option A : Ouvrir directement
open game.html

# Option B : Serveur local (recommandé)
python3 -m http.server 8080
# Puis ouvrir http://localhost:8080/game.html
```

3. **Configurer WLED** :
   - Ouvrir `settings.html`
   - Cliquer sur "🔍 Détection automatique"
   - Ou saisir manuellement l'adresse IP

### Option 3 : Hébergement sur serveur web

Pour un déploiement permanent accessible depuis internet.

1. **Uploader les fichiers** sur votre serveur web (Apache, Nginx, etc.)
2. **Configurer CORS** si nécessaire pour permettre les requêtes vers WLED
3. **Configurer HTTPS** (optionnel mais recommandé)

> **Attention** : Avec cette méthode, assurez-vous que votre WLED n'est pas exposé publiquement sur internet pour des raisons de sécurité.

## ⚙️ Configuration

### Configuration matrice LED

WLED doit être configuré pour votre matrice. Dans l'interface WLED :

1. **Config** → **LED Preferences**
2. **Length** : Nombre total de LEDs (ex: 256 pour 16×16)
3. **GPIO** : Pin de données (généralement GPIO 2 ou 4)

### Configuration dans settings.html

#### Position première LED
- `top-left` : Haut-Gauche (défaut)
- `top-right` : Haut-Droite
- `bottom-left` : Bas-Gauche
- `bottom-right` : Bas-Droite

#### Orientation
- `horizontal` : Câblage par lignes
- `vertical` : Câblage par colonnes

#### Serpentine
- ✅ Activé : Zigzag (ligne 1 →, ligne 2 ←, ligne 3 →...)
- ❌ Désactivé : Unidirectionnel (toutes les lignes →)

### Exemples de configuration

**Configuration classique 16×16 :**
```
Largeur: 16
Hauteur: 16
Première LED: top-left
Orientation: horizontal
Serpentine: ✅
```

**Matrice verticale :**
```
Première LED: top-left
Orientation: vertical
Serpentine: ✅
```

## 📱 Utilisation

### Jeu Casse-Briques

1. Ouvrir `game.html`
2. Cliquer sur le bouton de connexion (en haut à droite)
3. Cliquer sur "Démarrer le Jeu"
4. Déplacer la raquette avec souris/clavier/gamepad
5. Sur mobile : cliquer sur 🎮 pour afficher le gamepad

### Pixel Art

1. Ouvrir `pixelart.html`
2. Se connecter à WLED
3. Sélectionner une couleur dans la palette
4. Cliquer sur la grille pour dessiner
5. Utiliser les outils (pinceau, remplissage, gomme)

### Gamepad virtuel (mobile)

Le gamepad apparaît en plein écran et offre :
- **D-Pad** : Boutons ◄ et ► pour déplacer
- **START** : Démarrer le jeu
- **PAUSE** : Pause/Reprendre
- **Bouton 🎮** : Afficher/masquer le gamepad

## 🔧 Architecture Technique

### Communication WLED

#### WebSocket (temps réel)
```javascript
ws://[IP_WLED]/ws

// Activation mode live
{ "live": true, "lor": 1 }

// Format message sparse
{
  "seg": [{
    "id": 0,
    "i": [index1, "RRGGBB", index2, "RRGGBB", ...]
  }]
}
```

#### HTTP JSON API (configuration)
```javascript
http://[IP_WLED]/json/info  // Infos device
http://[IP_WLED]/json/state // État actuel
```

### Mapping LED

La fonction `getLEDIndex(x, y)` gère toutes les configurations :

```javascript
// Transformations selon configuration
1. Translation (start position)
2. Rotation/Flip (orientation)
3. Serpentine (zigzag)
```

### Optimisations

**Game loop :**
- Throttling à 20ms (50 FPS)
- Map pour déduplication
- Tracking positions précédentes
- Update uniquement pixels modifiés

**Messages :**
- Format sparse [index, color, ...]
- 4-12 valeurs par frame typique
- Au lieu de 256 pixels complets

**Motion blur :**
```javascript
Ball position t-0: white (#ffffff)
Ball position t-1: grey (#444444)
Ball position t-2: black or brick color
```

## 🌐 Compatibilité

### Navigateurs
- ✅ Chrome/Chromium 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Appareils
- 💻 Desktop (Windows, macOS, Linux)
- 📱 Mobile (iOS, Android)
- 📲 Tablettes

### WLED
- Version 0.13.0+
- WebSocket support requis
- Live mode enabled

## 🐛 Dépannage

### WLED non détecté

**Causes possibles :**
- WLED et navigateur sur réseaux différents
- Pare-feu bloquant les requêtes
- WLED en mode AP (Access Point)

**Solutions :**
1. Vérifier que WLED est sur le même réseau WiFi
2. Ouvrir l'interface WLED directement (http://wled.local)
3. Noter l'adresse IP affichée
4. La saisir manuellement dans settings.html

### Connexion WebSocket échouée

**Solutions :**
1. Vérifier que WLED répond à `http://[IP]/json/info`
2. Désactiver le mode live dans l'interface WLED
3. Redémarrer WLED
4. Réessayer la connexion

### Pixels mal placés sur la matrice

**Solutions :**
1. Ouvrir settings.html
2. Vérifier la configuration matrice :
   - Position première LED correcte ?
   - Orientation correcte ?
   - Serpentine activé si câblage en zigzag ?
3. Tester avec le pixel art pour vérifier
4. Ajuster la configuration

### Jeu lent/saccadé

**Solutions :**
1. Augmenter l'intervalle de rafraîchissement (50ms → 100ms)
2. Vérifier la puissance du signal WiFi
3. Réduire la luminosité dans WLED
4. Fermer les autres applications WLED

### Gamepad ne s'affiche pas

**Solutions :**
1. Vérifier que vous êtes sur un appareil tactile
2. Cliquer sur le bouton 🎮 en bas à gauche
3. Rafraîchir la page
4. Tester les événements tactiles

## 📄 Fichiers du projet

```
wled_game/
├── game.html          # Jeu casse-briques
├── pixelart.html      # Éditeur pixel art
├── settings.html      # Configuration centralisée
└── README.md          # Documentation
```

## 🔐 Sécurité & Confidentialité

- **Stockage local** : Paramètres sauvegardés dans localStorage du navigateur
- **Aucune collecte de données** : Tout reste sur votre appareil
- **Communication locale** : Réseau local uniquement (pas d'internet)

## 🤝 Contribution

Contributions bienvenues ! Pour proposer des améliorations :

1. Fork le projet
2. Créer une branche (`git checkout -b feature/amelioration`)
3. Commit les changements (`git commit -m 'Ajout fonctionnalité'`)
4. Push vers la branche (`git push origin feature/amelioration`)
5. Ouvrir une Pull Request

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier LICENSE pour plus de détails.

## 🙏 Remerciements

- [WLED Project](https://github.com/Aircoookie/WLED) - Contrôleur LED open-source
- Communauté WLED pour la documentation API
- Tous les contributeurs

## 📞 Support

Pour signaler un bug ou demander une fonctionnalité :
- Ouvrir une [issue](https://github.com/julienrat/videomaton_html/issues)
- Contact : julienrat@github

---

**Fait avec ❤️ pour la communauté WLED**

🌟 Si ce projet vous plaît, n'hésitez pas à lui donner une étoile !
