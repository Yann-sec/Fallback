# API Pool Manager — Gerenciamento, Rotação e Failover de APIs

Sistema de gerenciamento inteligente de múltiplos provedores de APIs, com suporte a rotação de chaves, balanceamento de requisições, monitoramento de disponibilidade e failover automático.

Inspirado em soluções de gerenciamento de provedores de IA, como o sistema de fallback da ARTEX AI.

---

## 1. Visão geral

O **API Pool Manager** é um sistema desenvolvido para centralizar o gerenciamento de múltiplos provedores de APIs em uma única interface.

Seu principal objetivo é permitir que uma aplicação utilize diferentes provedores e chaves de API de maneira inteligente, garantindo maior disponibilidade, continuidade de serviço e melhor aproveitamento dos limites disponíveis.

O sistema deverá funcionar como uma camada intermediária de gerenciamento, permitindo cadastrar, organizar, monitorar e alternar automaticamente entre diferentes provedores e suas respectivas chaves.

### Objetivos principais

- Centralizar o gerenciamento de múltiplos provedores.
- Permitir o cadastro de várias chaves por provedor.
- Implementar rotação automática de chaves.
- Implementar failover automático entre provedores.
- Evitar interrupções causadas por limites de requisições.
- Detectar automaticamente falhas e indisponibilidade.
- Permitir configuração manual e automática das estratégias.
- Disponibilizar uma interface visual para gerenciamento.

## 2. Funcionalidades

### 2.1. Gerenciamento de provedores

O sistema deverá permitir adicionar, editar, remover, ativar, desativar e reorganizar provedores de API.

Cada provedor deverá possuir:

- Nome do provedor.
- Identificador único.
- URL base da API.
- Tipo de autenticação.
- Modelo padrão.
- Lista de chaves de API.
- Prioridade de utilização.
- Status de funcionamento.
- Configurações individuais.
- Compatibilidade com APIs OpenAI-compatible.

Provedores inicialmente suportados:

- Groq
- NVIDIA NIM
- OpenRouter
- OpenAI
- Google Gemini
- Anthropic
- DeepSeek
- Provedores personalizados compatíveis com OpenAI.

### 2.2. Gerenciamento de múltiplas chaves

Cada provedor deverá permitir cadastrar múltiplas chaves de API.

Cada chave deverá possuir:

| Campo | Descrição |
|---|---|
| ID | Identificador único |
| API Key | Chave de autenticação |
| Nome | Identificação personalizada |
| Status | Ativa ou desativada |
| Prioridade | Ordem de utilização |
| Requisições | Quantidade de chamadas |
| Último uso | Data da última utilização |
| Último erro | Registro da última falha |
| Cooldown | Tempo de espera após falhas |
| Status operacional | Disponível, limitada ou indisponível |

Recursos da interface:

- Mostrar e ocultar API Keys.
- Copiar chave para a área de transferência.
- Adicionar e remover chaves.
- Ativar e desativar individualmente.
- Reordenar por arrastar e soltar ou botões.
- Visualizar estatísticas individuais.
- Identificar chaves com problemas.

As chaves deverão ser armazenadas de maneira segura, nunca expostas em logs ou respostas públicas da aplicação.

### 2.3. Rotação automática de chaves (Key Rotation)

Implementar um mecanismo de rotação inteligente entre as chaves cadastradas em cada provedor.

Estratégias disponíveis:

**Round Robin**

Alterna sequencialmente entre as chaves disponíveis.

**Random**

Seleciona aleatoriamente uma chave ativa.

**Least Used**

Prioriza a chave com menor utilização registrada.

**Priority Based**

Utiliza as chaves de acordo com a prioridade definida pelo administrador.

**Health Based**

Prioriza as chaves que apresentam melhor disponibilidade e menor incidência de erros.

O sistema deverá impedir que chaves desativadas, inválidas ou temporariamente bloqueadas sejam selecionadas.

### 2.4. Failover automático entre provedores

Exemplo de funcionamento:

1. Uma requisição é enviada ao provedor principal.
2. O sistema seleciona uma chave disponível.
3. O provedor retorna uma resposta.
4. Caso ocorra uma falha recuperável, o sistema identifica o problema.
5. A chave atual é temporariamente suspensa, quando apropriado.
6. O sistema tenta outra chave do mesmo provedor.
7. Se todas as chaves estiverem indisponíveis, tenta o próximo provedor.
8. A requisição é encaminhada ao próximo provedor compatível.
9. O resultado é devolvido à aplicação solicitante.

Tipos de falhas que deverão ser tratados:

- HTTP 401: autenticação inválida.
- HTTP 403: acesso não autorizado.
- HTTP 408: timeout.
- HTTP 429: limite de requisições excedido.
- HTTP 500: erro interno do servidor.
- HTTP 502: Bad Gateway.
- HTTP 503: serviço indisponível.
- HTTP 504: Gateway Timeout.
- Falhas de conexão.
- Erros de rede.
- Respostas inválidas.


### 2.5. Sistema de cooldown

Exemplo:

- HTTP 429: respeitar o cabeçalho Retry-After, quando disponível.
- HTTP 500: aplicar intervalo progressivo.
- HTTP 503: suspender temporariamente o provedor.
- Timeout: registrar a falha e aplicar política configurável.

O cooldown 

- Duração configurável.
- Recuperação automática.
- Tentativas de recuperação.
- Backoff exponencial.
- Possibilidade de intervenção manual.
- Histórico de indisponibilidade.



