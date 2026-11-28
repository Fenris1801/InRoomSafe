# Driver BUZZER -- Grove BUZZER

Driver bas niveau (registres AVR, sans bibliothèque Arduino) pour produire des sons et des mélodies avec un buzzer sur le port D d'un ATmega328P (Arduino Uno).

Le son est généré **en logiciel** : la broche est inversée à intervalles réguliers pour produire un signal carré à la fréquence voulue (pas de timer ni d'interruption).

---

## Modules pris en charge

Tableau commun aux drivers [LED](../LED/README.md), [BUTTON](../BUTTON/README.md) et [BUZZER](../BUZZER/README.md). Les lignes en **gras** concernent ce driver.

| Module                       | Signal                         | Driver(s)            | Connecteur | Broche(s) AVR                 | Exemple(s) |
|------------------------------|--------------------------------|----------------------|------------|-------------------------------|------------|
| Grove - Red LED              | 1 sortie (LED)                 | LED                  | D4         | `PD4`                         | [BUTTON](../../exemples/BUTTON/main.cpp), [LOUDNESS](../../exemples/LOUDNESS/main.cpp) |
| Grove - Button               | 1 entrée (bouton)              | BUTTON               | D3         | `PD3`                         | [BUTTON](../../exemples/BUTTON/main.cpp) |
| Grove - Red LED Button       | 1 sortie (LED) + 1 entrée (bouton) | LED + BUTTON     | D2         | LED `PD2`, bouton `PD3`       | [LED](../../exemples/LED/main.cpp), [BOUTTONLED](../../exemples/BOUTTONLED/main.cpp) |
| **Grove - Buzzer**           | **1 sortie (signal carré)**    | **BUZZER**           | **D5**     | **`PD5`**                     | [BUZZER](../../exemples/BUZZER/main.cpp) |

> Un connecteur Grove `Dn` relie le fil **jaune** à `Dn` et le fil **blanc** à `Dn+1`. Le Grove - Red LED Button sur D2 occupe donc aussi D3 : il ne peut pas être branché en même temps qu'un Grove - Button sur D3.

---

## Fichiers

| Fichier      | Rôle                                         |
|--------------|----------------------------------------------|
| `buzzer.h`   | Déclaration de l'API et de la structure `Note` |
| `buzzer.cpp` | Implémentation (registres `DDRD`, `PORTD`, boucles de délai) |

---

## Câblage

| Module         | Fil Grove | Broche Arduino | Broche AVR | Fonction     |
|----------------|-----------|----------------|------------|--------------|
| Grove - Buzzer | Jaune     | D5             | `PD5`      | Signal       |
| Grove - Buzzer | Rouge     | 5V             | -          | Alimentation |
| Grove - Buzzer | Noir      | GND            | -          | Masse        |

**Prérequis :** `F_CPU` doit être défini à la compilation (le Makefile passe `-DF_CPU=16000000L`), sinon les fréquences et durées sont fausses.

---

## API

Les fonctions prennent un **masque de bits sur le port D**, construit avec `_BV()` :

```cpp
#define buzzer _BV(PD5)   // 0b00100000
```

### `struct Note`

```cpp
struct Note
{
    unsigned int freq;        // fréquence en Hz, 0 = silence
    unsigned int durationMs;  // durée en millisecondes
};
```

### `void buzzerInit(unsigned char buzzer)`

Configure la broche en sortie, à l'état bas (buzzer silencieux).

| Registre | Opération          | Effet               |
|----------|--------------------|---------------------|
| `DDRD`   | `DDRD \|= buzzer`  | Broche en **sortie** |
| `PORTD`  | `PORTD &= ~buzzer` | Broche à `0`        |

Les autres broches du port D ne sont pas modifiées.

### `void mksound(unsigned char buzzer, unsigned int freqHz, unsigned int durationMs)`

Joue un son de fréquence `freqHz` pendant `durationMs` ms. **Fonction bloquante.**

- Ne fait rien si `freqHz == 0` ou `durationMs == 0`.
- Demi-période : `_delay_loop_2(loops)` avec `loops = F_CPU / (8 * freqHz)` (4 cycles par itération, soit `F_CPU / (2 * freqHz)` cycles).
- Nombre d'inversions : `freqHz * durationMs * 2 / 1000`.
- La broche est remise à `0` à la fin.

`loops` est plafonné à `0xFFFF` : la **fréquence minimale** est d'environ **31 Hz** à 16 MHz. En dessous, le son sort plus aigu que demandé.

### `void playMelody(unsigned char buzzer, const Note melody[], unsigned char length)`

Joue les `length` notes du tableau `melody` dans l'ordre. **Fonction bloquante.**

- Une note avec `freq == 0` est un **silence** de `durationMs` ms.
- `length` est un `unsigned char` : 255 notes maximum.

---

## Exemples d'utilisation

### Grove - Buzzer : son d'erreur

Voir [exemples/BUZZER](../../exemples/BUZZER/main.cpp).

```cpp
#include <avr/io.h>
#include <util/delay.h>
#include "BUZZER/buzzer.h"

#define buzzer _BV(PD5)   // Grove - Buzzer sur D5

const Note errorSound[] = {
    {150, 150},
    {0,    60},   // silence
    {150, 150},
    {0,    60},
    {110, 700},
};

const unsigned char errorSoundLength = sizeof(errorSound) / sizeof(errorSound[0]);

int main(void)
{
    buzzerInit(buzzer);

    while (1)
    {
        playMelody(buzzer, errorSound, errorSoundLength);
        _delay_ms(2000);
    }
}
```

### Grove - Buzzer : bip simple

```cpp
mksound(buzzer, 1000, 200);   // 1 kHz pendant 200 ms
```

---

## Compilation

Le driver doit être listé dans la variable `DRIVERS` du Makefile de l'exemple :

```makefile
DRIVERS_DIR=../../drivers
DRIVERS=BUZZER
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

### 1. Fonctions bloquantes

`mksound()` et `playMelody()` occupent le CPU pendant toute la durée du son : impossible de lire un bouton ou un capteur en même temps. Pour un son en tâche de fond, il faudrait passer par un timer matériel (par exemple Timer0 en mode CTC sur `OC0B` = `PD5`).

### 2. Précision de la fréquence

Le temps de la boucle (`PORTD ^= buzzer`, décrément) s'ajoute à chaque demi-période : la fréquence réelle est légèrement plus basse que demandée, surtout dans les aigus. Les interruptions actives allongent aussi le son.

### 3. Mélodies en RAM

Les tableaux `const Note[]` sont copiés en RAM au démarrage (2 Ko seulement sur l'ATmega328P, 4 octets par note). Pour de longues mélodies, les placer en flash avec `PROGMEM` (nécessite d'adapter `playMelody()` avec `pgm_read_word`).

### 4. Port D uniquement

Le driver accède en dur à `DDRD` / `PORTD` : le buzzer doit être sur `PD0`-`PD7` (D0-D7). Éviter `PD0` / `PD1`, utilisées par l'UART (téléversement et port série).

### 5. Ordre des `init`

`ledInit()` exécute `PORTD = 0;` : sans effet gênant ici (le buzzer est déjà à `0`), mais à garder en tête si d'autres périphériques partagent le port D (voir [LED](../LED/README.md)).

---

## Résumé

| Fonction                              | Registres touchés | Effet              |
|---------------------------------------|-------------------|--------------------|
| `buzzerInit(buzzer)`                  | `DDRD`, `PORTD`   | Sortie à `0`       |
| `mksound(buzzer, freqHz, durationMs)` | `PORTD`           | Son (bloquant)     |
| `playMelody(buzzer, melody, length)`  | `PORTD`           | Mélodie (bloquant) |
