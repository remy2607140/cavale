# Essai tapis

Page qui lit la vitesse d'un tapis ProForm / NordicTrack en Bluetooth, depuis un navigateur compatible (Bluefy sur iPad).
Lecture seule : aucune commande de départ, d'arrêt, de vitesse ni de pente.

Protocole d'après [QZ (qdomyos-zwift)](https://github.com/cagnulein/qdomyos-zwift). Licence GPL-3.0-or-later.

## Grand Air pour iPad

Dans `grand-air/` : l'application complète, à ouvrir dans Bluefy. Elle lit le tapis, règle sa pente (0 à 10 %) et, seulement après un appui, le lance à 2 km/h, l'arrête ou va vers la vitesse conseillée. Ces commandes passent par le Bluetooth : elles ne remplacent ni le bouton Stop du tapis, ni la clé de sécurité. Les séances et les vidéos restent sur l'appareil.

## Essai de la pente

Dans `pente/` : page d'essai qui ne règle que la pente, de 0 à 3 %. Elle ne contient aucun ordre de départ, d'arrêt ou de vitesse.

## Essai marche et arrêt

Dans `marche/` : page d'essai qui démarre la bande à 2 km/h, va jusqu'à 4 km/h et l'arrête. À utiliser sans personne sur la bande, à côté du bouton Stop.
