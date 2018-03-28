**Integração Cadastro Forma de Pagamento**

**URL:** _/cadastro/forma_pagamento_

| Parâmetro | Documentação | Tipo de Dado |
| --------- | ------------ | ------------ |
|cod_forma_pagto_pdv|Código da forma de pagamento no PDV|inteiro|
|cod_forma_pagto_erp|Código da forma de pagamento no ERP|inteiro|
|tipo_forma_pagto|Caractere que identifica o tipo da forma de pagamento (C-Cartão TEF, M-Cartão POS, D-Dinheiro, O-Convênio)|texto(1)|
|tipo_troco|Tipo da forma de pagamento que será usada como troco|texto(1)|
|cod_conta_contabil_debito|Código da conta contábil de débito|inteiro|
|cod_conta_contabil_credito|Código da conta contábil de crédito|inteiro|
|percentual_juros_mora|Percentual de juros diários por atrazo|numero(5,2)|
|emite_contra_vale|Indica se tal forma de pagamento emite contra-vale (T-Sim, F-Não)|char(1)|
|abrir_gaveta|Indica se ao finalizar uma venda com tal forma de pagamento, um evento será enviada para o periférico abrir abrir a gaveta (T-Sim, F-Não) |char(1)|
|recebe_contra_vale|Indica se tal forma de pagamento recebe contra-vale (T-Sim, F-Não)|char(1)|
|percentual_acrescimo_venda|Valor para ser acrescido na venda quando finalizado em tal forma de pagamento|numero(10,2)|
|cod_moeda|Código referente à moeda cadastrada anteriormente, cuja forma de pagamento irá respeitar|inteiro|
|descricao|Descrição da forma de pagamento|texto(60)|

