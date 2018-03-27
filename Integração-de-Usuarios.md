**Integração Cadastro de Usuários**

**URL:** _/cadastro/usuario_

| Parâmetro | Documentação | Tipo de Dado |
| --------- | ------------ | ------------ |
|cod_usuario|Código do usuário|inteiro|
|cod_empresa|Código da empresa relacionada ao usuário|inteiro|
|senha|Senha para acesso ao CISSBox|texto(10)|
|inativo|Indica se o usuário está ativo ou não [T-Inativo, F-Ativo]|texto(1)|
|tipo_usuario|Perfil do usuário [G-Gerente, O-Operadaor]|texto(1)|
**Integração Cadastro de Produtos**

**URL:** _/cadastro/produto_

| Parâmetro | Documentação | Tipo de Dado |
| --------- | ------------ | ------------ |
|cod_produto|Código do produto|inteiro|
|descricao_produto|Descricao do produto|texto(40)|
|codigo_barra|Código de barras do produto|numero(14)|
|inativo|Indica se o produto está ativo ou não [T-Inativo, F-Ativo]|texto(1)|

