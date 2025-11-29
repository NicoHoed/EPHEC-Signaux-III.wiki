# Reconnaissance de layout clavier

## reconnaissance ISO/ANSI

Sur le clavier nous detecton différent paramètre dont :


* Si il s'il agit d'un clavier Iso ou Ansi. 

Nous pouvons reconnaitre ce type de clavier par la forme de la touche enter
en Effet :

* si la forme du enter est un L inversé il s'agit la d'un clavier ISO 
* si il s'agit d'un rectangle il s'agit d'un ansi

le programme commence par détecter la position de la touche enter sur base de l'emplacement de la touche espace 

```bash
"ENTER_Y_TARGET_HR": 2.5,
"ENTER_Y_TOLERANCE_HR": 1.5,
```


puis elle regarde si la touche en question est : 

Ensuite, il vérifie si la touche identifiée est plus large que haute ou plus haute que large :

* plus large ==> ANSI
* plus haute ==> ISO

```bash
THRESHOLD_ENTER_RATIO_H_L_ISO = 1.2   
THRESHOLD_ENTER_RATIO_H_L_ANSI = 1.0
```