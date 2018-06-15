# Logistic Regression

Regresia Logistică este o metodă preluată din statistică, pe care o avem printre primele aleger atunci când vine vorba de clasificarea binară a unor date. Un exemplu clasic și cu care "o să ne jucăm la workshop" este cel al detecției de spam. Evident că asta e o problemă de clasificare binară (este/nu este spam sau, altfel pusă problema: este spam sau este ham).
Așa că o să intrăm într-o prezentare high-level a acestei metode (LR pe scurt), căci noi ne vom folosi de implementarea ei din bilbioteci, prin urmare nu este impus, beginneri fiind, să mergem așa departe cu interpretările într-un workshop de 6 ore.

Vom mai posta materiale mai detaliate despre asta, post-workshop.

## Funcția Logistică

De matematică nu avem cum să scăpăm în întregime. Doar... hei! Vorbim despre o metodă din Machine Learning, ce a fost preluată din zona de statistică. Iar inima LR pulsează matematică; mai precis, funcția asta despre care vorbim acum și a cărei imagini o aveți mai jos:

<img align=left src="https://3qeqpr26caki16dnhd19sv6by6v-wpengine.netdna-ssl.com/wp-content/uploads/2016/03/Logistic-Function.png"> 

Funcția din inima LR, este numită, în literatura de specialitate, **funcția sigmoidă** și se trasează în formă de "S", după cum se poate vedea în grafic. Această funcție a fost dezvoltată în zona de statistică pentru a descrie creșterea rapidă a populației în ecologie, cu maximizare la capacitatea mediului. Sigmoida primește orice număr real și îl mapează în intervalul [0, 1].

Formula după care calculăm sigmoida este:

**1 / (1 + e^-value)**

Aici e este baza logaritmului natural  (numărul lui Euler) iar value este valoarea pe care vrei tu de fapt să o transformi. Ce vedem noi alături este un grafic al intervalului [-5, 5], trecut prin sigmoidă și mapat în [0, 1].

nput values (x) are combined linearly using weights or coefficient values (referred to as the Greek capital letter Beta) to predict an output value (y). A key difference from linear regression is that the output value being modeled is a binary values (0 or 1) rather than a numeric value.

Un exemplu de ecuație din LR, putem să vedem mai jos:

**y = e^(b0 + b1*x) / (1 + e^(b0 + b1*x))**

Ecuația asta zice așa: 
  - am o necunoscută: y - clasa pe care o am de prezis
  - am un feature (în cazul ăsta): x
  - b0 este bias-ul, ca să-mi reducă șansele de undeflow.
  - b1 este coeficientul input-ului - o să avem b1, b2, ... în funcție de câte feature-uri avem date ca input. Pentru mine foarte importanți sunt acești coeficienți b1, pentru că ei îmi spun câtă importanță să acord fiecărui feature, cât de mult contează în decizia finală feature-ul căruia el îi dă greutate (weight). Pe ăștia vreau eu de fapt să îi învăț și tunez în procesul de învățare.

Deci reprezentarea modelului nostru constă din acești coeficienți b învățați.

## Probabilități și LR

LR modelează probabilitatea clasei default. De pildă în cazul cu "spam detection", mail-urile 'spam' ar trebui să fie mai puține decât cele 'ham', prin urmare, by default un mail este 'ham'.

Să luăm exemplul 'spam' detection:

P(type=ham|'sales')

Linia de mai sus se traduce în: probabilitatea ca un mail să fie ham, dat fiind feature-ul 'sales' - adică un cuvânt din textul mail-ului. Altfel spus, vrem să modelăm probabilitatea ca un input dat (cuvântul 'sales') să aparțină clasei default ('ham' = 1). Mai formal, poate fi scrisă așa:

**P(X) = P(Y=1|X)**

Acuma nu vă speriați, căci noi tot clasificare facem aici, chiar dacă prezicem probabilități de fapt. Gândiți-vă că nu e mare brânză să transformăm probabilitățile acelea în valori binare (0 sau 1).

LR este o metodă liniară. Totuși, predicțiile pot să fie transformate folosind funcția sigmoidă despre care vorbeam mai devreme. Pentru noi asta înseamnă că nu mai putem să vedem predicțiile ca pe o combinație liniară a input-urilor, ca la regresie liniară. Ca atare, continuând ideea de mai sus, modelul nostru poate să fie reprezentat așa:

**p(X) = e^(b0 + b1*X) / (1 + e^(b0 + b1*X))**

Dacă aplicăm ln ecuației, și o aranjăm un pic, avem:

**ln(p(X) / 1 – p(X)) = b0 + b1 * X**

Stânga: odds (șansele clasei default în condițiile curente):

**ln(odds) = b0 + b1 * X**

Mutăm la loc exponentul în dreapta:

**odds = e^(b0 + b1 * X)**
Asta ne ajută să înțelegem că modelul tot o combinație liniară a input-urilor este, dar aceasta ne dă logaritmul șanselor (odds).

## Învățarea în LR

Coeficienții (valorile beta b) din LR trebuiesc estimați din datele de training. Facem asta folosind estimarea **maximum likelihood** - un algoritm foarte comun în ML. Singura problemă cu maximum likelihood ar fi că face presupuneri foarte multe despre distribuția datelor.

Cei mai buni coeficienți în cazul nostru vor ajunge să prezică o valoare foarte apropiată de 1 în cazul 'ham' și foarte aproape de 0 pentru 'ham'. 

Ce face de fapt maximum likelihood pentru LR?
  - avem o procedură de căutare, care caută valori pentru coeficienți (valorile Beta) care să minimizeze eroare în probabilitățile prezise de model, relativ la groun truth (etichetele din setul de date). 

Nu intrăm în matematica pentru maximum likelihood. Este de ajuns să știm că ea face minimizarea erorii din partea de predicție.

## Referințe
[Logistic Regression Tutorial for Machine Learning](https://machinelearningmastery.com/logistic-regression-tutorial-for-machine-learning/)

[Guide to Logistic Regression](http://www.dataschool.io/guide-to-logistic-regression/)

[Logistic Regression for Machine Learning](https://machinelearningmastery.com/logistic-regression-for-machine-learning/)