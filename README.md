# Guia de Integração da Verificação de Identidade Monetarie

## 1. Objetivo

Este documento orienta a integração de sistemas parceiros com a jornada hospedada de verificação de identidade da Monetarie.

A jornada permite que o parceiro redirecione o usuário para uma página segura da Monetarie, onde serão realizadas a captura facial e a prova de vida. Ao final, o usuário retorna ao sistema do parceiro.

O parceiro não precisa integrar diretamente com o provedor biométrico nem implementar captura por câmera.

Ambientes:

| Ambiente | Identity API | Jornada do usuário |
| --- | --- | --- |
| Produção | `https://identity.monetarie.com` | `https://verify.monetarie.com` |
| Homologação | Informado durante o onboarding | Informado durante o onboarding |

As URLs de produção não utilizam o prefixo `/api`.

---

## 2. Visão geral do fluxo

```text
Usuário inicia uma proposta no sistema do parceiro
  -> Backend do parceiro cria uma jornada na Monetarie
  -> Monetarie retorna uma verification_url temporária
  -> Sistema do parceiro redireciona o usuário para a verification_url
  -> Usuário realiza a verificação facial na Monetarie
  -> Monetarie redireciona o usuário para o sistema do parceiro
  -> Backend do parceiro consulta o resultado definitivo
```

O navegador do usuário não deve chamar o endpoint de criação da jornada. Essa chamada deve ser realizada exclusivamente pelo backend do parceiro.

---

## 3. Informações necessárias para habilitação

Antes da homologação, o parceiro deve fornecer à Monetarie:

- nome da empresa e do produto;
- responsáveis técnicos;
- URLs de retorno de homologação;
- URLs de retorno de produção;
- URL para recebimento de webhook, caso utilize notificações;
- finalidade das verificações;
- estimativa de volume mensal.

A Monetarie fornecerá:

- `client_id`;
- `client_secret`;
- endereço do ambiente de homologação;
- suporte para validação do primeiro fluxo completo.

O `client_secret` é apresentado somente no provisionamento ou na rotação da credencial.

---

## 4. Segurança das credenciais

As credenciais devem ser armazenadas em cofre de segredos ou variável de ambiente protegida no backend.

Nunca inclua `client_id` ou `client_secret` em:

- frontend web;
- aplicativo mobile;
- parâmetros de URL;
- código-fonte público;
- logs;
- ferramentas de analytics;
- mensagens de erro apresentadas ao usuário.

A autenticação utiliza os seguintes headers:

```http
X-Client-Id: <client_id>
X-Client-Secret: <client_secret>
```

---

## 5. Criar uma jornada de verificação

Endpoint:

```http
POST /v1/verification-journeys
```

Exemplo de chamada:

```bash
curl --request POST \
  --url "https://identity.monetarie.com/v1/verification-journeys" \
  --header "X-Client-Id: <client_id>" \
  --header "X-Client-Secret: <client_secret>" \
  --header "X-Idempotency-Key: proposal-123456-identity-1" \
  --header "Content-Type: application/json" \
  --data '{
    "purpose": "transaction_authorization",
    "external_reference": "proposal_123456",
    "subject": {
      "type": "person",
      "document": "12345678910",
      "name": "Cliente Exemplo"
    },
    "return": {
      "success_url": "https://parceiro.example/propostas/123456/verificacao",
      "failure_url": "https://parceiro.example/propostas/123456/verificacao",
      "cancel_url": "https://parceiro.example/propostas/123456/verificacao"
    },
    "state": "contexto_opaco_do_parceiro",
    "metadata": {
      "project": "consignados",
      "source": "partner_form"
    }
  }'
```

### Campos da requisição

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| `purpose` | Sim | Finalidade da verificação. |
| `external_reference` | Recomendado | Identificador da proposta ou operação no parceiro. |
| `subject.type` | Sim | Atualmente deve ser `person`. |
| `subject.document` | Sim | CPF normalizado, preferencialmente somente com dígitos. |
| `subject.name` | Opcional | Nome da pessoa que realizará a verificação. |
| `return.success_url` | Sim | URL usada após verificação aprovada. |
| `return.failure_url` | Sim | URL usada após reprovação ou falha. |
| `return.cancel_url` | Sim | URL usada quando o usuário cancela a jornada. |
| `state` | Opcional | Valor opaco usado para restaurar o contexto do parceiro. |
| `metadata` | Opcional | Informações operacionais não sensíveis. |

Finalidades disponíveis:

| Valor | Uso sugerido |
| --- | --- |
| `transaction_authorization` | Contratação, aceite ou autorização de operação. |
| `generic_identity_verification` | Validação genérica de identidade. |
| `account_onboarding` | Abertura ou ativação de relacionamento. |
| `account_recovery` | Recuperação de acesso. |
| `trusted_device_binding` | Vinculação de dispositivo confiável. |
| `member_invite` | Convite ou inclusão de membro. |

Para operações de consignado, recomendamos `transaction_authorization`.

---

## 6. Resposta da criação

Exemplo:

```json
{
  "success": true,
  "message": "Verification journey created successfully",
  "data": {
    "id": "019f4000-1111-7222-8333-dddddddddddd",
    "verification_url": "https://verify.monetarie.com/v/vjt_token_temporario",
    "status": "created",
    "expires_at": "2026-07-14T15:30:00.000000Z",
    "created_at": "2026-07-14T15:00:00.000000Z"
  },
  "meta": []
}
```

O parceiro deve armazenar:

| Campo | Finalidade |
| --- | --- |
| `data.id` | Identificador da jornada. |
| `data.verification_url` | URL para redirecionar o usuário. |
| `data.expires_at` | Limite de validade da jornada. |
| `external_reference` enviado | Correlação com a proposta do parceiro. |

Após receber a resposta, redirecione o navegador:

```javascript
window.location.assign(response.data.verification_url);
```

Não tente abrir a jornada em `iframe`. O fluxo recomendado é redirecionar a página principal do navegador.

---

## 7. Idempotência

Envie uma chave única no header:

```http
X-Idempotency-Key: proposal-123456-identity-1
```

Recomendações:

- use uma chave por proposta e tentativa;
- reutilize a mesma chave em retries da mesma requisição;
- gere uma nova chave somente para uma nova tentativa autorizada;
- não utilize CPF, nome ou outro dado pessoal na chave.

Ao repetir a mesma chamada com a mesma chave e o mesmo conteúdo, a API devolve a mesma jornada e a mesma URL.

Se a mesma chave for reutilizada com conteúdo diferente, a API retorna HTTP `409`.

---

## 8. URLs de retorno

As origens das URLs de retorno precisam ser cadastradas previamente pela Monetarie para o client do parceiro.

Exemplo de origem autorizada:

```text
https://parceiro.example
```

Com essa origem cadastrada, o parceiro pode utilizar caminhos como:

```text
https://parceiro.example/propostas/123456/verificacao
https://parceiro.example/contratos/987654/retorno
```

Em produção, utilize sempre HTTPS.

A API rejeita URLs pertencentes a origens não cadastradas.

---

## 9. Retorno do usuário

Ao terminar a jornada, a Monetarie redireciona o usuário para uma das URLs informadas na criação.

Exemplo:

```text
https://parceiro.example/propostas/123456/verificacao
  ?verification_session_id=019f4000-1111-7222-8333-aaaaaaaaaaaa
  &journey_status=completed
  &state=contexto_opaco_do_parceiro
```

Parâmetros retornados:

| Parâmetro | Descrição |
| --- | --- |
| `verification_session_id` | Identificador da verificação criada. |
| `journey_status` | Estado final da jornada de navegação. |
| `state` | Mesmo valor opaco enviado pelo parceiro. |

Importante: os parâmetros da URL não devem ser usados para aprovar ou rejeitar uma operação. Eles servem apenas para restaurar a navegação e localizar a verificação.

O resultado deve ser confirmado pelo backend.

---

## 10. Consultar o resultado definitivo

Endpoint:

```http
GET /v1/verification-sessions/{verification_session_id}
```

Exemplo:

```bash
curl --request GET \
  --url "https://identity.monetarie.com/v1/verification-sessions/019f4000-1111-7222-8333-aaaaaaaaaaaa" \
  --header "X-Client-Id: <client_id>" \
  --header "X-Client-Secret: <client_secret>"
```

Resposta resumida:

```json
{
  "success": true,
  "message": "Success",
  "data": {
    "id": "019f4000-1111-7222-8333-aaaaaaaaaaaa",
    "provider": "unico",
    "status": "approved",
    "liveness_status": "approved",
    "external_reference": "proposal_123456",
    "created_at": "2026-07-14T15:01:00.000000Z",
    "updated_at": "2026-07-14T15:01:15.000000Z"
  },
  "meta": []
}
```

Status possíveis:

| Status | Significado | Ação sugerida |
| --- | --- | --- |
| `pending` | Processamento ainda não concluído. | Consultar novamente após alguns segundos. |
| `approved` | Verificação aprovada. | Prosseguir conforme a regra do produto. |
| `rejected` | Verificação reprovada. | Interromper ou direcionar para análise. |
| `failed` | Erro durante o processamento. | Permitir nova tentativa conforme a regra do produto. |
| `cancelled` | Verificação cancelada. | Reiniciar o fluxo, se aplicável. |
| `expired` | Verificação expirada. | Criar uma nova jornada. |

O parceiro deve aplicar sua própria regra de negócio usando o status confirmado pelo backend.

---

## 11. Webhook opcional

O parceiro pode solicitar o cadastro de um webhook para receber atualizações assíncronas.

Evento de conclusão:

```text
identity.verification.completed
```

Exemplo de payload:

```json
{
  "event": "identity.verification.completed",
  "id": "019f4000-1111-7222-8333-eeeeeeeeeeee",
  "occurred_at": "2026-07-14T15:01:15.000000Z",
  "data": {
    "verification_session_id": "019f4000-1111-7222-8333-aaaaaaaaaaaa",
    "provider": "unico",
    "status": "approved",
    "liveness_status": "approved",
    "external_reference": "proposal_123456"
  }
}
```

Recomendações para o receptor:

- responder HTTP `2xx` rapidamente;
- processar o evento de forma idempotente usando o campo `id`;
- validar a assinatura conforme as credenciais fornecidas pela Monetarie;
- não depender da ordem de entrega dos eventos;
- consultar a API quando precisar confirmar o estado mais recente.

O webhook complementa a consulta server-to-server. Ele não substitui a página de retorno do usuário.

---

## 12. Exemplo de implementação no backend

Exemplo em JavaScript/TypeScript:

```typescript
type CreateJourneyInput = {
  proposalId: string;
  document: string;
  name: string;
};

async function createIdentityJourney(input: CreateJourneyInput) {
  const response = await fetch(
    "https://identity.monetarie.com/v1/verification-journeys",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-Client-Id": process.env.MONETARIE_IDENTITY_CLIENT_ID!,
        "X-Client-Secret": process.env.MONETARIE_IDENTITY_CLIENT_SECRET!,
        "X-Idempotency-Key": `proposal-${input.proposalId}-identity-1`,
      },
      body: JSON.stringify({
        purpose: "transaction_authorization",
        external_reference: input.proposalId,
        subject: {
          type: "person",
          document: input.document.replace(/\D/g, ""),
          name: input.name,
        },
        return: {
          success_url: `https://parceiro.example/propostas/${input.proposalId}/verificacao`,
          failure_url: `https://parceiro.example/propostas/${input.proposalId}/verificacao`,
          cancel_url: `https://parceiro.example/propostas/${input.proposalId}/verificacao`,
        },
        state: input.proposalId,
        metadata: {
          project: "consignados",
          source: "partner_form",
        },
      }),
    },
  );

  if (!response.ok) {
    throw new Error(`Falha ao criar jornada: HTTP ${response.status}`);
  }

  return response.json();
}
```

O frontend do parceiro deve chamar seu próprio backend e receber somente a `verification_url` necessária para o redirecionamento.

---

## 13. Erros HTTP

| HTTP | Significado | Tratamento sugerido |
| --- | --- | --- |
| `401` | Credenciais ausentes ou inválidas. | Revisar credenciais e ambiente. |
| `403` | Client sem permissão. | Solicitar habilitação do escopo necessário. |
| `409` | Conflito de idempotência ou estado. | Não repetir com conteúdo diferente usando a mesma chave. |
| `422` | Dados inválidos ou URL não autorizada. | Corrigir os campos indicados em `errors`. |
| `429` | Limite de requisições excedido. | Respeitar `retry_after` e aplicar backoff. |
| `503` | Serviço temporariamente indisponível. | Tentar novamente com backoff. |

Formato de erro:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": {
    "return.success_url": [
      "The return URL is not allowed for this client."
    ]
  },
  "meta": []
}
```

Não exiba detalhes técnicos diretamente para o usuário final.

---

## 14. Retentativas e disponibilidade

Para erros de rede, HTTP `429`, HTTP `503` ou timeouts:

- aplique backoff exponencial;
- limite a quantidade de tentativas;
- reutilize a mesma `X-Idempotency-Key` durante o retry da mesma operação;
- respeite o campo `retry_after` quando presente;
- registre `external_reference`, horário e status HTTP para suporte.

Não registre credenciais, documentos completos ou URLs contendo tokens temporários.

---

## 15. Dados que não devem ser enviados em metadata

Não envie em `metadata`:

- CPF ou CNPJ;
- nome;
- e-mail;
- telefone;
- data de nascimento;
- senha;
- token;
- segredo;
- chave de API;
- dados bancários ou financeiros sensíveis.

Exemplo recomendado:

```json
{
  "project": "consignados",
  "source": "partner_form"
}
```

---

## 16. Checklist de homologação

- [ ] Receber `client_id` e `client_secret` de homologação.
- [ ] Armazenar credenciais somente no backend.
- [ ] Informar as origens de retorno à Monetarie.
- [ ] Criar a jornada pelo backend.
- [ ] Implementar idempotência.
- [ ] Redirecionar o navegador para `verification_url`.
- [ ] Implementar a página de retorno do usuário.
- [ ] Confirmar o resultado pelo backend.
- [ ] Tratar todos os status finais.
- [ ] Validar webhook, caso utilizado.
- [ ] Não registrar dados sensíveis em logs.
- [ ] Validar o fluxo de aprovação.
- [ ] Validar o fluxo de reprovação ou falha.
- [ ] Validar cancelamento e expiração.
- [ ] Solicitar credenciais e URLs de produção.

---

## 17. Suporte

Ao solicitar suporte, informe:

- ambiente utilizado;
- `external_reference`;
- `verification_session_id`, quando disponível;
- data e horário aproximado;
- status HTTP recebido;
- identificador de correlação informado pela resposta, quando disponível.

Nunca envie ao suporte por canais não seguros:

- `client_secret`;
- documento completo;
- dados biométricos;
- payload de captura;
- tokens temporários;
- chaves ou credenciais.

