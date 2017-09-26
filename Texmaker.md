# Instalação do Texmaker #

  * Acessar o site http://www.xm1math.net/texmaker/
  * Fazer a instalação padrão da última versão estável



## Instalação do Verificador Ortográfico para o Português ##

  * Acessar o site http://pt-br.libreoffice.org/projetos/projeto-vero-verificador-ortografico/
  * Baixar o arquivo zip do Verificador Ortográfico para o BrOffice 2.x
  * Descompactar os arquivos pt\_BR.dic e pt\_BR.aff para a pasta de instalação do  Textmaker. No Windows, normalmente em C:/Program Files/Texmaker
  * Na IDE do Textmaker acessar Opções -> Configurar o Textmaker
  * Escolher do lado esquerdo o link para as configurações do Editor
  * Selecionar o arquivo pt\_BR.dic para o campo Dicionário

![https://raw.githubusercontent.com/wiki/abntex/abntex2/images/TexmakerDic.png](https://raw.githubusercontent.com/wiki/abntex/abntex2/images/TexmakerDic.png)

## Instalação do Verificador Ortográfico no Linux (Debian e derivados) ##

  * Instalar o pacote `myspell-pt-br` com o seguinte comando
```bash
# apt install myspell-pt-br
```
  * Na IDE do Textmaker acessar Opções -> Configurar o Textmaker;
  * Escolher do lado esquerdo o link para as configurações do Editor;
  * Selecionar o arquivo `/usr/share/hunspell/pt_BR.dic` para o campo Dicionário.