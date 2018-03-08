
***

# Getting ready for Py@Codette v2!

In cardul workshop-urilor de Python organizate de Codette, vom lucra cu anumite programe si tool-uri precum **Anaconda** sau **pyautogui**. Deoarece instalarea acestora nu este un proces intocmai fun si error-free ne-am gandit ca ar fi mult mai eficient ca voi, participantele, sa veniti direct cu laptop-urile pregatite de workshop, in loc sa pierdem timp si rabdare la inceputul zilei.

1. [Instalare pachet Anaconda](#1-instalare-pachet-anaconda)
    * [Linux](#11-anaconda-pentru-linux)
    * [Windows](#12-anaconda-pentru-windows)
2. [Instalare modul pyautogui](#2-instalare-modul-pyautogui)
    * [Linux](#21-pyautogui-pentru-linux)
    * [Windows](#22-pyautogui-pentru-windows)
3. [Instalare PyCharm](#3-instalare-pycharm)
    * [Linux](#31-pycharm-pentru-linux)
    * [Windows](#32-pycharm-pentru-windows)
4. [Instalare Python 2](#4-instalare-python-2)
    * [Linux](#41-python-2-pentru-linux)
    * [Windows](#42-python-2-pentru-windows)
5. [Instalare PyQt4](#5-instalare-pyqt4)
    * [Linux](#51-pyqt4-pentru-linux)
    * [Windows](#52-pyqt4-pentru-windows)

## 1. Instalare pachet Anaconda

### 1.1 Anaconda pentru Linux:

Link-ul de instalare se gaseste [aici](https://www.anaconda.com/download/).

Pas 1: Alegem sistemul de operare potrivit.
![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_1.png)

Pas 2: Downloadam ultima versiune, Python 3.6.
![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_2.png)

Pas 3: Save file.
![pas 3](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_3.png)

Pas 4: Asteptam.

.
.
.
.

Pas 5: Fisierul se gaseste in /home/username/Downloads. In poza de mai jos am dat comanda `pwd` pentru a imi afisa directorul curent si `cd Downloads` pentru a intra in directorul Downloads. Deoarece scriptul downloadat nu este executabil by default, va trebui sa ii modificam permisiunile folosind comanda `chmod 771 Anaconda3-5.0.1-Linux-x86_64.sh`, pentru ca mai apoi sa folosim comanda `./Anaconda3-5.0.1-Linux-x86_64.sh` pentru a il rula si a incepe instalarea efectiva.
![pas 5](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_5.png)

Pas 6: Se urmeaza instructiunile din terminal. Pentru o deschidere mai la indemana a programului, la ultima intrebare se raspunde cu "yes". Se inchide apoi terminalul.
![pas 6](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_6.png)

Pas 7: Se da comanda `jupyter-notebook` in noul terminal deschis. Pentru a incepe a scrie cod, apasam pe New -> Python 3.
![pas 7](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_linux_7.png)

Pas 8: `print('Henlo')`

### 1.2 Anaconda pentru Windows:

Link-ul de instalare se gaseste [aici](https://www.anaconda.com/download/).

Pas 1: Alegem sistemul de operare potrivit.
![pas1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_1.png)

Pas 2: Downloadam ultima versiune, Python 3.6.
![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_2.png)

Pas 3: Executabilul se gaseste in C://Users/username/Downloads. Se ruleaza executabilul.

Pas 4: Next, next, next...
![pas 4](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_4.png)

Pas 5: Asteptam
.
.
.
.

Pas 6: Se deschide **Anaconda Navigator**
![pas 6](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_6.png)

Pas 7: Alegem **Jupyter Notebook**
![pas 7](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_7.png)

Pas 8: Pentru a incepe a scrie cod, apasam pe New -> Python 3.
![pas 8](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Anaconda_windows_8.png)

Pas 9: `print('Henlo')`


## 2. Instalare modul pyautogui

### 2.1 pyautogui pentru Linux:

Pas 1: Se identifica locatia de instalare `conda` folosind comanda `whereis conda`. 
![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Pyautogui_linux_1.png)

Pas 2: Navigam in folderul de instalare `conda` folosind comanda `cd` urmata de calea catre directorul din output-ul comenzii de mai sus (obs: `conda` este executabilul. Directorul in care vrem sa ne aflam este `bin`)
![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Pyautogui_linux_2.png)

Pas 3: In folderul curent se ruleaza comanda `conda install -c conda-forge pyautogui`
![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Pyautogui_linux_3.png)

*Observatie:* Pentru a verifica instalarea modulului pyautogui, introduceti intr-o celula in Jupyter Notebook urmatoarea secventa de cod:

    import pyautogui
    
    pyautogui.moveTo(500,500)

Daca nu apare nici o eroare la rulare, totul este in regula. Vom invata imediat ce face aceasta comanda, daca nu v-ati dat deja seama :)

### 2.2 pyautogui pentru Windows:

Pas 1: Se deschide **Anaconda Prompt**
![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Pyautogui_windows_1.png)

Pas 2: Se ruleaza comanda `conda install -c conda-forge pyautogui`
![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Pyautogui_windows_2.png)

*Observatie:* Pentru a verifica instalarea modulului pyautogui, introduceti intr-o celula in Jupyter Notebook urmatoarea secventa de cod:

    import pyautogui
    
    pyautogui.moveTo(500,500)

Daca nu apare nici o eroare la rulare, totul este in regula. Vom invata imediat ce face aceasta comanda, daca nu v-ati dat deja seama :)

## 3. Instalare PyCharm

### 3.1 Pycharm pentru Linux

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

### 3.2 Pycharm pentru Windows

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

## 4. Instalare Python 2

### 4.1 Python 2 pentru Linux

In mod normal, python 2 este instalat by default pe Linux. Daca nu se poate rula comanda de la pasul 3.1.6, se executa urmatoarele comenzi: 

`sudo apt update`

`sudo apt dist-upgrade`

`sudo apt install python2.7 python-pip`


### 4.2 Python 2 pentru Windows

Link-ul de instalare se gaseste [aici](https://www.python.org/downloads/).

Pas 1: Se alege ultima versiune de Python 2:

![pas 1](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows1.JPG)

Pas 2: Se instaleaza "For all Users". Optional, se alege un folder de instalare in afara de cel default:

![pas 2](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows2.JPG)

Pas 3: Next next next....

![pas 3](https://github.com/codettero/Py-Codette/blob/master/wiki_stuff/Python2Windows3.JPG)

Pas 4: Finish :)

## 5. Instalare PyQt4

### 5.1 PyQt4 pentru Linux

Pas 1: Se executa comanda `sudo apt-get install python-qt4`

Pas 2: Se executa comanda `sudo apt-get install libqt4-dev`

### 5.2 PyQt4 pentru Windows

Link-ul de instalare se gaseste [aici](https://sourceforge.net/projects/pyqt/files/).

Pas 1: Lansam executabilul:

Pas 2: Next, I agree, next.... (optional, se alege un folder de instalare altul decat cel default):

Pas 3: Asteptam...

Pas 4: Done!