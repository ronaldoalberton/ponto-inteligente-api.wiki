**Integração Configuração Emissão NFC-e**

**URL:** _/configuracao/nfce_

| Parâmetro | Documentação | Tipo de Dado |
| --------- | ------------ | ------------ |
|cod_empresa|Código da Empresa|inteiro|
|cod_pdv|Código do PDV|inteiro|
|tempo_timeout|Tempo máximo de espera para resposta do SEFAZ em segundos|inteiro|
|numero_nota|Número da última nota fiscal emitida pelo PDV|inteiro|
|valor_maximo_venda_sem_cpf|Valor máximo de venda sem informar o CPF do cliente|numero(14,2)|
|valor_maximo_venda_com_cpf|Valor máximo de venda informando o CPF do cliente|numero(14,2)|
|tipo_ambiente|Tipo do ambiente para emissão de NFC-e (P-Produção, H-Homologação)|texto(1)|
|data_validade_certificado|Data de validade do certificado digital|data|
|imprimir_duas_copias|Imprimir duas cópias da NFC-e (0-Não, 1-Sim)|inteiro|
|cod_token_nfce|Código do Token da NFC-e|texto(10)|
|token|Token NFC-e|texto(36)|
|horario_verao|Respeita o horário de verão (0-Não, 1-Sim)|inteiro|
|time_zone|Fuso horário|texto(6)|

