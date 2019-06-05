# Administration système et réseaux II - projet!

Guillaume VANDEN HERREWEGEN - Hubert VAN DE WALLE - Melvin CAMPOS CASARES

<p align="center"><img src ="https://github.com/melvinmajor/VPS-project/blob/master/wiki/wt-logo.png" /></p>

## Client
L’entreprise WoodyToys (WT), fabrique artisanale de jouets en bois.

## Les schémas réseau Woodytoys

Schéma logique du réseau de l'entreprise :

![Schéma logique du réseau](https://github.com/melvinmajor/VPS-project/raw/master/wiki/sch%C3%A9ma%20logique.png)

Schéma physique du réseau de l'entreprise :

![Schéma physique du réseau](https://github.com/melvinmajor/VPS-project/raw/master/wiki/sch%C3%A9ma%20physique.png)

## Le Dialplan

### Mail

| Nom | Service | Adresse e-mail |
|-----|---------|----------------|
| Guillaume | Compte test | guillaume@wt13.ephec-ti.be |
| Contact WoodyToys | Contact | contact@wt13.ephec-ti.be |
| Direction WoodyToys | Direction | direction@wt13.ephec-ti.be |
| Secrétariat WoodyToys | Direction | secretariat@wt13.ephec-ti.be |
| Atelier WoodyToys | Ouvrier | atelier@wt13.ephec-ti.be |
| Hangar WoodyToys | Ouvrier | hangar@wt13.ephec-ti.be |
| Michel Roux | Comptabilité | m.roux@wt13.ephec-ti.be |
| Christine Garcia | Comptabilité | c.garcia@wt13.ephec-ti.be |
| Service commercial | Vente | service-commercial@wt13.ephec-ti.be |
| Hubert Van De Walle | Vente | h.vandewalle@wt13.ephec-ti.be |
| Guillaume Vanden Herrewegen | Vente | g.vandenherrewegen@wt13.ephec-ti.be |
| Melvin Campos Casares | Vente | m.camposcasares@wt13.ephec-ti.be |
| John Doe | Vente | j.doe@wt13.ephec-ti.be |
| Albert Dupont | Vente | a.dupont@wt13.ephec-ti.be |

### Voice-Over IP

- **301 :** Direction
- **302 :** Secrétariat
- **311 :** Atelier (ouvriers)
- **312 :** Hangar (ouvriers)
- **321 :** Michel Roux (service comptable)
- **322 :** Christine Garcia (service comptable)
- **331 :** Service Commercial
- **332 :** Hubert Van De Walle (commercial)
- **333 :** Guillaume Vanden Herrewegen (commercial)
- **334 :** Melvin Campos Casares (commercial)
- **335 :** John Doe (commercial)
- **336 :** Albert Dupont (commercial)

Le _**VoiceMail WoodyToys**_ peut être joint au numéro suivant : **1230**

Il est bien entendu possible de créer de nouveaux utilisateurs dans le service comptabilité ainsi que pour les commerciaux.
Dans la configuration du DialPlan, il a été pensé de créer des numéros de 300 à 399 inclus.

De plus, lorsque le service commercial, le service comptabilité et les ouvriers tentent de joindre qui que ce soit dans la zone 300 à 309, ils sont automatiquement redirigé vers le secrétariat.

Les informations de connexion étant des informations sensibles, ils seront donné à part et ne seront pas disponible sur ce Wiki.