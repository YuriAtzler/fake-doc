# Autenticação

Este guia cobre todos os mecanismos de autenticação suportados pelo NexaFlow, incluindo autenticação local, OIDC/SSO, API Keys e autenticação de serviço a serviço.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Autenticação Local](#autenticação-local)
- [OIDC e Single Sign-On (SSO)](#oidc-e-single-sign-on-sso)
- [API Keys](#api-keys)
- [Autenticação de Serviço (mTLS)](#autenticação-de-serviço-mtls)
- [JWT e Sessões](#jwt-e-sessões)
- [Fluxo de Autenticação da CLI](#fluxo-de-autenticação-da-cli)
- [Considerações de Segurança](#considerações-de-segurança)

---

## Visão Geral

O NexaFlow suporta múltiplos mecanismos de autenticação que podem ser habilitados simultaneamente. A escolha depende do contexto:

| Mecanismo | Caso de Uso |
|---|---|
| Local (email/senha) | Desenvolvimento, instalações simples |
| OIDC/SSO | Ambientes corporativos com IdP existente |
| API Keys | Automações, integrações CI/CD, SDKs |
| mTLS | Comunicação segura entre serviços internos |
| GitHub/Google OAuth | Acesso de desenvolvedores individuais |

Todos os mecanismos emitem um **JWT de acesso** (válido por 15 minutos) e um **refresh token** (válido por 7 dias por padrão), que são usados para autenticar nas APIs do Control Plane e Core.

---

## Autenticação Local

A autenticação local é habilitada por padrão. Usuários são gerenciados diretamente no NexaFlow.

### Criando Usuários

Via CLI (requer role `admin`):

```bash
nexaflow user create \
  --email dev@empresa.com \
  --name "Maria Silva" \
  --role developer
```

O sistema envia um email com um link para definição de senha (expiração: 48h).

Via API:

```bash
curl -X POST https://nexaflow.seudominio.com/api/v3/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "dev@empresa.com",
    "name": "Maria Silva",
    "role": "developer",
    "sendInvite": true
  }'
```

### Políticas de Senha

Configure requisitos mínimos no `nexaflow.yaml`:

```yaml
security:
  password:
    minLength: 12
    requireUppercase: true
    requireLowercase: true
    requireNumbers: true
    requireSpecialChars: true
    maxAgeDays: 90
    preventReuse: 10
    lockoutAfterFailures: 5
    lockoutDurationMinutes: 15
```

### Multi-Factor Authentication (MFA)

MFA via TOTP (Google Authenticator, Authy, etc.) pode ser habilitado por usuário ou obrigatório para toda a organização:

```yaml
security:
  mfa:
    required: true       # Exige MFA para todos os usuários
    allowedMethods:
      - totp
      - webauthn
```

Usuários configuram o MFA em **Configurações > Segurança** no painel.

---

## OIDC e Single Sign-On (SSO)

Para integrar com provedores de identidade corporativos (Keycloak, Okta, Azure AD, Google Workspace, etc.).

### Configuração Geral

```yaml
security:
  oidc:
    enabled: true
    issuer: https://sso.empresa.com/realms/nexaflow
    clientId: nexaflow
    clientSecretFile: /run/secrets/oidc-client-secret
    redirectUri: https://nexaflow.empresa.com/auth/callback
    scopes:
      - openid
      - email
      - profile
      - groups
    # Campo do token JWT que contém os grupos do usuário
    groupsClaim: groups
    # Campo que identifica o usuário unicamente
    usernameClaim: email
    # Sincronizar automaticamente grupos do IdP como roles NexaFlow
    groupMapping:
      "nexaflow-admins": admin
      "engenharia-plataforma": operator
      "time-backend": developer
      "time-dados": developer
    # Criar usuário automaticamente no primeiro login
    autoProvision: true
```

### Configuração com Keycloak

1. No Keycloak, crie um novo **Client** com:
   - Client ID: `nexaflow`
   - Client Protocol: `openid-connect`
   - Access Type: `confidential`
   - Valid Redirect URIs: `https://nexaflow.empresa.com/auth/callback`
   - Web Origins: `https://nexaflow.empresa.com`

2. Em **Client Scopes**, adicione o mapper de groups:
   - Name: `groups`
   - Mapper Type: `Group Membership`
   - Token Claim Name: `groups`
   - Full group path: `OFF`

3. Copie o **Client Secret** e configure em `NEXAFLOW_SECURITY_OIDC_CLIENT_SECRET`.

### Configuração com Azure AD (Entra ID)

1. No Azure Portal, registre um novo aplicativo em **Entra ID > App registrations**.
2. Configure a URI de redirecionamento: `https://nexaflow.empresa.com/auth/callback`.
3. Em **Certificates & secrets**, crie um client secret.
4. Em **API permissions**, adicione `openid`, `email`, `profile`, e `GroupMember.Read.All`.
5. Configure o NexaFlow:

```yaml
security:
  oidc:
    enabled: true
    issuer: https://login.microsoftonline.com/<TENANT_ID>/v2.0
    clientId: <APPLICATION_CLIENT_ID>
    clientSecretFile: /run/secrets/azure-client-secret
    scopes:
      - openid
      - email
      - profile
      - https://graph.microsoft.com/GroupMember.Read.All
    groupsClaim: groups
```

---

## API Keys

API Keys permitem autenticação sem sessão interativa, ideal para:
- Pipelines CI/CD
- Integrações de terceiros
- Uso programático dos SDKs

### Criando uma API Key

Via interface web: **Configurações > API Keys > Nova API Key**

Via CLI:
```bash
nexaflow apikey create \
  --name "CI/CD GitHub Actions" \
  --role developer \
  --namespace meu-projeto \
  --expires 90d
```

Saída:
```
API Key criada com sucesso.
ID:     ak_01HXYZ...
Nome:   CI/CD GitHub Actions
Role:   developer
Expira: 2026-06-02

⚠ Copie a chave agora. Ela não será exibida novamente:

nf_live_v3_1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t
```

### Usando a API Key

Em requisições HTTP:
```bash
curl https://nexaflow.seudominio.com/api/v3/pipelines \
  -H "Authorization: Bearer nf_live_v3_1a2b3c..."
```

Na CLI:
```bash
export NEXAFLOW_API_KEY="nf_live_v3_1a2b3c..."
nexaflow pipeline list
```

### Escopos e Permissões

API Keys herdam as permissões da role atribuída, restritas opcionalmente a namespaces específicos:

```bash
nexaflow apikey create \
  --name "Deploy Bot - Produção" \
  --role operator \
  --namespace producao \
  --allowed-operations "pipeline:run,service:deploy"
```

---

## Autenticação de Serviço (mTLS)

Comunicação entre serviços dentro de uma instância NexaFlow usa TLS mútuo (mTLS) automaticamente. O NexaFlow gerencia um Certificate Authority (CA) interno e emite certificados para cada serviço registrado.

### Como Funciona

1. Ao registrar um serviço, o NexaFlow emite um certificado TLS único.
2. O sidecar proxy do serviço usa esse certificado para autenticar com o Core.
3. Certificados são rotacionados automaticamente a cada 24 horas.
4. Toda comunicação entre serviços é criptografada com TLS 1.3.

### Configuração do CA

Para uso de um CA externo (PKI corporativa):

```yaml
security:
  internalCA:
    # custom | auto-generated
    mode: custom
    certFile: /run/secrets/ca-cert.pem
    keyFile: /run/secrets/ca-key.pem
    certTTL: 24h
    caCertTTL: 8760h  # 1 ano
```

---

## JWT e Sessões

### Estrutura do JWT

O token JWT emitido pelo NexaFlow contém:

```json
{
  "sub": "usr_01HXYZ...",
  "email": "dev@empresa.com",
  "name": "Maria Silva",
  "roles": ["developer"],
  "namespaces": ["meu-projeto", "staging"],
  "iat": 1741132800,
  "exp": 1741133700,
  "jti": "tok_01HXYZ..."
}
```

### Renovando o Token

```bash
curl -X POST https://nexaflow.seudominio.com/api/v3/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refreshToken": "eyJhbGciOiJSUzI1NiJ9..."}'
```

### Revogando Sessões

```bash
# Revogar token específico
nexaflow auth revoke --token-id tok_01HXYZ...

# Revogar todas as sessões de um usuário (admin)
nexaflow user revoke-sessions --email dev@empresa.com
```

---

## Fluxo de Autenticação da CLI

A CLI usa o fluxo OAuth 2.0 Device Authorization Grant para autenticação interativa:

```bash
nexaflow auth login
```

```
Abrindo navegador para autenticação...
Se o navegador não abrir automaticamente, acesse:
  https://nexaflow.seudominio.com/auth/device?code=ABCD-EFGH

Aguardando autenticação...
✓ Autenticado com sucesso como dev@empresa.com
Token salvo em ~/.config/nexaflow/credentials
```

Para ambientes sem navegador (servidores, CI):

```bash
nexaflow auth login --api-key nf_live_v3_1a2b3c...
```

---

## Considerações de Segurança

### Rotação de Secrets

- Rotacione o `NEXAFLOW_SECRET_KEY` com o procedimento de migração documentado em `docs/guides/security/key-rotation.md`.
- API Keys devem ter validade máxima de 90 dias em produção.
- Não use API Keys com role `admin` em automações. Prefira roles com menor privilégio.

### Proteção contra Ataques

- **Brute Force**: Bloqueio automático após 5 tentativas falhas (configurável).
- **Timing Attacks**: Comparação constante de tokens usando `crypto/subtle`.
- **Token Leakage**: Logs são sanitizados — tokens nunca aparecem em logs ou traces.
- **CSRF**: Proteção habilitada no Control Plane com validação de origem.

### Auditoria

Todos os eventos de autenticação são registrados:

```bash
nexaflow audit log --filter "type=auth" --since 24h
```

```
2026-03-05 09:14:32  INFO  LOGIN_SUCCESS  user=dev@empresa.com  ip=192.168.1.10
2026-03-05 09:22:15  WARN  LOGIN_FAILED   user=hack@evil.com    ip=10.0.0.1  reason=invalid_password
2026-03-05 09:22:16  WARN  ACCOUNT_LOCKED user=hack@evil.com    reason=too_many_failures
```
