# Documentation Technique, SAV & Passation — PiloteSanté v2 (`IAE-HUB`)

> **Date de mise à jour** : 25 décembre 2026  
> **Version applicative** : v2.0 (Édition Apple Liquid Glass *Yadokari 0.1* + Bento Executive *Admin V45*)  
> **Statut** : Production active sur GitHub Pages (100 % côté client, zéro backend requis)

---

## 1. Fiche d'identité

| Champ | Valeur |
|---|---|
| **Nom de l'application** | PiloteSanté v2 — Suite Direction EMS & Sanitaire (`IAE-HUB`) |
| **URL de production** | <https://guilitkaludevi-creator.github.io/IAE-HUB/> |
| **Dépôt Git source** | <https://github.com/guilitkaludevi-creator/IAE-HUB.git> (branche `main`) |
| **Type d'application** | Single-Page Application (SPA) statique autonome (`index.html` unique) |
| **Public cible (Personas)** | Directeurs, directeurs adjoints, cadres de santé, RQGR et contrôleurs de gestion EMS / sanitaire (Master 2 MES — IAE Paris-Est / UPEC) |
| **Thèmes visuels** | Double thème persistant : **Obsidienne Polaire** (sombre, défaut) et **Givre Céleste** (clair) + mode **Contraste AAA** (WCAG) |
| **Hébergement** | GitHub Pages (branche `main`, racine `/`) |
| **Dépendance backend** | Aucune en production (100 % `localStorage` navigateur ; boilerplate Firestore documentaire inclus pour `pilotesante-mes`) |
| **Confidentialité / RGPD** | *Privacy by Design* — aucune donnée nominative ni donnée de santé transmise vers un serveur tiers |
| **Auteur & Contact technique** | **Guilit KALUSEVI** — `guilitkaludevi@gmail.com` — <https://www.linkedin.com/in/guilit-kalusevi/> |

---

## 2. Architecture & arborescence

### 2.1 Arborescence du dépôt

```text
IAE-HUB/
├── index.html                        # Application SPA complète (HTML + CSS Liquid Glass + JS + Three.js)
└── DOC_TECHNIQUE_SAV_PASSATION.md    # Présente documentation technique, SAV et passation
```

> Aucun outil de build (pas de Node, Vite, Webpack ni `node_modules`) n'est requis pour déployer l'application. Le fichier `index.html` est directement servi par GitHub Pages.

### 2.2 Architecture logique & pile technique

| Couche | Technologie | Rôle |
|---|---|---|
| **Structure & Responsive** | HTML5 sémantique, `100dvh`, `env(safe-area-inset-*)` | Compatibilité mobile-native iOS/Android sans zoom forcé (`viewport-fit=cover, interactive-widget=resizes-content`) |
| **Design System** | CSS custom properties + Tailwind CSS CDN (`future.hoverOnlyWhenSupported: true`) | Apple Liquid Glass (`backdrop-filter: blur(26px) saturate(185%)`, reflets spéculaires `inset 0 1px 0`, ombres ambiantes), Bento KPI cards teintées (cobalt, émeraude, violet, ambre), `tabular-nums` |
| **Icônes & Typographie** | Font Awesome 6.4.0 (CDN), SF Pro / system-ui, `Plus Jakarta Sans`, `JetBrains Mono` | Lisibilité exécutive, crénage négatif serré sur les titres, chiffres tabulaires alignés |
| **Motion & Accessibilité** | `--ease-apple: cubic-bezier(0.22, 1, 0.36, 1)`, `--ease-sheet: cubic-bezier(0.32, 0.72, 0, 1)` | Transitions vues/modales `420–440 ms`, révélations échelonnées `52 ms`, `:active { scale(0.97) }`, `:hover` strictement filtré par `@media (hover: hover) and (pointer: fine)`, respect de `prefers-reduced-motion` et `prefers-reduced-transparency` |
| **Visualisation 3D** | Three.js `r128` (CDN Cloudflare) | Carte interactive WebGL de l'écosystème Dirigeant EMS (`CODIR`, `ARS`, `EPRD`, `DUI NetVie`, `CVS`) avec drag souris/tactile et picking raycaster |
| **Persistance locale** | Web Storage API (`localStorage`) | Thème, annuaire promo étendu, consentement RGPD |

### 2.3 Navigation & modules fonctionnels

L'interface s'articule autour d'une **barre KPI exécutive Bento** (4 cartes cliquables calculées dynamiquement depuis `APP_DATA` et `APP_STATE`), d'une **barre latérale fixe en verre** sur desktop (`≥ 768 px`) et d'un **dock flottant Liquid Glass** à 7 pastilles squircle sur mobile (`< 768 px`) :

1. **Établissements** (`#etablissements`) — Référentiel filtrable par catégorie et recherche live (focus/curseur préservés) : MAS, FAM/EAM, IME/IEM, EHPAD/USLD, CHU/MCO, SMR, EMS Suisse Romande (Genève / Vaud). Modal de fiche détaillée (`openEtablissementModal`).
2. **Carrière MES** (`#carriere`) — 5 fiches de gouvernance (Directeur, Directeur Adjoint, RQGR, Chef de Service/Cadre, Contrôleur de Gestion) avec organigramme, équipes, champ décisionnel et DUD.
3. **Boîte à Outils** (`#boiteoutils`) — 5 sous-onglets :
   - `3A` : Réunions & instances (`CODIR` + focus 7 missions, `CODIREL`, `COPIL`, `CVS`, `CSE / CME`).
   - `3B` : Documents de pilotage (`EPRD`, `CPOM`, `PPI`, `DUERP & DUERME`, `Plan Bleu / PCA`).
   - `3C` : Acteurs & tutelles (`ARS`, `Conseil Départemental`, `HAS`, `MDPH`, `ANAP`, `DREETS`).
   - `3D` : Générateur interactif d'argumentaires **CNR** avec assemblage automatique dans `#cnrMemoBox` et copie presse-papiers.
   - `3E` : Protocole de crise 15 jours + **Simulateur SERAFIN-PH 2027–2035** (`updateSerafinSim`).
4. **Finances & Dialogue** (`#finances`) — 2 sous-onglets :
   - `4A` : Analyse des 5 pôles hospitaliers CréA/RTC avec sélecteur d'angle argumentaire (Directeur référent, Cadre supérieur, Contrôleur de gestion, Inspecteur ARS) et kit de réponse aux objections.
   - `4B` : **Simulateur ETP, vacataires & impact DMS** (`calculateEtpCost`, calcul automatique au chargement).
5. **RH & Plannings** (`#rh`) — 6 flashcards réglementaires RH et vérificateur automatique de conformité trame planning MAS 365j (`runPlanningAudit`).
6. **Carte 3D Écosystème** (`#carte3d`) — Scène Three.js interactive (souris + tactile) avec modale contextuelle par nœud (`open3DNodeModal`).
7. **Réseau MES** (`#promo`) — Annuaire filtrable, ajout de diplômé (`openAddPromoModal` / `saveNewPromoMember`), et modale de référence Firebase (`openFirebaseBoilerplateModal`).

### 2.4 Contrôles transverses & garde-fous DOM

- Fonctions globales exposées et inchangées : `switchTab`, `switchSubTab`, `renderNavigation`, `renderMainContent`, `renderExecutiveKpis`, `toggleTheme`, `applyThemeUI`, `toggleHighContrast`, `openGdprModal`, `acceptGdpr`, `clearAllData`, `confirmResetData`, `showModal`, `closeModal`, `showToast`, `toggleCnrSelection`, `copyCnrMemo`, `updateSerafinSim`, `calculateEtpCost`, `runPlanningAudit`, `initThreeJsScene`, `open3DNodeModal`, `openAddPromoModal`, `saveNewPromoMember`, `openFirebaseBoilerplateModal`.
- IDs critiques conservés : `app`, `executiveKpiStrip`, `desktopNav`, `mobileNav`, `mainContent`, `modalOverlay`, `modalCard`, `modalContent`, `gdprBanner`, `themeBtn`, `themeIcon`, `themeLabel`, `themeColorMeta`, `hcBtn`, `cnrMemoBox`, `serafinSlider`, `serafinYearLabel`, `serafinResults`, `etpInput`, `rateInput`, `monthsInput`, `etpCostResult`, `auditOutput`, `threeCanvas`, `pName`, `pRole`, `pEtab`, `pComp`, `pEmail`.

---

## 3. Modèle de données, `localStorage` & référence Firebase

### 3.1 Structures mémoire (`APP_DATA` et `APP_STATE`)

| Objet | Contenu réel dans `index.html` | Volume |
|---|---|---|
| `APP_DATA.tabs` | Définition des 7 onglets principaux (`id`, `title`, `icon`) | 7 entrées |
| `APP_DATA.etablissements` | Fiches techniques (`id`, `name`, `category`, `public`, `dispositifs`, `metiers`, `partenaires`, `vigilance`) | 7 fiches |
| `APP_DATA.carriereRoles` | Fiches métiers MES (`role`, `organigramme`, `responsabilite`, `equipes`, `decisionnel`, `dud`) | 5 fiches |
| `APP_DATA.reunions` | Instances réglementaires (`sigle`, `name`, `frequence`, `participants`, `objectif`, `pouvoir`, `focus7`) | 5 instances |
| `APP_DATA.documents` | Outils budgétaires/risques (`name`, `portee`, `details`) | 5 documents |
| `APP_DATA.cnrArguments` | Projets éligibles CNR (`cat`, `title`, `cout`, `text`) | 8 projets |
| `APP_DATA.poles` | Données CréA/RTC (`chirurgie`, `medecine`, `mtlm`, `smr`, `psychiatrie`) — **Recettes cumulées : 46 186 589 €** (`46,2 M€`) | 5 pôles |
| `APP_DATA.rhFlashCards` | Questions/réponses droit du travail et QVCT (`q`, `r`) | 6 fiches |
| `APP_DATA.planningRules` | Règles légales de conformité planning MAS (`rule`, `key`) | 5 règles |
| `APP_DATA.promoNetwork` | Annuaire initial par défaut (`id`, `name`, `role`, `etablissement`, `parcours`, `competences`, `email`, `phone`, `linkedIn`) | 4 contacts |

**Formules métier exactes** :
- **Base annuelle ETP** : `1 ETP = 1 820,04 h/an = 151,67 h/mois`.
- **Simulateur vacataires (`calculateEtpCost`)** :
  - `totalHours = etp × 151.67 × months`
  - `totalCost = totalHours × rate × 1.10` (majoration 10 % précarité/gestion).
- **Simulateur SERAFIN-PH (`updateSerafinSim`)** :
  - Dotation de référence : `baseDotation = 3 200 000 €` (MAS).
  - Scénario favorable : `round(baseDotation × (1 + 0.022 × (year - 2026)))`.
  - Scénario défavorable : `round(baseDotation × (1 - 0.012 × (year - 2026)))`.
- **KPI « Recettes 5 Pôles »** : somme dynamique des montants numériques de `APP_DATA.poles[].recettes`, affichée en `M€`.

### 3.2 Clés `localStorage` utilisées

| Clé `localStorage` | Type / Format | Valeur par défaut | Usage |
|---|---|---|---|
| `pilotesante_theme` | String (`'dark'` \| `'light'`) | `'dark'` (*Obsidienne Polaire*) | Persistance du thème clair/sombre (restauré avant rendu pour éviter tout flash FOUC) |
| `pilotesante_promo` | JSON Array d'objets membre | Copie de `APP_DATA.promoNetwork` | Sauvegarde des contacts ajoutés dans l'annuaire Promo MES |
| `pilotesante_gdpr` | String (`'true'`) | Absente (bannière affichée) | Mémorisation de l'acceptation de la bannière vie privée |

> **Droit à l'effacement** : `clearAllData()` (accessible depuis la modale Conformité ou le bouton de réinitialisation en en-tête) exécute `localStorage.clear()` puis recharge la page après confirmation utilisateur.

### 3.3 Référence Firebase réelle tirée du code (`pilotesante-mes`)

L'application ne réalise **aucune connexion Firebase active** en production. Toutefois, la fonction `openFirebaseBoilerplateModal()` embarque un **modèle d'intégration Firestore prêt à l'emploi** contenant les identifiants de projet de référence suivants :

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY_PLACEHOLDER",
  authDomain: "pilotesante-mes.firebaseapp.com",
  projectId: "pilotesante-mes",
  storageBucket: "pilotesante-mes.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

- **Collection cible documentée** : `promo_mes` (ajout via `addDoc(collection(db, "promo_mes"), member)`).
- **Sécurité** : aucune clé API réelle ni secret d'administration n'est présent dans le dépôt.
- **Évolution future recommandée** : si une synchronisation Cloud multi-utilisateurs est activée, mettre en place Firebase Auth + règles Firestore strictes (lecture/écriture authentifiées uniquement) et ne jamais déployer `firestore.rules` sans revue préalable.

---

## 4. Déploiement GitHub Pages

### 4.1 Procédure de mise en production

```powershell
# 1. Vérifier la syntaxe des scripts inline dans index.html
node -e "
const fs = require('fs'), vm = require('vm');
const html = fs.readFileSync('index.html', 'utf8');
[...html.matchAll(/<script(?:\s[^>]*)?>([\s\S]*?)<\/script>/gi)].forEach((m, i) => {
  if (/\bsrc\s*=/i.test(m[0].slice(0, m[0].indexOf('>'))) || !m[1].trim()) return;
  new vm.Script(m[1], { filename: 'inline-' + i + '.js' });
  console.log('OK script', i);
});
"

# 2. Contrôler les modifications
git status
git diff --stat

# 3. Commit & publication sur main (déclenche automatiquement GitHub Pages)
git add index.html DOC_TECHNIQUE_SAV_PASSATION.md
git commit -m "feat(ui): Apple Liquid Glass + Bento executive upgrade and SAV doc"
git push origin main
```

### 4.2 Vérification post-déploiement

1. Attendre 60–120 secondes la fin du workflow *pages-build-deployment* dans GitHub → onglet **Actions**.
2. Vérifier <https://guilitkaludevi-creator.github.io/IAE-HUB/> en navigation privée (contourne le cache navigateur).
3. Contrôler les 2 thèmes (*Obsidienne Polaire* / *Givre Céleste*), la barre Bento KPI, l'absence d'erreur console (`F12`), le simulateur ETP (`4B`), le simulateur SERAFIN-PH (`3E`) et le rendu mobile `390×844`.

### 4.3 Procédure de rollback

```powershell
git log -n 5 --oneline
git revert <commit_hash>
git push origin main
```

GitHub Pages republie automatiquement la version saine en 1 à 2 minutes.

---

## 5. Maintenance préventive (MCO) & sauvegardes

### 5.1 Fréquence de contrôle

| Fréquence | Action de maintenance | Responsable |
|---|---|---|
| **Trimestrielle** | Vérifier la disponibilité et les versions des 3 CDN (`cdn.tailwindcss.com`, `cdnjs.cloudflare.com` Font Awesome 6.4.0 & Three.js r128, `fonts.googleapis.com`) et tester l'ouverture de la Carte 3D | Mainteneur technique |
| **Annuelle (PLFSS / rentrée)** | Mettre à jour les constantes métier dans `APP_DATA` : montant PLFSS Branche Autonomie (`44,4 Md€`), valeurs UO pôles hospitaliers (`APP_DATA.poles`), dotation base SERAFIN-PH (`3 200 000 €`), règles légales RH/planning | Référent métier MES |
| **À chaque release** | Valider les scripts inline avec `node vm.Script`, tester le rendu desktop `1440×900` + mobile `390×844` (zéro débordement horizontal), vérifier `prefers-reduced-motion` et `prefers-reduced-transparency` | Mainteneur technique |
| **Ponctuelle** | Mettre à jour la présente documentation (`DOC_TECHNIQUE_SAV_PASSATION.md`) et son miroir central `08_DOC_SAV_PASSATION_PiloteSante_IAE_HUB.md` | Mainteneur technique |

### 5.2 Sauvegarde des données utilisateur (`localStorage`)

L'application ne possédant pas de base serveur, les ajouts à l'annuaire Promo MES existent uniquement dans le navigateur de chaque poste. Pour sauvegarder ou transférer la liste via la console DevTools (`F12` → Console) :

```javascript
// Exporter
copy(localStorage.getItem('pilotesante_promo'));

// Restaurer sur un autre navigateur
localStorage.setItem('pilotesante_promo', '<JSON_COLLÉ>');
location.reload();
```

Pour réinitialiser un poste proprement, utiliser le bouton *Réinitialiser* (icône flèche retour en haut à droite) ou exécuter `localStorage.clear(); location.reload();`.

---

## 6. Runbook SAV — Top 8 incidents

| # | Incident / Symptôme | Diagnostic rapide | Résolution pas à pas | Prévention |
|---|---|---|---|---|
| **1** | **Contacts ajoutés à l'annuaire Promo MES disparus** | Navigation privée, nettoyage du navigateur ou changement de navigateur (`localStorage` vide ou isolé). | Inspecter `localStorage.getItem('pilotesante_promo')` dans DevTools. Réimporter la sauvegarde JSON (section 5.2). | Exporter régulièrement le JSON ou activer la cible Firestore `pilotesante-mes` si usage partagé. |
| **2** | **Page brute sans styles ou Carte 3D noire/vide** | Proxy d'entreprise ou mode hors-ligne bloquant `cdn.tailwindcss.com` ou `cdnjs.cloudflare.com`. | Ouvrir `F12 → Network` et repérer les requêtes en échec (403/timeout). Autoriser les domaines CDN ou ouvrir depuis un réseau non filtré. | Prévoir si besoin un miroir interne local des assets (Tailwind compilé + Three.js local). |
| **3** | **Icône carrée vide dans une fiche ou bouton** | Nom de classe Font Awesome Pro ou inexistant en version `6.4.0` free (ex. `fa-building-hospital` ou `fa-flag-switzerland`). | Remplacer par une icône Font Awesome 6.4.0 free validée (`fa-hospital`, `fa-house-medical`, `fa-square-plus`, `fa-heart-pulse`, `fa-wheelchair`). | Tester visuellement chaque carte après tout ajout d'icône. |
| **4** | **Zone de résultat vide ou `NaN` dans le simulateur ETP ou SERAFIN-PH** | Champ numérique vidé ou saisie non numérique ; appel initial omis après rendu du sous-onglet. | Saisir des nombres valides (`2.0`, `35`, `3`). Vérifier que `renderMainContent()` appelle bien `updateSerafinSim()` sur `3e_flash` et `calculateEtpCost()` sur `4b_simulateurs`. | Garder les valeurs par défaut de secours (`|| 2.0`, `|| 35`, `|| 3`) dans `calculateEtpCost()`. |
| **5** | **Carte 3D décalée ou clics qui ne sélectionnent pas le bon nœud** | Redimensionnement du viewport ou DPR mobile modifié après `initThreeJsScene()`. | Rechanger d'onglet puis revenir sur **Carte 3D** pour réinitialiser la caméra et le canvas aux dimensions courantes (`rect.width` / `rect.height`). | Toujours utiliser `rect.width`/`rect.height` dans le raycaster (déjà corrigé en v2.0). |
| **6** | **Contraste insuffisant ou écran noir/jaune inattendu** | Mode **Contraste AAA** activé par erreur (classe `.high-contrast` sur `<html>`/`<body>`) ou préférence système réduisant la transparence. | Cliquer sur **Contraste AAA** pour revenir au rendu Liquid Glass standard, puis basculer entre **Givre Céleste** et **Obsidienne Polaire**. | Informer les utilisateurs que les 3 modes (Sombre, Clair, AAA) sont indépendants. |
| **7** | **Zoom intempestif iOS ou perte de focus pendant la recherche** | Police d'un `<input>` inférieure à `16px` ou re-rendu complet du DOM sans restauration du curseur. | Vérifier que `input, textarea, select { font-size: 16px !important; }` est actif et que `renderMainContent()` restaure bien `selectionStart`/`selectionEnd`. | Ne jamais ajouter `user-scalable=no` ni `maximum-scale=1` dans le `<meta viewport>`. |
| **8** | **Ancienne version toujours affichée après un `git push`** | Cache navigateur local ou latence CDN GitHub Pages (1–2 min). | Vérifier le statut vert dans GitHub → **Actions**, puis effectuer un rechargement forcé (`Ctrl+Shift+R` / `Cmd+Shift+R`) ou tester en navigation privée. | Communiquer la fin de déploiement après vérification HTTP directe sur l'URL live. |

---

## 7. Checklist de passation post-départ

À valider contradictoirement lors du transfert de responsabilité :

- [ ] **Accès GitHub** : transfert ou ajout d'un administrateur/mainteneur sur `https://github.com/guilitkaludevi-creator/IAE-HUB` et vérification de GitHub Pages actif sur `main / (root)`.
- [ ] **Validation technique locale** : exécution réussie de la vérification `node vm.Script` sur `index.html` et inspection console sans erreur ni débordement horizontal (`1440×900` et `390×844`).
- [ ] **Vérification des fonctionnalités métier** :
  - [ ] Barre Bento KPI (4 cartes cliquables, valeurs `7`, `46,2 M€`, `1 820 h/an`, `4+`).
  - [ ] Double thème persistant (`pilotesante_theme`) + mode Contraste AAA.
  - [ ] Générateur CNR + copie presse-papiers.
  - [ ] Simulateur SERAFIN-PH 2027–2035 (`3E`) & Simulateur ETP/Vacataires (`4B`).
  - [ ] Audit planning MAS 365j (`runPlanningAudit`).
  - [ ] Carte 3D interactive (souris & tactile).
  - [ ] Ajout / persistance d'un membre dans l'annuaire Promo MES (`pilotesante_promo`).
- [ ] **Conformité RGPD** : vérification qu'aucune donnée nominative sensible ni clé secrète réelle n'est commitée dans le dépôt ; bannière RGPD opérationnelle (`pilotesante_gdpr`).
- [ ] **Projet Firebase documenté (`pilotesante-mes`)** : confirmation qu'aucune facturation ni règle Firestore critique n'est active pour ce dépôt statique ; décision formelle si un raccordement Cloud futur est souhaité.
- [ ] **Documentation synchronisée** : présence et identité exacte de :
  - `IAE-HUB/DOC_TECHNIQUE_SAV_PASSATION.md`
  - `Documentation_Technique_SAV_Passation/08_DOC_SAV_PASSATION_PiloteSante_IAE_HUB.md`
- [ ] **Contact d'escalade archivé** : Guilit KALUSEVI — `guilitkaludevi@gmail.com` — <https://www.linkedin.com/in/guilit-kalusevi/>.
