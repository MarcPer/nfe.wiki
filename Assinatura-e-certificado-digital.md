## Visão geral
Além das informações que descrevem o serviço e as partes envolvidas, uma nota fiscal eletrônica deve ser assinada digitalmente. A assinatura digital, como sua análoga manuscrita, estabelece a autoria do documento. Ao contrário da assinatura manual, porém, a digital também garante que as informações no documento não mudaram após sua assinatura. Ela serve pois tanto para garantir a identidade do emitente quanto a integridade das informações da nota.

A assinatura se dá pelos seguintes passos:

1. A nota é gerada com as informações da transação;
2. todo o conteúdo passa por um [algoritmo de Hash](https://en.wikipedia.org/wiki/Hash_function), que gera uma série de caracteres de tamanho fixo;
3. esta série é assinada digitalmente com a chave privada do emitente.

O algoritmo de Hash é tal que se uma vírgula sequer mudar no conteúdo da nota, a série de caracteres gerada, chamada de *hash digest*, é totalmente modificada. Notas diferentes sempre dão origem, pois, a hash digests diferentes. Dessa forma, a comparação do hash digest da nota original com o da recebida permite dizer se houve mudança no conteúdo.

Tanto o cliente como o Fisco podem verificar a autenticidade da nota da seguinte maneira:

1. A nota inclui informação sobre a autoridade emissora do certificado usado na assinatura;
2. Obtém-se da autoridade certificadora a chave pública associada com a empresa emissora da nota;
3. Decifração do Hash digest com a chave pública;
4. Comparação do Hash digest gerado localmente a partir da nota com o que fora enviado com ela e decifrado com a chave pública.

A chave pública só irá decifrar corretamente o hash cifrado se ele tiver sido criptografado com a chave privada correta. Caso contrário, a sequência de caracteres obtida não será igual à que é gerada pelo algoritmo de hash da nota e a comparação irá falhar.

## Chaves pública e privada
*Por fazer*

## Certificado digital
Um certificado tipicamente contém informações da empresa detentora do certificado, do emissor do certificado, seu prazo de validade e assinatura do emissor, que comprova sua autoria. O certificado usado para comunicação da NFe segue especificação [x509](http://en.wikipedia.org/wiki/X.509) da *International Telecommunication Union*. Mais especificamente, o padrão adotado é o x509v3 que é o certificado x509 codificado na [base 64](https://en.wikipedia.org/wiki/Base64).

No Brasil, tipicamente ao comprar um certificado digital, um arquivo do tipo [PKCS12](http://en.wikipedia.org/wiki/PKCS_12) (extensão ```.p12``` ou ```.pfx```) é enviado ao comprador. Este arquivo contém o certificado e a chave privada (arquivo com extensão ```.pem```) e só pode ser aberto com uma senha, também enviada pela autoridade certificadora.

## Autoridades certificadoras
Alguns exemplos de emissoras no Brasil são:

* [SERPRO](http://www.serpro.gov.br/linhas-negocio/certificacao-digital)
* [SERASA](https://serasa.certificadodigital.com.br/)

## Outras referências

* [Explicações básicas sobre segurança, certificados e assinatura](http://searchsecurity.techtarget.com/definition/digital-certificate)
* [Descrição detalhada dos protocolos TLS/SSL](http://security.stackexchange.com/questions/20803/how-does-ssl-tls-work)