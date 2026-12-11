<div align="center">

<img src="mabuu-logo.webp" width="160" alt="Mabuu">

# Mabuu Care

### Comunicação aumentativa e alternativa para o dia a dia

Uma plataforma para pessoas com necessidades complexas de comunicação expressarem o que querem, precisam e sentem. O **Mabuu Fala** transforma cartões em voz e reúne rotinas visuais e recursos de acesso. O **Mabuu Care** conecta esse aplicativo ao acompanhamento por famílias e à colaboração com profissionais e instituições.

**A comunicação essencial é gratuita e funciona sem internet.**

[Site oficial](https://mabuucare.com.br) · [Painel web](https://painel.mabuucare.com.br)

</div>

---

## Por que o Mabuu Care?

Pedir água, avisar que algo dói ou dizer «minha vez» são ações do dia a dia. Uma prancha de Comunicação Aumentativa e Alternativa (CAA) dá à pessoa outra maneira de se expressar por meio de imagens, palavras e voz. A família pode adaptar o vocabulário ao cotidiano, e os adultos autorizados podem acompanhar o uso para entender em quais situações vale oferecer mais apoio.

O projeto prioriza crianças que usam CAA em casa e na escola. A prancha também foi concebida para pessoas de outras idades com limitações de fala, inclusive de origem motora ou cognitiva.

## Aplicativo Mabuu Fala

| Recurso | Como funciona | Situação |
|---|---|---|
| **Fala e conversa** | A pessoa toca cartões ilustrados, escolhe uma mensagem pronta ou monta uma frase. O aparelho fala em português, inglês ou espanhol. Fala rápida e cartões de ajuda dão acesso direto a mensagens frequentes. | Aplicativo Android em teste fechado |
| **Prancha e personalização** | A família pode criar cartões com fotos, escolher o que aparece na prancha e ajustar tamanho, aparência e voz. Os modos Casa e Escola oferecem vocabulários adequados a cada ambiente. | Cartões próprios no app de teste. A nova prancheta e os modos Casa e Escola estão na linha principal de desenvolvimento |
| **Rotinas** | Uma agenda visual mostra o que está acontecendo agora e o que vem depois. Atividades ilustradas de casa ou da escola permitem acompanhar a sequência do dia. | Agenda na linha principal. Interface com etapas, ações de concluir ou adiar e ajustes para celular e tablet em desenvolvimento |
| **Escolher com o olhar** | Prancha acessível pela câmera frontal. A pessoa calibra o olhar, aponta para regiões amplas e confirma a seleção por piscada dupla, permanência do olhar ou fechamento prolongado dos olhos. | Protótipo no Mabuu Fala para Android, iPad e iPhone, com validação em dispositivos físicos pendente |
| **Área do responsável e modo acompanhante** | O adulto pode personalizar a experiência, acompanhar o uso e, conforme o plano, convidar outras pessoas autorizadas. | Fluxos disponíveis no app em teste fechado |

A prancha, a montagem de frases, a voz do dispositivo e a emissão local das mensagens de SOS funcionam offline. Cadastro, sincronização e envio de avisos dependem de internet. Os avisos apoiam o acompanhamento cotidiano e devem ser tratados como sinalizações dentro do app.

## Níveis de acesso e painéis

A pessoa que se comunica usa o aplicativo. Os adultos acessam recursos conforme seu papel, sua relação com a pessoa e a finalidade do acompanhamento.

| Nível | Experiência | Situação |
|---|---|---|
| **Família** | Acompanha o uso, gerencia perfil e conta e autoriza vínculos. No app, a Área do responsável permite personalizar a prancha. | Painel web em operação. Nova tela inicial com gráficos integrada ao código |
| **Profissional** | Organiza carteira, sessões e metas. Com o aceite da família, vincula um atendido e publica orientações que a família pode ler e responder. | Implementado no app e na API, com lançamento pendente. Painel profissional web planejado |
| **Escola** | Professor ou profissional de educação especial acompanha os alunos vinculados por turma e turno. A criança pode usar vocabulário e rotina escolar na prancha. | Recursos iniciais no código do app e da API. Painel institucional com unidades, turmas e equipe planejado |
| **Clínica** | Compartilha a gestão da equipe, das carteiras de atendimento e das licenças, com acesso delimitado por vínculo. | Painel institucional planejado |
| **Rede pública ou secretaria** | Administra implantação, unidades, cotas e licenças patrocinadas e acompanha indicadores agregados. | Planejado |
| **Equipe Mabuu** | Oferece suporte e administra contas. Auditoria, contratos e gestão institucional fazem parte da evolução prevista. | Administração de contas em operação |

O desenho do painel unificado prevê **uma conta com múltiplos contextos**, com permissões avaliadas em cada contexto. O perfil pode receber vínculos de família, escola e clínica, cada um com seu próprio escopo. A família autoriza o compartilhamento. O benefício de uma licença institucional dá acesso a recursos, enquanto o acesso a dados segue as regras de vínculo e finalidade.

### Planos familiares e licenças

| Plano | Comunicação essencial | Acompanhamento |
|---|---|---|
| **Free** | CAA, voz do aparelho e SOS local offline | Histórico de até 7 dias |
| **Premium** | A mesma base essencial, com mais espaço para cartões próprios | Histórico de até 30 dias e convites para acompanhantes |

A plataforma prevê teste de Premium de 7 dias por conta. A cobrança pelas lojas está pendente. A licença patrocinada para escolas, clínicas e redes faz parte do planejamento institucional. A comunicação essencial continua disponível quando um benefício expira.

## Como funciona no dia a dia

1. **Personalizar.** O responsável escolhe o perfil e ajusta cartões e preferências para o cotidiano.
2. **Comunicar e acompanhar rotinas.** A pessoa usa a prancha para falar e consulta as próximas atividades quando a agenda está disponível.
3. **Entender o uso.** Com a autorização de estatísticas, a família consulta agregados de atividade como dias de uso, sessões, cartões, categorias e frases faladas.
4. **Colaborar.** Na experiência profissional já implementada para um próximo lançamento, a família aceita o vínculo e recebe orientações publicadas.

Indicadores descrevem a atividade no aplicativo. Sua interpretação precisa do contexto observado pela família ou pelo profissional.

## Arquitetura e tecnologia

| Camada | Tecnologia e responsabilidade |
|---|---|
| **Aplicativo** | Flutter e Dart. Prancha, síntese de voz nativa e armazenamento local para a experiência offline |
| **Painel web** | Next.js, React e TypeScript. Acompanhamento familiar e administração |
| **Serviços e dados** | API Node.js com Fastify e PostgreSQL. Contas, perfis, vínculos, sincronização e agregação de eventos |
| **Acesso ocular experimental** | MediaPipe no dispositivo. Estima a região observada e aciona os mesmos cartões da prancha |
| **Site institucional** | Site estático em português, inglês e espanhol |

A comunicação acontece no aparelho. Quando a coleta é autorizada, o app mantém os eventos de uso em uma fila local para envio quando houver conexão. A API valida o acesso aos dados associados ao perfil antes de servir o acompanhamento.

## Privacidade e segurança

- As estatísticas de uso têm autorização por perfil e trabalham com eventos de interação, sem o texto das frases ou as fotos dos cartões.
- No protótipo ocular, os quadros da câmera são processados no próprio dispositivo.
- O acesso à área do responsável no app tem proteção por PIN. App e painel usam sessões próprias, e o acesso a perfis é limitado ao escopo autorizado.
- O painel oferece exportação e exclusão de conta. O site também disponibiliza o fluxo público de exclusão.

## Próximas etapas

- Validar a nova prancheta, a experiência de rotinas e a seleção pelo olhar em aparelhos físicos.
- Publicar a área profissional já implementada e levar a carteira, as sessões, as metas e os vínculos ao painel web.
- Desenvolver o núcleo institucional, com organizações, papéis, permissões e licenças patrocinadas, para pilotos com escolas e posterior expansão a clínicas e redes públicas.
- Evoluir a sincronização de pranchas e cartões entre dispositivos.
- Avaliar a **Voz do Aconchego**, integração experimental de voz personalizada, e a geração de rascunhos de acompanhamento por IA, com revisão profissional antes de compartilhar.

## Sobre este repositório

Este é o repositório público de apresentação do Mabuu Care, projeto do Universo Lab. Ele documenta o produto, a arquitetura em alto nível e o roteiro de evolução. A implementação fica em um repositório privado.

*Panorama atualizado em 11 de dezembro de 2026.*
