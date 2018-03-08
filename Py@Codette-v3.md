
***

# Getting ready for Py@Codette v3!

In cardul workshop-urilor de Python organizate de Codette, vom lucra cu anumite programe si tool-uri precum **Pycharm** sau **PyQt**. Deoarece instalarea acestora nu este un proces intocmai fun si error-free ne-am gandit ca ar fi mult mai eficient ca voi, participantele, sa veniti direct cu laptop-urile pregatite de workshop, in loc sa pierdem timp si rabdare la inceputul zilei.

1. [Instalare PyCharm](#1-instalare-pycharm)
    * [Linux](#11-pycharm-pentru-linux)
    * [Windows](#12-pycharm-pentru-windows)
2. [Instalare Python 2](#2-instalare-python-2)
    * [Linux](#21-python-2-pentru-linux)
    * [Windows](#22-python-2-pentru-windows)
3. [Instalare PyQt](#3-instalare-pyqt)
    * [Linux](#31-pyqt4-pentru-linux)
    * [Windows](#32-pyqt5-pentru-windows)

## 1. Instalare PyCharm

### 1.1 Pycharm pentru Linux

Pas 1: Dam comanda urmatoare: `sudo add-apt-repository ppa:mystic-mirage/pycharm` . (Output-ul comenzii poate fi diferit in functie de acualitatea sistemului de operare)
![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmLinux1.png)

Pas 2: Dam comenzile urmatoare: `sudo apt update` si `sudo apt install pycharm-community`
![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmLinux2.png)

Pas 3: Se deschide Pycharm dand comanda `pycharm-community`

Pas 4: Se alege interpretorul python 2.7 atunci cand cream un proiect nou:
![pas 4](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmLinux4.png)

Pas 5: Se adauga un nou fisier python la proiectul nou creat:
![pas 5](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmLinux5.png)

Pas 6: Hello Python!
![pas 6](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmLinux6.png)

### 1.2 Pycharm pentru Windows

Link-ul de instalare se gaseste [aici](https://www.jetbrains.com/pycharm/download/download-thanks.html?platform=windows&code=PCC).

Pas 1: Lansam executabilul:

![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows1.JPG)

Pas 2: Next next next.... (optional, se alege un folder de instalare altul decat cel default):

![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows2.JPG)

Pas 3: Se alege tipul de launcher potrivit in comformitate cu arhitectura procesorului:

![pas 3](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows3.JPG)

Pas 4: Install..:

![pas 4](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows4.JPG)

Pas 5: Finish: 

![pas 5](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows5.JPG)

Pas 6: La prima rulare, se alege "Do not import settings", daca nu ati mai avut PyCharm instalat:

![pas 6](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows6.JPG)

Pas 7: Se creeaza un proiect, iar in folderul proiectului se adauga un nou fisier Python: 

![pas 7](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows7.jpg)

Pas 8: Hello, Python! -- daca exista erori la rulare, vezi [4.2](#42-pycharm-pentru-windows):

![pas 8](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PycharmWindows8.JPG)

## 2. Instalare Python 2

### 2.1 Python 2 pentru Linux

In mod normal, python 2 este instalat by default pe Linux. Daca nu se poate rula comanda de la pasul 1.1.6, se executa urmatoarele comenzi: 

`sudo apt update`

`sudo apt dist-upgrade`

`sudo apt install python2.7 python-pip`


### 2.2 Python 2 pentru Windows

Link-ul de instalare se gaseste [aici](https://www.python.org/downloads/).

Pas 1: Se alege ultima versiune de Python 2:

![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows1.JPG)

Pas 2: Se instaleaza "For all Users". Optional, se alege un folder de instalare in afara de cel default:

![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows2.JPG)

Pas 3: Next next next....

![pas 3](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows3.JPG)

Pas 4: Finish :)

## 3. Instalare PyQt

### 3.1 PyQt4 pentru Linux

Pas 1: Se executa comanda `sudo apt-get install python-qt4`

Pas 2: Se executa comanda `sudo apt-get install libqt4-dev`

### 3.2 PyQt5 pentru Windows

Pas 1: Se copiaza continutul [acestui fisier](https://raw.githubusercontent.com/codettero/Py-Codette/master/wiki_stuff/get-pip%20(1).py) intr-un document notepad pe care il numim `pip.py` si il salvam ca "All files"

![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PyQt_Windows_1.JPG)

Pas 2: Se deschide command prompt ca administrator si se navigheaza in folderul in care am salvat fisierul `pip.py` de mai sus, folosind comanda `cd cale\catre\fisier` (output-ul comenzii ar trebui sa fie diferit decat cel din figura)

![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PyQt_Windows_2.JPG)

Pas 3: Se efectueaza comanda `pip install PyQt5`(output-ul comenzii ar trebui sa fie diferit decat cel din figura, daca nu ati mai lucrat cu PyQt5 pana acum -- ar trebui sa inceapa procesul de instalare a pachetului)

![pas 3](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PyQt_Windows_3.JPG)

Pas 4: In Pycharm, se creaza un nou fisier .py si se scrie urmatoarea linie de cod `import PyQt5`, dupa care se ruleaza. Daca nu apar erori, pachetul a fost instalat cu succes.

![pas 4](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/PyQt_Windows_4.JPG)



