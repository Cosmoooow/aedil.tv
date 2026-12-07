# hamelaytv

Fork de [Free My TV](https://github.com/simbasjungles/free-my-tv) (licence MIT, conservée dans `LICENSE`) pour la TV
du salon : l'écran d'accueil de Free My TV, avec l'agenda et les rappels de Hamelay.

## Ce qui change par rapport à Free My TV

- **Nom :** tout ce qui s'affiche dit « Hamelay » (nom de l'appli, bannière, icône, textes, réglages). Le code interne
  garde les noms de Free My TV (`io.freemytv`, `HomeView`…) pour que les mises à jour se fusionnent facilement :
  `Ui.brand` remplace « Free My TV » par `Ui.NAME` au chargement des traductions.

- **Haut de l'écran › Hamelay** (réglage par défaut du fork) : la météo et une carte « Aujourd'hui » côte à côte, dans le
  verre de Free My TV ; seul un point ambre devant le titre signale Hamelay. Les recommandations restent disponibles en
  choisissant « Picks » dans *Home Settings › Top of the screen*.
- Les données viennent de l'API appareils de Hamelay, en lecture seule : voir [API-APPAREILS.md](API-APPAREILS.md). Sans
  serveur configuré, la carte affiche un exemple (marqué « exemple »).

Le code Hamelay est dans des fichiers à part (`Hamelay.java`) et quelques points d'accroche dans `HomeView.java`, pour
récupérer facilement les nouvelles versions de Free My TV :

```bash
git remote add upstream https://github.com/simbasjungles/free-my-tv.git   # une fois
git fetch upstream && git merge upstream/main
```

## Installer sur la TV

1. Télécharger `hamelay-tv-apk` depuis l'onglet *Actions* de GitHub (artefact de la dernière compilation, qui contient
   `hamelay-tv.apk`), ou compiler avec `./build.sh` (JDK 17, Android SDK build-tools 34 et platform android-34), qui
   produit `FreeMyTV.apk`.
2. Passer d'abord Free My TV en mode *Original* sur la TV, puis désinstaller la version officielle : Android refuse une
   mise à jour signée par une autre clé. Les réglages de Free My TV sont perdus.
3. `adb connect <IP>:5555`, puis `adb install -r hamelay-tv.apk`.
4. Sur TCL : `adb shell "appops set io.freemytv AUTO_START allow || appops set io.freemytv APP_AUTO_START allow"`
   après chaque installation.
5. Sur la TV : ouvrir l'appli *Hamelay* › *Home Screen* › *Hamelay*.

Le fork ne se met pas à jour tout seul (la mise à jour automatique ne vise que les versions officielles).

## Anciens noms (atel, puis aedil)

L'appli s'est appelée atel, puis aedil (renommée Hamelay le 7 décembre 2026). Une TV déjà installée passe à la nouvelle
version par-dessus, sans rien refaire : le paquet reste `io.freemytv` et la clé de signature la même. Elle garde son
jeton (envoyé sous `aedil_token` ou `atel_token`), l'agenda déjà lu et les rappels déjà montrés. `build.sh` lit encore
`aedil_server` dans un ancien `config.properties`, et la CI les secrets et la variable `AEDILTV_*` ou `ATELTV_*` tant
que les `HAMELAYTV_*` n'existent pas.

## Logo

L'icône et la bannière de la TV (`app/res/drawable-nodpi/icon.png` et `banner.png`) viennent du logo de Hamelay
(`hamelay/logo.svg`, copie de `public/logo.svg` du dépôt du serveur, 7 décembre 2026) : le H aux mâchoires de clé et le
mot en Outfit Bold. Ne pas relancer `tools/make_art.py` pour elles : ce script redessine l'art de Free My TV.
