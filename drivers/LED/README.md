# Driver LED -- Grove Red LED / Grove Red LED Button

Driver bas niveau (registres AVR, sans bibliothèque Arduino) pour piloter une ou plusieurs LED sur le port D d'un ATmega328P (Arduino Uno).

---

## Modules pris en charge

Tableau commun aux drivers [LED](../LED/README.md), [BUTTON](../BUTTON/README.md) et [BUZZER](../BUZZER/README.md). Les lignes en **gras** concernent ce driver.

| Module                       | Signal                         | Driver(s)            | Connecteur | Broche(s) AVR                 | Exemple(s) |
|------------------------------|--------------------------------|----------------------|------------|-------------------------------|------------|
| **Grove - Red LED**          | **1 sortie (LED)**             | **LED**              | **D4**     | **`PD4`**                     | [BUTTON](../../exemples/BUTTON/main.cpp), [LOUDNESS](../../exemples/LOUDNESS/main.cpp) |
| Grove - Button               | 1 entrée (bouton)              | BUTTON               | D3         | `PD3`                         | [BUTTON](../../exemples/BUTTON/main.cpp) |
| **Grove - Red LED Button**   | **1 sortie (LED)** + 1 entrée (bouton) | **LED** + BUTTON | **D2**   | **LED `PD2`**, bouton `PD3`   | [LED](../../exemples/LED/main.cpp), [BOUTTONLED](../../exemples/BOUTTONLED/main.cpp) |
| Grove - Buzzer               | 1 sortie (signal carré)        | BUZZER               | D5         | `PD5`                         | [BUZZER](../../exemples/BUZZER/main.cpp) |

> Un connecteur Grove `Dn` relie le fil **jaune** à `Dn` et le fil **blanc** à `Dn+1`. Le Grove - Red LED Button sur D2 occupe donc aussi D3 : il ne peut pas être branché en même temps qu'un Grove - Button sur D3.

---

## Fichiers

| Fichier   | Rôle                                       |
|-----------|--------------------------------------------|
| `led.h`   | Déclaration de l'API                       |
| `led.cpp` | Implémentation (registres `DDRD`, `PORTD`) |

---

## Câblage

| Module                 | Fil Grove | Broche Arduino | Broche AVR | Fonction   |
|------------------------|-----------|----------------|------------|------------|
| Grove - Red LED        | Jaune     | D4             | `PD4`      | LED rouge  |
| Grove - Red LED Button | Jaune     | D2             | `PD2`      | LED rouge  |
| (tous)                 | Rouge     | 5V             | -          | Alimentation |
| (tous)                 | Noir      | GND            | -          | Masse      |

**Logique : active à l'état haut.** Broche à `1` = LED allumée, broche à `0` = LED éteinte.

---

## API

Toutes les fonctions prennent un **masque de bits sur le port D**, construit avec `_BV()` :

```cpp
#define redLed _BV(PD2)   // 0b00000100
```

Un masque peut regrouper plusieurs LED : `_BV(PD2) | _BV(PD4)`.

### `void ledInit(unsigned char led)`

Configure la (ou les) broche(s) en sortie et éteint les LED.

| Registre | Opération      | Effet                                                    |
|----------|----------------|----------------------------------------------------------|
| `DDRD`   | `DDRD \|= led` | Broche en **sortie**                                     |
| `PORTD`  | `PORTD = 0`    | Met **tout le port D** à `0` (voir "Points d'attention") |

### `void switchLedOnOff(unsigned char led, unsigned char onOff)`

Allume ou éteint la LED.

| `onOff`        | Opération       | Effet       |
|----------------|-----------------|-------------|
| différent de 0 | `PORTD \|= led` | LED allumée |
| `0`            | `PORTD &= ~led` | LED éteinte |

### `void toggleLed(unsigned char led)`

Inverse l'état de la LED : `PORTD ^= led;`

---

## Exemples d'utilisation

### Grove - Red LED Button : clignotement

Voir [exemples/LED](../../exemples/LED/main.cpp).

```cpp
#include <avr/io.h>
#include <util/delay.h>
#include "LED/led.h"

#define redLed _BV(PD2)   // LED du Grove - Red LED Button sur D2

int main(void)
{
    ledInit(redLed);

    while (1)
    {
        switchLedOnOff(redLed, 1);
        _delay_ms(500);
        switchLedOnOff(redLed, 0);
        _delay_ms(500);
    }
}
```

### Grove - Red LED : témoin piloté par un autre module

Avec le Grove - Red LED sur D4, il suffit de changer le masque :

```cpp
#define redLed _BV(PD4)   // Grove - Red LED sur D4
```

Pour l'utilisation avec un bouton (Grove - Button ou bouton du Grove - Red LED Button), voir le driver [BUTTON](../BUTTON/README.md).

---

## Compilation

Le driver doit être listé dans la variable `DRIVERS` du Makefile de l'exemple :

```makefile
DRIVERS_DIR=../../drivers
DRIVERS=LED
INCLUDES=-I. -I${DRIVERS_DIR}
```

Puis depuis le dossier de l'exemple :

```sh
make          # compile -> Build/<PROGRAM>.hex
make upload   # flashe la carte (PORT=COM3 par défaut)
make clean
```

---

## Points d'attention

### 1. `ledInit()` remet tout le port D à zéro

`PORTD = 0;` n'agit pas seulement sur la LED : il éteint toutes les autres sorties du port D et **désactive les pull-up** des entrées déjà configurées (par exemple le bouton initialisé par `btnInit()`).

- **Contournement :** appeler `ledInit()` **avant** les autres `xxxInit()` du port D.
- **Correction conseillée :** remplacer `PORTD = 0;` par `PORTD &= ~led;`.

### 2. Port D uniquement

Le driver accède en dur à `DDRD` / `PORTD` : la LED doit être sur `PD0`-`PD7` (D0-D7). Éviter `PD0` / `PD1`, utilisées par l'UART (téléversement et port série).

### 3. Courant

Une broche de l'ATmega328P fournit au maximum 40 mA (20 mA recommandé). Une LED nue doit avoir sa résistance de limitation ; les modules Grove l'intègrent déjà.

---

## Résumé

| Fonction                     | Registres touchés | Effet                |
|------------------------------|-------------------|----------------------|
| `ledInit(led)`               | `DDRD`, `PORTD`   | Sortie + LED éteinte |
| `switchLedOnOff(led, onOff)` | `PORTD`           | Allume / éteint      |
| `toggleLed(led)`             | `PORTD`           | Inverse l'état       |
