# Integração de verificação de identidade no onboarding

## 1. Objetivo

Este documento descreve como a aplicação de onboarding deve integrar a verificação facial/liveness hospedada pela Monetarie.

O provider atual é a **Nextcode**. A aplicação não deve chamar a Nextcode nem a Identity Verification API diretamente. Toda criação e consulta deve passar pelo `accounts-service`.

Ao final do fluxo:

- o usuário realiza uma única captura facial;
- a captura é validada pela Nextcode;
- a Identity Verification API envia o resultado e a evidência ao `accounts-service`;
- o `accounts-service` utiliza a mesma imagem no FaceMatch do MostQI;
- o formulário final envia apenas `identity_verification_id`;
- o frontend não envia `selfie_file`.

## 2. Visão geral

```mermaid
sequenceDiagram
    participant U as Usuário
    participant O as Aplicação de onboarding
    participant A as accounts-service
    participant I as Identity Verification API
    participant W as verify.monetarie.com
    participant N as Nextcode
    participant M as MostQI

    U->>O: Inicia a verificação
    O->>A: Cria jornada hospedada
    A->>I: POST /v1/verification-journeys
    I-->>A: journey_id + verification_url
    A-->>O: journey_id + verification_url
    O->>W: Abre verification_url no SDK/modal
    W->>N: Envia captura para liveness
    N-->>I: Resultado da validação
    I->>A: Webhook assinado + evidência facial
    A->>A: Valida e armazena evidência no S3 privado
    W-->>O: Evento de conclusão
    O->>A: Consulta status da jornada
    A-->>O: approved + identity_verification_id
    O->>A: Envia formulário final
    A->>M: Documento + imagem do liveness
```

## 3. Pré-requisitos

- A página deve ser servida por HTTP ou HTTPS. Não utilizar `file://`.
- O domínio da aplicação deve estar configurado como tenant válido no `accounts-service`.
- As URLs de retorno devem estar autorizadas no client da Identity Verification API.
- O script do SDK deve estar disponível:

```html
<script src="https://verify-h.monetarie.com/sdk/v1/monetarie-identity.js"></script>
```

O usuário ainda não possui conta nesse momento. Portanto, as rotas deste fluxo **não exigem Bearer token**.

## 4. Criar a jornada

### Endpoint

```http
POST /api/v1/accounts/request/identity-verification/journeys
```

### Headers

```http
Content-Type: application/json
Accept: application/json
Origin: https://app.exemplo.com
X-Idempotency-Key: identity-{proposal_id}
```

O navegador envia `Origin` automaticamente. Não tente definir esse header manualmente no JavaScript.

`X-Idempotency-Key` é obrigatório. A mesma proposta deve reutilizar a mesma chave em retries. Não reutilize uma chave em propostas diferentes.

### Payload

```json
{
  "provider": "nextcode",
  "subject": {
    "document": "12345678910",
    "name": "Cliente Exemplo"
  },
  "return": {
    "success_url": "https://app.exemplo.com/onboarding",
    "failure_url": "https://app.exemplo.com/onboarding",
    "cancel_url": "https://app.exemplo.com/onboarding"
  },
  "state": "proposal_1234567891",
  "metadata": {
    "source": "web_app"
  }
}
```

### Campos

| Campo | Obrigatório | Descrição |
|---|---:|---|
| `provider` | Não | Use `nextcode`. Quando omitido, o backend utiliza o provider configurado. |
| `subject.document` | Sim | CPF do titular. Pode conter máscara; o backend normaliza para dígitos. |
| `subject.name` | Sim | Nome completo, entre 3 e 255 caracteres. |
| `return.success_url` | Sim | URL autorizada para retorno em caso de sucesso. |
| `return.failure_url` | Sim | URL autorizada para retorno em caso de falha. |
| `return.cancel_url` | Sim | URL autorizada para retorno em caso de cancelamento. |
| `state` | Não | Contexto opaco da proposta. Não colocar CPF, e-mail ou outros dados pessoais. |
| `metadata` | Não | Metadados não sensíveis, como origem e versão do fluxo. |

Não envie em `metadata`: CPF, documento, nome, e-mail, telefone, senha, token, secret, API key ou dados bancários.

### Resposta

```json
{
  "success": true,
  "message": "Jornada de verificação criada com sucesso.",
  "data": {
    "journey_id": "019f9000-1111-7222-8333-aaaaaaaaaaaa",
    "verification_url": "https://verify.monetarie.com/v/vjt_token",
    "status": "created",
    "expires_at": "2026-07-24T18:30:00.000000Z"
  },
  "meta": []
}
```

Guarde temporariamente:

- `journey_id`;
- `verification_url`;
- `expires_at`.

Não use `journey_id` como ID final da biometria. O ID final é `identity_verification_id`, disponibilizado após a conclusão.

## 5. Abrir o SDK

```javascript
const journey = await createJourney();

MonetarieIdentity.create({
  verificationUrl: journey.verification_url,
  autoStart: true,

  subject: {
    document: documentNumber.replace(/\D/g, ''),
    name: customerName
  },

  onReady() {
    setVerificationState("ready");
  },

  onProgress(result) {
    setVerificationState("processing");
    console.debug("Verification progress", result);
  },

  async onSuccess(result) {
    setVerificationState("confirming");

    try {
      const verification = await waitForJourneyCompletion(
        journey.journey_id
      );

      form.identity_verification_id =
        verification.identity_verification_id;

      setVerificationState("approved");
    } catch (error) {
      setVerificationState("error");
      showError(error.message);
    }
  },

  onFailure(result) {
    setVerificationState("rejected");
    console.warn("Verification rejected", result);
  },

  onCancel() {
    setVerificationState("cancelled");
  },

  onError(error) {
    setVerificationState("error");
    showError(error.message || "Não foi possível realizar a verificação.");
  }
}).open();
```

O `onSuccess` do SDK informa que a experiência de captura terminou. A decisão utilizada pelo onboarding deve ser confirmada no `accounts-service`.

## 6. Consultar a jornada

### Endpoint

```http
GET /api/v1/accounts/request/identity-verification/journeys/{journey_id}/status
```

### Headers

```http
Accept: application/json
Origin: https://app.exemplo.com
```

### Durante o processamento

```json
{
  "success": true,
  "data": {
    "journey_id": "019f9000-1111-7222-8333-aaaaaaaaaaaa",
    "identity_verification_id": null,
    "status": "pending"
  },
  "meta": []
}
```

### Após aprovação

```json
{
  "success": true,
  "data": {
    "journey_id": "019f9000-1111-7222-8333-aaaaaaaaaaaa",
    "identity_verification_id": "019f9000-1111-7222-8333-bbbbbbbbbbbb",
    "status": "approved"
  },
  "meta": []
}
```

### Polling recomendado

```javascript
const FINAL_STATUSES = [
  "approved",
  "rejected",
  "failed",
  "cancelled",
  "expired"
];

const wait = milliseconds =>
  new Promise(resolve => setTimeout(resolve, milliseconds));

async function waitForJourneyCompletion(journeyId) {
  const maximumAttempts = 30;

  for (let attempt = 0; attempt < maximumAttempts; attempt++) {
    const response = await fetch(
      `${accountsApi}/v1/accounts/request/identity-verification/` +
      `journeys/${journeyId}/status`,
      {
        headers: {
          Accept: "application/json"
        }
      }
    );

    const body = await response.json();

    if (!response.ok) {
      throw new Error(
        body.message || "Não foi possível consultar a verificação."
      );
    }

    const verification = body.data;

    if (verification.status === "approved" &&
        verification.identity_verification_id) {
      return verification;
    }

    if (FINAL_STATUSES.includes(verification.status)) {
      throw new Error(
        `A verificação foi finalizada como ${verification.status}.`
      );
    }

    await wait(2000);
  }

  throw new Error("Tempo excedido aguardando a verificação.");
}
```

Recomendação inicial:

- intervalo: 2 segundos;
- máximo: 30 tentativas;
- interromper imediatamente em status final;
- permitir uma nova tentativa completa quando houver falha recuperável.

## 7. Estados da interface

| Estado | Comportamento recomendado |
|---|---|
| `creating` | Desabilitar o botão enquanto a jornada é criada. |
| `ready` | SDK carregado e pronto para iniciar. |
| `processing` | Captura ou validação em andamento. |
| `confirming` | Captura concluída; aguardando webhook no backend. |
| `approved` | Habilitar continuidade do formulário. |
| `rejected` | Informar que a validação não foi aprovada e oferecer nova tentativa conforme a regra do produto. |
| `failed` | Informar indisponibilidade/falha e oferecer retry. |
| `cancelled` | Manter o usuário no formulário e permitir reabrir uma jornada válida ou criar outra. |
| `expired` | Criar uma nova jornada. |

Não permita o envio final enquanto:

- `status` não for `approved`; ou
- `identity_verification_id` estiver vazio.

## 8. Enviar a solicitação de conta

Após aprovação, envie o formulário como `multipart/form-data`.

```bash
curl --request POST \
  'https://accounts.example.com/api/v1/accounts/request' \
  --header 'Origin: https://app.exemplo.com' \
  --header 'Accept: application/json' \
  --header 'X-Idempotency-Key: account-request-proposal_1234567891' \
  --form 'person_type=fisica' \
  --form 'name=Cliente Exemplo' \
  --form 'cpf=12345678910' \
  --form 'identity_verification_id=019f9000-1111-7222-8333-bbbbbbbbbbbb' \
  --form 'document_type=RG' \
  --form 'document_front_file=@/caminho/rg-frente.jpg' \
  --form 'document_back_file=@/caminho/rg-verso.jpg' \
  --form 'email=cliente@exemplo.com' \
  --form 'phone=5571999999999' \
  --form 'birth_date=1990-01-15' \
  --form 'address[street]=Rua das Flores' \
  --form 'address[number]=123' \
  --form 'address[neighborhood]=Centro' \
  --form 'address[city]=Salvador' \
  --form 'address[state]=BA' \
  --form 'address[zip_code]=40000000'
```

### Alteração importante

Não enviar:

```text
selfie_file
```

A imagem utilizada pelo MostQI será a captura do liveness recebida no webhook da Identity Verification API.

## 9. Validações realizadas pelo backend

Ao receber o formulário final, o `accounts-service` verifica:

- tenant da verificação;
- documento associado;
- status `approved`;
- existência da evidência facial;
- correlação com `identity_verification_id`.

Se alguma condição não for atendida, o formulário será rejeitado com `422`.

## 10. Tratamento de erros

| HTTP | Situação | Ação recomendada |
|---:|---|---|
| `401` | Contexto de acesso inválido | Não repetir automaticamente; revisar ambiente/gateway. |
| `404` | Jornada não encontrada | Criar uma nova jornada ou revisar o tenant/origin. |
| `409` | Idempotência em processamento/conflito | Aguardar e consultar novamente; não gerar outra proposta silenciosamente. |
| `422` | Payload, URL de retorno ou estado inválido | Corrigir os campos e exibir mensagem adequada. |
| `429` | Rate limit | Aplicar backoff antes de repetir. |
| `502` | Identity Verification API indisponível | Exibir indisponibilidade temporária e permitir retry. |

Não mostrar mensagens técnicas, payloads do provider ou detalhes de assinatura ao usuário.

## 11. Segurança

- Não colocar credenciais da Identity Verification API no frontend.
- Não enviar `X-Client-Id` nem `X-Client-Secret`.
- Não armazenar a captura facial no navegador, local storage ou analytics.
- Não registrar documento completo, payload biométrico ou `verification_url` em logs de frontend.
- Não utilizar o callback visual do SDK como decisão final.
- Não confiar em parâmetros da URL de retorno como prova de aprovação.
- Não enviar `selfie_file` novamente.
- Não reutilizar `identity_verification_id` em outra proposta ou documento.

## 12. Checklist de implementação

- [ ] Criar jornada pelo `accounts-service`.
- [ ] Usar uma `X-Idempotency-Key` estável por proposta.
- [ ] Guardar `journey_id` apenas durante o fluxo.
- [ ] Abrir `verification_url` pelo SDK Monetarie.
- [ ] Implementar todos os callbacks do SDK.
- [ ] Consultar o status após `onSuccess`.
- [ ] Continuar somente com `approved`.
- [ ] Guardar `identity_verification_id` no estado do formulário.
- [ ] Enviar `identity_verification_id` na solicitação final.
- [ ] Remover a captura separada de selfie.
- [ ] Remover o envio de `selfie_file`.
- [ ] Tratar expiração, cancelamento, rejeição, timeout e rate limit.
- [ ] Validar o fluxo completo em homologação.

