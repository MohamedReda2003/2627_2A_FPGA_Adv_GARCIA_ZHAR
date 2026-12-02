<div align="center">

# TP FPGA Avancé — Soft-processeur Nios V

**TP FPGA Majeure** · ENSEA · 2G2 TD1 TP1

*GARCIA Lucas · ZHAR Mohamed Reda*

![VHDL](https://img.shields.io/badge/langage-VHDL-blue)
![C](https://img.shields.io/badge/langage-C-00599C)
![FPGA](https://img.shields.io/badge/FPGA-Cyclone%20V%205CSEBA6U23I7-orange)
![Soft](https://img.shields.io/badge/soft--processeur-Nios%20V%2Fm-1f6feb)
![Outil](https://img.shields.io/badge/outil-Quartus%2024.1-lightgrey)

</div>

---

## Sommaire

1. [Présentation](#1-présentation)
2. [Problèmes rencontrés](#2-problèmes-rencontrés)
   - [2.1 Erreur 13785 — bibliothèque `nios` introuvable](#21-erreur-13785--bibliothèque-nios-introuvable)
   - [2.2 Erreur 13806 — instanciation placée hors du `begin`](#22-erreur-13806--instanciation-placée-hors-du-begin)
   - [2.3 Problème du binôme — Quartus bloqué à la racine du projet](#23-problème-du-binôme--quartus-bloqué-à-la-racine-du-projet)
   - [2.4 Licence Quartus expirée — fin prématurée du TP](#24-licence-quartus-expirée--fin-prématurée-du-tp)
3. [Chenillard ping-pong](#3-chenillard-ping-pong)
4. [Écran magique (télécran)](#4-écran-magique-télécran)
5. [Bonus : effacer un trait en repassant dessus](#5-bonus--effacer-un-trait-en-repassant-dessus)
6. [Conclusion](#6-conclusion)
7. [Auteurs](#7-auteurs)

---

## 1. Présentation

Ce TP a pour objectif de mettre en œuvre un **soft-processeur Nios V/m** intégré à un design FPGA Cyclone V (carte DE10-Lite `5CSEBA6U23I7`). Le processeur est configuré dans **Platform Designer** (Qsys), généré en VHDL, puis instancié dans un top-level VHDL. Un programme C est ensuite cross-compilé et exécuté sur ce processeur pour piloter le matériel.

Le TP se déroule en trois grandes étapes :

1. **Mise en place du Nios V** : création du SOPC (processeur + mémoire on-chip + JTAG UART + PIO 10 bits), génération HDL, instanciation dans le top-level, flash de la carte et exécution d'un « Hello, world! ».
2. **Chenillard** : pilotage des 10 LED de la carte depuis le code C via le PIO.
3. **Petit projet — écran magique** : intégration du projet de télécran réalisé en TP mineur, lecture de l'accéléromètre ADXL345 via I²C, et effacement automatique de l'écran quand la carte est retournée.

> ⚠️ La suite du TP n'a pas pu être terminée en hardware à cause d'un problème de licence Quartus (voir [2.4](#24-licence-quartus-expirée--fin-prématurée-du-tp)). Ce compte rendu documente donc tous les problèmes rencontrés, le code prévu pour le chenillard, et l'algorithme prévu pour l'écran magique.

---

## 2. Problèmes rencontrés

La mise en route du Nios V s'est avérée plus compliquée que prévu. Quatre problèmes distincts ont jalonné le TP ; trois ont été résolus, le quatrième (licence) a bloqué toute la suite.

### 2.1 Erreur 13785 — bibliothèque `nios` introuvable

**Erreur affichée par Quartus :**

```
Error(13785): VHDL Use Clause error at tp_nios_v.vhd(4):
design library "nios" does not contain primary unit "nios"
```

**Cause.** Le top-level `tp_nios_v.vhd` contient la clause `library nios; use nios.nios;` (ajoutée à l'étape 2 de « De retour dans Quartus »), mais Quartus ne trouve pas l'entité `nios` dans cette bibliothèque. Cette erreur signifie en pratique l'une des deux choses suivantes :

- le fichier `sopc/nios/synthesis/nios.qip` n'a pas été réellement ajouté au projet Quartus (la popup d'acceptation a été fermée trop tôt) ;
- ou bien **le HDL n'a pas été généré** dans Platform Designer (étape « Generate HDL » oubliée), auquel cas le dossier `sopc/nios/synthesis/` est vide.

**Vérifications faites :**

1. Présence d'un `nios.vhd` dans `sopc/nios/synthesis/` ;
2. Présence de la ligne `set_global_assignment -name QIP_FILE ../sopc/nios/synthesis/nios.qip` dans `tp_nios_v.qsf` ;
3. Présence des lignes `-library nios` dans les `VHDL_FILE` importés via le `.qip`.

**Résolution.** La cause dans notre cas était un **Generate HDL oublié** dans Platform Designer : on l'avait fermé après avoir cliqué sur *Save*, sans passer par *Generate HDL*. Rouvrir `nios.qsys`, cliquer sur **Generate HDL → VHDL → Generate**, fermer, puis **recharger le projet** Quartus a corrigé l'erreur.

### 2.2 Erreur 13806 — instanciation placée hors du `begin`

**Erreur affichée par Quartus :**

```
Error(13806): VHDL syntax error at tp_nios_v.vhd(6) near text "nios0"
```

**Cause.** Lecture trop rapide du sujet : l'étape 2 dit « **avant la déclaration de l'entity**, ajoutez les deux lignes `library nios;` et `use nios.nios;` ». L'étape 3 dit « Instanciez le soft-processeur ». Le bloc d'instanciation `nios0 : entity nios.nios port map (...)` a été placé **avant l'entity**, juste après les `library`/`use`. Or en VHDL, **une instanciation de composant ne peut se trouver qu'à l'intérieur du corps d'une architecture**, entre `begin` et `end architecture`.

Le code fautif :

```vhdl
library ieee;
use ieee.std_logic_1164.all;
library nios;
use nios.nios;

nios0 : entity nios.nios           -- ← interdit ici
    port map ( ... );

entity tp_nios_v is
    port ( ... );
end entity tp_nios_v;

architecture rtl of tp_nios_v is
begin
end architecture rtl;
```

**Résolution.** Seules les `library`/`use` restent en tête. L'instanciation est déplacée dans l'architecture :

```vhdl
library ieee;
use ieee.std_logic_1164.all;
library nios;
use nios.nios;

entity tp_nios_v is
    port (
        i_clk   : in  std_logic;
        i_rst_n : in  std_logic;
        o_led   : out std_logic_vector(9 downto 0)
    );
end entity tp_nios_v;

architecture rtl of tp_nios_v is
begin
    nios0 : entity nios.nios
        port map (
            clk_clk                          => i_clk,
            reset_reset_n                    => i_rst_n,
            pio_0_external_connection_export => o_led
        );
end architecture rtl;
```

### 2.3 Nouveau Problème: Quartus bloqué à la racine du projet

Un problème distinct est apparu sur un de nos postes : **Quartus ne « voyait » que la racine du dossier de projet**, c'est-à-dire le dossier qui contenait le `.qpf`. Tout fichier placé en dehors de ce dossier était invisible à Quartus, ce qui rendait impossible l'ajout du `.qip` situé dans `../sopc/nios/synthesis/` (chemin relatif sortant du dossier `synt/`).

**Tentatives infructueuses :**

- **Changement des autorisations** du dossier parent (`chmod -R 777`, prise de propriété `chown`) : aucun effet, Quartus continuait à ignorer les fichiers hors racine.
- **Lancement de Quartus en administrateur** : aucun effet non plus, le blocage n'était pas une question de droits POSIX.
- **Changement du chemin de lancement** (lancer Quartus depuis un autre répertoire, modifier le `working_directory` du projet) : aucun effet.

**Hypothèse retenue.** Ce comportement ressemble à un **« sandboxing » de Quartus 24.1** lié au profil utilisateur ou à une installation portable — le logiciel restreint ses accès disque au répertoire courant du projet, indépendamment des droits POSIX. La seule parade efficace a été de **tout relocaliser dans le même dossier** : déplacer `sopc/` (et donc `nios.qsys`, `nios.sopcinfo`, `synthesis/`) pour qu'il soit un sous-dossier direct du dossier contenant le `.qpf`, et ajuster les chemins relatifs dans le `.qsf` (`QIP_FILE sopc/nios/synthesis/nios.qip` au lieu de `../sopc/...`).

> Sur l'autre poste (GARCIA Lucas), la hiérarchie `tp_nios_v/{rtl,synt,sim,sopc,soft}` préconisée par le sujet fonctionnait sans souci ; le binôme a donc repris le projet depuis ce poste pour la suite.

### 2.4 Licence Quartus expirée — fin prématurée du TP

**Erreur affichée par Quartus :**

```
Error (292037): Thank you for using the Quartus Prime software.
              Your 30-day evaluation period has expired.
Error (293001): Quartus Prime Full Compilation was unsuccessful. 1 error, 0 warnings
```

**Cause.** La version de Quartus installée sur le poste était une **version d'évaluation 30 jours**, dont la période a expiré en plein TP. Aucune compilation complète n'est plus possible — l'erreur est émise **avant** la phase d'analyse et empêche toute synthèse, placement et routage.

**Conséquence.** Impossible de flasher la carte pour la suite du TP : le code C du chenillard et celui de l'écran magique ont été écrits et compilés (côté Nios V, la cross-compilation RISC-V depuis RiscFree ne dépend pas de la licence Quartus), mais **la dernière étape de synthèse du FPGA n'a pas pu être relancée** après les modifications du top-level VHDL.

**Solution documentée mais non testée faute de temps.** Le sujet du TP renvoie vers un tutoriel de création de licence : <https://github.com/lfiack/ENSEA_2A_FPGA_Public/blob/main/majeure/3-tp/get_licence.md>. La procédure consiste à générer une licence gratuite pour le FPGA Cyclone V depuis le portail Intel FPGA Self Service Licensing Center, puis à l'importer dans Quartus (*Tools → License Setup*). Nous avons essayé mais ni nos poste ni un des postes de la salle de TP n'a reconnu ou accepté sa license.

---

## 3. Chenillard ping-pong

### Principe

Nous avons pensé à faire un **chenillard ping-pong**, plus visuel et plus intéressant à coder.

Une seule LED est allumée à la fois. Elle parcourt l'ensemble des 10 LED de LED0 vers LED9, puis **inverse son sens** lorsqu'elle atteint une extrémité et revient vers LED0. Le cycle se répète indéfiniment, sans saut visible.

| Sens | Trajet |
|---|---|
| `→` | LED0 → LED1 → … → LED9 |
| `←` | LED9 → LED8 → … → LED0 |

> LED0 et LED9 ne sont affichées qu'une fois par cycle, les autres deux fois — c'est l'effet visuel attendu du ping-pong classique.

### Pilotage du PIO depuis le C

La macro `IOWR_ALTERA_AVALON_PIO_DATA(base, data)` écrit `data` dans le registre de données du PIO. Avec un PIO de 10 bits connecté à `o_led` :

- bit 0 → LED0, bit 1 → LED1, … bit 9 → LED9 ;
- `0x001` allume LED0 seul, `0x200` allume LED9 seul, etc.

L'adresse de base `PIO_0_BASE` est définie automatiquement dans `bsp/system.h` à la génération de la BSP. Le délai entre deux pas est obtenu par `usleep(usec)`.

### Code C — `soft/app/main.c`

```c
#include <stdio.h>
#include <unistd.h>
#include "system.h"
#include "altera_avalon_pio_regs.h"

#define NB_LED      10
#define DELAY_US    100000                          /* 100 ms par pas      */
#define LED_FIRST   0x001u                          /* masque LED0         */
#define LED_LAST    (1u << (NB_LED - 1))            /* masque LED9 = 0x200 */

int main(void)
{
    unsigned int led = LED_FIRST;
    int direction = 1;                              /* +1 : vers LED9, -1 : vers LED0 */

    while (1) {
        IOWR_ALTERA_AVALON_PIO_DATA(PIO_0_BASE, led);
        usleep(DELAY_US);

        /* Inversion du sens aux deux extrémités */
        if (led == LED_LAST)              direction = -1;
        else if (led == LED_FIRST)        direction =  1;

        /* Décalage dans le sens courant */
        led = (direction > 0) ? (led << 1) : (led >> 1);
    }
    return 0;
}
```

### Procédure de test

1. Remplacer le contenu de `soft/app/main.c` par le code ci-dessus.
2. **Build** du projet dans RiscFree (la cross-compilation RISC-V ne dépend pas de la licence Quartus).
3. **Run → Run → Ashling RISC-V Hardware Debugging → app.elf** (procédure identique à « Hello, world! »).
4. Observer les LED : la LED allumée fait l'aller-retour LED0 ↔ LED9 toutes les ~2 s (10 × 100 ms × 2 trajets).

---

## 4. Écran magique (télécran)

### Lecture de la partie

La partie « Le retour de l'écran magique » du sujet demande explicitement :

1. **Intégrer** le projet de l'écran magique de mineure (le nôtre : <https://github.com/MohamedReda2003/FPGA-Tutorials/blob/main/telecran/README.md>) à notre design Nios V ;
2. **Ajouter un PIO** au soft-processeur — il servira de **signal d'effacement** envoyé au télécran hardware ;
3. **Supprimer et recréer la BSP et l'app** (étape obligatoire : `system.h` doit intégrer le nouveau PIO) ;
4. **Écrire le code C** qui détecte le retournement de la carte (via l'ADXL345) et **efface l'écran**, comme sur un vrai écran magique.

### Idée

Le télécran « hardware » du mineur est conservé tel quel : encodeurs → compteurs `x/y` → framebuffer dual-port → contrôleur HDMI 480p → ADV7513. Ce module possède une entrée `i_clear` (initialement branchée sur le bouton poussoir de l'encodeur gauche `i_left_pb`) qui déclenche le balayage d'effacement du framebuffer par le composant `ram_clear`.

L'intégration avec le Nios V consiste à **remplacer (ou compléter) ce bouton physique par un signal piloté par le soft-processeur** via un nouveau PIO. Le Nios V lit en permanence l'accéléromètre ADXL345 sur le bus I²C, et **détecte le retournement** de la carte (axe Z qui passe de +g à −g). Lorsque la carte est retournée, le Nios V **envoie une impulsion sur le PIO**, qui est câblée sur `i_clear` du télécran hardware.

```
             I²C                                  PIO_1
ADXL345 ────►┌──────────┐  z négatif détecté  ┌──────────┐──── i_clear ────► télécran (ram_clear)
             │  Nios V  │────────────────────►│ PIO 1    │                 (efface le framebuffer)
             └──────────┘                      └──────────┘
                ▲
   encodeurs ───┘ (toujours câblés directement au télécran hardware,
                   le Nios V n'intervient pas sur le tracé)
```

Le **tracé reste purement matériel** (encodeurs → framebuffer) : le Nios V ne fait que **surveiller l'orientation** et **déclencher l'effacement**. C'est exactement le comportement d'un vrai écran magique : on retourne l'écran pour effacer.

### Modifications à faire côté matériel (Platform Designer + VHDL)

1. **Platform Designer** : ajouter un second PIO (`pio_1`, largeur 1 bit) au soft-processeur, exporter `external_connection`, régénérer les adresses, **Generate HDL**.
2. **Top-level VHDL** : ajouter au `port map` du Nios :
   ```vhdl
   pio_1_external_connection_export => s_clear_nios
   ```
   puis connecter `s_clear_nios` à l'entrée `i_clear` du télécran (en OU avec le bouton physique si on veut garder les deux sources possibles).
3. **BSP** : supprimer `soft/bsp/` et le contenu de `soft/app/` (sauf `main.c`), régénérer :
   ```bash
   niosv-bsp -c -t=hal --sopc-info=sopc/nios.sopcinfo soft/bsp/settings.bsp
   niosv-app -a=soft/app/ -b=soft/bsp/ -s=soft/app/main.c
   ```
   puis réimporter BSP et APP dans RiscFree.

### Algorithme en C

L'algorithme se découpe en quatre temps :

1. **Initialisation I²C** — ouvrir le contrôleur I²C, cibler l'adresse de l'ADXL345.
2. **Test de présence** — lecture du registre `DEVID` (0x00), doit renvoyer `0xE5`.
3. **Démarrage de la mesure** — écriture du bit `Measure` (0x08) dans le registre `POWER_CTL` (0x2D).
4. **Boucle de surveillance** :
   - lire `z` tous les ~50 ms (registres `DATAZ0`/`DATAZ1`, adresses 0x36/0x37) ;
   - si `z` franchit un seuil négatif (carte retournée face en bas) **et** qu'on n'est pas déjà en état « retourné », **envoyer une impulsion sur le PIO clear** (mise à `1` pendant ~10 ms puis retour à `0`) ;
   - ne réarmer la détection que lorsque la carte revient en position normale (`z ≥ 0`), pour éviter de déclencher plusieurs effacements sur un seul retournement.

> Seuil `Z_FLIP_THRESHOLD = -50` : sur la plage ±2 g codée sur 10 bits (1 g ≈ 256 LSB), cela correspond à environ −0,2 g, confortablement au-dessus du bruit sans attendre une orientation parfaitement horizontale.

### Code C prévu — `soft/app/main.c`

```c
#include <stdio.h>
#include <unistd.h>
#include <stdint.h>
#include "system.h"
#include "altera_avalon_pio_regs.h"
#include "altera_avalon_i2c.h"

#define ADXL345_ADDR          0x53      /* 7-bit (SDO = 0, voir annexe TP) */
#define ADXL345_REG_DEVID     0x00
#define ADXL345_REG_POWER_CTL 0x2D
#define ADXL345_REG_DATAZ0    0x36
#define ADXL345_DEVID         0xE5
#define ADXL345_MEASURE_BIT   0x08

#define CLEAR_PIO_BASE        PIO_1_BASE       /* second PIO = signal d'effacement */
#define Z_FLIP_THRESHOLD      (-50)            /* ~ -0,2 g                       */
#define POLL_PERIOD_US       50000             /* 50 ms entre deux lectures      */
#define CLEAR_PULSE_US       10000             /* impulsion d'effacement 10 ms   */

/* Ouverture du contrôleur I²C et ciblage de l'ADXL345. */
static ALT_AVALON_I2C_DEV_t * i2c_init(void)
{
    ALT_AVALON_I2C_DEV_t *dev = alt_avalon_i2c_open("/dev/i2c_0");
    if (dev == NULL) {
        printf("[ERR] ouverture I2C impossible\n");
        return NULL;
    }
    alt_avalon_i2c_master_target_set(dev, ADXL345_ADDR);
    return dev;
}

/* Lecture d'un registre 8 bits de l'ADXL345. */
static uint8_t adxl345_read_reg(ALT_AVALON_I2C_DEV_t *dev, uint8_t reg)
{
    uint8_t rx = 0;
    alt_avalon_i2c_master_tx_rx(dev, &reg, 1, &rx, 1, ALT_AVALON_I2C_NO_INTERRUPTS);
    return rx;
}

/* Écriture d'une valeur dans un registre 8 bits de l'ADXL345. */
static void adxl345_write_reg(ALT_AVALON_I2C_DEV_t *dev, uint8_t reg, uint8_t val)
{
    uint8_t buf[2] = { reg, val };
    alt_avalon_i2c_master_tx(dev, buf, 2, ALT_AVALON_I2C_NO_INTERRUPTS);
}

/* Lecture de l'axe Z sur 16 bits signés (LSB d'abord). */
static int16_t adxl345_read_z(ALT_AVALON_I2C_DEV_t *dev)
{
    uint8_t reg = ADXL345_REG_DATAZ0;
    uint8_t rx[2] = { 0, 0 };
    alt_avalon_i2c_master_tx_rx(dev, &reg, 1, rx, 2, ALT_AVALON_I2C_NO_INTERRUPTS);
    return (int16_t)((rx[1] << 8) | rx[0]);
}

int main(void)
{
    /* 1. Init I²C + présence ADXL345 */
    ALT_AVALON_I2C_DEV_t *i2c = i2c_init();
    if (i2c == NULL) return -1;

    if (adxl345_read_reg(i2c, ADXL345_REG_DEVID) != ADXL345_DEVID) {
        printf("[ERR] ADXL345 absent\n");
        return -1;
    }
    printf("[OK ] ADXL345 detecte\n");

    /* 2. Démarrage de la mesure */
    adxl345_write_reg(i2c, ADXL345_REG_POWER_CTL, ADXL345_MEASURE_BIT);
    usleep(100000);                              /* stabilisation ~100 ms       */

    /* 3. Surveillance + déclenchement de l'effacement */
    int was_flipped = 0;
    IOWR_ALTERA_AVALON_PIO_DATA(CLEAR_PIO_BASE, 0);

    while (1) {
        int16_t z = adxl345_read_z(i2c);

        if (z < Z_FLIP_THRESHOLD && !was_flipped) {
            /* Carte retournée → impulsion sur le PIO clear */
            IOWR_ALTERA_AVALON_PIO_DATA(CLEAR_PIO_BASE, 1);
            usleep(CLEAR_PULSE_US);
            IOWR_ALTERA_AVALON_PIO_DATA(CLEAR_PIO_BASE, 0);
            was_flipped = 1;
            printf("[CLR] effacement de l'ecran (z = %d)\n", z);
        } else if (z >= 0) {
            /* Carte revenue en position normale → réarmement */
            was_flipped = 0;
        }

        usleep(POLL_PERIOD_US);
    }
    return 0;
}
```

---

## 5. Bonus : effacer un trait en repassant dessus

### Origine

Ce bonus a été développé et validé en **TP FPGA mineur** sur la version hardware du télécran (compte rendu précédent : <https://github.com/MohamedReda2003/FPGA-Tutorials/blob/main/telecran/README.md>).

### Principe (rappel)

Sur la version de base du télécran, chaque pixel visité est écrit à `1`. Le bonus consiste à **écrire l'inverse de la valeur déjà stockée** (opération *toggle*) au lieu d'écrire systématiquement `1` :

- pixel éteint (`0`) → on écrit `1` → le pixel est **tracé** ;
- pixel allumé (`1`) → on écrit `0` → le pixel est **effacé**.

On peut ainsi **gommer un trait en le repassant à l'envers** avec l'encodeur, sans avoir à effacer tout l'écran.

### Implémentation en VHDL

La logique tient en deux lignes autour du processus de tracé :

```vhdl
s_fb_we    <= r_toggle_pending and s_pos_on_screen;
s_fb_wdata <= (0 => not s_fb_qa(0));   -- inverse de la valeur stockée
```

où `s_fb_qa` est la sortie du port A de la RAM dual-port (lecture à un cycle de latence). Le séquencement se fait sur deux cycles via le registre `r_toggle_pending` : cycle 1, on présente l'adresse du nouveau pixel et la RAM lit l'ancienne valeur ; cycle 2, on active `we` et on écrit `not o_q_a`.

| Étape | Mouvement | Pixel basculé | Nouvelle valeur |
|---|---|---|---|
| 1 | x : 0 → 1 | 1 | 1 (tracé) |
| 2 | x : 1 → 2 | 2 | 1 (tracé) |
| 3 | x : 2 → 1 (repassage) | 1 | 0 (effacé) |

### Conservation dans le TP majeur

Comme le télécran « hardware » est **réutilisé tel quel** depuis le mineur, ce bonus **reste actif** dans le projet Nios V : il n'y a rien à recoder côté C. Le tracé et l'effacement par repassage sont gérés entièrement par la logique VHDL du télécran (encodeurs → framebuffer dual-port → toggle).

Le Nios V n'intervient que sur **l'effacement global** (déclenché par retournement de la carte via le PIO clear), qui est orthogonal au bonus : les deux fonctionnalités cohabitent sur le même framebuffer sans interférence.

---

## 6. Conclusion

Le TP a permis :

- de prendre en main **Platform Designer** et la création d'un soft-processeur Nios V/m (processeur + mémoire on-chip + JTAG UART + PIO) ;
- de comprendre le **flow complet** : génération HDL → ajout du `.qip` au projet Quartus → instanciation dans un top-level VHDL → flash de la carte → compilation et exécution d'un programme C depuis RiscFree ;
- de découvrir les pièges classiques du Nios V : oubli du **Generate HDL**, **acceptation du `.qip`**, et surtout **placement de l'instanciation à l'intérieur de l'architecture** ;
- de préparer le code pour le chenillard ping-pong et pour l'écran magique piloté par accéléromètre.

**Ce qui a été validé sur carte :** Hello, world! via `juart-terminal`.

**Ce qui n'a pas pu être testé sur carte :** chenillard et écran magique, à cause de l'expiration de la **licence Quartus 30 jours** en milieu de TP. La procédure de génération de licence est documentée dans le sujet (<https://github.com/lfiack/ENSEA_2A_FPGA_Public/blob/main/majeure/3-tp/get_licence.md>) et reste à appliquer pour terminer la validation.

**Leçons retenues :**

1. Toujours **Generate HDL** dans Platform Designer avant de fermer — et **accepter la popup** quand on ajoute un `.qip` dans Quartus.
2. En VHDL, une **instanciation** se fait **entre `begin` et `end architecture`**, jamais en dehors.
3. Vérifier la **licence Quartus** au démarrage d'un TP : une version d'évaluation 30 jours peut expirer à tout moment.
4. En cas de blocage d'accès fichiers dans Quartus, **relocaliser** les dossiers plutôt que de chercher un problème de droits POSIX — c'est souvent un phénomène de sandboxing logiciel.

---

## 7. Auteurs

- **GARCIA Lucas**
- **ZHAR Mohamed Reda**

ENSEA · 2G2 TD1 TP1

TP FPGA Majeure — Soft-processeur Nios V : <https://github.com/lfiack/ENSEA_2A_FPGA_Public/blob/main/majeure/3-tp/fpga_adv_tp.md>

Projet télécran précédent (mineure) : <https://github.com/MohamedReda2003/FPGA-Tutorials/tree/main/telecran>
