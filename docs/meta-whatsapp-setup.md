# Trilha × API oficial da Meta (WhatsApp Cloud API) — passo a passo

Registro do que foi feito para trocar o Z-API pela API oficial da Meta, e do que falta.
Serve de roteiro para repetir o processo depois.

## Decisão de modelo

- **Um único app Trilha na Meta**, no portfólio da Scorse Solution It, que vira **Tech Provider**.
- Em cada empresa cliente, a dona conecta o próprio número pelo botão **"Conectar com Facebook"**
  (Embedded Signup), na **conta Meta dela**. Assim, qualquer cobrança da Meta vai para o cartão dela.
- Usar **coexistência**: a cliente continua respondendo pelo app **WhatsApp Business** no celular, e as
  conversas aparecem no Trilha. O Trilha hoje só lê, não envia. Por isso o número não pode ficar
  "só na API".
- Custos da Meta no uso atual ≈ zero: receber é grátis, e responder pelo celular também.
  Só haveria cobrança se o Trilha passar a enviar templates pela API.

## Parte 1 — Criar o app na Meta (feito uma vez só, pela Scorse)

### O que foi feito (dez/2026)

1. **Login pelo Facebook, não pelo Instagram.**
   - Entrando pelo Instagram, o developers.facebook.com redireciona para o Meta Business Suite.
     Também não aparece registro de desenvolvedor, e "Criar um novo ID do app" fica cinza em
     Configurações > Apps.
   - Solução: entrar em facebook.com com o **perfil pessoal do Facebook** (de preferência numa janela
     anônima) e só então abrir **developers.facebook.com**. Aí aparece **"Meus apps"** no canto
     superior direito.
2. **Meus apps → Criar app.**
   - Nome: **Trilha**.
   - Caso de uso: **"Conectar-se com clientes pelo WhatsApp"** (só esse).
   - Portfólio empresarial: **Scorse Solution It**.
3. **Chave de acesso no Meta Business Suite.** No fim do assistente, a Meta mandou para o Business Suite
   criar uma **chave de acesso** (verificação de segurança da conta). Depois disso foi preciso
   **refazer a criação do app** desde o início.
4. Na segunda tentativa, o app foi criado e abriu o **painel do app Trilha**, com o tour inicial.

### Observações do teste de envio (Etapa 1)

- Número brasileiro cadastrado como destinatário **com o 9** depois do DDD: código de verificação chegou e o
  envio ficou como "Concluído" (aceito pela Meta), mas a mensagem **não foi entregue** (nem no WhatsApp
  Business nem no pessoal).
- **Sem o 9**: o código de verificação nem chegou → o formato certo para cadastrar é **com o 9**.
- O motivo de uma falha de entrega só aparece no **webhook** (evento `statuses` com código de erro). Sem
  webhook configurado, a tela de teste não mostra erro nenhum.
- Trocar para o template **hello_world** também não resolveu. **Pendência em aberto**: retomar quando o
  webhook estiver no ar para ver o código do erro de entrega.
- Ideia para avaliar depois: aproveitar o "agente do WhatsApp" que já existe para economizar alguma configuração.
- A seção "Verifique webhooks de teste" só mostra um payload de exemplo; não tem relação com a entrega.

### Tech Provider: modelo escolhido

- Em "Integre-se como Provedor de Tecnologia" foi escolhido **Independent Tech Provider** (sem Solution
  Partner): cada cliente paga a Meta direto, pelo cartão na conta WhatsApp dela, sem intermediário nem
  taxa extra. Dá para trabalhar com um parceiro no futuro, se precisar.
- A análise do app (App Review) é obrigatória nas duas opções.

### Atenção na Etapa 2 (Configuração da produção)

- **Não cadastrar ali o número de WhatsApp Business que é usado no celular.** O número adicionado pela
  Etapa 2 passa a funcionar só pela API e sai do app.
- Os números das clientes (e o da própria Scorse, se for usar o Trilha) entram pelo botão
  **"Conectar com Facebook"** (Embedded Signup) com **coexistência**, depois do Tech Provider.

### Dicas para a próxima vez

- Antes de começar, confira que o perfil do Facebook é **administrador (acesso total)** do portfólio,
  em Business Suite > Configurações > Usuários > Pessoas.
- Crie a chave de acesso no Business Suite **antes** de criar o app, para não ter que refazer.
- Os nomes dos menus da Meta mudam com frequência. Se algo não bater, procure pelo sentido.

### Próximos passos (pendentes)

- [ ] No painel do app, o WhatsApp **não aparece direto no menu**. O caminho é **Casos de uso →
      "Conectar-se com clientes pelo WhatsApp" → Personalizar**, e lá dentro o menu é:
      - Configuração básica → **Etapa 1. Experimente** (número de teste + token temporário + mensagem de teste),
        **Etapa 2. Configuração da produção**, **Etapa 3. Verificação da empresa**, Próximas etapas.
      - Torne-se um parceiro → **Torne-se um Provedor de Tecnologia** (Tech Provider).
      - A lista "Permissões e recursos" (business_management, email…) **não mexer** no início: as
        permissões necessárias são pedidas depois, na fase de Tech Provider / App Review.
- [~] **Verificação da empresa** (enviada em 17/12/2026, status "Em análise"): business.facebook.com > Configurações > Central de segurança (ou
      Informações da empresa) > Verificar. Pede CNPJ, razão social, endereço e site (apptrilha.com.br).
- [ ] Criar um **usuário do sistema** (Configurações > Usuários > Usuários do sistema) para ter um token
      permanente do lado do servidor.
- [ ] Configurar o **Embedded Signup** (Facebook Login for Business) e anotar o **App ID** e o
      **config_id**. Habilitar o fluxo de **coexistência**.
- [ ] **App Review / Tech Provider**: pedir `whatsapp_business_messaging` e
      `whatsapp_business_management`.
- [ ] Configurar o **webhook** do app apontando para a Cloud Function `wcrmMetaWebhook`, com o verify
      token, e assinar os campos `messages` e `smb_message_echoes`.

## Parte 2 — Mudanças no código (a fazer)

O código das Cloud Functions atuais (Z-API) **não está neste repositório**. Precisa ser trazido.

**Backend (Cloud Functions, `southamerica-east1`):**

- `wcrmMetaOnboard`: recebe `code`, `waba_id` e `phone_number_id` do Embedded Signup e troca o code por
  token. Depois faz `POST /{waba_id}/subscribed_apps` e grava o mapa `phone_number_id → uid`. O token
  fica **só no servidor**.
- `wcrmMetaWebhook`:
  - GET: responde ao `hub.challenge`.
  - POST: valida `X-Hub-Signature-256` com o app secret e acha a cliente pelo
    `metadata.phone_number_id`.
  - Grava em `clients/{uid}/contacts/{telefone}/messages/{wamid}` no formato atual (`fromMe`, `text`,
    `timestamp`, `messageId`, `messageType`, `source: "whatsapp"`).
  - Mensagens enviadas pelo celular (coexistência) chegam em `smb_message_echoes` e viram
    `fromMe: true`.
  - Mídia vem como `media_id` e precisa ser baixada com o token.
- `wcrmMetaStatus`: substitui `wcrmZapiStatus`.

**Front (`index.html`):**

- Trocar `ZapiConnect` (QR Code) por `MetaConnect`: carrega o SDK do Facebook, chama `FB.login` com o
  `config_id` e escuta o evento `WA_EMBEDDED_SIGNUP` para pegar os IDs.
- `ClientAccessForm` (admin): remover os campos Instance ID e Token do Z-API.

## Parte 3 — Roteiro por empresa cliente (depois que tudo estiver pronto)

1. A cliente precisa ter o número no **WhatsApp Business** (app) e um perfil do Facebook.
2. No Trilha, ela clica em **Conectar com Facebook**, cria ou escolhe o portfólio dela e conecta o
   número (coexistência).
3. Ela cadastra o cartão na conta WhatsApp dela, caso um dia haja cobrança.
4. Conferir se as mensagens novas aparecem no painel.
