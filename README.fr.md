<p align="center">
  <img src="tray.png" width="96" alt="Icône Tar V">
</p>

<h1 align="center">Tar V</h1>

<p align="center">
  <strong>Lanceur local Windows rapide, sobre et personnalisable</strong><br>
  <sub>Centralisez applications, jeux, fichiers, dossiers et raccourcis · 100 % local · Sandbox &amp; CSP stricte</sub>
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <strong>Français</strong>
</p>

<p align="center">
  <a href="#aperçu">Aperçu</a>
  &nbsp;·&nbsp;
  <a href="#fonctionnalités">Fonctionnalités</a>
  &nbsp;·&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#sécurité">Sécurité</a>
  &nbsp;·&nbsp;
  <a href="#développement">Développement</a>
  &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.1-61269C?style=flat-square" alt="Version 2.0.1">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 et 11">
  <img src="https://img.shields.io/badge/framework-Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="Licence MIT"></a>
</p>

---

## Présentation

Tar V est un panneau de lancement local conçu pour Windows. Il rassemble applications, jeux Steam, fichiers, dossiers, URL et raccourcis dans une interface invocable à tout moment par raccourci clavier global, sans compte ni service cloud.

Toute la configuration et le cache d'icônes restent stockés sur la machine locale.

---

## Aperçu

### Panneau de lancement

<p align="center">
  <img src="docs/screenshots/panel.png" width="760" alt="Panneau de lancement Tar V">
  <br>
  <sub>Groupes, recherche instantanée, icônes natives Windows et lancement rapide</sub>
</p>

### Centre de paramètres

<table>
  <tr>
    <td align="center"><strong>Mode sombre</strong></td>
    <td align="center"><strong>Mode clair</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/settings.png" alt="Centre de paramètres Tar V sombre"></td>
    <td><img src="docs/screenshots/settings-light.png" alt="Centre de paramètres Tar V clair"></td>
  </tr>
</table>

> [!NOTE]
> Les captures utilisent une configuration de test et des outils Windows intégrés, sans aucun fichier personnel ni chemin local.

---

## Fonctionnalités

- **Accès & lancement rapides** : raccourci global configurable, simple/double clic, lancement normal ou élevé (UAC ponctuel), masquage auto après lancement / perte de focus / `Échap`, affichage centré ou près du curseur.
- **Gestion des éléments & groupes** : applications, jeux, fichiers, dossiers, URL, `.lnk` et `.url` ; glisser-déposer, import par dossier, réorganisation par insertion ou échange, menu contextuel complet.
- **Recherche & actions par lot** : filtrage instantané, déplacement/édition groupés, tri alphabétique, suppression des doublons, détection des cibles manquantes et nettoyage des groupes vides.
- **Personnalisation & navigation** : thèmes sombre, clair et système ; couleurs, transparence, arrondis, colonnes, tailles de police et mode icônes seules ; changement de groupe par clic, survol, molette ou touches `1`–`9`.
- **Sauvegarde & restauration** : export/import JSON avec validation stricte de schéma et résumé explicite des options sensibles (démarrage auto, raccourci global, éléments élevés).

---

## Centre de paramètres

| Section | Contrôles |
| :--- | :--- |
| **Général** | Langue, démarrage avec Windows, barre de recherche |
| **Apparence** | Thème, synchronisation du centre de paramètres, couleurs, opacité, arrondis, colonnes, libellés et polices |
| **Préférences** | Simple/double clic, comportement du glisser, masquage automatique |
| **Affichage** | Raccourci global, touche `Échap`, positionnement de la fenêtre |
| **Onglets** | Changement au survol, à la molette ou via `1`–`9` |
| **Outils Windows** | Accès rapide aux utilitaires intégrés de Windows |
| **Maintenance** | Réparation d'icônes, tri, doublons, chemins invalides et groupes vides |
| **Sauvegarde** | Export et import vérifié de la configuration |

---

## Installation

1. Téléchargez `Tar V Setup 2.0.1.exe` depuis [Releases](../../releases).
2. Exécutez l'installeur NSIS et choisissez le dossier d'installation ainsi que les raccourcis souhaités.
3. Lancez Tar V et configurez votre raccourci global dans les paramètres.

La mise à niveau depuis 2.0.0 ou 1.x préserve les groupes, éléments et réglages existants (exportez une sauvegarde JSON préalable par précaution).

<details>
<summary><strong>Notes de version 2.0.1 &amp; 2.0.0</strong></summary>

- **2.0.1** : fiabilisation de la persistance lors des imports, conservation et ré-évaluation des raccourcis sources, icône de dossier Windows cohérente, résolution améliorée pour `.exe`/`.lnk`/`.url`/Squirrel.Windows (Discord, etc.), cache d'icônes isolé par source complète, sauvegarde transactionnelle des paramètres et erreurs structurées sans flux CLIXML brut.
- **2.0.0** : résolution d'icônes et protocoles Steam repensée, nouveau Centre de paramètres à navigation horizontale avec aperçu instantané, séparation des gros payloads d'icônes de la config principale, caches LRU bornés, durcissement sandbox/CSP/IPC et audit de publication.

</details>

---

## Sécurité

| Frontière | Protection |
| :--- | :--- |
| **Arguments de lancement** | Analyse en tableau et création de processus sans shell ; échappement dédié pour batch rejetant `%VAR%` et `!VAR!` |
| **Élévation** | Autorisation via UAC Windows avec séparation stricte entre cible et arguments |
| **PowerShell** | Invocation via `EncodedCommand` UTF-16LE et arguments passés littéralement |
| **Isolation Renderer** | `sandbox` et `contextIsolation` actifs, `nodeIntegration` désactivé, blocage des navigations externes et pop-ups |
| **CSP** | Interdiction des scripts distants/inline, événements inline et plugins ; polices embarquées localement |
| **Import de configuration** | Liste blanche de champs/types/tailles, rejet des groupes orphelins ou IDs dupliqués, confirmation des changements sensibles |
| **IPC & fichiers** | Vérification de la fenêtre et du frame source, relecture de la cible côté main process, normalisation stricte des chemins |
| **Audit de release** | Scan des artefacts pour détecter chemins locaux, motifs d'identifiants ou traces personnelles |

> [!CAUTION]
> Ne publiez pas de détails exploitables dans une issue publique. Ouvrez d'abord une issue neutre pour demander un canal privé.

---

## Développement

Prérequis : Windows 10/11 (x64), Node.js 20+ et npm.

```powershell
git clone https://github.com/StarsofDeduce/Tar-V.git
cd Tar-V
npm install
npm start
```

```powershell
npm test               # Tests fonctionnels et sécurité Node.js
npm run test:renderer  # Tests de régression Electron (sandbox & CSP)
npm run dist           # Packaging NSIS + version décompressée
npm run audit:release  # Audit de désensibilisation du package
```

<details>
<summary><strong>Structure du projet</strong></summary>

```text
Tar-V/
├── main.js                  # Processus principal Electron, icône et IPC
├── preload.js               # Pont API Renderer restreint
├── lib/                     # Arguments, schéma, cache LRU, sécurité, raccourcis
├── renderer/                # Panneau, Centre de paramètres, styles et polices locales
├── scripts/                 # Outils d'audit de release
├── test/                    # Tests fonctionnels, sécurité et régression UI
├── docs/screenshots/        # Captures README
└── LICENSE                  # Licence MIT
```

</details>

---

## FAQ

<details>
<summary><strong>Pourquoi certains jeux affichent-ils une icône générique ?</strong></summary>

Les raccourcis de jeu peuvent n'être que des liens protocolaires (`steam://`) sans image directe. Tar V lit d'abord l'icône locale déclarée puis bascule sur une icône protocolaire si la ressource a été déplacée. Utilisez **Paramètres → Maintenance → Réparation d'icônes** après une mise à jour.

</details>

<details>
<summary><strong>Puis-je synchroniser plusieurs ordinateurs ?</strong></summary>

Il n'y a pas de synchronisation cloud. Exportez votre JSON depuis « Sauvegarde et restauration » puis importez-le sur l'autre machine.

</details>

<details>
<summary><strong>macOS ou Linux sont-ils pris en charge ?</strong></summary>

Non : l'extraction d'icônes, les raccourcis `.lnk`, le lancement global et l'installeur ciblent exclusivement Windows.

</details>

---

## Licence

Distribué sous licence [MIT](./LICENSE).

<p align="center">
  <sub>Made with care by <a href="https://github.com/StarsofDeduce">StarsofDeduce</a></sub>
</p>
