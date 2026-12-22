# Mon compte Pixel iOS (AltStore / SideStore)

Vraie appli iPhone installable via AltStore : coquille native iOS
minimale (Swift, WKWebView plein écran) autour du portail
`~/workspace/pixel-compte-site/`. Après connexion avec ton compte
Pixel (@ + mot de passe), tu retrouves tout ce qui est synchronisé :

- **Lecture seule** : galerie sauvegardée, calendrier, contacts,
  notes, historique des discussions Messages, favoris du Store.
- **Modifiables dans l'appli** : Documents, Tableur, Présentations,
  resynchronisés vers le téléphone (dernier enregistrement gagne,
  avec avertissement si la version serveur a changé entre-temps).

Le mot de passe ne quitte jamais l'appli et n'est jamais stocké :
connexion, déchiffrement et rechiffrement se font localement
(WebCrypto, compatibles avec `CryptoBox.java` de Pixel Services).
Un compte 100 % local sur le téléphone n'est pas sur le serveur,
donc pas accessible ici : active la synchronisation dans
Pixel Services pour le retrouver dans l'appli.

- Nom affiché : **Mon compte Pixel**
- Bundle ID : `com.alex.pixelcompte`
- iOS 15 minimum, portrait et paysage (pratique pour le tableur)
- Icône : logo Pixel Services d'Alex, en 1024×1024 sans transparence
- Aucune permission demandée (pas de caméra, micro, contacts,
  localisation ni notifications) ; backend de synchro en https,
  ATS standard sans exception.

## Pourquoi un schéma custom

Les fichiers web embarqués sont servis par `WKURLSchemeHandler` sous
`pixelcompte://localhost/…`. En `file://`, WKWebView n'offre pas un
contexte sécurisé fiable : `crypto.subtle` (WebCrypto, indispensable
au déchiffrement du compte) peut y être absent et `localStorage`
capricieux. Un schéma custom avec hôte `localhost` est traité comme
un contexte sécurisé par WebKit (même principe que
`capacitor://localhost`, vérifié en pratique dans un simulateur
iOS) : WebCrypto fonctionne, origine stable entre lancements. Le
schéma `https` ne peut pas être intercepté dans WKWebView, d'où le
schéma custom. Les liens externes (Pixel Services, Pixel Messages
en pied de page) s'ouvrent dans Safari, jamais dans l'appli.
Reste à valider sur un vrai iPhone : connexion au vrai compte,
chaque onglet, édition Documents/Tableur/Présentations puis
synchro retour sur le téléphone.

Fichiers web : copie de `pixel-compte-site/` (`index.html`,
`style.css`, `app.js`, `crypto.js`, `office.js`, `logo.png`).
Adaptations natives minimales : `viewport-fit=cover` et marges
`safe-area` (encoche / barre d'accueil), textes « navigateur »
remplacés par « appli ». `window.__PIXEL_NATIVE__ = true` est
injecté par le natif. Si le portail web évolue, recopier ses
fichiers dans `PixelCompte/Web/` avant de recompiler.

## Compilation (Mac cloud gratuit)

La machine de build d'Alex est sous Linux, sans Xcode : aucun IPA
ne peut être compilé/signé ici. `.github/workflows/build-ipa.yml`
compile sur un runner `macos-14` GitHub Actions gratuit, sans
signature (`CODE_SIGNING_ALLOWED=NO`), emballe le `.app` en
`PixelCompte.ipa` (dossier `Payload/`) et le publie en artifact
téléchargeable. La signature se fait ensuite chez Alex, par
AltStore/SideStore avec son Apple ID gratuit.

Pour lancer : pousser ce dossier dans un dépôt GitHub
`pixel-compte-ios`, onglet Actions → « Build IPA (non signé) » →
Run workflow, puis télécharger l'artifact `PixelCompte-ipa`.

## Installation chez Alex

Voir `README-ALTSTORE.md` (français simple, étapes exactes Windows).

## Source AltStore

`altstore-source.json` est prêt à héberger en https une fois l'IPA
en ligne ; les champs `A_REMPLACER` (URL IPA, taille, date, icône,
URL de la source) sont à compléter à ce moment-là.
