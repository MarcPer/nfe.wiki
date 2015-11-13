# Notas fiscais eletrônicas
As documentações que descrevem a geração e envio de notas fiscais eletrônicas são comumente extensas e pouco objetivas. Espera-se este wiki ser um guia prático para sua geração e comunicação com as Secretarias da Fazenda ou Municípios.

O wiki contém informações tanto da NFe, nota fiscal eletrônica de produto, quanto da NFSe, nota fiscal de serviço. As do primeiro tipo são enviadas às Secretarias da Fazenda dos estados e consolidadas no banco de dados da Receita Federal, e seguem um padrão nacional, embora os endereços e alguns parâmetros usados na comunicação das notas difiram entre estados. As NFSes devem ser enviadas para um portal do município, e tanto a comunicação como as notas em si podem ser diferentes em cada município, porque não há um padrão obrigatório.

## NFe (Nota fiscal de produto)

### Referências

* [Perguntas frequentes - Portal NFe](http://www.nfe.fazenda.gov.br/portal/perguntasFrequentes.aspx?tipoConteudo=47FIo72z99s=)
* [Manual de orientação do contribuinte - versão 6.00](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=9hd38oni4Nc=)
* [Webservices de Homologação](http://hom.nfe.fazenda.gov.br/portal/WebServices.aspx)
* [Webservices de Produção](http://www.nfe.fazenda.gov.br/portal/WebServices.aspx)

## NFSe (Nota fiscal de serviço)
Cada município define como é feita a comunicação e o formato do XML que descreve o serviço e a tributação, chamado ora de *Recibo Provisório de Serviço*, ora de *Registro de Prestação de Serviços*, sempre com a sigla RPS. No entanto, há municípios que seguem o [padrão da ABRASF](http://www.flexdocs.com.br/guiaNFSe/gerar.RPS_v2.html) para o RPS, entre eles:
* Belo Horizonte
* Betim (verificar)
* Contagem (segundo [manual do usuário](http://www.contagem.mg.gov.br/arquivos/downloads/manual_usuario_nfs-e.pdf))

### Referências

#### Gerais
* [TagPlus](http://suporte.tagplus.com.br/knowledgebase/articles/239960-quais-s%C3%A3o-os-munic%C3%ADpios-atendidos-pela-nfs-e): Lista com alguns municípios e os padrões de NFSe adotados por cada.
* [Padrão RPS ABRASF](http://www.flexdocs.com.br/guiaNFSe/gerar.RPS_v2.html): Informações sobre o XML que descreve a NFSe
* [Notas Técnicas da ABRASF](http://www.abrasf.org.br/paginas_multiplas_detalhes.php?cod_pagina=1&titulo=TEMAS%20T%C9CNICOS&data=nao): Manual de integração e modelo conceitual da NFSe no padrão ABRASF.

#### Minas Gerais
* **Belo Horizonte** - [Manual de integração do contribuinte](http://www.pbh.gov.br/bhissdigital/download/nfse/Manual_De_Integracao_WebService_NFS-e_Belo_Horizonte.pdf): Informações para comunicação com o portal do município.
* **Betim** - [Página do GINFES](http://betim.ginfes.com.br/): A área do desenvolvedor contém informações sobre os WebServices, Schemas e os manuais de integração.
* **Contagem** - [Informações gerais](http://www.contagem.mg.gov.br/?guia=372059): Schemas, webservices e manual de integração.