# Mon compte Pixel sur iPhone avec AltStore

C'est une vraie appli iPhone, installée avec **AltStore Classic**, le
store alternatif gratuit. Tu te connectes avec ton **compte Pixel**
(ton pseudo **@…** et ton mot de passe de Pixel Services) et tu
retrouves tout ce qui est synchronisé depuis ton téléphone :

- ta **galerie** sauvegardée, ton **calendrier**, tes **contacts**,
  tes **notes**, l'historique de tes **messages** et tes
  **favoris du Store** (en lecture) ;
- tes **documents**, **tableurs** et **présentations**, que tu peux
  **modifier dans l'appli** : ça se resynchronise sur ton téléphone.

Ton mot de passe reste dans l'appli, il n'est envoyé nulle part :
tes données sont déchiffrées sur ton iPhone.

**Important :** si ton compte Pixel est en mode **100 % local** sur
ton téléphone, il n'existe pas sur le serveur, donc l'appli iPhone
ne peut pas le voir. Active la **synchronisation** dans
Pixel Services sur ton téléphone pour le retrouver ici. Et sans
compte, tout continue de marcher sur ton téléphone comme avant.

## Ce qu'il te faut

- Ton iPhone et un câble pour le brancher au PC.
- Un **PC Windows** (ou un Mac) sur le même Wi-Fi que l'iPhone.
- Ton **Apple ID** (celui de l'iPhone). C'est gratuit, pas besoin du
  compte développeur payant.
- Le fichier **PixelCompte.ipa** (Muse te le fournira une fois
  compilé sur le Mac cloud gratuit ; aucun IPA n'existe tant que
  cette compilation n'a pas tourné).

## Étape 1 — Préparer le PC (une seule fois)

Si tu as déjà installé AltStore pour Pixel Messages, saute
directement à l'étape 3.

1. Installe **iTunes** et **iCloud** depuis le site d'Apple
   (apple.com), **pas** depuis le Microsoft Store : AltStore ne sait
   pas utiliser les versions du Microsoft Store. Si tu les as déjà
   depuis le Microsoft Store, désinstalle-les d'abord.
2. Va sur **altstore.io**, télécharge **AltServer pour Windows**,
   décompresse et lance `Setup.exe`.
3. Lance AltServer **en tant qu'administrateur** (clic droit →
   Exécuter en tant qu'administrateur). Il se met dans la barre des
   tâches, près de l'horloge (petite flèche). Si Windows demande
   pour le pare-feu, autorise les réseaux privés.

## Étape 2 — Installer AltStore sur l'iPhone (une seule fois)

1. Branche l'iPhone au PC avec le câble, déverrouille-le, touche
   **Faire confiance** si l'iPhone le demande.
2. Ouvre **iTunes** sur le PC, clique sur l'icône de ton iPhone,
   coche **Synchroniser avec cet iPhone via Wi-Fi**, puis
   **Appliquer**. C'est ce qui permettra de renouveler l'appli sans
   câble ensuite.
3. Clique sur l'icône **AltServer** près de l'horloge →
   **Install AltStore** → ton iPhone.
4. Entre ton **Apple ID et son mot de passe**. Ils servent
   uniquement à créer ton certificat gratuit chez Apple. Ne les
   donne à personne d'autre, et Muse ne te les demandera jamais.
5. Sur l'iPhone : **Réglages → Général → VPN et gestion de
   l'appareil**, touche ton Apple ID, puis **Faire confiance**.
6. Si l'iPhone est sous iOS 16 ou plus : **Réglages →
   Confidentialité et sécurité → Mode développeur**, active-le,
   l'iPhone redémarre, confirme après le redémarrage. (L'option
   n'apparaît qu'après l'installation de la première appli
   AltStore.)
7. Laisse **Actualisation en arrière-plan** activée pour AltStore
   (**Réglages → Général → Actualisation en arrière-plan**) pour
   qu'il renouvelle tes applis tout seul.

## Étape 3 — Installer Mon compte Pixel

1. Mets le fichier **PixelCompte.ipa** sur ton iPhone ou ton PC
   (par exemple via Fichiers/iCloud Drive, ou en te l'envoyant).
2. Ouvre **AltStore** sur l'iPhone, onglet **Mes applis**, touche
   le **+** en haut, choisis **PixelCompte.ipa**.
   L'iPhone et le PC doivent être sur le même Wi-Fi, PC allumé avec
   AltServer lancé.
3. Ouvre **Mon compte Pixel** depuis ton écran d'accueil.
   Connecte-toi avec ton pseudo **@…** et le mot de passe de ton
   compte Pixel. Ensuite, touche les onglets : Galerie, Calendrier,
   Contacts, Notes, Messages, Documents, Tableur, Présentations,
   Favoris Store.

## La limite du compte gratuit (à connaître)

Apple limite les applis signées avec un Apple ID gratuit :

- **7 jours** : chaque appli expire après 7 jours si elle n'est pas
  renouvelée. AltStore la renouvelle tout seul quand ton iPhone
  est sur le même Wi-Fi que le PC allumé avec AltServer. Pense à
  laisser le PC allumé de temps en temps, ou renouvelle à la main
  dans AltStore → Mes applis → **Tout renouveler**.
  Si l'appli a expiré, ne la supprime pas : renouvelle-la.
  Supprimer l'appli n'efface pas tes données synchronisées (elles
  sont sur ton compte Pixel), tu devras juste te reconnecter.
- **3 applis maximum** en même temps, et AltStore compte comme une
  des trois. Donc AltStore + Mon compte Pixel + 1 autre (par
  exemple Pixel Messages), pas plus.

## Alternative : SideStore

**SideStore** fait la même chose sans PC après l'installation, mais
l'installation de départ est plus compliquée (fichier d'appairage,
VPN local WireGuard à laisser actif). Les limites 7 jours / 3
applis sont les mêmes. AltStore reste le plus simple avec ton PC
Windows.

## Pourquoi pas l'App Store ou AltStore PAL ?

- **App Store / TestFlight** : il faut un compte développeur Apple
  payant (99 $/an) et la validation d'Apple. On n'en a pas.
- **AltStore PAL** : c'est la boutique alternative européenne qui
  s'installe sans PC et sans expiration, mais publier une appli
  dedans exige aussi le compte développeur payant et la
  notarisation Apple. Sans ce compte, impossible d'y mettre
  Mon compte Pixel.

Donc : AltStore Classic + ton Apple ID gratuit, c'est la voie
gratuite. En attendant, le site marche aussi dans Safari :
https://is.gd/pixel_compte

## Limites de l'appli

- Galerie, calendrier, contacts, notes, messages et favoris sont
  en **lecture seule** : pour les modifier, passe par les applis
  sur ton téléphone, puis ça se synchronise.
- Documents, tableur et présentations sont modifiables ici. Si tu
  modifies le même fichier sur le téléphone et ici en même temps,
  le dernier enregistré gagne (l'appli te prévient avant
  d'écraser).
- Pas de notification : les nouveautés arrivent quand tu ouvres
  l'appli.
- Ton mot de passe n'est pas enregistré : tu te reconnectes à
  chaque ouverture de l'appli.
