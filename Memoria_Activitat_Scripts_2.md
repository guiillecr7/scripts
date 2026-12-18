# Activitat de scripts Bash

**Alumne:** Guillermo Solernou
**Entorn:** Zorin OS (VirtualBox), usuari `guille`, scripts a `/scripts_examen`

> Totes les captures són pròpies. Aquesta memòria documenta els tres scripts de les captures aportades.

---

## 1. `check_root.sh`: comprovació de privilegis de root

**Què fa:** comprova amb `$(id -u)` si l'script s'executa com a root. Si no ho és, mostra un error i surt amb codi 1. Si ho és, mostra l'usuari actual i el directori de treball (`$PWD`) i surt amb codi 0.

**Codi:**

```bash
#!/bin/bash

if [ "$(id -u)" -ne 0 ]; then
   echo "ERROR: Aquest script requereix  privilegis de root."
   exit 1
fi

echo "Usuari actual: $(whoami) (UID: $(id -u))"
echo "Directori de treball: $PWD"
exit 0
```

![Codi de check_root.sh](captures/01_check_root_codi_font.png)

**Proves i resultat:**

| Execució | Resultat observat |
|---|---|
| `./check_root.sh` (usuari normal) | Mostra el missatge d'error de privilegis. |
| `sudo ./check_root.sh` | Mostra `Usuari actual: root (UID: 0)` i `Directori de treball: /scripts_examen`. |

![Execució de check_root.sh](captures/02_check_root_execucio.png)

**Incidència:** el primer `chmod +x check_root.sh` va fallar amb `Operación no permitida`, perquè el fitxer s'havia creat amb `sudo nano` i pertany a root. Es va resoldre amb `sudo chmod +x check_root.sh`.

**Conclusió:** l'script distingeix entre usuari normal i root, i com a root mostra l'usuari i el directori de treball.

---

## 2. `check_space.sh`: validació d'un directori i càlcul d'espai

**Què fa:** rep un directori com a argument. Si no es passa cap argument, surt amb codi 1; si el directori no existeix, surt amb codi 2. Si és correcte, calcula l'espai amb `du -sh` i el mostra.

**Codi:**

```bash
#!/bin/bash

if [ "$#" -ne 1 ]; then
   echo "ERROR:CAL INDICAR UN DIRECTORI."
   exit 1
fi

directori="$1"

if [ ! -d "$directori" ]; then
   echo "ERROR:EL DIRECTORI INDICAT NO EXISTEIX."
   exit 2
fi

espai=$(du -sh "$directori" | awk '{print $1}')
echo "L'espai ocupat pel directori $directori és de $espai bytes."
exit 0
```

![Codi de check_space.sh](captures/03_check_space_codi_font.png)

**Proves i resultat:**

| Execució | Resultat observat |
|---|---|
| `./check_space.sh` (sense argument) | Error: cal indicar un directori. |
| `./check_space.sh /ruta/no/existente` | Error: el directori indicat no existeix. |
| `./check_space.sh /etc` | `L'espai ocupat pel directori /etc és de 15M bytes.` |

![Execució de check_space.sh](captures/04_check_space_execucio.png)

**Observació:** en l'execució sobre `/etc` apareixen avisos de `Permiso denegado` de `du` per a subdirectoris protegits (`/etc/ssl/private`, `/etc/credstore`, etc.), perquè l'script s'ha executat sense privilegis de root. L'espai mostrat és el dels fitxers que `du` ha pogut llegir.

**Conclusió:** l'script valida els dos casos d'error i calcula l'espai d'un directori vàlid.

---

## 3. `crea_usuari.sh`: creació d'un usuari amb validacions

**Què fa:** crea un usuari (`$1`) amb contrasenya (`$2`). Valida els privilegis de root (codi 1), que hi hagi exactament 2 arguments (codi 2) i que l'usuari no existeixi (codi 3). Si tot és correcte, el crea amb `useradd -m -s /bin/bash`, hi assigna la contrasenya amb `chpasswd` i surt amb codi 0.

**Codi:**

```bash
#!/bin/bash

if [ "$(id -u)" -ne 0 ]; then
   echo "ERROR: Aquest script requereix privilegis de superusuari."
   exit 1
fi

if [ "$#" -ne 2 ]; then
   echo "Ús: ./crea_usuari.sh <usuari> <contrasenya>"
   exit 2
fi

usuari="$1"
contrasenya="$2"

if id "$usuari" &>/dev/null; then

   echo "L'usuari $usuari ja existeix al sistema."
   exit 3
fi

useradd -m -s /bin/bash "$usuari"
echo "$usuari:$contrasenya" | chpasswd
echo "usuari $usuari creat correctament."
exit 0
```

![Codi de crea_usuari.sh](captures/05_crea_usuari_codi_font.png)

**Proves i resultat** (cada codi de retorn es comprova amb `echo $?`):

| Execució | Resultat observat | Codi |
|---|---|---|
| `./crea_usuari.sh alumne_test pass1234` (sense sudo) | Error de privilegis de superusuari. | 1 |
| `sudo ./crea_usuari.sh alumne_test` (1 argument) | `Ús: ./crea_usuari.sh <usuari> <contrasenya>` | 2 |
| `sudo ./crea_usuari.sh alumne_test pass1234` | `usuari alumne_test creat correctament.` | 0 |
| `sudo ./crea_usuari.sh alumne_test pass1234` (repetit) | `L'usuari alumne_test ja existeix al sistema.` | 3 |

Verificació de l'usuari creat:

```
$ id alumne_test
uid=1001(alumne_test) gid=1001(alumne_test) grupos=1001(alumne_test)
$ ls -ld /home/alumne_test
drwxr-x--- 3 alumne_test alumne_test 4096 dic 16 19:31 /home/alumne_test
```

![Execució i verificació de crea_usuari.sh](captures/06_crea_usuari_execucio.png)

**Conclusió:** els quatre camins de l'script (1, 2, 3 i 0) funcionen amb els codis de retorn esperats, i `id` i `ls -ld` confirmen que l'usuari i el seu directori personal s'han creat.

---

## Fonts consultades

- Enunciat de l'activitat.
- Pàgines del manual de `id`, `du`, `useradd`, `chpasswd` i `bash`.

## Declaració d'ús d'IA

He utilitzat **Claude (Anthropic)** per organitzar les captures pròpies i redactar el text d'explicació d'aquesta memòria. Els scripts i les proves s'han fet al meu equip.

*(Si has fet servir IA per escriure o corregir els scripts, afegeix-ho aquí.)*
