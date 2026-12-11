# Engenharia da Mabuu Care

[Apresentação em português](../README.md) · [English overview](../README.en.md)

Esta nota descreve decisões e limites da arquitetura em alto nível. Os nomes no exemplo OpenAPI são fictícios. Os diagramas representam o comportamento conceitual do produto, com a implementação de produção mantida em repositório privado.

## Sequência de comunicação e sincronização

A mesma ação de falar tem dois caminhos. A síntese de voz acontece no aparelho. Com consentimento, a atividade segue para uma fila e pode compor estatísticas posteriormente.

```mermaid
sequenceDiagram
    actor Pessoa as Pessoa que se comunica
    participant App as Mabuu Fala
    participant Voz as Voz do dispositivo
    participant Fila as Fila local
    participant API as API Mabuu
    participant Dados as Agregados de uso

    Pessoa->>App: Seleciona cartões e aciona Falar
    App->>Voz: Solicita a fala no dispositivo
    Voz-->>Pessoa: Reproduz a mensagem
    opt Coleta autorizada para o perfil
        App->>Fila: Registra a ocorrência da interação
        alt Conexão indisponível
            Note over App,Fila: A prancha continua disponível e o evento aguarda na fila
        else Conexão disponível
            Fila->>API: Envia eventos elegíveis
            API->>Dados: Registra a atividade para agregação
            API-->>Fila: Confirma os eventos recebidos
        end
    end
```

## Sequência de leitura no Painel da família

```mermaid
sequenceDiagram
    actor Responsavel as Responsável
    participant Painel as Painel da família
    participant API as API Mabuu
    participant Dados as Agregados de uso

    Responsavel->>Painel: Escolhe um perfil e um período
    Painel->>API: Solicita indicadores
    API->>API: Verifica sessão e escopo do perfil
    alt Acesso autorizado
        API->>Dados: Consulta os agregados do período
        Dados-->>API: Retorna a atividade disponível
        API-->>Painel: Apresenta indicadores do perfil
    else Acesso fora do escopo
        API-->>Painel: Recusa a consulta
    end
```

## Registros de decisão arquitetural

| ADR | Contexto e decisão | Consequência |
|---|---|---|
| **001 · Comunicação offline** | A fala precisa continuar disponível quando a rede oscila. A prancha, a montagem da frase e a voz do dispositivo são locais. | A fala funciona sem sincronização. O acompanhamento remoto depende da conexão e pode refletir um período ainda incompleto. |
| **002 · Telemetria separada do conteúdo** | O painel precisa mostrar atividade com coleta autorizada. A fila recebe ocorrências de interação, com conteúdo das frases, fotos e imagens da câmera fora desse fluxo. | Os agregados descrevem frequência e uso. A interpretação depende do contexto observado pela família ou pelo profissional. |
| **003 · Autorização por vínculo** | Uma conta pode desempenhar papéis diferentes em perfis e ambientes distintos. A API confere a relação com o perfil e o escopo da consulta. | Cada consulta aplica as permissões do contexto. A evolução institucional precisa preservar esses limites ao introduzir novos ambientes. |

## Exemplo fictício de contrato OpenAPI

O cenário ilustra uma consulta de leitura com resposta agregada. O caminho, o identificador e o formato abaixo foram criados para a documentação.

```yaml
openapi: 3.1.0
info:
  title: Demonstração de acompanhamento
  version: '1.0.0'
paths:
  /exemplo/perfis/{referencia}/atividade-semanal:
    get:
      summary: Consultar atividade agregada da semana
      parameters:
        - name: referencia
          in: path
          required: true
          schema:
            type: string
          example: perfil-demo
      responses:
        '200':
          description: Atividade disponível para o perfil autorizado
          content:
            application/json:
              schema:
                type: object
                required: [diasComUso, frasesFaladas]
                properties:
                  diasComUso:
                    type: integer
                    minimum: 0
                    maximum: 7
                  frasesFaladas:
                    type: integer
                    minimum: 0
              example:
                diasComUso: 4
                frasesFaladas: 12
        '401':
          description: Sessão ausente ou inválida
        '403':
          description: Consulta fora do escopo autorizado
```
