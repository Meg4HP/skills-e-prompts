Preciso ajustar a integração de geração e verificação de pix via API de acordo com a documentação:

Gerar PIX  
POST https://www.links-pagamentos.online/api-pix/chave_encriptada

Headers:  
Content-Type: application/json

Body:

~~~jsonc
{
  "amount": 200,                // Valor total da transação em centavos (200 = R$2,00)
  "description": "Pagamento via Pix", // Descrição que aparecerá na cobrança
  "customer": {
    "name": "Carlos Eduardo",          // Nome completo do comprador
    "document": "25747510860",         // CPF (somente números)
    "email": "carlos.eduardo@gmail.com", // E-mail para contato ou envio do comprovante
    "phone": "11987654321"             // Telefone com DDD (somente números)
  },
  "item": {
    "title": "E-book Como Vender no Pix", // Nome do produto ou serviço
    "price": 200,                         // Preço unitário em centavos (200 = R$2,00)
    "quantity": 1                         // Quantidade de unidades
  },
  "paymentMethod": "PIX",                 // Sempre use "PIX" para este endpoint
  "utm": "utm_source=facebook&utm_medium=cpc&utm_campaign=ebook_pix" // (Opcional) Parâmetros UTM para rastrear a origem da venda
}
~~~

Resposta de Sucesso:

~~~jsonc
{
  "pixCode": "00020126870014br.gov.bcb.pix...", // Código PIX para pagamento
  "transactionId": "e674f6ae-d2ff-41e3-94b7-5b2bdc1d6276", // ID único da transação
  "status": "PENDING" // Status inicial da transação
}
~~~

---
Possíveis Erros:

~~~jsonc
{
  "error": "CPF inválido"
}
~~~

~~~jsonc
{
  "error": "Valor mínimo de R$ 1,00"
}
~~~

~~~jsonc
{
  "error": "Chave API inválida ou expirada"
}
~~~

Verificar Status do PIX  
GET https://www.links-pagamentos.online/api-pix/chave_encriptada?transactionId=id_da_transacao


Resposta de Sucesso:

~~~jsonc
{
  "status": "PENDING",  // Status atual: "PENDING" (aguardando) ou "COMPLETED" (pago)
  "paidAt": "2024-02-20T15:30:00Z"  // Data do pagamento (apenas quando COMPLETED)
}
~~~

Possíveis Erros:

~~~jsonc
{
  "error": "Transação não encontrada"
}
~~~

~~~jsonc
{
  "error": "Chave API inválida ou expirada"
}
~~~

Observações Importantes  
O transactionId retornado na criação do PIX deve ser usado para verificar o status posteriormente;  
A chave da API é única por usuário e deve ser mantida em sigilo;  
Muito importante - 'utm' é opcional, mas deve receber corretamente sempre quando disponivel: Parâmetros devem sempre ser repassados em todas as páginas, nos links e redirects, para rastreamento de campanhas (Não filtrar por utm_* ou qualquer outro filtro, apenas repassar parâmetros em geral). Caso ainda não tenha código para isso, não gerar: verificar e aplicar [README do nlo-params](https://github.com/Meg4HP/snippets-de-codigo/blob/main/repasse%20de%20parametros/README.md)  
Todos os valores monetários são em centavos;  
O CPF deve ser válido e conter apenas números (11 dígitos). CPFs inválidos serão rejeitados.  
O telefone deve incluir DDD e conter apenas números.