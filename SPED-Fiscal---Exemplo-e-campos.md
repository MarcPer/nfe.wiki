# Exemplo
O exemplo abaixo foi retirado [daqui](http://www.spedbrasil.net/forum/topics/arquivo-contendo-o-bloco-k-sped-fiscal) e vários outros de arquivo de SPED Contábil se encontram [aqui](http://www1.receita.fazenda.gov.br/sistemas/sped-contabil/exemplos-de-arquivos.htm). Embora os campos do SPED Contábil sejam diferentes, a lógica de estruturação é a mesma da do SPED Fiscal e com os exemplos fica fácil entender como se deve ler a [documentação oficial][guia-pratico].

```
|0000|010|0|01012016|31012016|EMPRESA TESTE LTDA|99999999000272||RS|2243658792|4314902|||A|0|
|0001|0|
|0005|EMPRESA TESTE|40000000|RUA A|||CENTRO||||
|0100|EU|99999999131|939393|||||||||EU@EU.COM|3550308|
|0150|1|INDÚSTRIAS DE ACESSÓRIOS EM GERAL LTDA|1058|66666666000191|||3550308||RUA TORQUATO PEREIRA|99|||
|0150|PART01|Os Sopranos|1058|22204550000165||1675248438507|3106200||Rua dos Tuítes|770||Bairro da Rede|
|0175|15112014|11|111|
|0175|16112013|12|complemento anterior|
|0150|PART02|Breaking Bad|1058||15366264812|3946063476925|3106705||Rua dos Critais Azuis|737|Falar com Pinkman|El Paso|
|0190|CX|CX COM 50 UNIDADES|
|0190|UN|UNIDADE|
|0190|MT|METRO|
|0200|8899|TECIDO|||MT|01|99999999||||17|
|0200|8900|FORRO|||MT|01|34579098||||17|
|0200|8901|BOTÃO|||UN|01|23456765||||17|
|0220|CX|50|
|0200|8902|LINHA|||MT|01|87652345||||17|
|0200|8903|ETIQUETA|||UN|01|34567890||||17|
|0200|8904|SACO PLÁSTICO|||UN|02|45678765||||17|
|0200|770|COLETE FEMININO|||UN|04|23465432||||17|
|0210|8899|1,1|10|
|0210|8900|0,3|5|
|0210|8901|3|0|
|0210|8902|40|5|
|0210|8903|1|0|
|0210|8904|1|0|
|0200|771|COLETE FEMININO - SEGUNDA QUALIDADE|||UN|04|23456789||||17|
|0990|24|
|C001|0|
|C100|0|1|1|01|00|1|335||13012016|15012016|19250|0|||17500|2||||17500|2100|||1750|||||
|C170|1|8901||500|CX|17500||0|000|2101||17500|12|2100||||0|00||17500|10|1750||||||||||||||
|C190|000|2101|12|19250|17500|2100|0|0|0|1750||
|C990|5|
|D001|1|
|D990|2|
|E001|0|
|E100|01012016|31012016|
|E110|0|0|0|0|2100|0|0|0|0|0|0|0|2100|0|
|E500|0|01012016|31012016|
|E510|2101|00|17500|17500|1750|
|E520|0|0|1750|0|0|1750|0|
|E990|7|
|G001|1|
|G990|2|
|H001|1|
|H990|2|
|K001|0|
|K100|01012016|31012016|
|K200|31012016|770|10450|0||
|K200|31012016|8899|150|0||
|K200|31012016|8900|32961|0||
|K200|31012016|8901|2810|0||
|K200|31012016|8902|39800|0||
|K200|31012016|8903|10870|0||
|K200|31012016|8904|26870|0||
|K220|31012016|770|771|5|
|K230|10122015||2234/P|770|130|
|K235|28012016|8899|143||
|K235|28012016|8900|39||
|K235|28012016|8901|390||
|K235|28012016|8902|5200||
|K235|28012016|8903|130||
|K235|28012016|8904|130||
|K250|18012016|770|150|
|K255|18012016|8899|165||
|K990|20|
|1001|0|
|1010|N|N|N|N|N|N|N|N|N|
|1990|3|
|9001|0|
|9900|0000|1|
|9900|0001|1|
|9900|0005|1|
|9900|0100|1|
|9900|0150|1|
|9900|0190|3|
|9900|0200|8|
|9900|0210|6|
|9900|0220|1|
|9900|0990|1|
|9900|C001|1|
|9900|C100|1|
|9900|C170|1|
|9900|C190|1|
|9900|C990|1|
|9900|D001|1|
|9900|D990|1|
|9900|E001|1|
|9900|E100|1|
|9900|E110|1|
|9900|E500|1|
|9900|E510|1|
|9900|E520|1|
|9900|E990|1|
|9900|G001|1|
|9900|G990|1|
|9900|H001|1|
|9900|H990|1|
|9900|K001|1|
|9900|K100|1|
|9900|K200|7|
|9900|K220|1|
|9900|K230|1|
|9900|K235|6|
|9900|K250|1|
|9900|K255|1|
|9900|K990|1|
|9900|1001|1|
|9900|1010|1|
|9900|1990|1|
|9900|9001|1|
|9900|9990|1|
|9900|9999|1|
|9900|9900|44|
|9990|47|
|9999|112|
```

## Visão geral
Todos os campos são separados com `|` e o primeiro em cada linha (que chamaremos aqui de **chave**) sempre indica a que se referem as informações que seguem. Por exemplo, na terceira linha o primeiro valor é ```0005```, o que indica que os campos seguintes na mesma linha se referem aos "Dados complementares da Entidade", segundo o [guia prático da Receita][guia-pratico].

A ordem dos campos seguintes é indicada na documentação e deve ser respeitada. Se um deles não tiver valor, as barras delimitadoras deverão ficar vazias `||`.

Algumas chaves podem ser repetidas (informação de número de ocorrências na documentação), como é o caso da `K200`. Cada uma descreve um "Estoque Escriturado", segundo a documentação.

## Hierarquia
Algumas chaves indicam o início e o fim de uma seção. Por exemplo, as chaves `0000` e `9999` marcam sempre o início e o fim do documento, respectivamente. Outras seções com chaves de início e fim são os blocos; tipicamente iniciados com chaves com final `001` e terminados por chaves com final `990`. Por exemplo, a seção do arquivo que delimita o **bloco K** no documento é marcada pelas chaves `K001` e `K990`. Da mesma forma, tudo o que está entre `C001` e `C990` se refere ao **bloco C**.

Há outros valores, porém, que não são delimitados por chaves de início e fim, mas que obedecem também a uma hierarquia. Os campos com chave `0175`, por exemplo, indicam alterações nos dados de um participante e sempre fazem referência à chave `0150` mais próxima acima, que é a chave que indica os dados do participante correspondente. Por exemplo, há duas linhas com chave `0175` abaixo de uma linha com chave `0150`, esta última descrevendo a empresa `Os Sopranos`. Aquelas, portanto, são hierarquicamente filhas da linha com `Os Sopranos`. Alterações na empresa `Breaking Bad` deveriam vir abaixo da linha correspondente e ter novamente a chave `0175`.

A documentação oficial indica a relação pai-filho pelo nível hierárquico de cada chave. A chave `K200`, ("Estoque escriturado") mencionada anteriormente, tem nível hierárquico 3 enquanto a chave anterior, `K100` ("Período de apuração do ICMS/IPI"), tem nível 2, logo `K200` é filha de `K100`. A implicação lógica é que os itens `K200` que vêm abaixo de um item `K100` são movimentações de estoque dentro daquele período de apuração. De maneira geral, os registros são filhos da primeira linha acima com chave de nível hierárquico inferior.

A estrutura hierárquica é bem resumida nas primeiras 6 páginas do [Guia Prático][guia-pratico].

## Tipo, tamanho e número de ocorrências
Um campo pode ter o tipo numérico (`N`) ou alfanumérico (`C`). Os campos tamanho ("Tam") na documentação indicam o tamanho máximo daquele campo ou, se houver um asterisco, o número exato de caracteres ou números que ele deverá ter (e.g. `003*` significa exatamente três caracteres ou números). Quando o campo for numérico (isto é, quando o "tipo" for `N`), sempre há um tamanho especificado mas, quando o campo for alfanumérico ("tipo" `C`) e não houver tamanho definido, o máximo será de 255 caracteres.

O número de ocorrências é `1`, `V`, `1:1` ou `1:N`. Os dois primeiros se aplicam a chaves que não têm pai (o pai seria o delimitador da seção em que está); por exemplo `0100`, e indicam se pode haver apenas uma chave daquele tipo ou várias em um arquivo, respectivamente. Já os dois últimos valores (`1:1` e `1:N`) se aplicam a registros que possuem pais e naturalmente indicam se há um ou vários filhos por chave pai.

[guia-pratico]: http://www1.receita.fazenda.gov.br/sistemas/sped-fiscal/download/GUIA_PRATICO_DA_EFD-Versao_2.0.17.pdf