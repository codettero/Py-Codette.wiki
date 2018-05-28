# Introducere în Inteligență Artificială
Ultimul workshop din seria Py@Codette ne găsește dornici să vedem încă o dată cât de ușor este să lăsăm deoparte particularitățile și "chichițele" de limbaj și să ne concentrăm pe task-urile pe care le avem de rezolvat.
Vorbim despre Python, ca de obicei, dar ca rol secundar (tot ca de obicei). 

La fel cum o cameră foarte bună și ușor de mânuit te lasă pe tine, un amator într-ale aparaturii de specialitate, să-ți pui creativitatea la treabă și să faci un film excelent pentru ziua unui prieten. Tot așa, cu un minim de efort depus pentru a fi experți într-ale Python-ului, noi, la Py@Codette ne-am făcut treaba cu acest limbaj de programarea timp de trei ediții, fiecare în dublu exemplar. Până acum, am mapat pe Python noțiuni de bază din programare și ne-am folosit de facilitățile puse la dispoziție de către acesta pentru a face joculețe precum x&0 și Spânzurătoarea. Am mers și în zona de automatizare a task-urilor repetitive și am învățat cum să lăsăm un program să dea click-uri pentru noi, să deschidă browsere, să dea like-uri pe Facebook și să posteze în locul nostru. Ne-am "jucat" puțin și cu partea de procesare de imagini. Aici am văzut cum putem instrui un script să "brand-uiască" pentru noi toate imaginile dintr-un fișier și să ne facă colaje cu layout și imagini la alegerea noastră. Am explorat puțin și partea de GUI Programming și am văzut cât de simplu este să ne construim propriile interfețe pentru aplicații, folosind PyQt.

A venit vremea să încheiem seria de workshop-uri Py@Codette cu un workshop pe o temă de actualitate, dar în aceeași notă de "basics", workshop-ul fiind adresat începătorilor într-ale Inteligenței Artificiale. Pentru că, subiectul nu este unul tocmai trivial, aici o să cerem ca participanții să aibă un pic de experiență cu zona de Computer Science și/sau Matematică, pentru a ne putea concentra pe tehnicile cerute de tema acestui workshop, și nu pe a învăța programare / Matematică (pre-requisites în cazul IA-ului).

## Ce este Inteligența Artificială? 
Deși Inteligența Artificială începe să devină o parte tot mai prezentă în viețile noastre și în societate, iar oamenii au idee cam ce poate să facă, mulți tind să confunde această disciplină cu unele pe care le include, precum Machine Learning (ML - Învățarea Automată) sau Rețele Neurale. Pentru scopurile acestui workshop vom clarifica un pic lucrurile aici.

### Definiție
_Când vorbim despre **Inteligență Artificială**, în general ne vom referi la un **software**, un **program** cu ceva **mecanism de învățare**, care apoi folosește cunoștințele acumulate, ca să **ia decizii** în noi situații, la fel (sau cât mai aproape de) cum facem noi, oamenii._

### Scop și Mijloace
În IA se încearcă a se oferi computer-ului abilitatea de a raționa cât mai aproape de felul cum ar face-o un om.
Pentru asta, se observă îndeaproape felul cum gândește un utilizator uman, ce face în diverse situații (ca să putem fi capabili de a copia mecanismul în cauză).

Pusă altfel problema, putem spune că target-ul din AI este **determinarea conceptului de “similaritate”**. E ușor pt un computer să ne zică dacă două poze ale unui măr sunt identice sau dacă două propoziții sunt identice. Dar noi vrem să ne zică dacă două poze a două mere diferite din două unghiuri diferite conțin același obiect, și anume un măr. Se numește **capacitate de generalizare** ceea ce vrem noi aici.

Alex Rudnicky, profesor la Universitatea Carnegie Mellon a pus problema scopului IA-ului, într-o altă formă, la fel de adevărată:
> Reducerea unui comportament uman complex într-o formă în care să poată fi tratat din punct de vedere computațional. Asta ne permite să construim sisteme care să preia activități complexe ce le-ar fi utile oamenilor.

### De ce ar trebui să ne pese de IA?
Există multe păreri contra acestei discipline ce a câștigat relativ recent popularitate. De obicei aceste păreri tind să cam fie emise de către autori neavizați și care au idei minime (Matrix-Level) despre acest domeniu.

Adevărul este că, IA-ul vine ca o soluție ieftină la **automatizarea unor munci** (oarecum) **repetitive** pe care le făceau odată utilizatori umani. Putem fi cârcotași aici și să zicem că eliminăm niște job-uri din ecuație. Mda.. dar creem altele: mai exciting și mai bine plătite. Noi ca specie trebui să continuăm să evoluăm, și cu atât mai mult vom putea să facem treaba asta, cu cât vom lăsa mașinile să preia o parte din task-urile noastre boring și care ne solicită o bucățică infimă de creier(mult sub capacitatea noastră).

Trebuie să încercăm să vedem beneficiile acestui domeniu și să ne gândim că el face pentru industrie ce a făcut invenția mașinilor pentru transport: înlocuirea cailor cu mașini, apoi apariția camioanelor, etc. Să nu vorbim prea devreme și să nu fim prea reticenți. Desigur că va fi și un impact negativ asupra societății. Asta se întâmplă la trecerea dintr-o eră tehnologică la alta în general. Dar câte beneficii anunță să aducă… just think about it.

### De ce e acum un timp potrivit pentru înflorirea AI?
<img align="left" src="https://qz.com/wp-content/uploads/2017/08/image_classification_004-1.png?w=400">

Nu s-a văzut foarte mult potențial acum 20, 30, 40 de ani, etc, deși multe idei pe care le folosim în zona de AI nu sunt noi, ele datează **din urmă cu 50-60 de ani**.
Asta s-a întâmplat pentru că ne lipsea **puterea hardware** de a procesa cantitatea de date de care aveam nevoie pentru a antrena un AI. Mai mult decât atât, **ne lipseau aceste date** și **modalitățile de a le colecta** în cantitățile la care avem acces astăzi.

Problema puterii de procesare s-a rezolvat prin anul **2000** când **Nvidia a decis că GPU-urile lor sunt potrivite pentru a rula rețele neurale.**

Pe urmă, în **2009** a fost publicată o **bază de date imensă**, numită **ImageNet**, cu mai mult de 3 milioane de imagini cu etichete despre ce conțineau acestea. Tot Fei-Fei Li, [cea care a lansat ImageNet](https://qz.com/1290479/alibaba-baidu-tencent-all-investing-in-key-apple-manufacturer-foxconn-industrial-internet/), a făcut și o competiție anuală, unde s-au văzut rezultatele rulării unor algoritmi de AI pe acest set uriaș de date. Putem să vedem în imaginea alăturată, preluată din articoulul [de aici](https://qz.com/1046350/the-quartz-guide-to-artificial-intelligence-what-is-it-why-is-it-important-and-should-we-be-afraid/), cam cât s-au îmbunătățit rezultatele pentru clasificarea de imagini în ultimii șapte ani, odată ce au fost puse la un loc cele două elemente esențiale despre care am vorbit mai sus: anume puterea de antrenare (prin intermadiul utilizării GPU-urilor) și cantitatea de date (odată cu apariția setului ImageNet). 

Popularitatea domeniului despre care vorbim aici, a crescut pentru că au început în sfârșit și companiile să vadă cât de bine merg lucrurile și câte posibilități aduce partea asta de AI.

### Cât de departe am ajuns până acum cu cercetarea din zona de Inteligență Artificială?

Dacă am reușit să vă fac interesați de domeniul acesta, probabil este una dintre primele întrebări care v-au venit în minte. Adevărul este că suntem încă la bazele problemei. Nouă, ca oameni ni se pare trivial, să recunoaștem un măr într-o imagine, să facem legătura că el este tot fruct ca și o pară sau o cireașă, că putem face plăcintă folosind mere, etc.
Toate acestea, pentru un computer nu sunt deloc ceva extrem de simplu de făcut. La fel și cu înțelegerea textului.

Se poate spune că research-ul a ajuns destul de departe pe partea de procesare de imagini, există, ca fapt divers, disciplina numită Computer Vision, care a ajuns la performanțe impresionante, așa cum ne povestește Fei-Fei Li [aici](https://www.youtube.com/watch?v=ylVsqXzlJqA). Dar asta nu are nicio treabă cu alte subdomenii, precum Natural Language Processing, adică nu ajută cu nimic un AI să înțeleagă text. Asta duce la dezvoltarea unei inteligențe înguste. AI-ul meu o să fie bun la a înțelege ce se întâmplă în imagini, sau să înțeleagă text audio, etc. Dar nu o să le poate face pe toate deodată și să le învețe în același fel. Speranța merge către unificarea metodelor și contruirea unui AI cu capacitatea de a învăța din orice subdomeniu la fel.

Mai multe despre milestone-urile pe care le mai avem de trecut pentru a putea declara că am ajuns să programăm inteligență de nivel uman în mașini, puteți citi în [articolul acesta extrem de interesant.](https://www.huffingtonpost.com/entry/human-level-ai-how-far-are-we_us_59ecc013e4b092f9f241931e?guccounter=1)

### Ar trebui să ne facem griji de ce poate aduce Inteligența Artificială asupra omenirii?
Dacă ne-am uitat la suficient de multe filme SF și nu am scris niciodată cod, cu siguranță suntem la nivelul ăsta de "IA este ceva rău pentru că ne apropie tot mai mult de era în care roboții vor cuceri lumea."
Dar haide să aflăm ce are de spus despre asta Yann Lecun, cel ce conduce cercetarea pe AI la Facebook:
> Behavior like becoming violent when we feel threatened, being jealous, wanting exclusive access to resources, preferring our next of kin to strangers, etc were built into us by evolution for the survival of the species. Intelligent machines will not have these basic behavior unless we explicitly build these behaviors into them.

Cu alte cuvinte, noi suntem ăia maleficii și dacă vreodată mașinile ajung să cucerească lumea, responsabilitatea știm unde stă. Ca orice descoperire nouă și extrem de puternică, desigur că putem păstra niște rezerve, pentru că până la urmă, o tehnologie este la fel de bună ca cel care o utilizează. Iar Inteligența Artificială poate, cu siguranță, să fie angajată în task-uri care să confirme unele motive de îngrijorare.

Andrew Ng, membru fondator la Google Brain și fost responsabil șef pe AI la Baidu, exprimă pe scurt cam cum sună afirmațiile de genul "Robots will take over the world":
> The reason I say that I don’t worry about AI turning evil is the same reason I don’t worry about overpopulation on Mars before setting foot on it.

Aveți [aici](https://www.theregister.co.uk/2015/03/19/andrew_ng_baidu_ai/) un articol în care este scoasă în evidență afirmația de mai sus a lui Andrew.

## Câteva considerații mai teoretice despre IA
Inteligența Artificială nu este o disciplină de sine stătătoare. Ea implică, de cele mai mute ori și o oarecare cunoaștere a unuia sau a mai multora din domeniile din figura de mai jos.
<img align="left" width=600px src="https://github.com/codettero/Py-Codette/blob/master/Py4_Artificial_Intelligence/wiki_images/AI_related_disciplines.png">

Pe lângă asta, ca să facem un sistem inteligent cât mai aproape de un subiect uman, ne interesează cel puțin una dintre cele 3 funcții de mai jos pe care un om le îndeplinește cu succes (și implicit):
* Felul cum **raționează**
* Felul cum **învață**
* Partea de **rezolvare a problemelor**.

Partea de **Artificial**, înțelegem că vine din faptul că noi îndesăm inteligența asta într-un computer/sistem printr-un program scris astfel încât sistemul respectiv să aibă un anumit comportament (similar unui utilizator uman) într-o situație/domeniu dat(ă).

Dar, oare… de la ce vine **Intelligence**? Ce înseamnă asta pentru un specialist într-ale IA-ului?
> The ability of a system to **calculate**, **reason**, **perceive relationships and analogies**, **learn** from experience, **store** and **retrieve** information from memory, **solve problems**, **comprehend** complex ideas, **use natural language fluently**, **classify**, **generalize**, and **adapt** to new situations.

Câteva componente ale inteligenței, așa cum am definit-o aici, le regăsim în imaginea de mai jos, preluată din [acest tutorial](https://www.tutorialspoint.com/artificial_intelligence/artificial_intelligent_systems.htm).
<img align="left" width=600px src="https://github.com/codettero/Py-Codette/blob/master/Py4_Artificial_Intelligence/wiki_images/intelligence.jpg">

Astfel, un program care conține tehnici de AI:
* va fi făcut să rezolve probleme cu **grad mare de generalitate**, spre deosebire de unul fără AI, specializat pe un anumit tip de probleme.
* păstrează structura indiferent de modificările pe care le facem. Modificări care, btw, sunt extrem de ușor și rapid de făcut. Acest lucru nu este neapărat valabil și pentru un program fără AI.

Însă.. revenind la subiectul nostru: concret și formulat academic, la ce e bun IA-ul?
Pe noi ca și computer scientists ne deranjează **felul cum apar cunoștințele/informațiile din lumea reală** prin următoarele:
* **dezorganizare** și **formate multiple**
* **volum uriaș**
* predispoziție la **schimbare continuă**.

Ca să rezolvăm problema asta, de multe ori vom folosi tehnici de IA ca să **organizăm și folosim eficient datele** în așa fel încât ele să rămână într-o formă ușor de interpretat, să fie ușor de modificat cu scopul de corectare al erorilor și să aibă grad crescut de utilitate chiar și în cele mai incomplete sau innacurate situații.

Așa se face că spectrul de aplicații pentru această disciplină este unul larg:
* Natural Language Processing
* Gaming
* Expert System (aici e nevoie de mai mult decât AI și rezultatul este un sistem capabil să dea sfaturi user-ului într-un domeniu și o situație dată)
* Vision Systems
* Recunoașterea vorbirii
* Recunoașterea scrisului de mână
* Roboți inteligenți

Nu vom merge mai departe cu partea teoretică, deoarece sunt multe de spus despre fiecare subdomeniu din IA, și fiecare aplicație a acestuia. Noi astăzi ne vom concentra pe partea de game programming și 2 modalități de a adăuga inteligență unui joc. Pe urmă, ne vom duce către zona de Machine Learning, cu o tentă de Natural Language Processing, încercând să facem ceva clasificare de text. De citit paginile următoare de wiki pentru Py@Codette v4 pentru a câștiga mai mult insight despre ce se va face la workshop și despre nivelul începător într-ale Inteligenței Artificiale.

## Referințe
[Artificial Intelligence Overview](https://www.tutorialspoint.com/artificial_intelligence/artificial_intelligence_overview.htm )

[The Quartz Guide To Artificial Intelligence](https://qz.com/1046350/the-quartz-guide-to-artificial-intelligence-what-is-it-why-is-it-important-and-should-we-be-afraid/ )

[The data that transformed AI research—and possibly the world](https://qz.com/1290479/alibaba-baidu-tencent-all-investing-in-key-apple-manufacturer-foxconn-industrial-internet/)

[Stanford Engineering's Fei-Fei Li explores visual intelligence in computers](https://www.youtube.com/watch?v=ylVsqXzlJqA)

[Human-level AI: how far are we?](https://www.huffingtonpost.com/entry/human-level-ai-how-far-are-we_us_59ecc013e4b092f9f241931e?guccounter=1)

[ Data Centre Arrow HPC AI guru Ng: Fearing a rise of killer robots is like worrying about overpopulation on Mars](https://www.theregister.co.uk/2015/03/19/andrew_ng_baidu_ai/)