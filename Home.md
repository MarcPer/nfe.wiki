# Introdução
Este wiki trata da geração e envio de NFes (Nota Fiscal Eletrônica) e geração de arquivos de SPED (Serviço Público de Escrituração Digital).

## Notas fiscais eletrônicas
O wiki contém informações tanto da NFe, nota fiscal eletrônica de produto, quanto da NFSe, nota fiscal de serviço. As do primeiro tipo são enviadas às Secretarias da Fazenda dos estados e consolidadas no banco de dados da Receita Federal, e seguem um padrão nacional, embora os endereços e alguns parâmetros usados na comunicação das notas difiram entre estados. As NFSes devem ser enviadas para um portal do município, e tanto a comunicação como as notas em si podem ser diferentes em cada município, porque não há um padrão obrigatório.

Ambos os tipos são representados como arquivos XML e a comunicação se dá pelos webservices disponibilizados.

### NFe (Nota fiscal de produto)

#### Referências

* [Perguntas frequentes - Portal NFe](http://www.nfe.fazenda.gov.br/portal/perguntasFrequentes.aspx?tipoConteudo=47FIo72z99s=)
* [Manual de orientação do contribuinte - versão 6.00](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=9hd38oni4Nc=)
* [Webservices de Homologação](http://hom.nfe.fazenda.gov.br/portal/WebServices.aspx)
* [Webservices de Produção](http://www.nfe.fazenda.gov.br/portal/WebServices.aspx)

### NFSe (Nota fiscal de serviço)
Cada município define como é feita a comunicação e o formato do XML que descreve o serviço e a tributação, chamado ora de *Recibo Provisório de Serviço*, ora de *Registro de Prestação de Serviços*, sempre com a sigla RPS. No entanto, há municípios que seguem o [padrão da ABRASF](http://www.flexdocs.com.br/guiaNFSe/gerar.RPS_v2.html) para o RPS, entre eles:
* Belo Horizonte
* Betim (verificar)
* Contagem (segundo [manual do usuário](http://www.contagem.mg.gov.br/arquivos/downloads/manual_usuario_nfs-e.pdf))

#### Referências

##### Gerais
* [TagPlus](http://suporte.tagplus.com.br/knowledgebase/articles/239960-quais-s%C3%A3o-os-munic%C3%ADpios-atendidos-pela-nfs-e): Lista com alguns municípios e os padrões de NFSe adotados por cada.
* [Padrão RPS ABRASF](http://www.flexdocs.com.br/guiaNFSe/gerar.RPS_v2.html): Informações sobre o XML que descreve a NFSe
* [Notas Técnicas da ABRASF](http://www.abrasf.org.br/paginas_multiplas_detalhes.php?cod_pagina=1&titulo=TEMAS%20T%C9CNICOS&data=nao): Manual de integração e modelo conceitual da NFSe no padrão ABRASF.

##### Minas Gerais
* **Belo Horizonte** - [Manual de integração do contribuinte](http://www.pbh.gov.br/bhissdigital/download/nfse/Manual_De_Integracao_WebService_NFS-e_Belo_Horizonte.pdf): Informações para comunicação com o portal do município.
* **Betim** - [Página do GINFES](http://betim.ginfes.com.br/): A área do desenvolvedor contém informações sobre os WebServices, Schemas e os manuais de integração.
* **Contagem** - [Informações gerais](http://www.contagem.mg.gov.br/?guia=372059): Schemas, webservices e manual de integração.

## SPED
Os arquivos SPED contêm informações sobre produtos ou serviços já feitos (e possivelmente para os quais já foram emitidas notas fiscais) e devem ser enviados mensalmente por empresas que satisfaçam alguns critérios. O envio necessariamente deve ser feito pelos [programas oferecidos](http://idg.receita.fazenda.gov.br/orientacao/tributaria/declaracoes-e-demonstrativos/sped-sistema-publico-de-escrituracao-digital/sped-sistema-publico-de-escrituracao-digital) pela Receita mas, eles permitem a importação de arquivos com a estrutura correta que tenham sido gerados de outra maneira.

O arquivo importado consiste de campos separados com ```|``` (barras). Exemplos são dados na página de SPED do Wiki (em breve).

#### Referências
* [Guia prático da EFD (Escrituração Fiscal Digital) v2.0.17](http://www1.receita.fazenda.gov.br/sistemas/sped-fiscal/download/GUIA_PRATICO_DA_EFD-Versao_2.0.17.pdf) - Manual com os campos a serem preenchidos.
* [Download do PVA (Programa Validador e Assinador)](http://idg.receita.fazenda.gov.br/orientacao/tributaria/declaracoes-e-demonstrativos/sped-sistema-publico-de-escrituracao-digital/sped-sistema-publico-de-escrituracao-digital) - Programa que deve ser obrigatoriamente usado para validação e envio de arquivo SPED.
* [Receita, SPED Fiscal](http://www1.receita.fazenda.gov.br/sistemas/sped-fiscal/default.htm) - Página oficial do projeto SPED Fiscal da RFB.