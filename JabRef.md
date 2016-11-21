# Instalação do JabRef #

  * Acessar o site http://jabref.sourceforge.net/download.php
  * Instalar a última versão estável

## Altere o idioma para português

1. Acessar no menu: Options -> Prefererences
2. Alterar 'Language' para 'Brazilian Portuguese'.

![Mudando o idioma para portugues](https://raw.githubusercontent.com/wiki/abntex/abntex2/images/JabRef-mudando-idioma-para-portugues.png)

## Alterar a codificação padrão para os novos arquivos que serão gerados

  1. Acessar Opções -> Preferências -> Geral
  1. Escolher **UTF-8**  em “Codificação Padrão”

![https://raw.githubusercontent.com/wiki/abntex/abntex2/images/JabRefCodificacaoPadrao.png](https://raw.githubusercontent.com/wiki/abntex/abntex2/images/JabRefCodificacaoPadrao.png)

**Observação**: para alterar a codificação de arquivos .bib já existentes, é preciso:

  1. Acessar Arquivo -> Propriedades da Base de Dados
  1. Escolher **UTF-8** em “Codificação da base de dados”

![https://raw.githubusercontent.com/wiki/abntex/abntex2/images/JabRefCodificacaoArquivo.png](https://raw.githubusercontent.com/wiki/abntex/abntex2/images/JabRefCodificacaoArquivo.png)

## Novos campos

- Ver manual do abntex2cite, "7 Novos campos" (`texdoc abntex2cite`)
- `urlaccessdate` (*Opções > Configurar campos gerais*. Adicionar `urlaccessdate` após `url`.)
- `isbn` (*Opções > Personalizar tipos de referências*. Adicionar em `book`, `booklet`, `inbook`, `incollection`, `inproceedings`, `proceedings`,)
- `issn` (*Opções > Personalizar tipos de referências*. Adicionar em `article`, `book`, `inproceedings`, e `proceedings`.)

## Novas entradas .bib

- Ver manual do abntex2cite, "8 Novas entradas .bib" (`texdoc abntex2cite`)
- `@journalpart`
- `@monography`
    * Campos Obrigatórios: `author`, `title`, `school`, `year`
    * Campos opcionais: `type`, `address`, `mounth`, `note`
- `@patent`
- `@thesis`
    * Campos Obrigatórios: `author`, `title`, `school`, `year`
    * Campos opcionais: `type`, `address`, `mounth`, `note`

