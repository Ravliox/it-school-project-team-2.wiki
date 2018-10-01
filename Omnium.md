## Project Omnium

De-a lungul primului an de activitate al departamentului de IT, am adunat foarte multe componente. De multe ori acestea au fost rescrise peste cele vechi si au acumulat multe linii de cod redundate, clase de css nefolosite sau javascript mult prea complex.

Sa luam de exemplu aceasta secventa de cod din headerul de la site-ul EO8:
```
    <nav class = "navbar level custom">
      <div class = "navbar-brand level-left">
        <div class = "navbar-item">
```

In necunostinta de cauza, am adaugat clasa [level](https://bulma.io/documentation/layout/level/) la [navbar](https://bulma.io/documentation/components/navbar/) pentru a putea pozitiona logo-ul la stanga si meniul la dreapta, desi existau deja clasele [navbar-start si navbar-end](https://bulma.io/documentation/components/navbar/#navbar-start-and-navbar-end) care faceau acelasi lucru.

De asemenea clasa custom:

```
.custom {
  min-height: 15vh;
  background-color: var(--color1);
  transition: 1s all;
}
```

Poate fi aplicata direct pe navbar. De asemenea variabilele de culori de CSS default nu sunt foarte descriptive. De acum vom importa variabilele din fisiere SASS.

Proiectul consta in urmatorii pasi:

* Vom centraliza componentele noastre in folderul de components si vom creea o librarie de componente pe care putem sa le folosim oricand
* Vom lua codul de componentele vechi si il vom simplifica, stergand clasele de css nefolosite, simplificand structura de HTML, vom inlocui codul javascript custom cu librarii acolo unde este posibil si vom refactoriza cat mai mult
* Vom externaliza resursele cat mai mult: culorile se vor importa din fisierul appTheme.scss din /assets, toate imaginile vor fi puse in folderul /images si fisierele .json for fi puse in resources.

Scopul acestui proiect este sa avem un template cat mai curat de fiecare data cand ne apucam de lucrat la un site. Astfel trebuie sa incercam sa pastram codul pe care il scriem cat mai optim. Dupa ce vom termina de lucrat la componente, acest repository va ramane nemodificat cu exceptia bug fixing-ului si a adaugarii de noi componente. 

Cand vom incepe lucrul pentru un site vom clona acest repository si toate customizarile le vom face intr-un repository nou.

## Setup Visual Studio Code si coding style

Vom incepe prin a ne configura Visual Studio Code si a stabili cateva reguli de stil. In primul rand, pentru a evita liniile foarte mari (problema foarte mare pe parte de HTML datoringa nestingurilor foarte adanci) vom configura ca fisierele ce contin componentele noastra sa foloseasca **2 spatii pentru indentare in loc de 4**. 

Pentru a face asta global va trebui sa configuram settings.json pentru a seta indentarea pentru fisierele de tip ".vue" la 2 spatii:

[[/images/settings.png|Settings]]

Dupa care vom cauta setarea _editor.tabsize_ si vom da edit pe ea pentru a putea copia urmatorul obiect JSON in fereastra din dreapta:

    "[vue]": {
        "editor.insertSpaces": true,
        "editor.tabSize": 2,
        "editor.autoIndent": false
    }

**ATENTIE!** Daca avem deja un obiect in fereastra din dreapta va trebui sa punem virgula dupa el inainte sa adaugam setarea noastra.

[[/images/vueindent.png|Vue Indent]]

Ca si coding style vom pastra cele invatate la curs, un indent per nivel in HTML, un indent per nivel de block in JS si un indent per proprietate CSS. Pentru variabile vom folosi Camel Case( ex: namingStyle ).

## VS Code and Git

Ne amintim faptul ca lucrul pe Git se rezuma la a creea branchuri din proiect si a merge-ui branchurile in master. Nu vom adauga niciodata schimbari pe master direct.

Pentru inceput vom deschide un folder in VS Code si vom deschide consola folosind combinatia de taste CTRL + ~ si vom rula comanda 

`git clone https://github.com/Ravliox/omnium`

Acum ca am clonat proiectul putem face urmatoarele actiuni pe el:

* **fetch**  va actualiza branchurile locale cu cele de pe repository-ul online de pe GitHub
* **pull**  va trage branchurile online in proiectul nostru local (avem si optiunea pull from)
* **stage**  echivalent cu `git add .` va marca schimbarile noastre ca fiind gata pentru **commit**. In VS Code avem optiunea de a vedea schimbarile per fisier si de a selecta individual ce schimbari dorim.
* **commit**  va marca schimbarile noastre ca fiind permanente si pregatite pentru **push**
* **checkout** va schimba branchul curent cu altul selecta de noi
* **push**  va face upload la schimbarile noastre pe repository-ul online

Workflow-ul obisnuit de lucru va fi urmatorul:

* Veti creea un branch nou:

* Veti folosi combinatia de taste CTRL + Shift + P pentru a deschide meniul de comenzi din VS Code, in care veti scrie Git fetch.

* Veti da checkout pe acel branch deschizand din noul meniul de comenzi si scriind Git checkout si selectand branchul vostru

* Veti face modificari, si pe sectiunea de version control le veti verifica, le veti da stage si commit, urmat de push.

* Daca reluati lucrul dupa o perioada mai lunga de timp nu uitati sa dati un pull from master, in cazul in care apar conflicte.


[[/images/newbranch.png|New Branch]]

[[/images/fetch.png|Fetch]]

[[/images/checkout.png|Checkout]]

[[/images/stage.png|Stage]]

[[/images/commit.png|Commit]]

[[/images/push.png|Push]]

## GitHub Projects

Vom folosi o metoda noua pentru a managui taskurile folosind GitHub projects. Pe sectiunea Issues aveti taskurile descrise in detaliu. Veti intra pe taskul pe care il doriti si la sectiunea _Assignees_ veti selecta userul vostru.

[[/images/asign.png|Asign]]


Pe sectiunea de projects veti vedea schema actuala a proiectului impartite pe 3 coloane: To DO(taskurile care nu au fost inca incepute ), In Progress si Done. In momentul in care va veti asigna un task, va trebui sa le mutati (dand click si tragand cardurile) de pe board din coloana To DO in coloana in progress.

Va veti creea branchul si veti lucra pe el, iar cand sunteti gata sa predati taskul veti face pull request, iar in descrierea pull requestului veti scrie resolve #numar_task astfel:

[[/images/resolve.png|Resolved]]


In momentul in care pull requestul vostru va fi acceptat taskul vostru va fi trecut automat in coloana Done.

## Resources
* [Documentatie Sass](https://sass-lang.com/)
* [Vue.js documentation](https://vuejs.org/v2/guide/)
* [Documentatie IT School Vue](https://drive.google.com/file/d/0B408JYTFnKKDQzU4NnFBN1RRT28/view?usp=sharing)
* [Bulma](https://bulma.io/)
* [Buefy (Componente de Bulma cu JavaScript incluse)](https://buefy.github.io/#/)
* [Vue Resource (pentru calluri HTTP)](https://github.com/pagekit/vue-resource)
* [Repository cu toate site-urile noastre](https://github.com/Ravliox/eestec-sites)

Aveti dependintele deja introduce in package.json. Trebuie doar sa dati `npm install` dupa ce dati `git clone`.