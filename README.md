<div align="center">

<img src="mabuu-logo.webp" width="160" alt="Mabuu">

# Mabuu Care

### Comunicação aumentativa e alternativa para o dia a dia

**Papel de Washington Campos** · Cofundador, produto e engenharia<br>
**Estado** · Android em teste fechado. iOS (iPhone e iPad) em desenvolvimento. Painel da família em operação.<br>
**Foco** · Comunicação Aumentativa e Alternativa (CAA), experiência móvel offline, privacidade desde a concepção e comunicação acessível.

![Flutter](https://img.shields.io/badge/Flutter-Aplicativo-027DFD?style=for-the-badge&logo=flutter)
![Next.js](https://img.shields.io/badge/Next.js-Painel-171717?style=for-the-badge&logo=nextdotjs)
![Fastify](https://img.shields.io/badge/Fastify-API-323330?style=for-the-badge&logo=fastify)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Dados-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

[Site oficial](https://mabuucare.com.br) · [Painel da família](https://painel.mabuucare.com.br) · [English](README.en.md)

</div>

---

## Em uma frase

A **Mabuu Care** desenvolve tecnologia assistiva para comunicação aumentativa e alternativa (CAA). Seu aplicativo, o **Mabuu Fala**, permite que pessoas com necessidades complexas de comunicação usem cartões, frases e voz no próprio dispositivo, mesmo sem internet. As famílias podem personalizar a experiência e, com consentimento para a coleta de estatísticas, acompanhar o uso no **Painel da família**.

## Minha atuação

Sou **Washington Campos, cofundador responsável por produto e engenharia**. Minha atuação vai da concepção do Mabuu Fala à estratégia de evolução da plataforma.

- **Produto e validação.** Defino as jornadas de comunicação, rotinas e acompanhamento familiar. Priorizo o que entra no beta e o que precisa de validação antes de avançar, como a seleção pelo olhar.
- **Arquitetura e desenvolvimento full stack.** Trabalho no aplicativo Flutter, no Painel da família em Next.js e nos serviços Fastify e PostgreSQL que conectam perfis, sincronização e acompanhamento.
- **Decisões técnicas e estratégia.** Conduzo as escolhas de funcionamento offline, processamento local, coleta com consentimento e acesso por vínculo. Defino como essas decisões orientam a evolução dos ambientes profissional e institucional.

## Validação do produto

- **33 famílias participaram do beta fechado do Mabuu Fala no Android.** Esse número registra a participação no beta.
- **Incubação no Tiradentes Innovation Center**, conforme o material institucional da Mabuu Care.

## Produto em imagens

![Prancha do Mabuu Fala em um iPad com cartões ilustrados de fala rápida e barra de frase](capturas/prancha.webp)

Capturas do aplicativo e do Painel da família em ambiente de demonstração, com perfis e métricas fictícios. As telas podem incluir recursos em desenvolvimento.

| Experiência | Demonstração |
|---|---|
| **Prancha e montagem de frase** | [Prancha](capturas/prancha.webp) · [Montagem de frase](capturas/frase.webp) · [GIF da jornada no app](capturas/mabuu-fala.gif) |
| **Rotinas visuais** | [Agenda de atividades](capturas/rotinas.webp) |
| **Acompanhamento** | [Painel da família](capturas/painel-da-familia.webp) · [Modo acompanhante no app](capturas/acompanhante.webp) |

---

## Por que o Mabuu Care?

Pedir água, avisar que algo dói ou dizer «minha vez» são ações do dia a dia. Uma prancha de Comunicação Aumentativa e Alternativa (CAA) dá à pessoa outra maneira de se expressar por meio de imagens, palavras e voz. A família pode adaptar o vocabulário ao cotidiano, e os adultos autorizados podem acompanhar o uso para entender em quais situações vale oferecer mais apoio.

## Para quem é o Mabuu Fala?

O Mabuu Fala foi pensado para **crianças e adultos que precisam de apoio para se comunicar**, incluindo **pessoas neurodivergentes**, como pessoas autistas que usam pouca ou nenhuma fala ou que precisam de outra forma de se expressar em certos momentos. Em casa e na escola, uma prancha com imagens familiares pode ajudar a escolher uma brincadeira, pedir uma pausa ou participar de uma conversa. As rotinas visuais ajudam a antecipar o que vem depois. [Referência sobre comunicação aumentativa e alternativa](https://www.asha.org/njc/aac/)

A comunicação alternativa também pode apoiar pessoas com **paralisia cerebral**, **sequelas de AVC ou de traumatismo craniano**, **esclerose lateral amiotrófica (ELA)** ou **esclerose múltipla (EM)**, quando a condição afeta a fala ou o acesso aos meios de comunicação. O ponto de partida é o que cada pessoa quer comunicar e como ela consegue acessar a prancha no dia a dia. [Referência sobre CAA em diferentes condições](https://www.asha.org/Practice-Portal/Professional-Issues/Augmentative-and-Alternative-Communication/) · [Recursos de comunicação na esclerose múltipla](https://www.mssociety.org.uk/about-ms/signs-and-symptoms/speech/managing-speech-problems)

---

## Principais recursos

> **Legenda de status**<br>
> ✅ Em operação · 🧪 Teste fechado · 🔬 Protótipo<br>
> 🛠️ Em desenvolvimento ou com lançamento pendente · 🗺️ Planejado

### Aplicativo Mabuu Fala

| Recurso | Como funciona | Situação |
|---|---|---|
| **Fala e conversa** | A pessoa toca cartões ilustrados, escolhe uma mensagem pronta ou monta uma frase. O aparelho fala em português, inglês ou espanhol. Fala rápida e cartões de ajuda dão acesso direto a mensagens frequentes. | 🧪 Android |
| **Prancha e personalização** | A família pode criar cartões com fotos, escolher o que aparece na prancha e ajustar tamanho, aparência e voz. Os modos Casa e Escola oferecem vocabulários adequados a cada ambiente. | 🧪 Cartões próprios · 🛠️ Nova prancheta e modos Casa e Escola |
| **Rotinas** | Uma agenda visual mostra o que está acontecendo agora e o que vem depois. Atividades ilustradas de casa ou da escola permitem acompanhar a sequência do dia. | 🛠️ Agenda no código, com ajustes para celular e tablet |
| **Escolher com o olhar** | Prancha acessível pela câmera frontal. A pessoa calibra o olhar, aponta para regiões amplas e confirma a seleção por piscada dupla, permanência do olhar ou fechamento prolongado dos olhos. | 🔬 Android, iPad e iPhone. Validação em aparelhos físicos pendente |
| **Área do responsável e modo acompanhante** | O adulto pode personalizar a experiência, acompanhar o uso e, conforme o plano, convidar outras pessoas autorizadas. | 🧪 Android |

A prancha, a montagem de frases, a voz do dispositivo e a emissão local das mensagens de SOS funcionam offline. Cadastro, sincronização e envio de avisos dependem de internet. Os avisos apoiam o acompanhamento cotidiano e devem ser tratados como sinalizações dentro do app.

### Níveis de acesso e painéis

A pessoa que se comunica usa o aplicativo. Os adultos acessam recursos conforme seu papel, sua relação com a pessoa e a finalidade do acompanhamento.

| Nível | Experiência | Situação |
|---|---|---|
| **Família** | Acompanha o uso, gerencia perfil e conta e autoriza vínculos. No app, a Área do responsável permite personalizar a prancha. | ✅ Painel da família · 🛠️ Nova tela inicial com gráficos integrada ao código |
| **Profissional** | Organiza carteira, sessões e metas. Com o aceite da família, vincula um atendido e publica orientações que a família pode ler e responder. | 🛠️ App e API implementados, com lançamento pendente · 🗺️ Painel profissional |
| **Escola** | Professor ou profissional de educação especial acompanha os alunos vinculados por turma e turno. A criança pode usar vocabulário e rotina escolar na prancha. | 🛠️ Recursos iniciais no app e na API · 🗺️ Painel escolar |
| **Clínica** | Compartilha a gestão da equipe, das carteiras de atendimento e das licenças, com acesso delimitado por vínculo. | 🗺️ Painel da clínica |
| **Rede pública ou secretaria** | Administra implantação, unidades, cotas e licenças patrocinadas e acompanha indicadores agregados. | 🗺️ Planejado |
| **Equipe Mabuu** | Oferece suporte e administra contas. Auditoria, contratos e gestão institucional fazem parte da evolução prevista. | ✅ Administração de contas |

O desenho do painel unificado prevê **uma conta com múltiplos contextos**, com permissões avaliadas em cada contexto. O perfil pode receber vínculos de família, escola e clínica, cada um com seu próprio escopo. A família autoriza o compartilhamento. O benefício de uma licença institucional dá acesso a recursos, enquanto o acesso a dados segue as regras de vínculo e finalidade.

### Planos e licenças

A comunicação essencial funciona offline nos planos Free e Premium. O Premium amplia os recursos de acompanhamento e personalização. O licenciamento institucional está planejado. [Site oficial da Mabuu Care](https://mabuucare.com.br)

---

## Arquitetura

A plataforma da Mabuu Care é organizada em camadas. **A comunicação acontece no aparelho**, onde o Mabuu Fala carrega os cartões, monta frases e usa a voz do sistema. A API conecta o aplicativo ao Painel da família para sincronização de perfis, acompanhamento de uso e gestão de acesso.

```text
┌────────────────────────────────────────────────────────┐
│                 Camada de apresentação                 │
│   App Flutter · Painel Next.js · Site institucional    │
├────────────────────────────────────────────────────────┤
│                  Camada de aplicação                   │
│    Voz no aparelho · Sincronização · Sessões na API    │
├────────────────────────────────────────────────────────┤
│             Camada de dados e integrações              │
│   SQLite/Drift · PostgreSQL · MediaPipe (protótipo)    │
├────────────────────────────────────────────────────────┤
│                   Camada de domínio                    │
│     Cartões · Frases · Rotinas · Perfis e vínculos     │
└────────────────────────────────────────────────────────┘
```

No **Mabuu Fala**, cada recurso separa apresentação, regras de domínio e acesso a dados. A prancha e as rotinas usam armazenamento local. No protótipo **Escolher com o olhar**, a câmera fornece a entrada para selecionar cartões da mesma prancha.

No **Painel da família**, o responsável acompanha a atividade e administra a conta. A **API Fastify** verifica sessões e permissões, processa eventos autorizados e acessa o PostgreSQL. O **site institucional** é servido de forma independente.

---

## Principais decisões de engenharia

A [documentação técnica pública](docs/engenharia.md) reúne diagramas de sequência, registros de decisão arquitetural e um exemplo fictício de contrato OpenAPI.

- **Comunicação offline desde a concepção.** Prancha, construção de frases, síntese de voz e SOS local funcionam sem conexão.
- **Voz e câmera processadas no dispositivo.** A fala usa a síntese nativa, e o protótipo ocular analisa os quadros da câmera localmente para reduzir a exposição de dados.
- **Sincronização assíncrona.** Uma fila persistente no aparelho guarda os eventos autorizados até que haja conexão para enviá-los.
- **Autorização por vínculo e finalidade.** O acesso considera o papel do adulto, sua relação com o perfil e o escopo em que atua.
- **Separação entre conteúdo e acompanhamento.** A telemetria registra eventos de interação. Textos de frases, fotos dos cartões e imagens da câmera ficam fora desse fluxo.
- **Comunicação essencial preservada após o fim do plano pago.** Os recursos adicionais seguem os limites do plano, e a pessoa continua usando a prancha e a voz para se comunicar.

---

## Acompanhamento e indicadores

Com a coleta autorizada, o aplicativo registra eventos de interação como sessões, cartões tocados, categorias abertas e frases faladas. Os eventos ficam em fila no aparelho até haver conexão. A API agrega a atividade por período e o painel apresenta indicadores ao adulto autorizado.

A leitura dos números ganha contexto quando a família ou o profissional conhece a rotina em que o app foi usado. Os indicadores medem **atividade no aplicativo**. A evolução prevista para o acesso institucional mantém o vínculo explícito e reserva à rede pública uma visão agregada.

---

## Inteligência artificial e visão computacional

| Frente | O que faz | Situação |
|---|---|---|
| **Escolher com o olhar** | Usa visão computacional no aparelho para estimar a região observada e selecionar cartões da prancha. | 🔬 Android, iPhone e iPad. Validação em aparelhos físicos pendente. |
| **Voz do Aconchego** | Usa uma amostra de voz autorizada para gerar áudios dos cartões com uma voz familiar. O desenho prevê guardar os áudios gerados no aparelho para uso offline. | 🛠️ Integração parcial com ElevenLabs, desativada na versão atual. |
| **Resumo do avanço** | Propõe usar métricas de atividade e registros de sessões autorizados para preparar um rascunho de acompanhamento. O profissional revisa e decide o que compartilhar com a família. | 🗺️ Planejado. |

### Escolher com o olhar

Quando tocar a tela é difícil por mobilidade reduzida, fraqueza ou fadiga, **o olhar pode ser uma forma de acessar a prancha**. Pense em alguém que quer dizer “preciso mudar de posição”, escolher o que beber ou continuar uma conversa. A proposta é permitir que a própria pessoa selecione a mensagem com os olhos e que o aparelho a fale em voz alta. Esse tipo de acesso é usado como recurso de comunicação alternativa, inclusive por algumas pessoas com ELA. A adequação depende dos movimentos que a pessoa consegue fazer com conforto e consistência. [Referência sobre comunicação e acesso ocular na ELA](https://www.als.org/navigating-als/living-with-als/therapies-care/augmentative-alternative-communication)

O protótipo percorre quatro etapas: a câmera identifica a posição relativa do olhar, a calibração relaciona essa posição à tela, o app destaca uma região ampla e a pessoa confirma o cartão. Piscar duas vezes é uma das formas de confirmação. O responsável também pode configurar a permanência do olhar ou um fechamento prolongado dos olhos.

A câmera é usada localmente durante a sessão. A saída da seleção pode ser uma pasta, uma ação de navegação ou uma mensagem falada pela mesma síntese de voz do aplicativo.

---

## Como funciona no dia a dia

```text
Personalizar → Comunicar e seguir rotinas → Acompanhar → Compartilhar orientações
     ↑                                                            │
     └────────────────────── Ajustar com a família ────────────────┘
```

1. **Personalizar.** O responsável escolhe o perfil, ajusta o vocabulário e acrescenta cartões com fotos do cotidiano.
2. **Comunicar e seguir rotinas.** A pessoa seleciona cartões para pedir algo, expressar um sentimento ou montar uma frase. A agenda ilustra a atividade atual e as próximas etapas.
3. **Acompanhar.** Quando há autorização para a coleta, a família consulta os indicadores agregados no app ou no Painel da família.
4. **Compartilhar orientações.** Na experiência profissional preparada para um próximo lançamento, a família aceita um vínculo e recebe orientações publicadas pelo profissional.
5. **Ajustar.** A família usa a experiência em casa, na escola e nos atendimentos para adaptar cartões e preferências.

### Fluxo dos dados

```mermaid
flowchart LR
    A["Mabuu Fala"] --> B["Prancha, Rotinas e voz local"]
    A -->|"Eventos autorizados"| C["Fila no aparelho"]
    C -->|"Quando houver conexão"| D["API Mabuu"]
    D --> E[("PostgreSQL")]
    D -->|"Indicadores por perfil"| F["Painel da família"]
```

---

## Tecnologias

| Área | Tecnologias |
|---|---|
| Aplicativo para Android e iOS | Flutter · Dart · Riverpod · síntese de voz do dispositivo |
| Armazenamento e fila local | SQLite · Drift |
| Painel web | Next.js · React · TypeScript · Tailwind CSS |
| API e persistência | Node.js · Fastify · PostgreSQL |
| Protótipo ocular | MediaPipe Face Landmarker · CameraX no Android · AVFoundation no iOS |
| Contratos e infraestrutura | OpenAPI · Docker · Nginx · GitHub Actions |
| Site institucional | HTML estático pré-renderizado em português, inglês e espanhol |

---

## Privacidade e segurança

- As estatísticas de uso têm autorização por perfil e trabalham com eventos de interação, sem o texto das frases ou as fotos dos cartões.
- No protótipo ocular, os quadros da câmera são processados no próprio dispositivo.
- O acesso à área do responsável no app tem proteção por PIN. App e painel usam sessões próprias, e o acesso a perfis é limitado ao escopo autorizado.
- O Painel da família oferece exportação e exclusão de conta. O site também disponibiliza o fluxo público de exclusão.

---

## Roteiro de evolução

- Validar a nova prancheta, a experiência de rotinas e a seleção pelo olhar em aparelhos físicos.
- Publicar a área profissional já implementada e levar a carteira, as sessões, as metas e os vínculos ao futuro painel profissional.
- Desenvolver o núcleo institucional, com organizações, papéis, permissões e licenças patrocinadas, para pilotos com escolas e posterior expansão a clínicas e redes públicas.
- Evoluir a sincronização de pranchas e cartões entre dispositivos.
- Avaliar a **Voz do Aconchego**, integração experimental de voz personalizada, e a geração de rascunhos de acompanhamento por IA, com revisão profissional antes de compartilhar.

---

## Filosofia do repositório

Este é o repositório público de apresentação da Mabuu Care e do Mabuu Fala. Ele documenta o produto, a arquitetura em alto nível e o roteiro de evolução. A implementação fica em um repositório privado.

*Panorama atualizado em 11 de dezembro de 2026.*
