# Guia de Integração da Verificação de Identidade Monetarie

## 1. Objetivo

Este documento orienta a integração de sistemas parceiros com a jornada hospedada de verificação de identidade da Monetarie.

A jornada pode ser aberta por redirecionamento ou em um modal incorporado ao formulário por meio do SDK Web Monetarie.

O parceiro não precisa integrar diretamente com o provedor biométrico nem implementar captura por câmera.

### Escopo disponível

A jornada disponibilizada atualmente realiza captura facial e validação de liveness. O resultado informa se a captura foi processada e se a prova de vida foi aprovada pelo provedor configurado para o cliente.

Nesta versão, a jornada não realiza:

- captura de RG, CIN, CNH ou outro documento de identidade;
- OCR ou extração de dados de documentos;
- documentoscopia;
- comparação entre a selfie e a fotografia de um documento (FaceMatch).

Essas funcionalidades poderão ser incorporadas futuramente ao mesmo contrato de jornada. Até que sejam disponibilizadas formalmente, o parceiro não deve enviar imagens de documentos em `metadata`, `subject` ou qualquer outro campo da API.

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
  -> Usuário realiza a captura facial e a prova de vida na Monetarie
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

O redirecionamento continua disponível. Para manter o usuário na página, utilize somente o SDK oficial descrito abaixo; não crie um `iframe` manualmente.

### Modal incorporado com o SDK Web

Inclua o SDK na página do parceiro:

```html
<script src="https://verify.monetarie.com/sdk/v1/monetarie-identity.js"></script>
```

Depois que o backend do parceiro devolver `verification_url`, abra a jornada:

```javascript
const verification = MonetarieIdentity.create({
  verificationUrl: response.data.verification_url,
  autoStart: true,
  subject: {
    document: form.document.replace(/\D/g, ''),
    name: form.name,
  },
  appearance: {
    width: '520px',
    height: '760px',
    borderRadius: '8px',
    overlayColor: 'rgba(9, 18, 15, 0.82)',
    closeButtonColor: '#173f35',
    zIndex: 2147483647,
  },
  showCloseButton: true,
  closeOnBackdrop: false,

  onReady() {
    console.log('Verificação pronta');
  },

  onProgress(result) {
    console.log('Processando', result);
  },

  onStatus(result) {
    console.log('Status atual da jornada', result.status);
  },

  onSuccess(result) {
    console.log(result.verificationSessionId);
    atualizarStatusDaProposta('verificação concluída');
  },

  onFailure(result) {
    atualizarStatusDaProposta('verificação não aprovada');
  },

  onCancel() {
    atualizarStatusDaProposta('verificação cancelada');
  },

  onError(error) {
    console.error(error.message);
  },
});

verification.open();
```

Com `autoStart: true`, a câmera é aberta assim que a jornada e a origem do parceiro são validadas. `subject.document` e `subject.name` são obrigatórios nesse modo e são enviados ao iframe somente por `postMessage`, sem parâmetros de URL. Omita `autoStart` para manter a confirmação manual dentro da jornada.

O SDK cria um modal com iframe, solicita permissão para câmera e fecha automaticamente após conclusão, reprovação ou cancelamento. Para controlar o fechamento manualmente, informe `autoClose: false` e chame `verification.close()`.

O botão `×` fecha somente o modal e não cancela a jornada. Assim, o usuário pode fechar a verificação para revisar o formulário e abrir novamente a mesma `verification_url`, desde que a jornada ainda esteja válida. Para cancelar definitivamente, use o botão **Cancelar** exibido na jornada ou chame `verification.cancel()` explicitamente.

Quando a jornada estiver incorporada, **Voltar para o formulário** fecha o modal sem navegar o iframe para a URL de retorno. No fluxo hospedado sem SDK, o mesmo link continua redirecionando o navegador para a URL configurada.

O modal usa por padrão um formato vertical de `520 × 760 px`, limitado ao espaço disponível. O objeto `appearance` permite ajustar largura, altura, raio, overlay, botão de fechar e `z-index`. Em telas de até `600 px`, a experiência permanece fullscreen para preservar espaço, instruções e enquadramento da câmera. `showCloseButton: false` oculta o botão de fechar, enquanto `closeOnBackdrop: true` permite fechar ao clicar fora do modal; nenhuma dessas ações cancela a jornada.

Callbacks disponíveis:

| Callback | Quando ocorre |
| --- | --- |
| `onOpen` | Modal inserido na página. |
| `onReady` | Jornada carregada e origem validada. |
| `onStatus` | Estado atual recebido ao abrir a jornada e em cada atualização. |
| `onCameraOpened` | Captura facial iniciada. |
| `onProgress` | Verificação enviada para processamento. |
| `onSuccess` | Resultado normalizado como aprovado. |
| `onFailure` | Resultado final diferente de aprovado. |
| `onCancel` | Jornada cancelada. |
| `onExpired` | Jornada expirada. |
| `onError` | Falha de configuração, câmera ou comunicação. |
| `onEvent` | Recebe todos os eventos para telemetria não sensível. |

Ao abrir ou reabrir o modal, o SDK consulta novamente a jornada e chama `onStatus` com os campos `journeyId`, `verificationSessionId`, `status` e `livenessStatus`. Se a jornada já estiver concluída, rejeitada, cancelada ou expirada, o callback específico correspondente também será chamado.

A origem da página que incorpora o SDK deve estar cadastrada em `allowed_return_urls`. O SDK valida `origin` e a janela remetente em todas as mensagens. O navegador nunca recebe `client_secret`, API Key do provider ou token server-to-server.

O callback melhora a experiência, mas não é fonte definitiva para aprovação. O backend deve confirmar `verificationSessionId` pela consulta autenticada ou pelo webhook.

Para câmera em iframe, a página do parceiro não pode bloquear a funcionalidade por `Permissions-Policy`. Caso defina esse header, autorize o domínio Monetarie conforme sua política de segurança.

O domínio `verify.monetarie.com` também precisa ser publicado sem `X-Frame-Options: SAMEORIGIN` e com uma política `frame-ancestors` compatível. Essa configuração pertence à CDN/proxy do ambiente e deve ser validada em cada publicação.

Se o parceiro utilizar CSP, deve autorizar pelo menos:

```text
script-src https://verify.monetarie.com
frame-src https://verify.monetarie.com
```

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
| `approved` | Captura facial processada e liveness aprovado. | Prosseguir conforme a regra do produto. |
| `rejected` | Liveness não aprovado pelo provedor. | Interromper ou direcionar para análise. |
| `failed` | Erro durante o processamento. | Permitir nova tentativa conforme a regra do produto. |
| `cancelled` | Verificação cancelada. | Reiniciar o fluxo, se aplicável. |
| `expired` | Verificação expirada. | Criar uma nova jornada. |

O parceiro deve aplicar sua própria regra de negócio usando o status confirmado pelo backend.

O status `approved` não representa, nesta versão, conferência de dados cadastrais, autenticidade documental ou comparação da selfie com a fotografia de um documento.

---

## 11. Webhook opcional

O parceiro pode solicitar o cadastro de um webhook para receber atualizações assíncronas.

Evento de conclusão:

```text
identity.verification.completed
```

O nome do evento indica que o processamento terminou. Ele também é enviado quando o resultado final é `rejected` ou `failed`; portanto, o consumidor deve sempre avaliar `data.status`.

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

### Evidência da captura Nextcode

Quando contratado e habilitado para o webhook, o evento de conclusão da Nextcode inclui a captura utilizada na validação:

```json
{
  "event": "identity.verification.completed",
  "data": {
    "verification_session_id": "019f4000-1111-7222-8333-aaaaaaaaaaaa",
    "provider": "nextcode",
    "status": "approved",
    "liveness_status": "approved",
    "capture": {
      "content": "data:image/png;base64,...",
      "mime_type": "image/png",
      "size": 842556,
      "sha256": "29d3bd8aa473ef7fb29981fe6f0b519b09479b10b99e00c2abad0492429f1fbf"
    }
  }
}
```

A evidência é opcional e está disponível inicialmente apenas para Nextcode. O parceiro deve validar a assinatura antes de processá-la, conferir `sha256`, evitar logs do campo `content` e aplicar sua própria política de acesso, consentimento e retenção. A Monetarie mantém a captura criptografada somente durante a janela de entrega e retries, apagando-a após sucesso, falha definitiva ou expiração.

Essa evidência corresponde à captura facial utilizada no liveness. Ela não é uma imagem de documento e não representa resultado de FaceMatch.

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
- imagem ou Base64 de documento;
- imagem ou Base64 de selfie.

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
- [ ] Considerar que a aprovação atual confirma liveness, não FaceMatch ou documentoscopia.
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
