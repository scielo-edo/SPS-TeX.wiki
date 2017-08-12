## O que é o SPSTeX (SciELO Publishing Schema _Plus_ TeX)

Um projeto para diagramar artigos acadêmicos em TeX diretamente do Xml no formato [SciELO Publishing Schema](http://docs.scielo.org/projects/scielo-publishing-schema/pt_BR/1.3-branch/), com a ajuda da aplicação `jats2tex`. O projeto está dividido em:

* Instruções de uso da apliação `jats2tex`;
* Exemplos de templates LaTeX;
* Exemplos de templates jats2tex;
* Descrição de todas as tags Xml do projeto SPS para conversão em TeX;

## Para quem se destina este projeto

Esta documentação foi escrita para um tipo de usuário administrador que deseja escrever um template jats2tex em yaml, experiente na edição de xml (SciELO Publishing Schema/jats), com noções de LaTeX, mas que não é desenvolvedor de software nem está familiarizado com linguagens e sintaxes de programação. 

## Como começar

* Para saber como funciona a ferramenta, primeiro acesse o site [jats2tex.beijaflor.io](https://jats2tex.beijaflor.io/), crie um usuário e entenda o que é um [[template jats2tex]];
* Para instalar o aplicativo em sua máquina local, baixe e instale o [último release](https://github.com/beijaflor-io/jats2tex/releases);
* Abra um terminal e verifique se o comando jats2tex está disponível;
  * Tips: instale o terminal [cmder](http://cmder.net/) (windows) ou [terminator](https://gnometerminator.blogspot.com.br/p/introduction.html) (linux);
  * Tips: instale o editor de texto [sublime text](https://www.sublimetext.com/);
* Para acessar a versão web localmente, digite no terminal `jats2tex-web` (linux) ou `jats2tex-web.exe` (windows). Abra o endereço [localhost:3000](http://localhost:3000/) em seu browser;
