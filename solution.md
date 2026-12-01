---
title: "1.4 Python - Loops - Solution"
description: "Progresse sur les boucles for et while en Python, ainsi que sur les instructions break et continue."
show_toc: true
parent: "1.4 Python - Loops"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-4-python-loops/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 1

> Écris un programme qui calcule la somme des entiers entre 0 et 1000 (tous deux inclus) qui sont divisibles par 2 ou par 5, mais pas par 10.

```python
somme = 0

for nombre in range(0, 1001):
    if (nombre % 2 == 0 or nombre % 5 == 0) and nombre % 10 != 0:
        somme += nombre

print(somme)   # 250000
```

Un nombre est divisible par `d` lorsque le reste de sa division par `d` vaut 0 (`nombre % d == 0`).

## Mission 2

> Écris un programme qui compte le nombre de chiffres d'un nombre saisi par l'utilisateur.
>
> Par exemple, le nombre 987354 contient 6 chiffres.

```python
nombre = abs(int(input("Entre un nombre : ")))   # abs() ignore le signe moins

compteur = 1
while nombre >= 10:
    nombre //= 10      # on retire le dernier chiffre
    compteur += 1

print("Ce nombre contient", compteur, "chiffre(s)")
```

Tant que le nombre a au moins deux chiffres, on retire son dernier chiffre avec la division entière par 10. Le compteur démarre à 1 pour que `0` compte bien pour un chiffre.

## Mission 3

> Écris un programme qui calcule la factorielle d'un nombre positif choisi par l'utilisateur.
>
> Par exemple, la factorielle de 4 est égale à 4 × 3 × 2 × 1 = 24.

```python
nombre = int(input("Entre un nombre positif : "))

factorielle = 1
for i in range(1, nombre + 1):
    factorielle *= i

print("La factorielle de", nombre, "est égale à", factorielle)
```

Par convention, la factorielle de 0 vaut 1 : dans ce cas la boucle ne s'exécute pas et `factorielle` garde sa valeur de départ.

## Mission 4

> Écris un programme qui inverse les chiffres d'un nombre positif.
>
> Par exemple, 67531 devient 13576.

```python
nombre = int(input("Entre un nombre positif : "))

inverse = 0
while nombre > 0:
    dernier_chiffre = nombre % 10           # on récupère le dernier chiffre
    inverse = inverse * 10 + dernier_chiffre  # on l'ajoute à droite de l'inverse
    nombre //= 10                           # on le retire du nombre

print(inverse)
```

Avec 67531 : l'inverse vaut successivement 1, 13, 135, 1357 puis 13576.

## Mission 5

> Écris un programme utilisant une boucle `while` qui additionne les carrés des nombres entiers (en commençant par 1) tant que la somme reste inférieure ou égale à 300. Une fois que la somme dépasse 300, affiche la somme finale ainsi que le dernier nombre dont le carré a été ajouté.

```python
somme = 0
nombre = 0

while somme <= 300:
    nombre += 1
    somme += nombre ** 2

print("Somme finale :", somme)            # 385
print("Dernier nombre ajouté :", nombre)  # 10
```

1² + 2² + … + 9² = 285, ce qui est encore inférieur à 300. On ajoute donc 10² = 100, et la somme passe à 385.

## Mission 6

> Écris un programme qui affiche la table de multiplication de chaque nombre entre 1 et 10 (tous deux inclus) :
> - si le nombre est inférieur ou égal à 5, affiche ses multiplications par 1 jusqu'à 10 ;
> - sinon, affiche ses multiplications par 1 jusqu'à 5.
>
> Le résultat doit ressembler à ceci :

```python
for nombre in range(1, 11):
    if nombre <= 5:
        fin = 10
    else:
        fin = 5

    print("la table de multiplication de ", nombre)
    for multiplicateur in range(1, fin + 1):
        print(nombre * multiplicateur, end=" ")
    print()   # retour à la ligne après la table
    print()   # ligne vide entre deux tables
```

`end=" "` remplace le retour à la ligne de `print()` par une espace : tous les résultats d'une table s'affichent sur la même ligne.
