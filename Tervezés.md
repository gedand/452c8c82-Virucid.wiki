- [UML Komponensdiagram](#uml-komponensdiagram)
- [UML Szekvenciadiagramok](#uml-szekvenciadiagramok)
  * [Bejelentkezés](#bejelentkezés)
  * [Regisztráció](#regisztráció)
  * [CAFF fájlfeltöltés](#caff-fájlfeltöltés)
  * [CAFF letöltés](#caff-letöltés)
  * [CAFF törlése](#caff-törlése)
  * [Keresés](#keresés)
  * [Kommentelés](#kommentelés)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# UML Komponensdiagram

A rendszer több komponensből áll, amelyeket az alábbi ábra szemléltet:

<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/komponensdiagram.png" alt="Komponens diagram" width="50%" height="50%">

A rendszer összesen hét interfészt nyújt a felhasználók számára:
* Regisztráció: Ezen az interfészen tudják az új felhasználók az új fiókjukat létrehozni.
* Bejelentkezés: A felhasználó ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* Adat módosítása: Az adminisztrátorok ezen az interfészen keresztül tudják módosítani a módosítható adatokat.
* Kép törlés: Az adminisztrátorok ezen az interfészen keresztül tudják törölni a törölhető adatokat.
* Megjegyzés hozzáfűzés: A felhasználók ezen az interfészen tudnak megjegyzéseket hozzáfűzni a fájlokhoz.
* Keresés: A felhasználók ezen az interfészek tudnak keresni a fájlok között.
* Fájl feltöltés: A felhasználók ezen az interfészen tudnak fájlokat feltölteni a rendszerbe.
* Fájl letöltés: A felhasználók ezen az interfészen tudnak fájlokat letölteni a rendszerből a saját számítógépükre. 

A felhasználói adatokat a felhasználói adatbázisban tároljuk. Az adatok lekérdezéséhez egy különálló logikai komponenst fogunk megvalósítani. A feltöltött CAFF fájlok tárolása és kezelése egy hasonló séma szerint lesz implementálva. A két logikai komponens között külön interfészt hozunk létre, mivel CAFF kezelőben végrehajtott módosításokhoz ellenőriznünk kell a felhasználó szerepkörét.

# UML Szekvenciadiagramok

## Bejelentkezés
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia2.jpg" alt="Szekvenciadiagram" width="40%" height="40%">

## Regisztráció
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia3.jpg" alt="Szekvenciadiagram" width="40%" height="40%">

## CAFF fájlfeltöltés
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia1.jpg" alt="Szekvenciadiagram" width="40%" height="40%">

## CAFF letöltés
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia4.png" alt="Szekvenciadiagram" width="40%" height="40%">

## CAFF törlése
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia7.png" alt="Szekvenciadiagram" width="40%" height="40%">

## Keresés
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia6.png" alt="Szekvenciadiagram" width="40%" height="40%">

## Kommentelés
<img src="https://github.com/gedand/452c8c82-Virucid/blob/main/images/szekvencia5.png" alt="Szekvenciadiagram" width="40%" height="40%">