## Visão geral
Além das informações que descrevem o serviço e as partes envolvidas, uma nota fiscal eletrônica deve ser assinada digitalmente. A assinatura digital, como sua análoga manuscrita, estabelece a autoria do documento. Ao contrário da assinatura manual, porém, a digital também garante que as informações no documento não mudaram após sua assinatura. Ela serve pois tanto para garantir a identidade do emitente quanto a integridade das informações da nota.

A assinatura se dá pelos seguintes passos:

1. A nota é gerada com as informações da transação;
2. todo o conteúdo passa por um algoritmo de Hash e sai com tamanho fixo;
3. o hash digest é assinado com a chave privada do emitente.

Tanto o cliente como o Fisco podem verificar a autenticidade da nota da seguinte maneira:

1. A nota inclui informação sobre a autoridade emissora do certificado usado na assinatura;
2. Obtém-se da autoridade certificadora a chave pública associada com a empresa emissora da nota;
3. Decifração do Hash digest com a chave pública;
4. Comparação do Hash digest resultante com o enviado na nota.

Se a assinatura for válida, não há como gerar o hash digest sem a chave privada, logo pode-se garantir que a nota foi de fato assinada por quem disse tê-la assinado.

## Certificado digital
Um certificado consiste em um 