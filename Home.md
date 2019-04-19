Welcome to the it-school-project-team-2 wiki!
## VS Code and Git

Ne amintim faptul ca lucrul pe Git se rezuma la a creea branchuri din proiect si a merge-ui branchurile in master. Nu vom adauga niciodata schimbari pe master direct.

Pentru inceput vom apasa combinatia de taste CTRL+SHIT+P si vom cauta *git clone*

<p align="center">
    <img src = "./images/git-clone.png">
</p>

Vom apasa ENTER si vom introduce linkul catre repository-ul nostru. Dupa cateva momente repository-ul va fi clonat si ne va aparea un prompts in dreapta jos 'Open Repository'. Vom da click pe el si VS Code-ul se va deschide automat in folderul clonat.

Acum ca am clonat proiectul putem face urmatoarele actiuni pe el:

* **fetch**  va actualiza branchurile locale cu cele de pe repository-ul online de pe GitHub
* **pull**  va trage branchurile online in proiectul nostru local (avem si optiunea pull from)
* **stage**  echivalent cu `git add .` va marca schimbarile noastre ca fiind gata pentru **commit**. In VS Code avem optiunea de a vedea schimbarile per fisier si de a selecta individual ce schimbari dorim.
* **commit**  va marca schimbarile noastre ca fiind permanente si pregatite pentru **push**
* **checkout** va schimba branchul curent cu altul selecta de noi
* **push**  va face upload la schimbarile noastre pe repository-ul online

Workflow-ul obisnuit de lucru va fi urmatorul:

* Veti creea un branch nou:

<p align="center">
    <img src = "./images/newbranch.png">
</p>

* Veti folosi combinatia de taste CTRL + Shift + P pentru a deschide meniul de comenzi din VS Code, in care veti scrie Git fetch.

<p align="center">
    <img src = "./images/fetch.png">
<p>

* Veti da checkout pe acel branch deschizand din noul meniul de comenzi si scriind Git checkout si selectand branchul vostru

<p align="center">
    <img src = "./images/checkout.png">
</p>

* Veti face modificari, si pe sectiunea de version control le veti verifica, le veti da stage si commit, urmat de push.

<p align="center">

<img src = "./images/vsc.PNG">

<img src = "./images/stage.png">

<img src = "./images/commit.png">

<img src = "./images/push.png">

</p>
* Daca reluati lucrul dupa o perioada mai lunga de timp nu uitati sa dati un pull from master, in cazul in care apar conflicte.

## GitHub Projects

Vom folosi o metoda noua pentru a managui taskurile folosind GitHub projects. In faza de analiza a proiectului vostru veti intra pe sectiunea *Issues* unde va veti defini taskurile. La fiecare issue ii veti da un titlu si o scurta descriere, dupa care ii veti seta
boardul (issue boardul deja este facut in repository-ul vostru. Trebuie doar sa il asignati taskurilor).

<p align="center">
    <img src = "./images/issue1.PNG">
    <img src = "./images/issue2.png">
    <img src = "./images/asign.png">
</p>

Pe sectiunea de projects veti vedea schema actuala a proiectului impartite pe 3 coloane: To DO(taskurile care nu au fost inca incepute ), In Progress si Done. In momentul in care va veti asigna un task, va trebui sa le mutati (dand click si tragand cardurile) de pe board din coloana To DO in coloana in progress.

Va veti creea branchul si veti lucra pe el, iar cand sunteti gata sa predati taskul veti face pull request, iar in descrierea pull requestului veti scrie resolve #numar_task astfel:

[[/images/resolve.png|Resolved]]


In momentul in care pull requestul vostru va fi acceptat taskul vostru va fi trecut automat in coloana Done.

## Conflicte

Uneori se intampla sa avem conflicte la pull request astfel:

<p align="center">
    <img src = "./images/conflict1.PNG">
</p>

Conflictele apar atunci cand cod adaugat de tine se afla in conflict cu varianta actuala a programului. De exemplu:

In fisierul App.vue avem urmatoarea linie de cod:

```
<p class = "text">
    Marian
</p>
```

Vin doi programatori Isabela si Francesco, isi fac fiecare cate un branch pe care modifica linia din interiorul tagurilor _p_:

Isabela:

```
<p class = "text">
    Isabela
</p>
```

Francesco: 

```
<p class = "text">
    Francesco
</p>
```

Isabela este prima care da pull request. Iar branchul master este actualizat cu schimbarea _Marian -> Isabela_ la linia respectiva. Dar urmeaza si ca Francesco sa dea pull request si ii va aparea un conflict. Acest lucru se datoreaza faptului ca schimbarea pe care o aduce Francesco este _Marian -> Franceso_. Dar pe GitHub _Marian_ nu mai exista, a fost actualizat cu _Isabela_ deja. Git-ul vede faptul Francesco incearca sa schimbe o linie de cod care a fost actualizata inainte de varianta actuala a branchului sau si spune STOP, conflict.

Conflictele sunt un fenomen inevitabil oricat de clean am lucra (asta nu inseamna ca nu trebuie sa avem grija cum lucram), dar din fericire sunt in 90% din cazuri usor de reparat. Acestea se rezolva pe branchurile voastre locale, urmand sa actualizam branchul online cu conflictul rezolvat. 

Voi incepe prin a da checkout pe branchul caruia doresc sa ii fac pull request. Dupa care voi dai **pull** de pe master-ul de pe repository-ul online:

<p align="center">
    <img src = "./images/conflict2.png">
    <img src = "./images/conflict3.png">
    <img src = "./images/conflict4.png">
</p>

In stanga jos va aparea urmatorul prompt:

<p align="center">
    <img src = "./images/conflict5.PNG">
</p>

Iar in sectiunea de Source Control unde de obicei dam stage vom vedea urmatoarea:

<p align="center">
    <img src = "./images/conflict6.PNG">
</p>

In _Merge Changes_ vom vedea niste fisere marcate cu un _C_ albastru. Acelea sunt fiserele ce au conflicte. Daca voi da click pe ele, Visual Studio Code imi va deschide fisierul cu zona cu conflicte marcata vizual:

<p align="center">
    <img src = "./images/conflict7.PNG">
</p>

Zona cu gri sunt ce se afla pe branchul **nostru**, iar ce e cu albastru este ce vine de pe **master**. Observati ca deasupra zonei colorate avem un meniu cu urmatoarele optiuni

* **Accept Current Change** Va mergui branchurile pastrand ce ati scris voi pe branch
* **Accept Incoming change** Va sterge ce ati facut voi si va adauga schimbarile de pe master in proiectul vostru
* **Accept Both changes** Va pastra ambele schimbari si ce ati scris voi si ce vine de pe master. Cel mai probabil aici va trebuie sa refaceti formatarea sau sa adaugat virgule lipsa, sa stergeti taguri duplicate etc.
* **Compare Changes** Va deschide o interfata unde va pune ambele schimbari side-by-side

Aici ne vom gandi ce exact dorim. Daca ambele schimbari si cea ce vine de pe master si a noastra trebuie sa ajunga in codul final, vom selecta  **Accept Both changes**. Daca doar una trebuie atunci vom selecta care dintre ele. Dupa ce rezolvam facem stage la fisiere cum faceam inainte:

<p align="center">
    <img src = "./images/conflict8.PNG">
</p>

Dupa care vom da push si vom observa ca suntem liberi sa facem pull requestul.

## Resources
* [Documentatie Sass](https://sass-lang.com/)
* [Vue.js documentation](https://vuejs.org/v2/guide/)
* [Documentatie IT School Vue](https://docs.google.com/document/d/1MmeZdXT7xkAVm3nzEnsS4-eOhydbYAc44Xok8bYz3Fg/edit?usp=sharing)
* [Bulma](https://bulma.io/)
* [Buefy (Componente de Bulma cu JavaScript incluse)](https://buefy.github.io/#/)
* [Vue Resource (pentru calluri HTTP)](https://github.com/pagekit/vue-resource)

Aveti dependintele deja introduce in package.json. Trebuie doar sa dati `npm install` dupa ce dati `git clone`.
