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

## Resources
* [Documentatie Sass](https://sass-lang.com/)
* [Vue.js documentation](https://vuejs.org/v2/guide/)
* [Documentatie IT School Vue](https://docs.google.com/document/d/1MmeZdXT7xkAVm3nzEnsS4-eOhydbYAc44Xok8bYz3Fg/edit?usp=sharing)
* [Bulma](https://bulma.io/)
* [Buefy (Componente de Bulma cu JavaScript incluse)](https://buefy.github.io/#/)
* [Vue Resource (pentru calluri HTTP)](https://github.com/pagekit/vue-resource)
* [Repository cu toate site-urile noastre](https://github.com/Ravliox/eestec-sites)

Aveti dependintele deja introduce in package.json. Trebuie doar sa dati `npm install` dupa ce dati `git clone`.