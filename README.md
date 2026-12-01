# Cadastro com consulta de CEP

Fiz uma página de cadastro onde a pessoa digita o CEP e o endereço aparece sozinho.

Página no ar: https://morales7-dev.github.io/cadastro-cep/cadastro.html

## O que eu testei na API

1. **CEP certo (01001000):** deu status 200 e mostrou o endereço (Praça da Sé, São Paulo).
2. **CEP que não existe (99999999):** deu status 200, mas a resposta veio como erro: true.
3. **CEP incompleto (123):** deu Network Error no Hoppscotch. O certo seria erro 400, mas o navegador bloqueou.

## Mensagens que aparecem na página

- CEP incompleto: "CEP incompleto. Digite os 8 números."
- CEP não existe: "CEP não encontrado."
- Sem internet: "Sem conexão ou serviço indisponível."

## Observação

Fiz sozinho e pelo celular, com ajuda de IA. Por isso não tem commits de outras pessoas e usei o Hoppscotch no lugar do Thunder Client.
