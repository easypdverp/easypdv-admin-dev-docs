---
title: Autenticação
description: Fluxo de autenticação JWT no Despensinha ERP.
sidebar:
  order: 1
---

A autenticação usa JWT com renovação de sessão. O `AuthProvider` mantém o objeto `AuthModel`, e `AuthInit` carrega os dados do usuário para o `AuthContext`. A autorização usa as permissões de `currentUser` por meio do provider CASL.

## Arquivos Principais

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/modules/auth/core/AuthContext.ts` | Instância estável do contexto, tipos e estado inicial |
| `src/app/modules/auth/core/Auth.tsx` | `AuthProvider`, `AuthInit`, `useAuth` e reexportação de `AuthContext` |
| `src/app/modules/auth/core/AuthHelpers.ts` | Persistência da autenticação no storage |
| `src/app/modules/auth/core/_requests.ts` | Login, refresh e consulta do perfil |
| `src/app/modules/auth/core/googleLogin.ts` | Resolução do `GOOGLE_CLIENT_ID` e controle de exibição do login social |
| `src/api/axios.ts` | Interceptors e renovação compartilhada de tokens |
| `src/app/casl/AbilityContext.tsx` | `AbilityProvider`, `useAbility`, `useCanAny` e `Can` |

## Fluxo de Login

1. O formulário envia `username` e `password` para `POST /auth/login`.
2. O envelope da API retorna um `AuthModel`, persistido por `saveAuth` e `AuthHelpers.setAuth`.
3. Com `auth.token` disponível, `AuthInit` consulta `GET /account/details` por `getUserPreferencesDetails()`.
4. A resposta `AccountDetailsDto` preenche `currentUser` por `setCurrentUser`.
5. `AbilityProvider` deriva as permissões de `currentUser.permissions` e os componentes consomem a sessão por `useAuth()`.
6. Quando `GOOGLE_CLIENT_ID` está disponível, o fluxo de autenticação social usa `GoogleOAuthProvider` e `GoogleLogin` nos pontos de entrada compatíveis.

### Dados da sessão

| Campo | Tipo | Responsabilidade |
|-------|------|-----------------|
| `auth.token` | `string` | JWT enviado nas chamadas autenticadas |
| `auth.refresh_token` | `string`, opcional | Credencial usada para renovar a sessão |
| `auth.type` | `string` | Tipo de autenticação usado no header |
| `currentUser` | `AccountDetailsDto`, opcional | Perfil obtido de `/account/details` |
| `GOOGLE_CLIENT_ID` | `string` | Identificador do cliente OAuth usado no login com Google |
| `VITE_DISABLE_GOOGLE_LOGIN` | `string` | Flag de ambiente que desabilita a exibição do login Google |

O perfil é carregado pela API. A leitura do claim `exp` do JWT serve à verificação de expiração do token.

## Interceptors e renovação

O interceptor de requisição lê `getAuth()` e monta `Authorization` com `auth.type` e `auth.token`. O interceptor de resposta verifica o envelope `ApiResponse`; uma falha semântica com `status: 401` pode iniciar a renovação mesmo quando o HTTP é `200`.

| Etapa | Comportamento |
|-------|---------------|
| Detecção | `success: false`, status semântico `401` e `refresh_token` disponível |
| Controle de repetição | `_retry` limita a repetição da requisição original |
| Renovação | `refreshToken()` envia `refresh_token` a `POST /auth/refresh-token` |
| Concorrência | `getRefreshedAuth()` compartilha `refreshPromise` entre chamadas simultâneas |
| Persistência | `setAuth()` grava o novo `AuthModel` |
| Reenvio | A requisição original recebe o novo token e é executada novamente |
| Falha | O payload de erro HTTP é rejeitado quando disponível; nos demais casos o auth é removido e o erro é propagado |

Respostas binárias retornam dados crus. Uma resposta JSON em uma chamada de streaming é lida como `ApiResponse` para preservar o tratamento de falhas e refresh. O código completo está em [API e Endpoints](/latest/arquitetura/api-endpoints/).

### SSE de notificações e do chat

`getFreshToken()` verifica a expiração do token com margem de 10 segundos e renova pelo mesmo `refreshPromise` compartilhado quando necessário; um token que o `jwtDecode` não lê é tratado como vencido. O módulo de notificações chama esse helper antes de abrir o `EventSource` com `?token=...`, a cada (re)conexão, porque o backend só valida o token na abertura do stream e o token enviado na URL não passa pelo interceptor de requisição do Axios.

O chat do agente usa outro caminho: o pedido ao stream aceita `text/event-stream` e `application/json` (sem isso o backend não serializa o envelope de erro e devolve 200 vazio) e usa `validateStatus: () => true` para não lançar nessas respostas. É o próprio interceptor de sucesso (`onResponse`) que lê o envelope JSON quando o content-type é `application/json` e, numa falha semântica 401, repete a chamada com o token renovado antes de devolver a resposta para quem chamou; `onResponseError` só rejeita, sem participar desse fluxo.

## AuthHelpers

| Método | Responsabilidade |
|--------|-----------------|
| `getAuth()` | Lê o `AuthModel` persistido |
| `setAuth(auth)` | Persiste a autenticação e emite `AUTH_EVENT_KEY` |
| `removeAuth()` | Remove a autenticação e emite `AUTH_EVENT_KEY` |

O provider escuta `AUTH_EVENT_KEY` para atualizar seu estado quando a persistência muda.

## AuthContext e useAuth

`AuthContext.ts` concentra a instância do contexto para manter sua identidade durante HMR. `Auth.tsx` reexporta essa instância e implementa `useAuth()` com `useContext(AuthContext)`.

| Propriedade | Responsabilidade |
|-------------|-----------------|
| `auth` | Credenciais atuais ou `undefined` |
| `saveAuth` | Atualiza estado e persistência da autenticação |
| `currentUser` | Perfil do usuário ou `undefined` |
| `setCurrentUser` | Atualiza o perfil carregado |
| `logout` | Limpa autenticação, perfil e define a mensagem de erro opcional |
| `errorMessage` | Mensagem opcional da sessão |

```tsx
import { useAuth } from '@/app/modules/auth/core/Auth';

function UserMenu() {
  const { currentUser, logout } = useAuth();
  return <button onClick={() => logout()}>{currentUser?.name}: Sair</button>;
}
```

`AuthInit` mantém a tela de carregamento enquanto existe token sem perfil carregado. Os componentes usam `currentUser` para identidade e a camada CASL para decidir acesso a recursos.

## Controle de acesso por permissões

| Componente / Hook | Responsabilidade |
|-------------------|------------------|
| `AbilityProtectedRoute` | Protege rotas por uma ou mais permissões |
| `Can` | Renderiza blocos condicionais no JSX |
| `useAbility()` | Acesso programático a `ability.can('access', permission)` |
| `useCanAny()` | Verifica se o usuário possui qualquer permissão de um grupo |

`permissionGroups.ts` reúne os grupos `DASHBOARD_*_PERMISSIONS`, `PICKLIST_PERMISSIONS`, `WAREHOUSE_TASK_PERMISSIONS` e `PURCHASE_INVOICE_READ_PERMISSIONS` usados por rotas, menus e componentes.

## Permissões de Acesso

O módulo de autenticação também participa do controle de acesso por permissões por meio de `AbilityProtectedRoute`. A navegação e a renderização de páginas protegidas dependem do conjunto de permissões disponível no usuário autenticado.

### Componentes e responsabilidades

| Componente | Responsabilidade |
|------------|-----------------|
| `AbilityProtectedRoute` | Valida se o usuário possui a permissão exigida para renderizar a rota |
| `PERMISSIONS` | Constantes de autorização usadas nas rotas protegidas |
| `AuthContext` | Disponibiliza o usuário atual para regras de acesso e hooks consumidores |

### Fluxo de autorização

1. A aplicação lê o usuário autenticado a partir do `AuthContext`.
2. As rotas protegidas recebem a permissão esperada em `permission`.
3. `AbilityProtectedRoute` verifica se o usuário possui a permissão.
4. Se a permissão existir, o componente filho é renderizado; caso contrário, a navegação é bloqueada pela regra de acesso da aplicação.

### Exemplos de uso

#### Dashboard
A rota `dashboard/*` aceita as permissões do grupo `DASHBOARD_PERMISSIONS`.

```tsx
<Route
  element={
    <AbilityProtectedRoute permissions={DASHBOARD_PERMISSIONS}>
      <DashboardWrapper />
    </AbilityProtectedRoute>
  }
  path="dashboard/*"
/>
```

#### Relatórios
O módulo de relatórios usa permissões específicas para cada grupo de páginas e subrotas. Cada rota recebe uma permissão do objeto `PERMISSIONS`, como:

| Rota | Permissão |
|------|------------|
| `/relatorios/vendas/geral` | `PERMISSIONS.RELATORIOS_VENDAS_VENDAS` |
| `/relatorios/vendas/produtos-nao-encontrados` | `PERMISSIONS.RELATORIOS_VENDAS_PRODUTOS_NAO_ENCONTRADOS` |
| `/relatorios/vendas/venda-financa` | `PERMISSIONS.RELATORIOS_VENDAS_VENDA_E_FINANCA` |
| `/relatorios/suprimentos/estoque/entrada-saida` | `PERMISSIONS.RELATORIOS_SUPRIMENTOS_ESTOQUE_ENTRADA_SAIDA` |
| `/relatorios/financeiro/geral/balancete` | `PERMISSIONS.RELATORIOS_FINANCEIRO_BALANCETE` |

### Estrutura de rota protegida

```tsx
<Route
  element={
    <AbilityProtectedRoute permission={PERMISSIONS.RELATORIOS_FINANCEIRO_BALANCETE}>
      <Routes>
        ...
      </Routes>
    </AbilityProtectedRoute>
  }
/>
```

## Permissões e integração com a sessão

A sessão autenticada alimenta a camada de autorização. O `currentUser` exposto pelo `AuthContext` serve como base para as decisões de acesso nas rotas protegidas e nos componentes que consultam permissões na interface.

## Autenticação em componentes de formulário

Componentes de tela consomem o estado global de autenticação para tomar decisões de acesso, personalização e exibição de informações do usuário. O `AuthContext` centraliza esse fluxo e evita leitura direta de storage nos componentes.

## Logout

O logout limpa o estado autenticado e remove os tokens armazenados, encerrando a sessão local.

### Efeitos do logout

| Ação | Resultado |
|------|-----------|
| Remoção de `auth.token` | Interceptores deixam de enviar autenticação |
| Remoção de `auth.refresh_token` | Renovação de sessão fica indisponível |
| Limpeza do `currentUser` | Interface volta ao estado anônimo |
| Redirecionamento | Usuário retorna para a tela de acesso |

## Configuração de login com Google

O fluxo de autenticação social compartilha o mesmo `GOOGLE_CLIENT_ID` entre os pontos de entrada do sistema. O valor é resolvido em `src/app/modules/auth/core/googleLogin.ts` e controla a renderização do provider OAuth, do botão de login e da prévia de configuração da interface.

### Arquivo principal

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/modules/auth/core/googleLogin.ts` | Resolução do client ID e flag de desativação |
| `src/app/modules/auth/AuthWrapper.tsx` | Envolvimento da árvore com `GoogleOAuthProvider` |
| `src/app/modules/auth/components/Login.tsx` | Exibição do botão de autenticação com Google |
| `src/app/pages/preferences/interface/components/InterfaceLoginSettings.tsx` | Prévia da tela de login com suporte ao estado do Google |
| `src/app/pages/preferences/user-session/UserPreferencesPage.tsx` | Seção de contas conectadas e login social |
| `src/app/pages/preferences/user-session/UserPreferencesWrapper.tsx` | Provider OAuth para a página de preferências de sessão |

### Resolução do `GOOGLE_CLIENT_ID`

| Fonte | Descrição |
|-------|-------------|
| `import.meta.env.VITE_APP_GOOGLE_CLIENT_ID` | Client ID compilado no build |
| `VITE_DISABLE_GOOGLE_LOGIN` | Flag de ambiente que desativa a exposição do login social |
| `GOOGLE_CLIENT_ID` | Valor final exportado para os componentes consumidores |

O módulo calcula `GOOGLE_CLIENT_ID` com base no build e na flag de ambiente. Quando `VITE_DISABLE_GOOGLE_LOGIN === 'true'`, o valor exportado é vazio e os componentes omitem os controles de login social.

### Estrutura do helper

| Constante | Responsabilidade |
|-----------|-----------------|
| `isGoogleLoginDisabled` | Indica se a interface de Google fica desabilitada |
| `buildClientId` | Lê o client ID do ambiente de build |
| `GOOGLE_CLIENT_ID` | Exporta `''` ou o client ID válido |

### Fluxo de uso

1. `AuthWrapper` lê `GOOGLE_CLIENT_ID` e envolve a árvore com `GoogleOAuthProvider` quando o valor é válido.
2. `Login` usa a constante para decidir a presença do botão `GoogleLogin`.
3. `InterfaceLoginSettings` usa a mesma constante para exibir a prévia do botão e o texto “ou com e-mail”.
4. `UserPreferencesWrapper` envolve a página de preferências com `GoogleOAuthProvider` quando o login social está habilitado.
5. `UserPreferencesPage` consulta `GOOGLE_CLIENT_ID` para controlar a renderização da seção “Contas conectadas”.

### Provider OAuth

| Componente | Responsabilidade |
|------------|-----------------|
| `GoogleOAuthProvider` | Disponibiliza o client ID para componentes da biblioteca `@react-oauth/google` |
| `GoogleLogin` | Renderiza o botão de entrada com conta Google |
| `GOOGLE_CLIENT_ID` | Define se o provider e os controles ficam ativos |

### Login na tela de acesso

Quando `GOOGLE_CLIENT_ID` está disponível, a tela de login renderiza o botão social junto da alternativa por e-mail. O componente `Login` consome a constante compartilhada e a envia para o `GoogleLogin` por meio do provider OAuth já existente na árvore.

| Prop | Tipo | Responsabilidade |
|------|------|-----------------|
| `locale` | `string` | Define o idioma da interface do botão |
| `size` | `string` | Define o tamanho visual do botão |
| `text` | `string` | Define a mensagem exibida pelo botão |
| `onSuccess` | função | Recebe o resultado do login social |
| `onError` | função | Trata falhas do fluxo OAuth |

### Prévia da tela de login nas preferências

`InterfaceLoginSettings` usa `GOOGLE_CLIENT_ID` para controlar a exibição da área de preview.

| Condição | Interface exibida |
|----------|-------------------|
| `GOOGLE_CLIENT_ID` válido | Botão “Continuar com Google” e separador “ou com e-mail” |
| `GOOGLE_CLIENT_ID` vazio | Somente campos de e-mail e senha na prévia |

### Contas conectadas nas preferências do usuário

`UserPreferencesPage` calcula `showConnectedAccounts` a partir do estado de conexão com Google e da disponibilidade do client ID.

| Expressão | Finalidade |
|-----------|------------|
| `isGoogleConnected` | Indica se a conta do usuário já está vinculada ao Google |
| `!!GOOGLE_CLIENT_ID` | Indica se o login social está disponível no ambiente |
| `showConnectedAccounts` | Controla a exibição da seção “Contas conectadas” |

#### Fluxo da seção

1. A página lê os dados de sessão e perfil.
2. `showConnectedAccounts` define se a card “Contas conectadas” aparece.
3. Se o usuário estiver conectado ao Google, o botão `Desconectar` é exibido.
4. Se não houver vínculo e `GOOGLE_CLIENT_ID` estiver disponível, o componente `GoogleLogin` aparece para vinculação.
5. Quando a conexão não está habilitada no ambiente, a seção permanece oculta.

#### Estrutura da seção

| Elemento | Responsabilidade |
|----------|-----------------|
| `MetronicCard` | Contêiner visual da seção |
| `GoogleLogin` | Ação de conexão com a conta Google |
| `sendUnLinkGoogleAccountRequest()` | Desvincula a conta conectada |
| `handleGoogleLoginSuccess()` | Processa a associação da conta após login |
| `handleGoogleLoginError()` | Trata erro de autenticação social |

## Contexto do Cliente no Módulo de Agente

O módulo de chat de agente usa o contexto autenticado para enriquecer chamadas ao backend com o contexto do usuário e da navegação atual.

### `AgentContextProvider`

| Componente / Hook | Responsabilidade |
|-------------------|-----------------|
| `AgentContextProvider` | Mantém o contexto de cliente para o módulo de agente |
| `useAgentSelectedEntities()` | Registra entidades selecionadas da tela atual |
| `useAgentClientContext()` | Retorna a função que monta o contexto do cliente |

O contexto enviado para o backend usa a estrutura `AgentClientContextDto`:

| Campo | Tipo | Descrição |
|-------|------|-------------|
| `module` | string | Módulo derivado da rota atual |
| `screen` | string | Caminho normalizado da tela atual |
| `selected_entities` | `Record<string, unknown>` | Entidades selecionadas na interface |

### Derivação do Contexto de Tela

`deriveScreenContext(pathname)` converte a rota atual em um par `{ module, screen }`.

| Regra | Resultado |
|-------|-----------|
| `/cadastros/catalogo/...` | `module = "catalog"` |
| `cadastros`, `vendas`, `suprimentos`, `financas`, `relatorios`, `preferencias` | mapeados para nomes internos de módulo |
| UUIDs na rota | Substituídos por `:id` |
| Segmentos numéricos | Substituídos por `:id` |

## Integração com o Módulo de Agente

A autenticação é usada em fluxos que dependem do usuário logado, como o chat unificado do agente.

### Componentes Relacionados

| Componente | Responsabilidade |
|------------|-----------------|
| `AgentChatWidget` | Exibe o botão flutuante do assistente |
| `UnifiedChatContainer` | Carrega o painel de chat unificado |
| `ChatPanel` | Orquestra as abas do assistente, mensagens e encaminhamento humano |
| `useUnifiedChat()` | Une o fluxo de IA e o fluxo de atendimento humano |
| `useChatwootChat()` | Gerencia a conversa com Chatwoot |
| `useAgentChat()` | Gerencia o fluxo de IA interno |

### Fluxo de Dados

1. `useAuth()` disponibiliza `currentUser`
2. `useChatwootIdentity()` usa `currentUser.id`, `name`, `email` e `telephone` para identificar o contato no Chatwoot
3. `useAgentClientContext()` monta o contexto enviado nas requisições do assistente
4. `useUnifiedChat()` seleciona a origem da conversa entre IA e atendimento humano
5. `ChatPanel` renderiza `ThreadPrimitive.Messages`, `ComposerPrimitive.Input` e `ComposerPrimitive.Send`

## Permissões em telas e fluxos

A autenticação também governa:

- exibição de abas do dashboard por grupo de permissões;
- acesso a telas de Preferências, Relatórios, Suprimentos, Financeiro, Notificações e Espaço do Contador/Gestor;
- ações de formulário, como criação de marcadores, lotes, ajustes de estoque, importação de NFe e execução de operações de picklist;
- exibição de botões e menus contextuais em tabelas e modais.

### Inventário de Suprimentos

Na página `SupplyInventoryProductPage`, a autenticação e a autorização definem as ações disponíveis sobre os alertas de inventário. O componente processa `ProductInventoryAlertDto` e usa `alert.action_type?.value` para decidir qual fluxo de interface é permitido.

#### Componentes e responsabilidades

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/pages/supply/inventory/SupplyInventoryProductPage.tsx` | Orquestra o fluxo de alertas de inventário e os modais acionados pelas ações do alerta |
| `src/app/pages/supply/inventory/components/AlertsPanel.tsx` | Renderiza a lista de alertas e controla a liberação das ações por permissão |

#### Estrutura do alerta

| Campo | Tipo | Descrição |
|-------|------|-------------|
| `alert.type.value` | string | Tipo visual do alerta, usado para definir a variante de exibição |
| `alert.action_type?.value` | string \| undefined | Tipo da ação executável associada ao alerta |
| `alert.action_type?.value === 'NAVIGATE_BATCH'` | ação | Navega para o fluxo de lote |
| `alert.action_type?.value === 'NAVIGATE_DEPOSIT'` | ação | Navega para o fluxo de depósito, com controle por permissão |
| `alert.action_type?.value === 'CREATE_ORDER'` | ação | Abre o fluxo de criação de ordem de compra, com controle por permissão |

#### Fluxo de renderização em `AlertsPanel`

1. O componente percorre `alerts` com `map`.
2. A variante visual é obtida por `ALERT_VARIANT_MAP[alert.type.value]`.
3. A ação executável é lida por `alert.action_type?.value`.
4. O cálculo de `canAct` verifica:
   - `NAVIGATE_BATCH` sem exigência adicional;
   - `NAVIGATE_DEPOSIT` com `ability.can('access', PERMISSIONS.SUPRIMENTOS_AJUSTES_DE_ESTOQUE)`;
   - `CREATE_ORDER` com `ability.can('access', PERMISSIONS.SUPRIMENTOS_ORDEMS_DE_COMPRA)`.
5. Quando `canAct` é verdadeiro, o alerta exibe a ação correspondente na interface.

#### Fluxo de ação em `SupplyInventoryProductPage`

O handler `handleAlertAction(alert: ProductInventoryAlertDto)` trata a ação executável do alerta a partir de `alert.action_type?.value`.

| Ação | Comportamento |
|------|---------------|
| `NAVIGATE_DEPOSIT` | Define `setAddEntryInitialType('BALANCE')` e abre o modal de inclusão |
| `NAVIGATE_BATCH` | Dispara o fluxo de navegação relacionado ao lote |
| `CREATE_ORDER` | Encaminha para a criação de ordem de compra, conforme a regra de navegação da tela |

#### Integração com permissões

| Permissão | Uso |
|-----------|-----|
| `PERMISSIONS.SUPRIMENTOS_AJUSTES_DE_ESTOQUE` | Libera ações relacionadas a depósito e ajuste de estoque |
| `PERMISSIONS.SUPRIMENTOS_ORDEMS_DE_COMPRA` | Libera ações relacionadas à criação de ordem de compra |

## Fluxo de Separação de Picklist

A tela de separação de picklist usa a autenticação para identificar o operador e controla a confirmação de quantidades por item em uma tarefa de separação. O estado da página mantém quantidades não confirmadas no cliente até o envio explícito da linha selecionada.

### Arquivos Principais

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/pages/supply/picklist/PicklistSeparationPage.tsx` | Página de separação de picklist, tabela e ações por linha |
| `src/app/pages/supply/picklist/components/QuantityInput.tsx` | Campo numérico usado para ajustar quantidades |
| `src/app/pages/supply/picklist/core/_utils.ts` | Funções utilitárias para cálculo e limpeza de quantidades exibidas |
| `src/app/pages/supply/picklist/core/_requests.ts` | Requisições de detalhe, histórico e edição de itens |

### Estado Local da Página

| Estado | Tipo | Responsabilidade |
|--------|------|-----------------|
| `unconfirmedQuantities` | `Record<string, number>` | Quantidades ajustadas no cliente e ainda não confirmadas |
| `lastFocusedRow` | `string \| null` | Identificador da última linha com foco |
| `mutatingItemId` | `string \| null` | Identificador do item em envio para a API |
| `isFinishSeparateModalVisible` | `boolean` | Controle do modal de encerramento da separação |

### Funções Utilitárias

| Função | Responsabilidade |
|--------|-----------------|
| `getDefaultQuantity(item)` | Calcula a quantidade base exibida para um item da separação |
| `getDisplayedQuantity(item, unconfirmedQuantities)` | Retorna a quantidade exibida considerando o estado local |
| `discardSavedQuantities(prev, items)` | Remove do estado local os itens já confirmados na origem |

### Fluxo de Dados da Tabela

1. `useQuery` carrega os detalhes da tarefa com `getTaskSeparationDetails`.
2. `handleDataChange` recebe a lista de itens da tarefa e limpa quantidades já confirmadas no estado local.
3. A coluna de quantidade usa `getDisplayedQuantity(row.original, unconfirmedQuantities)` para exibir o valor em edição.
4. `QuantityInput` atualiza `unconfirmedQuantities` somente quando a interação parte da digitação do usuário.
5. Um badge `Não confirmado` aparece quando a quantidade exibida difere da quantidade base do item.
6. O botão de confirmação envia a linha com a quantidade exibida no momento da ação.

### Coluna de Quantidade

O campo de quantidade é renderizado em um bloco vertical com o input e um indicador visual de confirmação pendente.

| Elemento | Responsabilidade |
|----------|-----------------|
| `QuantityInput` | Permite incremento, decremento e digitação livre |
| Badge `Não confirmado` | Indica divergência entre o valor exibido e a base da tarefa |

### Coluna de Ação

A ação de separar usa a quantidade exibida no momento do clique.

| Condição | Comportamento |
|----------|---------------|
| `item.completed === false` | Exibe botão de confirmação |
| `quantity !== getDefaultQuantity(item)` | Exibe botão de confirmação |
| `separateItemMutation.isPending` | Mostra estado de carregamento no botão da linha ativa |

### `QuantityInput`

O componente `QuantityInput` encapsula o campo numérico com botões de incremento e decremento e usa `react-number-format` para leitura formatada do valor.

| Prop | Tipo | Responsabilidade |
|------|------|-----------------|
| `quantity` | `number` | Valor exibido no input |
| `onChange` | função | Recebe o valor numérico digitado |
| `onIncrement` | função | Incrementa a quantidade |
| `onDecrement` | função | Decrementa a quantidade |
| `onFocus` | função | Registra a linha focada |
| `inputRef` | `ref` | Acesso direto ao elemento HTML do input |

#### Comportamento de Entrada

| Regra | Descrição |
|-------|-------------|
| Digitação | Atualiza a quantidade somente quando o evento é disparado por interação do usuário |
| Integração com `NumericFormat` | `onValueChange` lê `event` para evitar propagação de mudanças originadas por atualização de prop |
| Seleção ao focar | O componente mantém o foco operacional da linha durante a edição |

### Integração com a tarefa

A página de separação usa `editSeparationTaskItem` para enviar o item com a quantidade exibida no momento da confirmação. O fluxo preserva o estado visual do usuário até que a linha seja submetida para a API.

### Estrutura da quantidade exibida

| Origem | Uso |
|--------|-----|
| Quantidade base da tarefa | Referência inicial para exibição |
| `unconfirmedQuantities` | Sobrescreve o valor mostrado no campo enquanto o operador edita |
| Quantidade enviada | Valor presente em `quantity` no item submetido |

## Confirmação pública de cadastro

A tela de confirmação de cadastro (`CustomerRegistrationConfirmationPage`) roda fora da autenticação do admin; a rota está documentada em [Roteamento](/arquitetura/roteamento/).

Ela confirma um cadastro de cliente feito no EasyPDV Touch, quando o cliente recebe o link por SMS. Ao abrir, consulta só `GET /public/customer-registration/{token}`; o `POST /public/customer-registration/{token}/confirm` só sai do clique em Confirmar, porque os aplicativos de SMS e WhatsApp abrem o link sozinhos para gerar a prévia. Essas rotas ficam na raiz da API, fora do prefixo `/admin` da `baseURL` padrão do client. Quando a consulta já retorna o cadastro confirmado ou expirado, a tela mostra a mensagem correspondente sem precisar do clique; um token desconhecido (HTTP 404) mostra o mesmo texto do link expirado, e o erro da confirmação (HTTP 409) mostra a mensagem do envelope.

## Usuários: tabela de listagem

A listagem de usuários usa `@tanstack/react-table` para montar cabeçalho, linhas e células a partir de `ColumnDef<User>`. O componente `UsersTable` consome o estado de consulta do provider e delega a renderização para células especializadas, como seleção, dados do usuário, último login, autenticação em dois passos e ações da linha.

### Arquivos principais

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/modules/apps/user-management/users-list/table/UsersTable.tsx` | Composição da tabela de usuários com `useReactTable` |
| `src/app/modules/apps/user-management/users-list/table/columns/_columns.tsx` | Definição das colunas com `ColumnDef<User>` |
| `src/app/modules/apps/user-management/users-list/table/columns/CustomHeaderColumn.tsx` | Renderização de headers com `flexRender` |
| `src/app/modules/apps/user-management/users-list/table/columns/CustomRow.tsx` | Renderização das linhas visíveis |
| `src/app/modules/apps/user-management/users-list/table/columns/UserCustomHeader.tsx` | Cabeçalhos com ordenação e integração com filtros |
| `src/app/modules/apps/user-management/users-list/table/columns/UserSelectionHeader.tsx` | Header da coluna de seleção |
| `src/app/modules/table/DataTable.tsx` | Função `dateRangeFilterFn` reutilizada nos filtros de tabela |

### Estrutura da tabela

| Elemento | Responsabilidade |
|----------|-----------------|
| `useReactTable` | Gera o modelo da tabela com `getCoreRowModel()` |
| `table.getFlatHeaders()` | Obtém a lista plana de headers para a linha de cabeçalho |
| `table.getRowModel().rows` | Obtém as linhas visíveis para renderização |
| `flexRender()` | Renderiza `header` e `cell` definidos nas colunas |
| `dateRangeFilterFn` | Filtro por intervalo de datas reutilizado por colunas compatíveis |

### Colunas disponíveis

| Coluna | Responsabilidade |
|--------|-----------------|
| `selection` | Seleção de linhas com checkbox em massa |
| `name` | Exibe o componente `UserInfoCell` |
| `role` | Mostra a função do usuário via `accessorKey` |
| `last_login` | Exibe o último acesso com `UserLastLoginCell` |
| `two_steps` | Mostra o estado de autenticação em dois fatores com `UserTwoStepsCell` |
| `joined_day` | Exibe a data de ingresso via `accessorKey` |
| `actions` | Renderiza `UserActionsCell` com ações contextuais |

### Fluxo de dados da tabela

1. `useQueryResponseData()` fornece o array de `users`.
2. `useMemo()` estabiliza `users` e `usersColumns`.
3. `useReactTable()` monta o modelo de linhas e headers.
4. `CustomHeaderColumn` recebe cada `Header<User, unknown>` e usa `flexRender` para o conteúdo do cabeçalho.
5. `CustomRow` percorre `row.getVisibleCells()` e renderiza cada célula com `flexRender`.
6. As células especializadas acessam os dados por `row.original`, preservando o tipo do modelo `User`.

### `UserCustomHeader`

O componente `UserCustomHeader` coordena ordenação, estado visual e integração com o provider de consulta.

| Prop | Tipo | Responsabilidade |
|------|------|-----------------|
| `className` | `string`, opcional | Classes visuais do `th` |
| `title` | `string`, opcional | Rótulo exibido no header |
| `tableProps` | `HeaderContext<User, unknown>` | Contexto do header para leitura de coluna e ordenação |

#### Comportamento

| Regra | Descrição |
|-------|-------------|
| Clique no header | Chama `sortColumn()` para alternar ordenação |
| Estado de filtro inicial | Usa `initialQueryState` para controlar direção e persistência |
| Classe de ordenação | Aplica `table-sort-asc` ou `table-sort-desc` conforme o estado |
| Cursor | Mantém `cursor: pointer` quando o header é acionável |

### `UserSelectionHeader`

A seleção em massa fica isolada no header da primeira coluna.

| Elemento | Responsabilidade |
|----------|-----------------|
| Checkbox do header | Chama `onSelectAll` |
| `isAllSelected` | Controla o estado marcado/desmarcado |
| `w-10px pe-2` | Define o layout da coluna de seleção |

### `CustomRow`

O componente `CustomRow` renderiza apenas as células visíveis da linha.

| Elemento | Responsabilidade |
|----------|-----------------|
| `row.getVisibleCells()` | Lista as células ativas para o row atual |
| `cell.id` | Chave estável para cada `<td>` |
| `clsx` | Aplica alinhamento à direita na coluna `actions` |

### Filtro por intervalo de datas

`dateRangeFilterFn` é exportada de `src/app/modules/table/DataTable.tsx` para uso em colunas com filtragem por período.

| Campo | Responsabilidade |
|-------|-----------------|
| `row` | Linha avaliada no filtro |
| `columnId` | Identificador da coluna filtrada |
| `value.start` | Data inicial do intervalo |
| `value.end` | Data final do intervalo |

O filtro usa `dayjs(row.getValue<Date>(columnId))` e `date.isBetween(value.start, value.end, 'day', '[]')` para avaliar a data por dia com inclusão das bordas.

## Filtros de cupons por período e status

A listagem de cupons usa um filtro composto de intervalo de datas, status e estado de ativação. O componente `CouponListFilter` sincroniza a seleção da interface com a query string e mantém o intervalo em escala de dia completo para leitura consistente no backend.

### Comportamento do filtro

| Entrada | Tratamento |
|---------|------------|
| `start_date` e `end_date` na URL | Convertidos para `dayjs(...).startOf('day')` e `dayjs(...).endOf('day')` |
| `dateRange` na UI | Serializado com formato `YYYY-MM-DDTHH:mm:ss.SSS` |
| `active` | Lido da URL e refletido no estado local |
| `status` | Convertido para a opção correspondente no seletor |

### Fluxo de dados

1. O componente lê os filtros da URL.
2. Datas presentes na query são normalizadas para início e fim do dia.
3. O estado local `dateRange` recebe objetos `Date` prontos para o calendário.
4. O objeto `filters` é preenchido com timestamps em formato ISO local sem timezone explícito.
5. `setFilter(filters)` persiste a seleção para a consulta da listagem.

### Serialização de datas

| Situação | Formato |
|----------|---------|
| Filtro aplicado na interface | `YYYY-MM-DDTHH:mm:ss.SSS` |
| Valor exibido para seleção | `Date` com início e fim do dia |
| Recarregamento da página | Leitura da URL e restauração do estado do filtro |

## Tipagem de elementos React em componentes de interface

Alguns componentes de dropdown, modal e seleção usam `React.JSX.Element` em vez de `JSX.Element` para tipagem explícita do retorno de elementos React. Isso aparece em itens de ação, opções de seletor e elementos renderizados por configuração.

### Componentes relacionados

| Arquivo | Responsabilidade |
|---------|-----------------|
| `src/app/modules/widgets/Dropdown/BulkActionsDropdown.tsx` | Tipagem de `element` em ações em massa |
| `src/app/modules/widgets/Dropdown/RowMenuDropdown.tsx` | Tipagem de `element` em ações de menu de linha |
| `src/app/pages/home/calendar/modal/AddAppointmentModal.tsx` | Tipagem da label de opções de cor |
| `src/app/pages/home/calendar/modal/EditAppointmentModal.tsx` | Importação explícita de `JSX` para tipagem local |

### Uso de `React.JSX.Element`

| Contexto | Tipo |
|---------|------|
| Elemento customizado em ação de dropdown | `React.JSX.Element` |
| Label que aceita texto ou componente | `string | React.JSX.Element` |
| Importação de tipo em modal | `type JSX` de `react` |

## Veja Também

- [Error Handling](/arquitetura/error-handling/) — Tratamento centralizado de erros, incluindo erros de autenticação
- [API e Endpoints](/arquitetura/api-endpoints/) — Endpoints de autenticação (`/auth/login`, `/auth/refresh-token`)
- [Hooks Customizados](/modulos/hooks/) — Outros hooks do sistema