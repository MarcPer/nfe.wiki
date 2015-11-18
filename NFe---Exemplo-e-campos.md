### Exemplo
O exemplo abaixo de uma NFE já assinada inclui alguns dos campos (alguns obrigatórios , outros opcionais) que podem ser encontrados no XML de uma NFE e explicita a estrutura a ser seguida.
```xml
<?xml version="1.0" encoding="utf-8"?>
<NFe xmlns="http://www.portalfiscal.inf.br/nfe">
<infNFe Id="NFe43120103987283000133550010000006241607910981" versao="2.00">
  <ide>
    <cUF>43</cUF>
    <cNF>60791098</cNF>
    <natOp>5.101 - VENDA</natOp>
    <indPag>1</indPag>
    <mod>55</mod>
    <serie>1</serie>
    <nNF>624</nNF>
    <dEmi>2012-01-25</dEmi>
    <tpNF>1</tpNF>
    <cMunFG>4313409</cMunFG>
    <tpImp>1</tpImp>
    <tpEmis>1</tpEmis>
    <cDV>1</cDV>
    <tpAmb>2</tpAmb>
    <finNFe>1</finNFe>
    <procEmi>0</procEmi>
    <verProc>2.02</verProc>
  </ide>
  <emit>
    <CNPJ>03987283000133</CNPJ>
    <xNome>MINHA EMPRESA TESTE LTDA.</xNome>
    <xFant>MINHA EMPRESA FANTASIA TESTE</xFant>
    <enderEmit>
    <xLgr>RUA TESTE</xLgr>
    <nro>123</nro>
    <xBairro>CENTRO</xBairro>
    <cMun>4312345</cMun>
    <xMun>PORTO ALEGRE</xMun>
    <UF>RS</UF>
    <CEP>93000000</CEP>
    <cPais>1058</cPais>
    <xPais>BRASIL</xPais>
    <fone>5111223344</fone>
    </enderEmit>
    <IE>0868689965</IE>
    <CRT>1</CRT>
  </emit>
  <dest>
    <CNPJ>99999999000191</CNPJ>
    <xNome>NF-E EMITIDA EM AMBIENTE DE HOMOLOGACAO - SEM VALOR FISCAL</xNome>
    <enderDest>
      <xLgr>AV. DOS TESTES</xLgr>
      <nro>202</nro>
      <xBairro>CENTRO</xBairro>
      <cMun>4369854</cMun>
      <xMun>PORTO ALEGRE</xMun>
      <UF>RS</UF>
      <CEP>93000000</CEP>
      <cPais>1058</cPais>
      <xPais>BRASIL</xPais>
    </enderDest>
    <IE>ISENTO</IE>
  </dest>
  <det nItem="1">
    <prod>
      <cProd>15036</cProd>
      <cEAN/>
      <xProd>PRODUTO TESTE REF 123123</xProd>
      <NCM>84123123</NCM>
      <CFOP>5101</CFOP>
      <uCom>UN</uCom>
      <qCom>1.0000</qCom>
      <vUnCom>590.0000</vUnCom>
      <vProd>590.00</vProd>
      <cEANTrib/>
      <uTrib>UN</uTrib>
      <qTrib>1.0000</qTrib>
      <vUnTrib>590.0000</vUnTrib>
      <indTot>1</indTot>
    </prod>
    <imposto>
      <ICMS>
        <ICMSSN101>
          <orig>0</orig>
          <CSOSN>101</CSOSN>
          <pCredSN>2.82</pCredSN>
          <vCredICMSSN>16.64</vCredICMSSN>
        </ICMSSN101>
      </ICMS>
      <PIS>
        <PISOutr>
          <CST>99</CST>
          <vBC>0.00</vBC>
          <pPIS>0.00</pPIS>
          <vPIS>0.00</vPIS>
        </PISOutr>
      </PIS>
      <COFINS>
        <COFINSOutr>
          <CST>99</CST>
          <vBC>0.00</vBC>
          <pCOFINS>0.00</pCOFINS>
          <vCOFINS>0.00</vCOFINS>
        </COFINSOutr>
      </COFINS>
    </imposto>
  </det>
  <total>
    <ICMSTot>
      <vBC>0.00</vBC>
      <vICMS>0.00</vICMS>
      <vBCST>0.00</vBCST>
      <vST>0.00</vST>
      <vProd>590.00</vProd>
      <vFrete>0.00</vFrete>
      <vSeg>0.00</vSeg>
      <vDesc>0.00</vDesc>
      <vII>0.00</vII>
      <vIPI>0.00</vIPI>
      <vPIS>0.00</vPIS>
      <vCOFINS>0.00</vCOFINS>
      <vOutro>0.00</vOutro>
      <vNF>590.00</vNF>
    </ICMSTot>
  </total>
  <transp>
    <modFrete>1</modFrete>
  </transp>
  <cobr>
    <dup>
      <nDup>624</nDup>
      <dVenc>2013-02-08</dVenc>
      <vDup>590.00</vDup>
    </dup>
  </cobr>
  <infAdic>
    <infCpl>TESTE DE INFORMACOES ADICIONAIS</infCpl>
  </infAdic>
</infNFe>
<Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
  <SignedInfo>
    <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
    <SignatureMethod Algorithm="http://www.w3.org/2000/09/xmldsig#rsa-sha1"/>
    <Reference URI="#NFe43120101951363000175550010000006241607910981">
    <Transforms>
    <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
    <Transform Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315"/>
    </Transforms>
    <DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"/>
    <DigestValue>w9ST4BFe2YG5i/ifHycd4fBMQ=</DigestValue>
    </Reference>
  </SignedInfo>
  <SignatureValue>El98tgmZRnakzzbLqjzuLDlWzL5cZJc8Xg8BOnffj5SIfqhuSvq/v7UOy6Sz80u4dV1GCFuycOV4wHdIfitzlmnfiDJkjIpjrrYOwOpiL5DCXgPWcbRwAVjIA04T/d6AL/dErwKvpS1GBAySz/Ds6KX03jtheFNgCpyeg=</SignatureValue>
  <KeyInfo>
    <X509Data>
      <X509Certificate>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</X509Certificate>
    </X509Data>
  </KeyInfo>
</Signature>
</NFe>
```

### Como ler o manual de leiaute da Receita
Todos os campos estão descritos na [nota técnica 2013/005 v1.22](http://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=tW+YMyk/50s=), no anexo I, mas não há legenda no documento, que resolvi incluir abaixo:

1. **#**: Número incremental do campo para referência no próprio anexo.
2. **ID**: Identificador usado apenas para referência no próprio anexo.
3. **Campo**: Nome do campo que estará no arquivo XML
4. **Descricao**: Descrição sobre o campo
5. **Ele**: Tipo do campo, que deve ser um dos seguintes
  * **G**: Tag de XML com filhos, e.g. a tag `<ide>` em `<ide> <cUF>31</cUF> </ide>`
  * **A**: Atributo da tag referenciada na coluna `Pai`, e.g. o atributo `nItem` em `<det nItem="1">`
  * **ID**: Atributo `ID` da tag `infNFe` 
  * **RC**: Regra de validação, não deve ser preenchido.
  * **E**: Tag contendo valor cujo tipo é especificado na coluna **Tipo**. Por exemplo, a tag `<cUF>` em `<cUF>31</cUF>`
  * **CE**:
  * **CG**:
6. **Pai**: Tag pai do item. Se item for também uma tag, deverá estar dentro da tag pai; se for um atributo, deverá estar na própria tag pai, como `versao` em `<infNFe versao="...">`, cujo pai é `infNFe`
7. **Tipo**: Atributo para tags cujos filhos são valores e não outras tags, como `<dEmi>2010-12-02</dEmi>`. Pode ser um dos seguintes:
  * **C**: Caracter qualquer
  * **N**: Número inteiro ou racional com ponto separando os decimais
  * **D**: Data no formato especificado na coluna **Observação**. Pode ser *AAAA-MM-DDTHH:mm:ss* como em `<dhRecbto>2010-12-02T16:59:41</dhRecbto>` ou *AAAA-MM-DD* como em `<dVenc>2014-05-28</dVenc>`.
8. **Ocor.**: Número de ocorrências de uma tag. Por exemplo, a tag `<detExport>` está associada ao valor 0-500 nessa coluna, e pode portanto aparecer na nota fiscal de 0 a quinhentas vezes.
9. **Tam.**: Tamanho permitido do valor em uma tag do tipo **E**, i.e. uma tag que não tem outras tags como filhas. Pode ser um intervalo como *1-60* em `cProd`, um conjunto como *0, 8, 12, 13, 14* em `cEANTrib`, e pode incluir tamanhos possíveis antes e depois do ponto separador no caso de campos numéricos. Por exemplo, o campo `vUnTrib` tem tamanho *11v0-10*, o que significa 11 dígitos antes do ponto e de 0 a 10 depois (e.g. 12345678901.0001).
10. **Observação**: Observação específica do campo.

### Minúcias em campos específicos
Chave de acesso da nota. Toda nota fiscal tem uma tag `NFe` com o atributo `Id`, chamado na documentação técnica de "Chave de acesso", e cujo valor é uma sequência de 47 caracteres. A chave de acesso é formada, segundo a [NT2009/006](http://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=tW+YMyk/50s=) pág. 37, pelos seguintes, na ordem mostrada:

* Caracteres *NFe*: (importante manter as maiúsculas e a letra *e* minúscula) [3 caracteres]
* AAMM: Ano e mês da emissão da nota (eg. 1504) [4 caracteres]
* CNPJ: CNPJ do emitente [14 caracteres]
* mod: Modelo da nota (tipicamente 55; 65 para NFC-e; ver [NT2013/005-v1.22](http://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=tW+YMyk/50s=), pág. 45) [2 caracteres]
* serie: Número escolhido pelo emitente para controle interno (não pode ser entre 890 a 899, restritos à emissão pelo site do Fisco nem de 900 a 999, restritos à emissão no SCAN [3 caracteres]
* nNF: Número do documento fiscal [9 caracteres]
* tpEmis: Tipo de emissão. Ver [NT2013/005-v1.22](http://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=tW+YMyk/50s=) [1 caracter]
* cNF: Valor aleatório escolhido pelo emitente para evitar duplicidade da chave [8 caracteres]
* DV: Dígito verificador, gerado a partir dos campos anteriores pelo algoritmo descrito a seguir [1 caracter]

O dígito verificado é gerado pelo [seguinte algoritmo](www.tce.mt.gov.br/conteudo/download/id/30069):
> O  dígito  verificador  da  chave  de  acesso  da  NF-e  é  baseado  em  um  cálculo  do módulo 11. O módulo 11 de um número é calculado multiplicando-se cada algarismo pela seqüência de multiplicadores 2,3,4,5,6,7,8,9,2,3, ... posicionados da direita para a esquerda.
A somatória dos resultados das ponderações dos algarismos é dividida por 11 e o DV (dígito verificador) será a diferença entre o divisor (11) e o resto da divisão: 
 DV = 11 - (resto da divisão)  
Quando o resto da divisão for 0 (zero) ou 1 (um), o DV deverá ser igual a 0 (zero).

**Exemplo**: Suponha que a chave tenha apenas 10 caracteres se desconsiderados o "NFe" e DV. Nesse caso o algoritmo seria aplicado da seguinte forma:

Dígito  | Multiplicador | **Produto**
------- | ------------- | -----------
1       | 3             | 3
5       | 2             | 10
0       | 9             | 0
6       | 8             | 48
4       | 7             | 32
7       | 6             | 49
9       | 5             | 54
0       | 4             | 0
1       | 3             | 3
2       | 2             | 4

A soma dos produtos é 203 que, dividido por dá 18 resto 5. O dígito verificador logo é 11 - 5 = 6. Se o resto fosse 0 ou 1, o dígito verificador seria 0.

### Alguns esclarecimentos sobre campos específicos:

Campo | Descrição | Referência |
----- | --------- | ---------- |
`xml` | Primeira tag do XML, explicita o formato do arquivo e sua decodificação (que deve ser UTF-8). | [w3schools](http://www.w3schools.com/xml/)
`NFe` | Schema da receita que indica as tags válidas no XML |
`infNFe` | Informações da nota. Apenas informações da assinatura não são colocadas dentro desta tag. Contém atributos versão e Id (chave de acesso)|
`ide` | Informações gerais da nota, como a categoria do serviço e data de emissão |
`cUF` | Código da Unidade Federal | [IBGE](http://www.ibge.gov.br/home/geociencias/areaterritorial/principal.shtm) |
`cNF` | Código arbitrário de 8 caracteres incluído, com `tpEmis`, na chave de acesso. | [Nota técnica 2007/005](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=OK31wgvsgf0=), pág. 4 |
`natOp` | Natureza da operação |  |
`indPag` | Forma de pagamento (0: à vista, 1: à prazo, 2: outros)  | [Nota técnica 2013/005] (http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=Y8Fq5xEqz7M=)  |
`mod` | Modelo da nota: 55 para NFE e 65 para nota fiscal de consumidor eletrônica (NFCe).  | [Nota técnica 2012/004] (http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=FbhXv6LN5zw=) e [perguntas frequentes] (http://www.nfe.fazenda.gov.br/portal/perguntasFrequentes.aspx?tipoConteudo=E4+tmY+ODf4=) |
`tpEmis` | Forma de emissão da NFE (Normal é _1_) | [Nota técnica 2007/005](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=OK31wgvsgf0=), pág. 3 |
`emit` | Tag raiz com as informações do emitente | |
`CNPJ` | CNPJ do emitente | |
`xNome` | Nome da empresa | |
`xFant` | Nome fantasia da empresa | |
`enderEmit` | Tag dentro da qual são incluídas informações de endereço do emitente. | |
`xLgr` | Logradouro | |
`nro` | Número do endereço. Se validação da nota for feita usando [libxml](http://www.xmlsoft.org/) e os arquivos XSD da Receita, [é necessário](https://groups.google.com/d/msg/nfephp/WUrnn3yGWeY/suUdOd6OLB8J) mudar o padrão de validação deste campo, trocando `{0,}` por `*` em `tiposBasico_v3.10.xsd` | |
`xBairro` | Bairro | |
`cMun` | Código do município | [IBGE] (http://www.ibge.gov.br/home/geociencias/areaterritorial/area.shtm) |
`fone` | Telefone com DDD seguido do número. Comporta até 11 dígitos. | [Nota técnica 2007/005](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=OK31wgvsgf0=), pág. 4 |
`cPais` | Código do país | [Banco Central](http://www.bcb.gov.br/rex/Censo2000/port/manual/pais.asp?idpai=censo2000inf) |
`NVE` | Nomenclatura de valor aduaneiro. Código composto de duas letras e 4 algarismos que identifica a mercadoria para aprimorar estatística de comércio exterior da RFB. Um produto pode possuir mais de um código. | [Tabela de códigos na RFB](http://www.receita.fazenda.gov.br/aduana/Estatisticas.htm)
`CFOP` | Código Fiscal de Operações e Prestações. Identifica como se deu a compra e com que finalidade (e.g. *1111: Compra para industrialização de mercadoria recebida anteriormente em consignação industrial*) | [RFB](http://www1.receita.fazenda.gov.br/sistemas/efd-contribuicoes/tabela-codigos/Tabela_CFOPOperacoesGeradorasCreditos.xls) e [Site Contábil](http://www.sitecontabil.com.br/tabelas/cfop/pag_um.html) |
`NCM` | Código do produto ou serviço prestado. Informar apenas os dois dígitos (correspondendo ao *capítulo* do produto) se a operação não for de comércio exterior ou o produto não tiver tributação do IPI | [Códigos NCM na RFB](http://www4.receita.fazenda.gov.br/simulador/PesquisarNCM.jsp) e [Nota técnica 2013/005] (http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=Y8Fq5xEqz7M=), pág. 54 |
`EXTIPI` | Exceção da Tabela de Incidência do Imposto sobre Produtos Industrializados. Declara que uma alíquota diferente de IPI deverá ser aplicada ao produto, não a definida pelo seu código NCM, como normal. | [Ass Tecnologia](http://www.asstecnologia.com.br/blog/?p=2088) e [Lista de exceções na RFB](http://www.receita.fazenda.gov.br/aliquotas/downloadarqtipi.htm)