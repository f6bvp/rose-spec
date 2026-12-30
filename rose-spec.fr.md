# Couche paquet de ROSE : une spécification descriptive

Version 2, 30 décembre 2026.
Bernard Pidoux, F6BVP.
Traduction française du texte anglais « ROSE packet layer: a descriptive
specification » ; en cas de doute, le texte anglais fait foi.

## Statut de ce document

Aucune spécification officielle de ROSE n'a jamais été publiée.
La Radio Amateur Telecommunications Society (RATS) avait annoncé un
« ROSE Implementer's Guide », mais on n'en connaît aucun exemplaire.
La référence a toujours été le code source des implémentations.

Ce document décrit la couche paquet de ROSE telle que deux
implémentations la pratiquent réellement :

- le commutateur ROSE de la RATS écrit par Thomas A. Moulton, W2VY, pour
  les matériels de type TNC-2 (C et assembleur Z80, versions de 1988 à
  1995) ;
- la famille de protocoles ROSE du noyau Linux (`net/rose`), écrite en
  1996 par Jonathan Naylor, G4KLX, et toujours en service aujourd'hui,
  par exemple sous le logiciel de nœud FPAC.

Il a été vérifié sur une capture de 24 heures faite les 2 et 3 décembre
2026 sur un nœud FPAC sous Linux qui a 13 voisins ROSE dans six pays
(108 935 trames AX.25, 52 869 paquets ROSE).

Le code source de la RATS est diffusé sous une licence restrictive.
Ce document décrit seulement des comportements et des formats ; il ne
reproduit pas ce code.

Quand les deux implémentations diffèrent, les deux comportements sont
donnés, marqués **RATS** et **Linux**.
« Linux » désigne le code actuel des modules du noyau, tel qu'il est
maintenu dans le dépôt `linux-netdev/mod-orphan` (décembre 2026) ; les
noyaux plus anciens sont cités quand leur comportement compte pour
l'interfonctionnement.

## 1. Ce qu'est ROSE

ROSE (RATS Open Systems Environment) est une couche réseau pour le
packet radio amateur.
Elle a été conçue à la RATS, dans le New Jersey, à la fin des années
1980 ; ses premières versions s'appelaient « COSI-Switch » avant d'être
renommées ROSE.

Un réseau ROSE est fait de commutateurs (appelés aussi nœuds) reliés à
leurs voisins par des connexions AX.25.
Un utilisateur, ou une application, demande un appel vers une station
désignée par un indicatif et par l'adresse à 10 chiffres du commutateur
où se trouve cette station.
Les commutateurs établissent l'appel de proche en proche, sans que
l'utilisateur ait à connaître le chemin, un peu comme un appel
téléphonique.
Une fois l'appel établi, les données circulent dans l'ordre, avec un
contrôle de flux sur chaque saut, jusqu'à ce qu'un des deux côtés
libère l'appel.

ROSE fonctionne au-dessus d'AX.25, la couche liaison des radioamateurs,
elle-même dérivée de la couche liaison de X.25.
Entre commutateurs voisins, ROSE n'utilise que le mode connecté d'AX.25
(trames I).

**ROSE n'est pas FPAC.**
FPAC, et d'autres logiciels de nœud, sont des applications qui
*utilisent* ROSE : l'interface utilisateur de FPAC, son démon d'échange
des routes et son serveur de pages blanches ouvrent des appels ROSE
comme n'importe quelle autre application.
Leurs protocoles ne font pas partie de ROSE ; ils sont décrits dans un
document séparé (voir l'annexe B).

## 2. Termes

| Terme | Sens |
|---|---|
| commutateur, nœud | Station qui fait fonctionner la couche paquet de ROSE. |
| voisin | Commutateur joint directement par une connexion AX.25. |
| lien | La connexion AX.25 entre deux voisins, et l'état ROSE de cette connexion. |
| adresse | Adresse ROSE à 10 chiffres (section 4). |
| appel | Connexion ROSE entre deux extrémités, éventuellement à travers plusieurs commutateurs. |
| voie logique | Le numéro qui désigne un appel sur un lien (section 6). |
| saut | La partie d'un appel sur un lien. Un appel qui traverse *n* commutateurs a *n*+1 sauts. |
| route de transit | L'état qu'un commutateur de transit garde pour un appel qu'il relaie. |

## 3. Couche liaison

### 3.1 Connexion AX.25

Deux commutateurs voisins échangent les paquets ROSE dans des trames I
d'AX.25, avec l'identifiant de protocole **PID 0x01**.
Les trames UI ne sont pas utilisées.

Chaque paquet ROSE est transporté dans une trame I.
Un paquet plus long que la taille de trame AX.25 du lien est transporté
par la segmentation d'AX.25 (PID 0x08), et réassemblé par AX.25 avant
d'arriver à ROSE.
**Linux** remet ses paquets à AX.25 avec une limite de 260 octets,
quelle que soit la taille de trame réglée sur le port (256 par défaut) :
un paquet ROSE de 260 octets au plus part dans une seule trame I, un
paquet plus long est segmenté.
Ni la taille de trame ni la segmentation ne sont négociées avec le
voisin.
Une implémentation qui accepte au plus 256 octets dans une trame I doit
en tenir compte sur un lien vers un commutateur Linux.

Les indicatifs AX.25 du lien sont les indicatifs ROSE des deux
commutateurs.
Un commutateur utilise en général un indicatif réservé à ROSE (par
exemple F6BVP-9), distinct de son indicatif d'accès des utilisateurs.

Le lien est établi à la demande, quand le premier paquet doit partir
vers un voisin, ou quand le voisin se connecte.

**RATS** : une trame portant un autre PID que 0x01 fait couper la
connexion AX.25 par le commutateur.

### 3.2 Redémarrage du lien

Avant qu'un appel soit établi sur un lien, ce lien doit être
*redémarré* :

1. un commutateur envoie un **Restart Request** sur la voie logique 0 ;
2. l'autre répond par un **Restart Confirmation**.

Le lien est alors utilisable dans les deux sens.

Un Restart Request reçu sur un lien déjà redémarré signifie que le
voisin a perdu tous ses appels (il a redémarré, ou sa couche ROSE a été
rechargée).
Le commutateur qui le reçoit libère tous les appels et toutes les routes
de transit qui utilisaient ce lien, puis confirme le redémarrage.

**Linux** :

- Les paquets à envoyer sur un lien non redémarré sont mis en attente,
  un Restart Request est envoyé, et il est renvoyé toutes les T0
  jusqu'au retour d'un Restart Request ou d'un Restart Confirmation ; la
  file d'attente part alors.
- Le Restart Request qu'il envoie porte la cause 0x00 et le diagnostic
  0x00.
- L'octet de cause d'un Restart Request reçu décide lequel des deux côtés
  attribue les voies logiques en montant et lequel en descendant
  (section 6.2).

## 4. Adresses

### 4.1 Format

Une adresse ROSE compte 10 chiffres décimaux, transportés sur 5 octets
en DCB (décimal codé binaire), le premier chiffre dans le demi-octet de
poids fort du premier octet.

    2080 175520
    ---- ------
    |    partie nationale (6 chiffres)
    DNIC (4 chiffres)

Les quatre premiers chiffres sont le DNIC (Data Network Identification
Code) du pays : 2080 pour la France, 3100 pour les États-Unis, 5050 pour
l'Australie, 3020 pour le Canada.

Le manuel utilisateur de la RATS demande que les six chiffres nationaux
suivent le plan de numérotation téléphonique du pays : en Amérique du
Nord, l'indicatif régional et le central du lieu où se trouve le
commutateur.
La documentation de FPAC donne la même règle pour la France, où
l'adresse est tirée de la hiérarchie des numéros de téléphone ; le choix
final appartient à l'opérateur du commutateur.

### 4.2 Routage par préfixe d'adresse

Les commutateurs routent les appels par préfixe d'adresse : une entrée de
la table de routage contient une adresse et un masque, qui est le nombre
de chiffres de tête qui doivent correspondre (de 0 à 10).
Un commutateur peut répondre pour plusieurs adresses.

## 5. Formats des paquets

### 5.1 En-tête de paquet

Tout paquet ROSE commence par un en-tête de 3 octets :

    octet 0   Q  D  0  1 | LCI bits 11-8
    octet 1   LCI bits 7-0
    octet 2   type de paquet

- Les bits 5-4 de l'octet 0 valent toujours `0 1` : l'identificateur
  général de format de ROSE, qui indique des numéros de séquence modulo
  8.
- Q (bit 7) est le bit qualificatif des paquets de données ; 0 dans les
  autres paquets.
- D (bit 6) n'est pas utilisé ; toujours 0.
- LCI est l'identifiant de voie logique sur 12 bits (section 6).

L'octet 0 vaut donc 0x10 dans presque tous les paquets, et 0x90 dans un
paquet de données qui porte le bit Q.

**RATS** : un paquet dont l'octet 0 ne respecte pas ce format reçoit en
réponse un paquet Diagnostic (code 40).

### 5.2 Types de paquets

| Type | Octet 2 | LCI | Longueur |
|---|---|---|---|
| Call Request | 0x0B | non nul | 15 + facilities |
| Call Accepted | 0x0F | non nul | 3, en général 5 |
| Clear Request | 0x13 | non nul | 5 |
| Clear Confirmation | 0x17 | non nul | 3 |
| Data | `rrr m sss 0` | non nul | 3 + données |
| RR (prêt à recevoir) | `rrr 00001` | non nul | 3 |
| RNR (pas prêt à recevoir) | `rrr 00101` | non nul | 3 |
| Reset Request | 0x1B | non nul | 5 |
| Reset Confirmation | 0x1F | non nul | 3 |
| Interrupt | 0x23 | non nul | 4 ou plus |
| Interrupt Confirmation | 0x27 | non nul | 3 |
| Restart Request | 0xFB | 0 | 5 |
| Restart Confirmation | 0xFF | 0 | 3 |
| Diagnostic | 0xF1 | 0 | 4 ou plus |

`rrr` est le numéro de séquence en réception P(R), `sss` le numéro de
séquence en émission P(S), et `m` le bit « suite » (section 5.5).

Les codes 0x09 (REJ), 0xF3 et 0xF7 (enregistrement) sont réservés ;
aucune des deux implémentations ne les envoie ni ne les accepte.

Un récepteur distingue les paquets dans cet ordre : d'abord les codes
fixes du tableau, puis RR et RNR par leurs 5 bits de poids faible, puis
Data par le bit 0 à 0.

### 5.3 Call Request

    position  taille  champ
    0         3       en-tête, type 0x0B
    3         1       longueurs d'adresses : 0xAA
    4         5       adresse appelée (DCB)
    9         5       adresse appelante (DCB)
    14        1       longueur F des facilities
    15        F       facilities (section 5.4)

L'octet des longueurs d'adresses donne le nombre de chiffres de l'adresse
appelante (demi-octet de poids fort) et de l'adresse appelée (demi-octet
de poids faible) ; les deux valent toujours 10, d'où 0xAA.

Linux ignore, sans répondre, un Call Request dont l'octet 3 n'est pas
0xAA, ou qui s'arrête avant la longueur des facilities.

Aucune donnée utilisateur ne suit les facilities dans les paquets de la
capture.

### 5.4 Facilities

Le champ des facilities est une suite de facilities, en deux jeux.
Chaque jeu commence par un marqueur de deux octets :

| Marqueur | Jeu |
|---|---|
| `00 00` | facilities ROSE |
| `00 0F` | facilities d'adresse |

Le code source des deux implémentations nomme le jeu d'adresse « CCITT »,
du nom de l'organisme qui a défini ce codage.

Dans un jeu, les deux bits de poids fort du code de facility donnent sa
longueur :

| Code | Paramètre |
|---|---|
| 0x00-0x3F | 1 octet |
| 0x40-0x7F | 2 octets |
| 0x80-0xBF | 3 octets |
| 0xC0-0xFF | 1 octet de longueur L, puis L octets |

Un récepteur saute une facility qu'il ne connaît pas en appliquant cette
règle.

#### 5.4.1 Facilities ROSE (marqueur 00 00)

| Code | Nom | Paramètre |
|---|---|---|
| 0x3F | drapeaux de traitement | 1 octet de drapeaux pour le traitement des erreurs (RATS) ; non utilisé par Linux |
| 0x7F | marque de routage | 2 octets (section 7.5) |
| 0xE9 | digipeater côté appelé | L = 7, une adresse AX.25 |
| 0xEB | digipeater côté appelant | L = 7, une adresse AX.25 |
| 0xED | indicatif en échec | L = 7, adresse AX.25 du commutateur où l'appel a échoué |
| 0xEE | adresse en échec | L = 6 : 1 octet, puis l'adresse sur 5 octets de ce commutateur |
| 0xEF | liste de digipeaters | L = 7 × n, n adresses AX.25 |

- Le digipeater côté appelant (0xEB) est celui que l'appelant a utilisé
  pour joindre son commutateur d'entrée ; le digipeater côté appelé
  (0xE9) est celui que le commutateur de sortie doit utiliser pour
  joindre la station appelée.
- 0xED, 0xEE et 0xEF viennent de Linux, pas de la RATS.
- Dans 0xEF, une adresse dont le bit H (bit 7 de son octet de SSID) est à
  1 est un digipeater du côté appelant ; une adresse dont le bit H est à
  0 est du côté appelé.
  Une application Linux peut donner jusqu'à 6 digipeaters en tout pour un
  appel.
  Linux envoie 0xEF avant 0xEB et 0xE9, et continue d'envoyer 0xEB et
  0xE9 pour les commutateurs plus anciens.
  Quand 0xEF est présent, Linux ignore 0xEB et 0xE9.
- Avec exactement 6 digipeaters, Linux (décembre 2026) envoie une 0xEF
  fausse : L vaut 42, mais 5 adresses seulement (35 octets) suivent.
  Le récepteur prend alors la facility suivante pour la sixième adresse,
  et l'appel est normalement refusé, par Linux aussi.
  Avec 5 digipeaters ou moins, la facility est juste.
- Linux décode 0xED et 0xEE quand elles sont présentes dans un Call
  Request, mais aucune application ne peut les lire (la requête
  `SIOCRSGFACILITIES` est définie et n'est pas réalisée), et il ne les
  produit pas.

Le jeu ROSE n'est envoyé que s'il y a quelque chose à y mettre.
En pratique, chaque Call Request porte au moins la marque de routage.

Ordre des facilities :

- **RATS** : 0x3F, 0xE9, 0xEB, puis 0x7F.
- **Linux** : 0x7F, 0xEF, 0xEB, puis 0xE9.

#### 5.4.2 Facilities d'adresse (marqueur 00 0F)

| Code | Nom |
|---|---|
| 0xC9 | adresse et indicatif appelés |
| 0xCB | adresse et indicatif appelants |

Les deux sont toujours présentes, 0xC9 en premier.
Linux ne le vérifie pas : un Call Request qui ne les porte pas est
relayé tel quel, et au commutateur appelé il est refusé comme un appel
qu'aucune application ne prend (cause 0x05, diagnostic 120).
Chacune porte une adresse sous la forme d'un point d'accès au service de
réseau OSI (NSAP), suivie de l'indicatif en texte :

    position  taille  champ
    0         1       code : 0xC9 ou 0xCB
    1         1       L : longueur de ce qui suit (octets)
    2         1       longueur du NSAP qui suit, en demi-octets
    3         3       47 00 11
    6         1       0x0A : nombre de chiffres de l'adresse ROSE
    7         5       adresse ROSE (DCB)
    12        n       indicatif en texte ASCII, par exemple "F6KKR-8"

- `47` indique un NSAP au format ICD de la norme ISO 6523, et `00 11` est
  le code ICD.
  Le code source de la RATS appelle 0011 « the RATS ICD », le code propre
  à la RATS.
  Les deux implémentations écrivent ces trois octets comme des
  constantes et ne les vérifient pas à la réception.
- L'indicatif est écrit en majuscules, suivi d'un tiret et du SSID en
  décimal, même quand le SSID vaut 0 (« F3KT-0 »).
  Il n'y a pas d'octet de fin ; sa longueur se déduit de L.
- Avec un indicatif de n octets, L = 10 + n, et l'octet 2 vaut
  2 × (9 + n).
  Un SSID à deux chiffres ajoute un octet au texte, 1 à L et 2 à
  l'octet 2.

**Linux** refuse une facility d'adresse dont L est inférieur à 10 ou
supérieur à 20 (cause 0x03, diagnostic 76).

#### 5.4.3 Exemple

Ce Call Request a été envoyé par F6BVP-9 à son voisin F6KKR-9, pour un
appel de F6BVP-3 à l'adresse 2080175520 vers F6KKR-8 à l'adresse
2080178520 :

    10 02 0b                    en-tête : LCI 2, Call Request
    aa                          longueurs d'adresses 10 et 10
    20 80 17 85 20              adresse appelée 2080178520
    20 80 17 55 20              adresse appelante 2080175520
    2d                          longueur des facilities : 45
    00 00                       facilities ROSE
    7f c0 02                    marque de routage 0xC002
    00 0f                       facilities d'adresse
    c9 11 20 47 00 11 0a        appelé : L 17, NSAP de 32 demi-octets
       20 80 17 85 20           2080178520
       46 36 4b 4b 52 2d 38     "F6KKR-8"
    cb 11 20 47 00 11 0a        appelant : L 17, NSAP de 32 demi-octets
       20 80 17 55 20           2080175520
       46 36 42 56 50 2d 33     "F6BVP-3"

### 5.5 Data

    octet 0   Q 0 0 1 | LCI bits 11-8
    octet 1   LCI bits 7-0
    octet 2   P(R) (3 bits) | M | P(S) (3 bits) | 0
    octet 3.. données utilisateur

- P(S) est le numéro de séquence de ce paquet, P(R) le numéro de
  séquence du prochain paquet attendu de l'autre côté ; les deux sont
  modulo 8.
- Le bit Q marque des données *qualifiées* : des données destinées à
  l'application qui gère l'appel, plutôt qu'à l'utilisateur.
  ROSE le transporte de bout en bout sans le modifier.
  Linux le remet aux applications qui le demandent (option de socket
  `ROSE_QBITINCL`).
- Le bit M indique que la suite du même message arrive dans le paquet
  suivant.
  **Linux** ne le met jamais : il envoie un paquet pour chaque message
  que l'application écrit, de la longueur écrite ; une écriture de 700
  octets part en un seul paquet de 703 octets, transporté par la
  segmentation d'AX.25.
  Le code qui découpe les messages avec le bit M existe dans le noyau
  depuis les années 1990, mais il n'a jamais été compilé.
  Linux ne regarde pas non plus le bit M à la réception : l'application
  reçoit chaque paquet comme un message séparé, et ne peut pas savoir
  que le bit était mis.
  Un commutateur de transit Linux transmet le bit sans le changer.
- Dans la capture, les données utilisateur vont jusqu'à 250 octets : les
  applications comme FPAC n'écrivent pas plus à la fois.

### 5.6 RR et RNR

Trois octets ; P(R) dans les 3 bits de poids fort de l'octet 2.
RR acquitte les paquets de données jusqu'à P(R) − 1 ; RNR fait de même et
demande à l'autre côté de ne plus envoyer de données jusqu'à l'arrivée
d'un RR.

### 5.7 Call Accepted

**Linux** envoie 5 octets : l'en-tête, puis 0x00 (pas d'adresses) et
0x00 (pas de facilities).
Un récepteur devrait accepter un Call Accepted de n'importe quelle
longueur d'au moins 3 octets.

### 5.8 Clear, Reset et Restart Request

L'octet 3 est la cause, l'octet 4 le diagnostic (section 9).
Les confirmations font 3 octets.

Linux envoie toujours Restart Request et Reset Request avec la cause 0x00
et le diagnostic 0x00.

### 5.9 Diagnostic

Envoyé sur la voie logique 0 pour signaler un paquet qui n'a pas pu être
traité du tout.

    octet 3     code de diagnostic (section 9.2)
    octets 4-6  les 3 premiers octets du paquet en cause (attendus par Linux)

**RATS** envoie seulement le code de diagnostic (4 octets).
**Linux** note dans son journal un paquet Diagnostic reçu de 7 octets ou
plus et ignore un paquet plus court ; il n'en envoie jamais.

### 5.10 Interrupt

Interrupt transporte un ou plusieurs octets de données utilisateur
urgentes, en dehors du contrôle de flux ; il reçoit en réponse un
Interrupt Confirmation.
**RATS** traite les deux dans l'état de transfert de données.
**Linux** ne les envoie pas et ne les traite pas dans un appel qui se
termine à une application locale : le paquet est ignoré, et aucun
Interrupt Confirmation ne revient.
Il en va de même pour tout type de paquet qu'il ne connaît pas.
Un commutateur de transit Linux relaie ces paquets comme les autres.

## 6. Voies logiques

### 6.1 Portée

La voie logique désigne un appel sur un lien.
Elle est choisie à l'établissement de l'appel, et elle ne vaut que sur ce
lien : chaque saut d'un appel a sa propre voie logique, et un commutateur
de transit fait correspondre la voie logique du saut entrant à celle du
saut sortant.
Le numéro est libéré quand l'appel est libéré sur ce saut, et peut alors
servir à un autre appel.

La voie logique 0 est réservée aux paquets qui concernent tout le lien :
Restart Request, Restart Confirmation et Diagnostic.
Tout autre type de paquet est invalide sur la voie 0, et ces trois-là
sont invalides sur toute autre voie.

Les applications au-dessus de ROSE utilisent des appels ordinaires :
aucun numéro de voie logique n'est réservé à un service.

### 6.2 Choix d'une voie logique

Le côté appelant d'un saut choisit une voie logique libre sur le lien
pour chaque nouvel appel.
Pour que deux voisins ne prennent pas la même voie au même moment, l'un
cherche en montant à partir de 1, et l'autre en descendant à partir de
sa voie la plus haute.

**Linux** fixe les rôles avec le Restart Request : le commutateur qui a
*reçu* un Restart Request de cause 0x00 cherche en montant à partir
de 1 ; celui qui l'a envoyé cherche en descendant à partir de son
maximum.
Quand les deux envoient un Restart Request au même moment, chacun en a
reçu un et les deux cherchent en montant ; ils peuvent alors choisir la
même voie (section 6.3).
Le maximum est le réglage `maximum_virtual_circuits`, 50 par défaut.
Dans la capture, les voies 1 à 5 et 44 à 50 sont celles qui servent.

**RATS** accepte des voies logiques jusqu'à 254.

### 6.3 Erreurs

Un Call Request sur une voie logique déjà occupée sur ce lien remplace
l'ancien appel : le voisin l'a manifestement perdu.
**Linux** libère l'appel local qu'il avait sur cette voie (une
application le voit se terminer avec la cause 0x05), sans rien envoyer
pour lui, ou libère l'autre moitié de la route de transit (cause 0x05,
diagnostic 0), puis traite le nouveau Call Request.
Il fait de même quand son propre appel sur cette voie attend encore le
Call Accepted, c'est-à-dire quand deux Call Request se croisent sur une
même voie : l'appel de Linux est abandonné au profit de celui qui
arrive.
Dans ce cas (décembre 2026), l'application n'est pas avertie de l'échec
de son appel : `connect()` se termine sans erreur, et l'écriture
suivante échoue.

Pour un paquet autre qu'un Call Request sur une voie logique sans appel,
voir la section 7.9.

## 7. Procédures

### 7.1 États d'un appel

Chaque extrémité de chaque saut d'un appel est dans un de ces états :

| État | Sens |
|---|---|
| Prêt | aucun appel sur cette voie logique |
| Attente de Call Accepted | Call Request envoyé |
| Attente d'acceptation | Call Request reçu, l'application ne l'a pas encore accepté (acceptation différée de Linux) |
| Transfert de données | appel établi |
| Attente de Reset Confirmation | Reset Request envoyé |
| Attente de Clear Confirmation | Clear Request envoyé |

### 7.2 Établissement d'un appel

1. Le commutateur appelant envoie un Call Request sur une voie logique
   libre du lien vers l'adresse appelée, et lance T1.
2. Chaque commutateur de transit relaie le Call Request (section 7.4).
3. Le commutateur qui répond pour l'adresse appelée cherche
   l'application de l'indicatif appelé (section 7.3) et répond par un
   Call Accepted, ou refuse l'appel par un Clear Request.
4. Le Call Accepted remonte le chemin ; au commutateur appelant, il
   arrête T1 et l'appel passe en transfert de données.

Si T1 expire, le commutateur appelant libère l'appel.

### 7.3 Choix de l'application au commutateur appelé

ROSE n'a pas de numéros de port.
Au commutateur qui répond pour l'adresse appelée, c'est l'indicatif
appelé, tiré de la facility 0xC9, qui choisit l'application, comme le
ferait un numéro de port dans d'autres réseaux.
Par exemple, sous FPAC, l'indicatif du nœud mène à son interface
utilisateur, WP-0 à son serveur de pages blanches, FPACRT-0 à son démon
d'échange des routes, et l'indicatif d'une station d'utilisateur à cette
station.

**Linux** cherche une application à l'écoute sur l'adresse appelée et
l'indicatif appelé, puis une application à l'écoute sur l'adresse
appelée sans indicatif (qui prend tout).
S'il n'y en a pas, ou si l'application à l'écoute ne peut plus prendre
d'appels, l'appel est libéré avec la cause 0x05, diagnostic 120.

### 7.4 Routage des appels dans un commutateur de transit

Un commutateur qui ne répond pas pour l'adresse appelée d'un Call Request
le relaie :

1. il cherche l'adresse appelée dans sa table de routage, les entrées
   les plus précises d'abord (masque le plus long), et prend le premier
   voisin de l'entrée trouvée dont le lien est redémarré ;
   **Linux** garde jusqu'à trois voisins par entrée, par ordre de
   préférence, et passe aux entrées moins précises quand aucun voisin
   d'une entrée n'a son lien redémarré ; il n'établit pas un lien pour
   relayer un appel ;
2. il choisit une voie logique libre sur le lien vers ce voisin ;
3. il enregistre une route de transit : lien et voie logique entrants,
   lien et voie logique sortants, ainsi que la marque de routage,
   l'adresse appelante et les deux indicatifs de l'appel ;
4. il envoie le Call Request sur le lien sortant, **inchangé à part la
   voie logique** : les adresses, les indicatifs et les facilities, marque
   de routage comprise, passent tels qu'ils sont arrivés.

Ensuite, tout paquet qui arrive sur une voie logique de la route de
transit repart sur l'autre, seule la voie logique étant changée.
La route de transit est supprimée au passage du Clear Confirmation.
**Linux** relaie les autres paquets quels que soient leur longueur et
leur type, connu ou non.

**Linux** refuse de relayer quand son réglage `routing_control` vaut 0 :
l'appel est libéré avec la cause 0x0D, diagnostic 0.

Erreurs au relais :

| Situation | Clear Request renvoyé |
|---|---|
| aucune route vers l'adresse appelée | cause 0x0D, diagnostic 0 |
| une route existe, mais aucun voisin n'a son lien redémarré | **Linux** (décembre 2026) : cause 0x0D, diagnostic 0, comme sans route ; pour un appel d'une application locale, cause 0x09 si les liens sont tombés récemment |
| aucune voie logique libre vers le commutateur suivant | cause 0x05, diagnostic 71 |
| boucle détectée (section 7.5) | cause 0x0D, diagnostic 120 |
| facilities impossibles à décoder | cause 0x03, diagnostic 76 |

### 7.5 Détection des boucles

Le commutateur appelant met une marque de routage (facility 0x7F) dans
chaque Call Request : une valeur de 16 bits peu susceptible d'être
utilisée par un autre appel au même moment.

- **RATS** : un compteur d'appels dans l'octet de poids fort et un
  nombre aléatoire dans l'octet de poids faible.
- **Linux** : une valeur calculée à partir de l'adresse du socket en
  mémoire et de la voie logique.

Les commutateurs de transit ne la changent jamais.
Un commutateur qui reçoit un Call Request portant la même marque de
routage, la même adresse appelante et les mêmes indicatifs appelant et
appelé qu'un appel qu'il relaie déjà sait que l'appel lui est revenu, et
le libère avec la cause 0x0D, diagnostic 120.

### 7.6 Transfert de données et contrôle de flux

Chaque saut a son propre contrôle de flux, modulo 8, avec une fenêtre de
W paquets (**Linux** : `window_size`, 7 par défaut).
La fenêtre n'est pas négociée : elle devrait avoir la même valeur des
deux côtés d'un saut.

- Un commutateur numérote les paquets de données qu'il envoie avec P(S),
  à partir de 0.
- Il peut avoir au plus W paquets non encore acquittés.
- Il acquitte les paquets reçus avec le P(R) d'un paquet de données qui
  part dans l'autre sens, ou avec RR.
  **Linux** envoie RR tout de suite quand la fenêtre est pleine, ou
  quand le délai de retenue de l'acquittement expire (5 s par défaut) ;
  il envoie RNR à la place quand son tampon de réception est à moitié
  plein.
- ROSE ne renvoie jamais de lui-même un paquet de données : il n'y a pas
  de temporisateur de retransmission.
  La liaison de données en dessous est fiable ; les paquets perdus à
  l'intérieur d'un commutateur sont récupérés par un reset (section 7.7).

Un commutateur qui reçoit un P(R) qui n'acquitte pas un paquet qu'il a
envoyé fait un reset de l'appel.
**Linux** fait aussi un reset de l'appel quand un paquet de données
arrive avec un P(S) inattendu (un paquet a été perdu), après avoir
acquitté ce qu'il a reçu dans l'ordre.

### 7.7 Reset

Un Reset Request remet le contrôle de flux de l'appel à son point de
départ sans libérer l'appel.
Des deux côtés, P(S) et P(R) repartent de 0, et le côté qui avait des
paquets de données non acquittés les renvoie.
Les données en cours d'acheminement à ce moment peuvent être perdues ou,
au pire, dupliquées.
**Linux** ne lit pas la cause ni le diagnostic du Reset Request, et
n'avertit pas l'application que l'appel a subi un reset.

Note d'interfonctionnement : un commutateur qui fait un reset parce qu'il
refuse un paquet de données (trop long, par exemple) reçoit le même
paquet après le reset, et l'échange peut continuer sans fin.
Libérer l'appel évite cela.

Le récepteur répond par un Reset Confirmation.
Si aucun n'arrive avant l'expiration de T2, l'émetteur libère l'appel.
Quand deux Reset Request se croisent, chacun termine le reset de l'autre
côté ; **Linux** répond quand même par un Reset Confirmation, et ignore
celui qu'il reçoit après la fin du reset.

Un commutateur de transit relaie Reset Request et Reset Confirmation
comme tout autre paquet, pour que le reset atteigne l'autre extrémité.

### 7.8 Libération

L'une ou l'autre extrémité, ou tout commutateur du chemin, peut libérer
un appel :

1. il envoie un Clear Request avec une cause et un diagnostic, et lance
   T3 ;
2. le voisin répond par un Clear Confirmation et libère la voie logique ;
   un commutateur de transit transmet le Clear Request au saut suivant ;
3. au Clear Confirmation, l'émetteur libère la voie logique.

Quand les deux côtés envoient un Clear Request en même temps, chacun
prend le Clear Request de l'autre comme la fin de l'appel.
**Linux** y répond quand même par un Clear Confirmation, qui arrive chez
un voisin qui a peut-être déjà libéré la voie.

**Linux** ne renvoie pas le Clear Request quand T3 expire : il libère
l'appel localement.

**Linux** libère aussi un appel sans trafic pendant
`no_activity_timeout` (0 par défaut : jamais).

### 7.9 Paquets sur une voie logique sans appel

Un paquet autre qu'un Call Request peut arriver sur une voie logique qui
n'a pas d'appel sur ce lien : l'appel a été perdu d'un côté, par exemple
après un redémarrage, une panne de lien ou une libération croisée.

**RATS** :

- Clear Request : réponse par un Clear Confirmation.
- Clear Confirmation : réponse par un Clear Request (diagnostic 20) ; la
  voie attend ensuite le Clear Confirmation de cette demande.
- autres paquets : Clear Request avec un diagnostic qui indique l'état.

**Linux** (décembre 2026 et après) :

- Clear Request et Clear Confirmation : pas de réponse.
- autres paquets : Clear Request avec la cause 0x13 (erreur de procédure
  locale), diagnostic 36 (voie logique non attribuée).

**Noyaux Linux plus anciens** :

- avec `routing_control` à 1, la valeur par défaut : aucune réponse ;
- avec `routing_control` à 0 : un Clear Request (cause 0x0D) pour chaque
  paquet, Clear Confirmation compris.

Note d'interfonctionnement : un commutateur qui répond à un Clear Request
sur une voie inconnue par un Clear Confirmation peut boucler sans fin
avec un commutateur Linux plus ancien réglé avec `routing_control` à 0,
qui répond à chaque Clear Confirmation par un Clear Request.
C'est pourquoi le Linux actuel ne confirme pas.
Le voisin garde alors la voie jusqu'à l'expiration de son propre T3.

### 7.10 Panne de lien

Quand la connexion AX.25 vers un voisin tombe, tous les appels qui
utilisent ce lien sont perdus :

- le commutateur libère les appels de ses applications locales ;
- pour chaque route de transit, il libère l'autre moitié avec la cause
  0x09 (hors service), diagnostic 0.

**Linux** évite ensuite ce voisin pour les nouveaux appels des
applications locales pendant `link_fail_timeout` (120 s par défaut), et
le lien doit être redémarré avant d'être réutilisé.

## 8. Temporisateurs

| Temporisateur | Actif dans | À l'expiration | Réglage Linux, défaut |
|---|---|---|---|
| T0 | lien non redémarré | renvoyer le Restart Request | `restart_request_timeout`, 180 s |
| T1 | attente de Call Accepted | libérer l'appel | `call_request_timeout`, 200 s |
| T2 | attente de Reset Confirmation | libérer l'appel | `reset_request_timeout`, 180 s |
| T3 | attente de Clear Confirmation | libérer l'appel localement | `clear_request_timeout`, 180 s |
| retenue | transfert de données, données non acquittées | envoyer RR (ou RNR) | `acknowledge_hold_back_timeout`, 5 s |
| inactivité | transfert de données | libérer l'appel | `no_activity_timeout`, 0 (arrêt) |
| panne de lien | après une panne de lien | voisin de nouveau utilisable | `link_fail_timeout`, 120 s |

Les réglages Linux sont dans `/proc/sys/net/rose/` ; les temporisateurs
y sont en millisecondes.

## 9. Causes et diagnostics

### 9.1 Causes

Elles sont transportées dans les Clear, Reset et Restart Request.

| Cause | Sens | Vue dans la capture |
|---|---|---|
| 0x00 | à l'initiative de l'extrémité (libération normale) | 375 |
| 0x01 | numéro occupé | |
| 0x03 | facility invalide | |
| 0x05 | encombrement du réseau | |
| 0x09 | hors service | 28 |
| 0x0B | accès interdit | |
| 0x0D | non joignable | 351 |
| 0x11 | erreur de procédure distante | |
| 0x13 | erreur de procédure locale | 1 |
| 0x39 | navire absent | |

(Décompte des 755 Clear Request de la capture ; les 8 Reset Request et
les 17 Restart Request ont tous la cause 0x00.)

### 9.2 Diagnostics

Le diagnostic donne la raison plus en détail.
0 signifie qu'il n'y a pas d'autre information.
Valeurs utilisées par les deux implémentations :

| Diagnostic | Utilisé pour |
|---|---|
| 0 | pas d'autre information |
| 17-19 | paquet non permis dans l'état de redémarrage du lien (RATS) |
| 20-26 | paquet non permis dans l'état d'établissement ou de libération (RATS) |
| 27-29 | paquet non permis dans l'état de transfert de données (RATS) |
| 33 | type de paquet non reconnu (RATS) |
| 36 | paquet sur une voie logique sans appel ; aussi (RATS) un paquet sur la voie 0 qui relève d'une autre voie, ou une voie au-dessus de 254 |
| 38 | paquet trop court (RATS) |
| 40 | octet 0 de l'en-tête invalide (RATS) |
| 41 | paquet Restart ou Diagnostic sur une voie autre que 0 (RATS) |
| 71 | aucune voie logique libre vers le commutateur suivant (Linux) |
| 76 | facilities impossibles à décoder (Linux) |
| 120 | boucle détectée ; aucune application pour l'appel ; plus de mémoire (Linux) |

## 10. Accès des utilisateurs

La façon dont une station d'utilisateur joint un commutateur est en
dehors de la couche paquet, mais elle explique les facilities.

**RATS** : un utilisateur se connecte en AX.25 à l'indicatif de
destination, en donnant comme digipeaters le commutateur d'entrée et
l'adresse de destination :

    C N2FWI via N2DSY-3,201744

N2DSY-3 est le commutateur d'entrée et 201744 l'adresse de destination,
donnée comme un pseudo-indicatif de six chiffres (le DNIC du commutateur
d'entrée est ajouté).
Les digipeaters placés avant le commutateur deviennent la facility 0xEB,
et un digipeater placé après l'adresse devient la facility 0xE9.

**Linux** n'a pas d'accès des utilisateurs à lui : cet accès est assuré
par des applications (par exemple FPAC), qui acceptent la connexion AX.25
et ouvrent un appel ROSE pour elle.

## Annexe A. Notes pour les analyseurs de protocoles

- Un paquet ROSE est le contenu d'une trame I d'AX.25 de PID 0x01.
  Les 4 bits de poids fort de son premier octet valent 0x1 (0x9 avec le
  bit Q).
- Un appel sur un saut est identifié par le lien AX.25 (la paire
  d'indicatifs et le port) et la voie logique, de son Call Request à son
  Clear Confirmation.
  La même voie logique est réutilisée pour des appels ultérieurs.
- Les deux sauts d'un appel dans un commutateur de transit portent le
  même Call Request, octet pour octet sauf la voie logique ; la marque de
  routage et l'adresse appelante permettent de les associer.
- Seul l'indicatif appelé dit à quelle application un appel est destiné ;
  les données qui suivent sont définies par cette application, pas par
  ROSE.
- Un paquet de données qui porte le bit Q transporte des données pour
  l'application à l'autre extrémité, pas pour l'utilisateur.

## Annexe B. Applications qui utilisent ROSE

FPAC (logiciel de nœud pour Linux, de Jean-Paul Roubelat, F6FBB,
maintenu aujourd'hui par F6BVP) et d'autres programmes utilisent des
appels ROSE pour leurs propres services.
Ces services ne font pas partie de ROSE :

- l'interface utilisateur du nœud, appelée à l'indicatif du nœud ;
- l'échange des routes entre nœuds FPAC (annonces FPAC/1 et appels
  FPACRT-0) ;
- les pages blanches (appels WP-0).

Leurs protocoles sont décrits dans un document séparé de la
documentation de FPAC, « Protocoles des applications FPAC » :
<https://f6bvp.org/fpac-protocols-fr.html>, et `doc/fpac-protocols.md`
(en anglais) dans la branche `fpac-4.2` de
<https://github.com/f6bvp/fpac>.

## Annexe C. Sources

- Commutateur ROSE de la RATS, code source et manuels, 1988-1995, de
  Thomas A. Moulton, W2VY, et de la Radio Amateur Telecommunications
  Society : élément de l'Internet Archive « RATS ROSE X.25 Packet Switch
  Historical Software and Source Code ».
  Utilisés ici : le décodage des paquets, les tables d'états, le
  traitement des facilities, et les manuels utilisateur et système.
- Documents de la RATS réunis par N2IRZ, 1990-1992 (Internet Archive), et
  le site web archivé de la RATS, 1997-2000.
- Noyau Linux, `net/rose` et `include/net/rose.h`, tels que maintenus
  dans `linux-netdev/mod-orphan` (décembre 2026).
- Capture faite sur le nœud FPAC sous Linux F6BVP-8, du 2 décembre 2026
  11:01 UTC au 3 décembre 2026 11:01 UTC.
