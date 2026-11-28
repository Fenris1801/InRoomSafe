# Driver BUTTON -- Grove Button / Grove LED Button

Driver bas niveau (registres AVR, sans bibliothèque Arduino) pour lire l'état d'un ou plusieurs boutons sur le port D d'un ATmega328P (Arduino Uno).

> Ce driver gère uniquement **le bouton**. La LED rouge du Grove - Red LED Button se pilote avec le driver [LED](../LED/README.md).

---

## Modules pris en charge

Tableau commun aux drivers [LED](../LED/README.md), [BUTTON](../BUTTON/README.md) et [BUZZER](../BUZZER/README.md). Les lignes en **gras** concernent ce driver.

| Module                       | Signal                         | Driver(s)            | Connecteur | Broche(s) AVR                 | Exemple(s) |
|------------------------------|--------------------------------|----------------------|------------|-------------------------------|------------|
| Grove - Red LED              | 1 sortie (LED)                 | LED                  | D4         | `PD4`                         | [BUTTON](../../exemples/BUTTON/main.cpp), [LOUDNESS](../../exemples/LOUDNESS/main.cpp) |
| **Grove - Button**           | **1 entrée (bouton)**          | **BUTTON**           | **D3**     | **`PD3`**                     | [BUTTON](../../exemples/BUTTON/main.cpp) |
| **Grove - Red LED Button**   | 1 sortie (LED) + **1 entrée (bouton)** | LED + **BUTTON** | **D2**   | LED `PD2`, **bouton `PD3`**   | [LED](../../exemples/LED/main.cpp), [BOUTTONLED](../../exemples/BOUTTONLED/main.cpp) |
| Grove - Buzzer               | 1 sortie (signal carré)        | BUZZER               | D5         | `PD5`                         | [BUZZER](../../exemples/BUZZER/main.cpp) |

> Un connecteur Grove `Dn` relie le fil **jaune** à `Dn` et le fil **blanc** à `Dn+1`. Le Grove - Red LED Button sur D2 occupe donc aussi D3 : il ne peut pas être branché en même temps qu'un Grove - Button sur D3.

---

## Fichiers

| Fichier      | Rôle                                               |
|--------------|----------------------------------------------------|
| `button.h`   | Déclaration de l'API                               |
| `button.cpp` | Implémentation (registres `DDRD`, `PORTD`, `PIND`) |

---

## Câblage

| Module                 | Fil Grove | Broche Arduino | Broche AVR | Fonction            | Driver   |
|------------------------|-----------|----------------|------------|---------------------|----------|
| Grove - Button         | Jaune     | D3             | `PD3`      | Bouton              | `BUTTON` |
| Grove - Red LED Button | Jaune     | D2             | `PD2`      | LED rouge           | `LED`    |
| Grove - Red LED Button | Blanc     | D3             | `PD3`      | Bouton              | `BUTTON` |
| (tous)                 | Rouge     | 5V             | -          | Alimentation        | -        |
| (tous)                 | Noir      | GND            | -          | Masse               | -        |

**Logique du bouton : active à l'état bas.** La broche est à `1` au repos (pull-up) et passe à `0` quand on appuie. Le driver inverse cette logique pour que `btnIsPressed()` renvoie `1` quand le bouton est appuyé.

---

## API

Toutes les fonctions prennent un **masque de bits sur le port D**, construit avec `_BV()` :

```cpp
#define bluebtn _BV(PD3)   // 0b00001000
```

### `void btnInit(unsigned char btn)`

Configure la (ou les) broche(s) du bouton en entrée avec pull-up interne.

| Registre | Opération       | Effet                                       |
|----------|-----------------|---------------------------------------------|
| `DDRD`   | `DDRD &= ~btn`  | Broche en **entrée**                        |
| `PORTD`  | `PORTD \|= btn` | Active la **résistance de pull-up** interne |

Les autres broches du port D ne sont pas modifiées.

### `unsigned char btnIsPressed(unsigned char btn)`

Lit l'état instantané du bouton.

| Retour | Signification                 |
|--------|-------------------------------|
| `1`    | Bouton appuyé (broche à `0`)  |
| `0`    | Bouton relâché (broche à `1`) |

Implémentation : `return !(PIND & btn);`

> Si `btn` contient plusieurs broches, la fonction renvoie `1` dès qu'**au moins une** est à `0`.

---

## Exemples d'utilisation

### Grove - Red LED Button : le bouton bascule sa propre LED

Voir [exemples/BOUTTONLED](../../exemples/BOUTTONLED/main.cpp).

```cpp
#include <avr/io.h>
#include "BUTTON/button.h"
#include "LED/led.h"

#define btn    _BV(PD3)   // bouton du module (fil blanc)
#define redLed _BV(PD2)   // LED du module (fil jaune)

int main(void)
{
    ledInit(redLed);   // d'abord la LED (voir "Points d'attention")
    btnInit(btn);

    while (1)
    {
        if (btnIsPressed(btn))
            toggleLed(redLed);
    }
}
```

### Grove - Button + Grove - Red LED

Voir [exemples/BUTTON](../../exemples/BUTTON/main.cpp). Même code, avec le bouton sur D3 et la LED sur D4 :

```cpp
#define btn    _BV(PD3)   // Grove - Button sur D3
#define redLed _BV(PD4)   // Grove - Red LED sur D4
```

---

## Compilation

Le driver doit être listé dans la variable `DRIVERS` du Makefile de l'exemple :

```makefile
DRIVERS_DIR=../../drivers
DRIVERS=BUTTON LED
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

### 1. `ledInit()` écrase le pull-up du bouton

`ledInit()` exécute `PORTD = 0;`, ce qui **remet à zéro tout le port D**, y compris le bit de pull-up activé par `btnInit()`. Dans les exemples actuels, `btnInit()` est appelé **avant** `ledInit()` : le pull-up interne est donc désactivé.

- **Contournement :** appeler `ledInit()` **avant** `btnInit()`.
- **Correction conseillée dans le driver LED :** remplacer `PORTD = 0;` par `PORTD &= ~led;`.

### 2. Pas d'anti-rebond (debounce)

`btnIsPressed()` lit l'état brut de la broche. Un appui mécanique génère plusieurs transitions pendant quelques millisecondes, et tant que le bouton est maintenu la fonction renvoie `1` à chaque appel. Dans une boucle sans délai, la LED bascule donc en continu pendant l'appui (comportement visible dans `exemples/BOUTTONLED`).

Pour détecter un **appui unique**, détecter le front et ajouter un délai :

```cpp
#include <util/delay.h>

unsigned char previous = 0;

while (1)
{
    unsigned char current = btnIsPressed(btn);
    if (current && !previous)      // front montant : nouvel appui
    {
        toggleLed(redLed);
        _delay_ms(20);             // laisse passer les rebonds
    }
    previous = current;
}
```

### 3. Port D uniquement

Le driver accède en dur à `DDRD` / `PORTD` / `PIND` : le bouton doit être sur `PD0`-`PD7` (D0-D7). Éviter `PD0` / `PD1`, utilisées par l'UART (téléversement et port série).

---

## Résumé

| Fonction            | Registres touchés | Effet / retour             |
|---------------------|-------------------|----------------------------|
| `btnInit(btn)`      | `DDRD`, `PORTD`   | Entrée + pull-up           |
| `btnIsPressed(btn)` | `PIND` (lecture)  | `1` appuyé / `0` relâché   |
