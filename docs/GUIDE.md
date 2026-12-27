# MineWatch 1.1

MineWatch surveille les appareils du réseau local sur un LILYGO T-Display S3 Long de 3,4 pouces. L'écran AXS15231B reçoit une image RGB565 de 180 × 640 pixels, tournée en logiciel. Le pilote tente de détecter le CST3530 puis l'ancien tactile AXS. La carte utilise son propre Wi-Fi 2,4 GHz. Une fois la configuration terminée, l'interface reste sur le LILYGO.

## Du premier démarrage au premier relevé

![Accueil de configuration](Bienvenue.png)

1. Au premier démarrage, attends « Wi-Fi de la maison ». Cet écran attend une action avant d’activer la radio. Si la carte se réinitialise déjà à ce stade, le lancement du Wi-Fi et la recherche des mineurs n’ont pas encore eu lieu.
2. Touche **Choisir mon Wi-Fi**. Le LILYGO écoute les réseaux 2,4 GHz pendant quelques secondes. Il affiche jusqu’à 48 résultats triés par signal, par pages de trois. Touche le nom de ta box. Le bouton de page permet de consulter la suite, **Relancer** actualise la liste et **Masqué** permet de saisir un autre nom.

![Liste de réseaux simulés](Reseaux.png)

3. Saisis la clé avec le clavier AZERTY. **Maj** reste actif jusqu’à la pression suivante. **123** affiche les chiffres et les premiers symboles, **2/2** les autres et **ABC** les lettres. **Eff.** retire un caractère. **Voir** rend la clé visible jusqu’à **Cacher** ou la fermeture du clavier. Le chiffre au-dessus de la saisie indique sa longueur. La clé attendue comprend 8 à 63 octets ou 64 chiffres hexadécimaux. Un réseau ouvert accepte une clé vide. Préfère un réseau domestique protégé.
4. Appuie sur **Connecter**. Le LILYGO attend jusqu’à 22 secondes pour obtenir une connexion avec une adresse IP. Après environ trois secondes de connexion sur un réseau privé compatible, il mémorise les nouveaux identifiants, puis lance la découverte. En cas d’échec de connexion, choisis à nouveau ton réseau et vérifie la clé. L’ancien réseau reste disponible si la connexion à la nouvelle box a échoué.
5. Pour changer le réseau en cours de surveillance, touche **Menu**, **Changer de Wi-Fi** et confirme. Tu peux aussi maintenir **BOOT** trois secondes, puis relâcher. La surveillance reprend après la nouvelle connexion. Lors d’une perte de réseau, la carte tente une reconnexion puis renouvelle l’essai toutes les 25 secondes.

![Clavier avec clé fictive masquée](Clavier.png)

### Option téléphone

Depuis l’accueil Wi-Fi, touche **Téléphone** ou appuie brièvement sur **BOOT**. La carte crée son point d’accès uniquement sur demande. Scanne le QR code ou rejoins le Wi-Fi temporaire MineWatch avec la clé affichée. Accepte de rester sur ce réseau sans Internet et ouvre http://192.168.4.1. La page est locale. Choisis la box, saisis la clé et valide. L’option peut servir pour les caractères absents du clavier tactile, sous réserve de compatibilité de la box et du pilote. Le point d’accès se coupe après envoi, après cinq minutes ou par **Retour**. La disparition du réseau temporaire est normale. Un échec renvoie à la sélection du réseau.

### Si la carte redémarre

La version 1.0 demandait un redémarrage après cinq secondes en cas d’échec du point d’accès. La version 1.1 affiche une erreur et attend. Le logiciel n’appelle plus ESP.restart(). Un redémarrage de la carte peut toujours provenir d’un autre défaut.

Le LILYGO consigne l’étape de démarrage avant l’activation du Wi-Fi, la recherche des réseaux, le portail, la connexion et la recherche des mineurs. Il efface ce repère après 30 secondes de surveillance continue. En cas de redémarrage prématuré, il affiche **Démarrage interrompu** et attend ton choix. Une coupure volontaire pendant cette période produit le même effet. Le texte après la barre oblique indique la dernière étape enregistrée. Il indique quand l’interruption est survenue, sans en établir la cause.

| Motif | Vérification |
|---|---|
| BROWNOUT | L’ESP32-S3 a détecté une baisse de tension. Essaie un câble de données court sur un port USB direct. |
| POWERON | Mise sous tension. C’est normal après branchement. Ce motif seul ne permet pas de diagnostiquer une coupure. |
| PANIC | Le système a signalé un plantage. Note l’étape et les messages USB disponibles. |
| WDT | Le système a signalé un dépassement du délai de surveillance. Note l’étape et le journal disponible. |
| SW ou EXT | Réinitialisation logicielle ou externe rapportée par la puce. |

Pour lire les messages disponibles, ouvre l’installateur dans Chrome ou Edge, déplie **Si le LILYGO redémarre encore**, clique sur **Lire le diagnostic USB** et choisis le port. Garde la carte en fonctionnement normal. Cette lecture dure jusqu’à 12 secondes et ne lance aucune écriture. Si le port disparaît, l’historique complet peut manquer. Une photo du message affiché sur la carte peut suffire. Garde le mot de passe, le QR code et la sauvegarde privés.

En mode de reprise, essaie **Wi-Fi enregistré** ou choisis un réseau. Pendant l’activation de la radio, la carte prévient puis éteint brièvement son rétroéclairage. Elle demande une puissance d’émission maximale de 8,5 dBm pour cette session, au lieu de 13 dBm en démarrage normal. La portée peut diminuer. Le rétroéclairage est commandé en continu, sans modulation PWM. Le réglage **Niveau** agit sur les couleurs de l’image. La protection de sous-tension reste active.

## Lire les écrans

Ces vues sont produites par le moteur graphique du firmware avec des valeurs de démonstration. La carte ne génère aucune fausse mesure.

![Liste des mineurs et mesures](Accueil.png)

![Alertes et interruption de communication](Alertes.png)

Le nombre en haut à gauche indique combien de mineurs sur l'ensemble des pages communiquent un débit positif sans alerte. Le chiffre bleu additionne les watts disponibles de toutes les pages. Une étoile signale qu'au moins un appareil n'a pas fourni de puissance récente. Les valeurs sont celles des API. Elles peuvent exclure l'alimentation, la carte mère ou les autres composants d'un rig. Le programme n'extrapole pas les watts à partir du débit. Il ne cumule pas les débits de machines qui peuvent utiliser des algorithmes différents.

![Fiche d'un mineur](Detail.png)

Touche la ligne pour voir l'IP, le modèle ou l'algorithme, le protocole, l'âge de la mesure et les parts acceptées ou refusées lorsqu'elles existent. La courbe représente au maximum 32 mesures reçues, dans l'ordre, avec le zéro en bas. Le temps entre deux points peut varier. Après une coupure, la courbe reste historique et passe au gris. Le signe ~ indique une moyenne de remplacement.

| État | Signification |
|---|---|
| Actif | Débit supérieur à zéro, aucun des critères d'alerte disponibles n'est présent. Cela ne confirme ni le paiement ni le bon fonctionnement de chaque puce. |
| Attente | Appareil mémorisé en attente de confirmation ou requête manquée. |
| Absent | Trois échecs consécutifs de consultation ou mesure périmée après environ 75 s. Une perte de l'API peut donner le même résultat qu'une panne. |
| Débit nul | La valeur reçue est égale à zéro, ce qui peut arriver au démarrage. |
| Faible | Débit inférieur à 70 % du débit attendu fourni par l'API. |
| Chaud | Une mesure atteint le seuil visuel choisi. Certaines puces très différentes remontent des capteurs différents. |
| Pause | Pause ou arrêt signalé par le logiciel. |
| Défaut | Par exemple, protection thermique AxeOS, défaut matériel publié ou GPU désactivé. |
| Mesure ? | Une source reconnue répond sans donner de débit exploitable. |

![Écran de réglages](Reglages.png)

Le menu permet de régler l’intensité de l’image, de retourner l'écran, de choisir les pages automatiques ou manuelles, de relancer la configuration Wi-Fi et d'oublier les absents. L'alerte de température est initialisée à 80 °C. Chaque pression fait défiler les seuils de 60 à 95 °C par pas de 5, puis la désactivation. Il s'agit d'un réglage d'affichage commun aux appareils. Adapte-le aux spécifications de tes machines. Laisse actives leurs propres protections thermiques. MineWatch n'envoie aucune commande de réglage, de redémarrage ou de coupure.

## Compatibilité

La recherche fonctionne sur le réseau local. MineWatch ne se connecte pas au compte HiveOS en ligne. Un rig HiveOS nécessite une interface locale compatible accessible, ou le relais décrit plus loin.

| Famille | Source consultée automatiquement | Conditions et limites |
|---|---|---|
| Bitaxe, NerdAxe Gamma, NerdQAxe et dérivés | HTTP 80, GET /api/system/info | AxeOS ou format compatible. Le débit est lu en GH/s. Puissance, température maximale des capteurs ASIC reconnus, ventilateur et parts si fournis. |
| Bitmain Antminer et compatibles CGMiner ou BMminer | TCP 4028, summary puis stats en JSON | L'accès en lecture doit être disponible. Les champs varient selon le modèle. Le nom peut rester CGMiner. Le courant, la température et les watts ne sont pas déduits d'une puissance nominale. |
| NMMiner | HTTP 80, GET /api/system/info ou annonces UDP 12345 | Réponses avec identity.hwModel et miner.hashRate ou anciens messages BoardType et HashRate avec unité. |
| NerdMiner V2 BitMaker | Annonce UDP 12345 avec l'extension fournie | Le micrologiciel standard consulté ne diffuse pas d'API de télémétrie locale compatible. Voir plus bas. NMMiner et NerdMiner V2 sont des firmwares différents. |
| T-Rex | HTTP 4067, GET /summary | Débit principal, température maximale et somme des watts si chaque GPU remonte sa puissance. |
| GMiner | HTTP 10050, GET /stat | Format devices, speed et speed_unit compatible. Débit principal uniquement. |
| XMRig | HTTP 18088 ou 8080, GET /2/summary | API locale accessible en lecture, selon la configuration. Les watts et la température sont souvent absents. |
| Autres rigs NVIDIA | Relais facultatif extras/rig.py | Sans API de minage reconnue, le relais peut afficher les températures et watts disponibles via nvidia-smi. Le débit reste inconnu. |

Les noms de marque n'identifient pas de façon certaine un protocole. Pour chaque IP, la première interface reconnue est retenue. Un firmware protégé par authentification, limité au PC lui-même, chiffré en HTTPS uniquement ou qui utilise un autre port n'est pas forcément détectable. La carte n'essaie jamais de mot de passe. Ne publie pas les API sur Internet. Préfère un accès local en lecture restreint à la carte, ou le relais local pour un rig.

## Détection et vérification chez toi

1. Vérifie que le LILYGO, les mineurs Wi-Fi et les mineurs câblés se voient sur le même réseau local. Un réseau invité, l'isolation des clients, un VLAN ou un pare-feu peuvent bloquer les échanges.
2. Dans Menu, regarde l'IP du LILYGO. Par exemple, pour 192.168.1.40 avec un masque 255.255.255.0, les appareils du réseau domestique 192.168.1.x sont recherchés, hors adresse du LILYGO et passerelle.
3. La recherche active utilise la table ARP du Wi-Fi, en groupes de quatre adresses. Seuls les voisins trouvés sont interrogés sur les interfaces listées ci-dessus. La découverte active se limite au bloc /24 du LILYGO ou au sous-réseau réel s'il est plus petit. Seules les plages IPv4 privées 10.x.x.x, 172.16 à 172.31.x.x et 192.168.x.x sont acceptées. Un réseau plus large peut laisser certains appareils hors de la zone de recherche.
4. Suis le pourcentage du premier passage. La durée dépend du réseau. Les appareils connus sont interrogés environ toutes les 15 secondes et la recherche reprend toutes les 5 minutes. « Scan » relance la découverte dès la fin du passage en cours. Les appareils à diffusion UDP envoient leurs relevés selon leur propre fréquence.
5. Pour contrôler un Bitaxe, ouvre http://ADRESSE_DU_MINEUR/api/system/info en remplaçant le nom par son IPv4. Compare les champs hashRate, temp et power au LILYGO. Par exemple, 1200 GH/s correspondent à 1,20 TH/s. Un léger écart entre relevés est possible.
6. Pour essayer l'alerte sans toucher au mineur, si ta box le permet, bloque temporairement son accès depuis le LILYGO, puis rétablis-le. Surveille les états Attente, Absent et le retour des mesures. Une perte du Wi-Fi du LILYGO est affichée séparément.
7. Si la box réattribue des IP, une nouvelle recherche peut corriger l'association grâce à l'adresse MAC observée. La double identification reste possible, notamment en UDP. Une réservation DHCP simplifie le suivi. Utilise « Oublier les absents » après la découverte pour retirer une ancienne entrée.

La liste est limitée à 24 appareils. Le stockage des changements est différé d'environ 20 secondes pour limiter les écritures. Au redémarrage, la carte revalide les appareils mémorisés. Les mesures et courbes ne sont pas conservées. Les identifiants Wi-Fi sont enregistrés dans la mémoire NVS locale, sans chiffrement ajouté. Le portail de configuration se ferme après la saisie. Les messages réseau de télémétrie sont en clair et ne prouvent pas l'identité de l'émetteur. Utilise un réseau de confiance.

## Extension facultative pour NerdMiner V2

Cette étape concerne uniquement un NerdMiner V2 BitMaker qui ne publie pas de mesures. Elle exige de recompiler son firmware pour son propre modèle. Sauvegarde sa configuration et conserve une copie du projet d'origine. Sur une variante différente, vérifie d'abord que le compteur global totalKHashes existe et représente des milliers de hachages cumulés.

1. Copie extras/NerdMiner/MineWatchBeacon.h dans le dossier src du projet BitMaker-hub/NerdMiner_v2.
2. Dans src/NerdMinerV2.ino.cpp, ajoute la ligne suivante avec les autres inclusions.

        #include "MineWatchBeacon.h"

3. Dans la fonction loop() existante, ajoute cet appel juste après wifiManagerProcess(). Garde le reste de la fonction.

        mineWatchBeacon();

4. Compile le projet du NerdMiner pour sa carte exacte puis mets-le à jour avec son propre fichier. Après connexion, le module diffuse le débit moyen des dix dernières secondes environ. Le nom et le débit sont les seuls renseignements propres à l'appareil envoyés. Le portefeuille et le mot de passe ne sont pas inclus. Les annonces restent visibles par les autres appareils du même réseau.
5. Le module a été compilé isolément avec un compteur fictif. L'intégration à une révision particulière du NerdMiner et son impact sur le débit restent à vérifier.

## Relais facultatif sur un rig

Le relais Python 3.9 ou plus récent fonctionne sans bibliothèque à installer. Laisse-le tourner sur le PC du rig si son API n'est joignable que depuis ce PC. Il consulte uniquement les services locaux indiqués dans le tableau pour T-Rex, GMiner et XMRig. À défaut, il essaie nvidia-smi. Il n'ouvre aucun serveur et n'active aucune API.

Depuis le dossier MineWatch sous Windows, essaie d'abord cette commande sans diffusion.

    py -3 extras/rig.py --test

Si des mesures apparaissent, lance la commande suivante pour les annoncer toutes les dix secondes sur le réseau local. Arrêt par Ctrl+C.

    py -3 extras/rig.py --nom "Rig atelier"

Pour éviter la diffusion à tout le réseau, ajoute --ip suivi de l'adresse privée du LILYGO affichée dans Menu, par exemple --ip 192.168.1.40. Sous Linux, utilise python3 à la place de py -3. En présence de plusieurs cartes réseau, choisis l'envoi direct. Les valeurs NVIDIA concernent les GPU visibles par le pilote.

## Dépannage USB et recompilation

Le fichier Installer.html intègre le binaire et les bibliothèques d'installation. Il ne charge aucune ressource distante. Le contrôle automatique vérifie le processeur et les 16 Mo de flash. Vérifie visuellement le modèle exact avant de commencer. Une carte à démarrage sécurisé ou flash chiffrée sort du cadre de cette installation.

Si Web Serial est indisponible, utilise l'image fusionnée MineWatch-Long.bin seule, à l'adresse 0x0, pour cette carte uniquement. Avec Python sous Windows et esptool 4.9.0, la commande suivante utilise COM7 comme exemple. Modifie le port selon le Gestionnaire de périphériques.

    py -3 -m pip install esptool==4.9.0
    py -3 -m esptool --chip esp32s3 --port COM7 --baud 460800 write_flash 0x0 MineWatch-Long.bin

Ne débranche pas la carte pendant l'écriture. Appuie sur RST après vérification si le redémarrage automatique ne fonctionne pas. Pour revenir à une sauvegarde intégrale du même LILYGO, utilise cette même commande avec le fichier de sauvegarde complet à la place de MineWatch-Long.bin. Cette restauration écrase les modifications ultérieures.

Si le tactile ne réagit pas, BOOT permet toujours de changer de page et de reconfigurer le Wi-Fi par appui prolongé. Le contrôle de rétroéclairage est sur GPIO1. La dalle utilise CS 12, horloge 17, D0 à D3 sur 13, 18, 21, 14 et RST 16. Le bus tactile utilise SDA 15, SCL 10 et interruption 11. Le pilote CST utilise aussi GPIO2 pour la remise à zéro. Aucune mise à jour du micrologiciel tactile n'est programmée.

Le dossier firmware est un projet PlatformIO, plateforme espressif32 6.10.0, Arduino-ESP32 2.0.17, mémoire qio_opi. Depuis ce dossier, pio run -e long compile la carte. pio run -e long -t upload écrit la compilation sur la carte branchée. Les polices et ArduinoJson sont fournis. Le fichier isolé .pio/build/long/firmware.bin est l'application seule. Il ne remplace jamais l'image fusionnée à l'adresse 0.

Depuis le dossier installer-src, npm ci puis node bundle.mjs reconstruisent la page d'installation à partir de l'image fusionnée présente à la racine du dossier MineWatch et des rendus de l’accueil, des réseaux et de la liste de mineurs dans docs, avec les mentions de licence fournies. Pour recréer l'image fusionnée à partir des composants PlatformIO, voir tests/merge.py.

## Vérifications et limites

- Compilation de l'image ESP32-S3 et vérification des empreintes du chargeur et de l'application par esptool.
- Avec bash tests/run.sh sous Linux et g++, 113 contrôles sur des données synthétiques, dont 10 échanges avec des serveurs simulés sur l'interface de boucle locale. Ces essais couvrent les unités, les champs absents, le statut, le format HTTP, le délai de péremption, la liste et les changements d'adresse. Seize vues sont également générées sur ordinateur.
- Neuf scénarios sur ordinateur avec l’interface et la logique de démarrage de l’application, en simulant les appels au matériel. Ils couvrent le clavier, dix minutes simulées sans interaction, la connexion, la perte du réseau, la reconnexion, le changement de box, les erreurs et la reprise après interruption.
- Essai de la page locale sous Chromium avec port série simulé. Le modèle virtuel à 8 Mo est refusé et le flux d'installation décompressé pour le modèle simulé à 16 Mo est identique au BIN fourni. Le lecteur de diagnostic est testé avec des messages USB simulés.
- Aucun essai matériel. La reconnaissance ARP sur la box, le portail sur téléphone, les mesures réelles, la sauvegarde USB physique, le tactile et la dalle restent à valider sur place.

## Références techniques

- [Motifs de redémarrage de l’ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/v4.4.7/esp32s3/api-reference/system/system.html) et [détection des baisses de tension](https://docs.espressif.com/projects/esp-idf/en/v4.4.7/esp32s3/api-guides/fatal-errors.html#brownout)
- [Signalement sur le rétroéclairage de la Long](https://github.com/Xinyuan-LilyGO/T-Display-S3-Long/issues/22). Cette observation sur une autre carte ne permet pas de conclure sur la tienne.

- [Fiche constructeur LILYGO](https://lilygo.cc/en-us/products/t-display-s3-long) et [exemples officiels](https://github.com/Xinyuan-LilyGO/T-Display-S3-Long)
- [AxeOS](https://github.com/bitaxeorg/ESP-Miner/blob/master/main/http_server/openapi.yaml) et [NerdOS](https://github.com/shufps/nerd-os-rs/blob/main/docs/API.md)
- [NerdMiner V2 de BitMaker](https://github.com/BitMaker-hub/NerdMiner_v2), [NMMiner HTTP](https://wiki.nmminer.com/docs/api/system/) et [NMMiner UDP](https://github.com/NMminer1024/NMController_web)
- [API CGMiner](https://github.com/bitmaintech/cgminer/blob/master/API-README), [T-Rex](https://github.com/trexminer/T-Rex/wiki/API), [GMiner](https://github.com/develsoftware/GMinerRelease), [XMRig](https://xmrig.com/docs/miner/api/summary)
- [esptool-js](https://github.com/espressif/esptool-js), [Arduino-ESP32](https://github.com/espressif/arduino-esp32/tree/2.0.17)

Les licences des polices et composants intégrés sont précisées dans licenses et dans firmware/lib/ArduinoJson. Les autres composants de compilation restent disponibles via PlatformIO.
