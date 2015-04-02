# Como contribuir com código e ferramentas utilizadas no desenvolvimento do abnTeX2 #

Esta página contém sugestão de ferramentas e instruções para contribuir com código-fonte ao projeto abnTeX2.

## Como contribuir com código ##

Para [contribuir](ComoContribuir.md) com código-fonte próprio ao abnTeX2:

  1. Leia as [diretrizes de desenvolvimento do abnTeX2](Diretrizes.md);
  1. Instale a ferramenta de controle de versões [Git](http://git-scm.com/);
    * Se preferir, use também um cliente com [interface gráfica para o Git](http://git-scm.com/download/gui/linux);
  1. Faça um [clone](https://github.com/abntex/abntex2.git) do código-fonte no Github;
  1. Mantenha seu repositório local atualizado com o comando **git pull**;
  1. Estude o código e faça sua contribuição;
  1. Anote no arquivo [README](https://github.com/abntex/abntex2/blob/master/doc/latex/abntex2/README) em `/doc/latex/abntex2/README` as alterações realizadas por você;
    * Anote também no cabeçalho do arquivo alterado o que foi modificado. Veja exemplos nos próprios arquivos. Não é necessário anotar as alterações no cabeçalho dos modelos de documentos. Nesse caso, apenas o faça no arquivo `README`;
  1. Envie a sua contribuição ao repositório com **git commit** e **git push**
    * Se você ainda não tiver, solicite acesso de escrita no repositório ao grupo de discussão [abntex2@googlegroups.com](mailto:abntex2@googlegroups.com).

## Como compilar o código-fonte do abnTeX2 ##

Uma vez com um clone do repositório, para compilar o código-fonte siga os seguintes passos a partir de um terminal Linux ou Mac OS X:

```
   cd abntex2
   ./build.sh
```

O aplicativo `build.sh` produz os arquivos para distribuição na pasta `target`. Entre os arquivos produzidos, estão os PDF de exemplo e a documentação, além da estrutura TDS ([LaTeX Directory Structure](http://tug.org/tds/tds.pdf)), que contém os arquivos prontos para serem instalados numa distribuição LaTeX.

Para ver a lista completa de opções do aplicativo `build.sh`, digite:

```
   ./build.sh --help
```

## Sugestão de ferramentas para o desenvolvimento ##

Consulte as sugestões de [ferramentas para se trabalhar com LaTeX](https://github.com/abntex/abntex2/wiki/Ferramentas).

## Disponibilizar um novo release do abnTeX2 ##

Consulte a página [DisponibilizarNovoRelease](DisponibilizarNovoRelease.md).

# Veja também #

[Diretrizes do projeto](Diretrizes.md)

[Como contribuir com o projeto](ComoContribuir.md)

[Como customizar o abnTeX2](ComoCustomizar.md)

[Ferramentas para se trabalhar com LaTeX](Ferramentas.md)

[Orientações sobre disponibilização de um novo release](DisponibilizarNovoRelease.md)