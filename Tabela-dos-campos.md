# Campos no XML
A tabela abaixo mostra campos (obrigatórios ou opcionais) que podem ser encontrados no XML de uma NFE. A primeira coluna indica o campo e seus pais. Por exemplo, `<infNFe><emit><CNPJ>` dá a descrição do campo CNPJ, mas também indica que ele deverá estar dentro da tag `<emit>`, que por sua vez estará dentro da tag `<infNFe>`, como a seguir:

    <infNFe Id="NFe43120103987283000133550010000006241607910981" versao="2.00">
    <emit>
    <CNPJ>03987283000133</CNPJ>
    ...
    </emit>
    </infNFE>

Todas as tags devem estar dentro de uma tag mãe `<NFE>`, e esta será portanto omitida. A seguir a tabela:

Campo | Descrição | Exemplo |
----- | --------- | ------- |
`<?xml version="1.0" encoding="utf-8"?>` | Primeira tag do XML, explicita o formato do arquivo e sua decodificação (que deve ser UTF-8). | -- |
`<NFe xmlns="http://www.portalfiscal.inf.br/nfe">` | Schema da receita que indica as tags válidas no XML | -- |