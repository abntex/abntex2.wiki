# Customizações conhecidas do abnTeX2 #

Esta página lista as customizações conhecidas do abnTeX2.

Se você criou uma customização do abnTeX2 para sua instituição ou universidade, avise o [grupo de desenvolvedores](http://groups.google.com/group/abntex2) do abnTeX2 para que esta página seja atualizada com sua contribuição.

Caso queira criar uma nova customização do abnTeX2, use as customizações listadas nesta página como referência. **Porém, não deixe de ler a página [Como customizar o abntex2](https://github.com/abntex/abntex2/wiki/ComoCustomizar).**


## Departamento de Engenharia Elétrica e Computação da Escola de Engenharia de São Carlos, Universidade de São Paulo (EESC/USP) ##

  * Responsável:
    * [Átila](mailto:athila.uno@gmail.com)
    * [Renato Monaro](mailto:renato.monaro@gmail.com)
    * [Filipe Saraiva](mailto:filip.saraiva@gmail.com)
  * Tipo de distribuição:
    * Classe `eesc`
  * Descrição:
    * Este modelo é uma implementação das normas para produção de textos estabelecida pela Universidade de São Paulo e mais especificamente pelo Departamento de Engenharia Elétrica da Escola de Engenharia de São Carlos.
  * URL:
    * http://lsee.sel.eesc.usp.br/index.php?option=com_phocadownload&view=category&id=6:modelo-de-dissertao-e-tese&Itemid=30

## Instituto de Ciências Matemáticas e de Computação de São Carlos, Universidade de São Paulo (ICMC-USP) ##

  * Responsável:
  * [mailto: danielmario2@gmail.com Daniel Mário]
  * Tipo de distribuição:
    * Pacote `capa-icmc.sty`
  * Descrição:
    * Customização de capa e de folha de rosto para o modelo do ICMC-USP.
  * URL:
    * https://bitbucket.org/danielmario/capa-icmc

## Pontifícia Universidade Católica de Minas Gerais (PUCMinas) ##
  * Responsável:
  * [Ricardo Carlini Sperandio](mailto:rcarlini@gmail.com)
  * Tipo de distribuição:
    * Pacote `abntex2-pucminas.sty`
  * Descrição:
    * Customização de capa, folha de rosto, folha de aprovação, sumário, número de níveis do documento (suporte a nível quinário), formatação do texto e dos títulos e definição de macros auxiliares.
  * URL:
    * https://code.google.com/p/abntex2/source/browse/#hg%2Fcontrib%2Fcustomizacoes%2Fpucminas
  * nstruções:
    * Baixe o _package_ [abntex2-pucminas.sty](https://github.com/abntex/abntex2-contrib/blob/master/customizacoes/pucminas/abntex2-pucminas.sty), a imagem do brasão da PUCMinas [abntex2-pucminas-brasao.pdf] e salve-os junto com o arquivo principal do seu documento;
    * Acrescente ao preâmbulo de qualquer modelo do abnTeX2:
```
\usepackage{abntex2-pucminas}
```
    * caso queira gerar uma capa com brasão use a opção _combrasao_ do pacote:
```
\usepackage[combrasao]{abntex2-pucminas}
```
    * O pacote fornece um 'hack' para customização dos pacote _algorithm_, redefinindo a 'Lista de algoritmos', o 'autoref' e o 'caption', para ativar essas modificações é necessário utilizar a opção _hackalgorithm_ e definir a utilização do pacote **após** o _algorithm_ :
```
\usepackage{algorithm}
\usepackage[combrasao,hackalgorithm]{abntex2-pucminas}
```
    * O pacote fornece os novos comandos:
```
\departamento{nome do departamento} % o nome do departamento
\subtitulo{Subtitulo do trabalho} % como o título deve ser em caixa alta, mas o subtitulo não, há esse novo comando (ele inclui o : ao final do título)
\membrobancaA[UFMG]{Dr. Prof. João das Couves} % Prof. convidado 1, caso não seja professor da pucminas, a instituição deve ser passada como parâmetro.
\membrobancaB{Memrbo 2} % prof. convidado 2
\membrobancaC{Membro 3} % prof convidado 3
\datadefesa{x de mês de ano} % data por extenso, para a folha de aprovação
%---
\foa % equivale a {\legend{Fonte: Elaborada pelo autor.}}
\fad{cite} % equivale a {\legend{Fonte: Adaptada de \citeonline{cite}.}}
\fod{cite} % equivale a {\legend{Fonte: \citeonline{cite}.}}
\fodp % equivale a {\legend{Fonte: Dados da pesquisa.}}
```
    * Caso o coorientador ou o orientador não sejam da PUCMinas, a instituição associada a eles pode ser modificada através da redefinição dos comandos _\imprimirmeCoorientadorinst_ e _\imprimirmeOrientadorinst_ respectivamente.


## Universidade Federal do Ceará (UFC) ##

  * Responsáveis:
    * [Ednardo Rodrigues](mailto:ednardorodrigues@dee.ufc.br)
    * [Edvander Pires](mailto:edvanderpires@gmail.com)
    * [Luan Falcão Daniel Santos](mailto:luan_aero@yahoo.com.br)
  * Tipo de distribuição:
    * Pacote `abntex2-ufc.sty`
  * Descrição:
    * Customização de capa, de folha de rosto e folha de aprovação.
  * URL:
    * https://code.google.com/p/abntex2/source/browse/#hg%2Fcontrib%2Fcustomizacoes%2Fufc
  * Instruções:
    * Baixe o _package_ [abntex2-ufc.sty](https://abntex2.googlecode.com/hg/contrib/customizacoes/ufc/abntex2-ufc.sty), a imagem do brasão da UFC [abntex2-ufc-brasao.pdf](https://abntex2.googlecode.com/hg/contrib/customizacoes/ufc/abntex2-ufc-brasao.pdf) e salve-os junto com o arquivo principal do seu documento;
    * Acrescente ao preâmbulo de qualquer modelo do abnTeX2:
```
\usepackage{abntex2-ufc}
```
    * Use a macro \membroum{nome do primeiro membro da banca examinadora} e \membrodois{nome do segundo membro da banca examinadora} no preâmbulo do seu documento para definir o nome dos membros da banca examinadora.
    * Use a macro `\imprimirfolhadeaprovacao` para imprimir a folha de aprovação customizada, `\imprimirfolhaderosto` para imprimir a folha de rosto (Não utilize a macro `\imprimirfolhaderosto*`, pois a ficha catalográfica deve ser impressa por uma das bibliotecas da UFC) e `\imprimircapa` para imprimir a capa.
    * Pronto, a capa, a folha de rosto e a folha de aprovação estarão customizados.

## Universidade Estadual do Ceará (UECE) ##

  * Responsável:
    * [Thiago Nascimento](mailto:thiagonascimento.uece@gmail.com)
  * Tipo de distribuição:
    * Pacote `uecetex2.sty`
    * Modelos de documentos
  * Descrição:
    * Criação de novos modelos de documentos.
  * URL:
    * https://github.com/thiagodnf/uecetex2
    * [Tópico no grupo de discussão abntex2](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/abntex2/cTz4i9JJxqA/9Ql9DdxupVgJ)

## Universidade do Gama (FGA-UnB) ##

  * Responsável:
    * [Edson Alves](mailto:edsomjr@gmail.com)
  * Tipo de distribuição:
    * Um modelo baseado na classe abntex2
  * Descrição:
    * Customização de capa, novos comandos para convidados e palavras chave. A estrutura monolítica do modelo de trabalho acadêmico foi divida em dezenas de arquivos, um para cada elemento.
  * URL:
    * https://github.com/fga-unb/template-latex-tcc

## Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG) ##

  * Responsável:
    * [Cristiano Fraga G. Nunes](mailto:cfgnunes@gmail.com)
  * Tipo de distribuição:
    * Classe `abntex2-cefetmg`
  * Descrição:
    * Este modelo é uma implementação das normas para produção de textos estabelecida pelo CEFET-MG
  * URL:
    * https://github.com/cfgnunes/latex-cefet-mg

## Instituto Militar de Engenharia (IME) ##

  * Responsável:
    * [Jan Segre](https://github.com/jansegre)
  * Tipo de distribuição:
    * Classe `ime-abntex2.cls`
  * Descrição:
    * "Classe para trabalho em latex no IME."
    * Customização de Capa, Folha de Rosto, Ficha Catalográfica e Folha de aprovação
  * URL:
    * https://github.com/jansegre/ime-abntex2

## Escola Politécnica da Universidade de São Paulo (EPUSP) ##

  * Responsável:
    * [Bruno Fernandes](mailto:brunocfp@gmail.com)
  * Tipo de distribuição:
    * Pacote `capa-epusp-abntex2.sty`
  * Descrição:
    * Customizações do abntex2 (capa e folha de rosto) para monografias (trabalhos de conclusão de curso, dissertações e teses) da Escola Politécnica da USP;
    * Para utilizar, copie o arquivo `capa-epusp-abntex2.sty` para a pasta do seu projeto e adicione ao seu arquivo latex:
```
\usepackage{capa-epusp-abntex2}
```
  * URL:
    * https://github.com/brunocfp/capa-epusp-abntex2
    * (ver [discussão no grupo de desenvolvedores](https://groups.google.com/forum/#!msg/abntex2/nXuYyFGzB1w/OjNs3ATa1XQJ))

## Universidade Estadual Paulista (Unesp) - Programa Interunidades de Pós-Graduação em Ciência e Tecnologia em Materiais ##

  * Responsável:
    * [Alexandre Fioravante de Siqueira](https://sites.google.com/site/siqueiraaf/)
  * Tipo de distribuição:
    * Pacote `abntex2-unesp-posmat.sty`
  * Descrição:
    * Contém modificações do cabeçalho, capítulos, fonte, entre outras.
    * Para utilizar, copie o arquivo `abntex2-unesp-posmat.sty` para a pasta do seu projeto e adicione ao seu arquivo latex:
```
\usepackage{abntex2-unesp-posmat}
```
  * URL:
    * https://github.com/alexandrejaguar/posmat-unesp

## Universidade Federal de Santa Catarina (UFSC) ##

1. **Customização de [Mateus Dubiela Oliveira](https://github.com/mateusduboli)**
   * Tipo de distribuição:
     * Classe `ufsc-thesis.cls`
   * Descrição:
     * Customização de capa, comandos de citação e modelo simplificado de documento
   * URL:
     * https://github.com/mateusduboli/ufsc-thesis-latex

1. **Customização de [Luiz-Rafael Santos](https://github.com/lrsantos11) e [Evandro Coan](https://github.com/evandrocoan)**
   * Tipo de distribuição:
     * Pacote `ufscthesisx.sty`
   * Descrição:
     * Customização do abnTeX2 para o modelo indicado pela Biblioteca Universitária da UFSC
   * URL:
     * https://github.com/ufsc/ufscthesisx


## Instituto de Pesquisas Tecnológicas do Estado de São Paulo (IPT) ##

  1. **Customização de [João Ricardo Petreli Jorge](mailto:joao.petrelli@gmail.com)**:
    * Tipo de distribuição:
      * Pacote `iptex.sty`
    * Descrição:
      * Customização de capa, folha de rosto, novos comandos e fonte
    * URL:
      * https://github.com/joaopetreli/iptex

  1. **Customização de [Leandro Avanço](mailto:leandro.avanco@gmail.com)**:
    * Tipo de distribuição:
      * Pacote `iptabntex2.sty`
    * Descrição:
      * Configuração da fonte Arial;
      * Configuração do modelo para utilizar Sumário no padrão ABNT 6027;
      * Configuração das opções de Referências conforme manual do IPT;
      * Configuração para remoção de espaços extras entre as frases;
      * Remoção da hifenização;
      * Adequação do espaçamento entre linhas;
      * Adequação dos tamanhos das fontes;
      * Novos comandos para curso, área de concentração, membros da banca, afiliação, mês e palavras chaves;
      * Alinhamento do título do capítulo Referencias a esquerda;
      * Criação de estilo de capítulo conforme manual do IPT;
      * Customização da capa, folha de aprovação e folha de rosto para o padrão IPT, com os novos comandos criados;
      * Configuração para numeração das páginas em modo 'twoside';
      * Reconfiguração da página de Dedicatória;
      * Reconfiguração das fontes no Sumário;
      * Ajuste do espaçamento da Lista de Siglas;
      * Configuração para remover espaços excessivos entre parágrafos no modo 'twoside';
      * Reconfiguração para manter o '-' no Apêndice e Anexo no Sumário
    * URL:
      * https://github.com/lavanco/iptabntex2

## Sistemas de Informação da Universidade Federal de Viçosa (UFV) ##

  * Responsável:
    * [Rodrigo Smarzaro](mailto:smarzaro@gmail.com)
  * Tipo de distribuição:
    * Pacote `abntex2-UFV.sty`
  * Descrição:
    * Customização de capa, folha de rosto, novos comandos
  * URL:
    * https://bitbucket.org/smarzaro/abntex2-ufv/

## Universidade do Sul de Santa Catarina (Unisul) ##

  * Responsável:
    * [Jonathan Henrique de Souza](mailto:jonathan.henrique@icloud.com)
  * Tipo de distribuição:
    * Classe `abntex2-unisul.cls`
  * Descrição:
    * Customização de capa, folha de rosto, novos comandos, fontes
    * Modelo próprio de trabalho acadêmico
  * URL:
    * https://github.com/jonathanhds/abntex2-unisul

## Universidade Regional do Noroeste do Estado do Rio Grande do Sul (UNIJUI) ##

  * Responsável:
    * [Gustavo Freddo Breunig](mailto:gustavofbreunig@gmail.com)
  * Tipo de distribuição:
    * Pacote `unijui.sty`
  * Descrição:
    * Espaçamentos da capa e folha de rosto de acordo com o documento oficial
    * Fonte Arial (pode ser Times também)
    * Tamanho das fontes
    * Folha de Aprovação
    * Título das referências em negrito
  * URL:
    * https://github.com/gustavofbreunig/abntex2unijui

## Universidade Federal do Paraná (UFPR) ##

  * Responsável:
    * [Emilio Kava](mailto:e_e_k_@hotmail.com)
  * Tipo de distribuição:
    * Pacote `UFPR.sty`
  * Descrição:
    * Customização de capa, folha de rosto, sumário, fontes dos títulos principais, lista de símbolos e siglas
  * URL:
    * [Código do pacote](https://code.google.com/p/ufpr-abntex/source/browse/)
    * [Discussão no fórum latex-br](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/latex-br/mgjR_a9yhOw/egeSyysWgiUJ)

## Instituto de Pesquisas Energéticas e Nucleares (IPEN) ##

  * Responsável:
    * [Vinicius Massuchetto](mailto:vmassuchetto@gmail.com)
  * Tipo de distribuição:
    * Pacote `ipen.sty`
  * Descrição:
    * Novo modelo com alteração de fontes
    * Customização de capa, folha de rosto, fontes
  * URL:
    * https://github.com/vmassuchetto/ipen-abntex2

## Universidade Federal de Alagoas (UFAL) ##

  * Responsável:
    * [Herica Machado](mailto:hericalu@gmail.com)
  * Tipo de distribuição:
    * Classe `diretrizes.cls`
  * Descrição:
    * Novos comandos de dados,
    * Customização de capa, folha de rosto, fontes
    * Alteração completa do layout padrão
  * URL:
    * https://code.google.com/p/modelo-monografia-ufal/

## Instituto Federal de Educação, Ciência e Tecnologia de São Paulo Campos do Jordão (IFSP) ##

  * Responsável:
    * [Matheus Liberato Domingues da Silva](mailto:matheusliberatosbs@gmail.com)
  * Tipo de distribuição:
    * Classe `tcc.cls`
  * URL:
    * https://github.com/MatheusLiberato/tcc/

## Universidade do Oeste de Santa Catarina (Unoesc) ##

  * Responsável:
    * [Jonas Alessi](mailto:alessi.jonas@gmail.com)
  * Tipo de distribuição:
    * Classe `abntex2-unoesc.cls`
  * URL:
    * https://github.com/jonasalessi/abntex2-unoesc

## Departamento de Engenharia de Controle e Automação da Universidade Federal de Ouro Preto (UFOP) ##

  * Responsável:
    * [Danny A. V. Tonidandel](mailto:tonidandel@gmail.com)
  * Tipo de distribuição:
    * Classe `abntex2ufop.cls`
  * Descrição:
    * Modelo 1 `modelo-trabalho-academico-compativel-normas-abnt':
      * Alterações de capa e elementos pré-textuais;
      * Separação de capítulos (da parte textual) em arquivos separados (pasta "capitulos");
      * Citação autor-data
    * Como usar?
      * Modelo 1: compilador pdflatex + biblatex para as referências
    * Modelo 2 - `LaTeX para Filósofos':
      * Classe abntex2ufop + BibLaTeX-ABNT (pacote de estilo)
      * Sistema de citações em notas de rodapé com nomenclatura reduzida (como op. cit., idem, ibidem etc), bem comum às Ciências Humanas. Ideal para notas bibliográficas e comentátios ao longo do texto;
    * Como usar?
      * Modelo 2: utilizar compilador XeLaTeX + biber para as referências 
  * URL:
    * https://github.com/tonidandel/abntex2ufop

## Instituto de Ciências da Computação e Matemática Computacional da Universidade de São Paulo (ICMC/USP) ##

  * Responsável:
    * [Humberto Lidio Antonelli](mailto:lordantonelli@gmail.com)
  * Tipo de distribuição:
    * Classe `icmc.cls`
  * Descrição:
    * Alterações de capas e elementos pré-textuais
    * Criação de dezenas de novos comandos
  * URL:
    * https://github.com/lordantonelli/thesis-model-icmc/
    * [Discussão no grupo abntex2](https://groups.google.com/d/msgid/abntex2/d54040f0-8404-41cf-ae11-c27116b79515%40googlegroups.com)

## Universidade Federal da Bahia (UFBA) ##

  * Responsável:
    * [Marton Sandes](mailto:mssandes@gmail.com)
  * Tipo de distribuição:
    * Pacote `UFBA.sty`
  * Descrição:
    * Alterações de capas e elementos pré-textuais
    * Novos comandos
    * Gráficos da faculdade
  * URL:
    * https://github.com/mssandes/ABNTEX_UFBA
    * [Discussão no grupo abntex2](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/abntex2/1oV0P_TVSTs/QZ-CJkHiPpEJ)

## Universidade Federal do Rio Grande do Sul (UFRGS) ##

  * Responsável:
    * [mcruas](https://github.com/mcruas)
  * Tipo de distribuição:
    * Classe `dissertacao-ufrgs-abntex2.cls`
  * Descrição:
    * Capa
    * Folha de rosto
    * Ficha catalográfica
    * Inclui modelo de trabalho acadêmico
  * URL:
    * https://github.com/mcruas/dissertacao-ufrgs-abntex2

## Escola Nacional de Ciências Estatísticas (ENCE) ##

  * Responsável:
    * [Leandro Marino](mailto:leandromarino@leandromarino.com.br)
  * Tipo de distribuição:
    * Pacote `abntex2-ENCE.sty`
  * Descrição:
    * Capa
    * Folha de rosto
    * Inclui modelo de trabalho acadêmico
    * Inclui modelo em Word
  * URL:
    * https://github.com/leandromarino/abntex2-ence

## Universidade do Estado do Amazonas (UEA) ##

  * Responsável:
    * [nilmonto](https://github.com/nilmonto)
  * Tipo de distribuição:
    * Classe `uea-abntex2.cls`
  * Descrição:
    * Capa, Folha de rosto, novos comandos
    * Inclui modelo de trabalho acadêmico
  * URL:
    * https://github.com/nilmonto/uea-abntex2

## Universidade Federal da Fronteira Sul (UFFS) ##

  * Responsável:
    * [Juliano Dorneles dos Santos](https://github.com/bughead)
  * Tipo de distribuição:
    * Classe `uea-abntex2.cls`
  * Descrição:
    * Alterações a padrão de capa
  * URL:
    * https://github.com/bughead/abntex2_uffs

## Universidade Estadual da Paraíba - UEPB: Centro de Ciências Humanas e Exatas - CCHE ##

  * Responsável:
    * [Brauner Gonçalves Coutinho](https://github.com/braunergc)
  * Tipo de distribuição:
    * Modelo
  * URL:
    * https://github.com/braunergc/cchetex

## Departamento de Ciência da Computação da Universidade Federal de Roraima (DCC/UFRR) ##

  * Responsável:
    * [Rafael Sá Menezes](https://github.com/RafaelSa94)
  * Tipo de distribuição:
    * Pacote `abntex_dcc_ufrr.sty`
  * Descrição:
    * Capa
    * Folha de rosto
    * Folha de aprovação
  * URL:
    * https://github.com/RafaelSa94/abntex_dcc_ufrr/

## Departamento de Computação e o Programa de Pós-Graduação em Ciência da Computação da Universidade Federal de Sergipe

  * Responsável:
    * [Kalil Araujo Bispo](https://git.dcomp.ufs.br/kalilbispo)
  * Tipo de distribuição:
    * Classe `dcomp-abntex2.cls`, pacotes e modelos.
  * Descrição:
    * Fontes -> Times New Roman
    * Sumário -> Tradicional, com hierarquia entre capítulos e seções
    * Listas -> Ilustrações, Tabelas e Códigos
    * Capa -> Imagens do DCOMP/PROCC e UFS adicionadas
    * Folha de rosto
    * Ficha catalográfica
    * Folha de Aprovação
  * URL:
    * https://git.dcomp.ufs.br/kalilbispo/abntex2-DCOMP-UFS


## Instituto Federal de Tecnologia do Piauí (IFPI) ##

* Responsável:
    * [Rafael M. Lins de Araújo](https://github.com/g0dkar)
  * Tipo de distribuição:
    * Um projeto completo e como parte dele o pacote abntex-ifpi, que pode ser usado separadamente.
  * Descrição:
    * Normalização de fontes
    * Capa no padrão da Instituição, com Brasão Nacional Oficial
    * Folha de rosto
    * Folha de Aprovação
    * Comando `\codigo{}` para alterar a fonte do texto para `monoespaçada`
    * Ambiente 'lista' para listas de pontos corretamente alinhadas ao texto: `\begin{lista} \item ... \item ... \end{lista}`
  * URL:
    * https://github.com/g0dkar/abntex-ifpi


## Faculdade de Tecnologia de Americana (FATEC-AM) ##

* Responsável:
    * [Kleber de Oliveira Andrade](https://github.com/kleberandrade/)
  * Tipo de distribuição:
    * Um projeto completo e como parte dele o pacote fatecam-abntex2, que pode ser usado separadamente.
  * Descrição:
    * Normalização de fontes
    * Listas -> Ilustrações, Tabelas, Quadros e Algoritmos
    * Capa no padrão da Instituição, com Brasão Nacional Oficial
    * Folha de rosto
  * URL:
    * https://github.com/kleberandrade/fatecam-abntex2


## Universidade Federal de Ouro Preto (PROFMAT-UFOP) ##

* Responsável:
    * [Prof. Edney Oliveira](mailto:edney@ufop.edu.br)
  * Tipo de distribuição:
    * Modelos de Dissertação para o PROFMAT-UFOP e Monografia para o curso de Matemática-UFOP
  * Descrição:
    * Adaptação da capa e contra-capa.
    * Inclusão no preâmbulo pacotes e adaptações matemáticas pertinentes aos usuários finais.
    * Modificação dos textos do Resumo, da Introdução e da Conclusão no arquivo mestre.
    * Inclusão no arquivo abntex2-modelo-include-comandos.tex, renomeando-o por abntex2-modelo-include-comandosUFOP.tex de uma seção sobre Teoremas e uma ampliação no texto da seção de Equações matemáticas.
    * Por incompatibilidades, remoção de tudo relacionado a Quadros.
  * URL:
    * https://github.com/edney04/Modelo-disserta-o-PROFMAT-UFOP-e-modelo-Monografia-Matem-tica-UFOP




# Deseja customizar o abnTeX2? #

Veja as [orientações sobre como customizar o abnTeX2](ComoCustomizar) para sua universidade ou instituição.

# Veja também #

[Iniciativas conhecidas com abnTeX2](Iniciativas)