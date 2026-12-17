# Dernière !

Jeu de cartes de défausse multijoueur en ligne, à jouer entre amis en se partageant un lien.
2 à 8 joueurs, sur téléphone ou ordinateur, avec des robots pour compléter la table.

## Jouer

1. Ouvrir le site, entrer son prénom → **Créer une partie**.
2. Envoyer le lien affiché (bouton Copier / Partager).
3. Les amis ouvrent le lien, entrent leur prénom → **Rejoindre**. L'hôte lance la partie.

## Règles

- Chacun reçoit 7 cartes. Pose une carte de la **même couleur** ou du **même symbole** que celle du dessus,
  sinon pioche une carte (jouable tout de suite si elle convient).
- **⊘** le suivant passe · **⇄** changement de sens · **+2** le suivant pioche 2 et passe ·
  **★ Joker** choix de la couleur · **+4** Joker, le suivant pioche 4 et passe.
- Avec 2 cartes ou moins, appuie sur **« Dernière ! »**. Si tu oublies, un autre peut faire **« Contre ! »** :
  tu pioches 2 cartes.
- Le premier qui vide sa main gagne la manche et marque les points des cartes restantes
  (chiffres = valeur, actions = 20, jokers = 50).

## Options (cochées par l'hôte dans le salon)

- **✂️ Coupe** : si quelqu'un pose une carte et que tu as exactement la même (même couleur, même symbole),
  tu peux la poser tout de suite, même hors de ton tour. Le jeu repart après toi.
- **💀 Mode Carnage** : le mode sans pitié. Cartes +6 et +10, 🎯 Roulette (le suivant pioche jusqu'à tomber
  sur la couleur choisie), 🌪 Tornade (tout le monde passe, tu rejoues), 🔥 Purge (défausse toutes tes cartes
  de cette couleur). Le 7 échange ta main avec qui tu veux, le 0 fait tourner toutes les mains.
  Les cartes + se cumulent toujours. À 25 cartes en main : éliminé.
- **🖕 Animations trash** : un +2 / +4 déclenche une animation bien violente (doigt d'honneur, explosion,
  écran qui tremble, phrase de chambrage). Le téléphone de la victime vibre.
- **🃏 Multi-cartes** : à ton tour, pose d'un coup toutes tes cartes de même symbole (ex. trois 4) :
  touche la première, ajoute les autres, puis « Poser ». Plusieurs +2 s'additionnent, plusieurs ⊘ font
  sauter plusieurs joueurs, deux ⇄ s'annulent.
- **Cumul des +2** : face à un +2 / +4, renvoie un +2 / +4 et le total passe au joueur d'après ;
  celui qui ne peut pas pioche tout. Avec la Coupe, on peut aussi couper un +2 avec le même +2.

## Smileys

Bouton 😀 (et palette dans le salon) : Content 😄🥳😍👍😎, Triste 😢😭😩💀🙏, Provoc 😜😏🤡😈🐢🥱.
Le smiley s'envole au-dessus du joueur, chez tout le monde. Les robots réagissent aussi.

## Sons

Effets sonores générés par le navigateur (aucun fichier) : carte posée, pioche, à toi de jouer, « Dernière ! »,
coupe, +2/+4 (avec un « Ouuuuuh ! » de foule quand quelqu'un ramasse), Tornade, Purge, Roulette, échange, élimination (suivie d'un éclat de rire), victoire, défaite, smileys.
Bouton 🔊 / 🔇 en haut de l'écran (le choix est mémorisé).

## Hébergement (GitHub Pages)

Settings → Pages → *Deploy from a branch* → `main` / `/ (root)` → Save.
Le jeu sera à l'adresse `https://githubloic.github.io/derniere/`.

## Fonctionnement

Bouton **👀 Regarder une partie de robots** sur l'accueil : simulation où des robots jouent entre eux,
toutes les mains visibles (pause, vitesse, nombre de robots).

Un seul fichier `index.html`, sans build. Les navigateurs se connectent directement entre eux
(WebRTC via [PeerJS](https://peerjs.com)). L'appareil qui crée la partie fait office de table :
il doit garder la page ouverte. Un joueur qui recharge sa page retrouve sa main ; un joueur
déconnecté joue en automatique.
