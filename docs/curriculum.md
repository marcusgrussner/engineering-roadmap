# Apple Platform Engineering Academy

**Especificação curricular e plano de execução — v1.0**  
**Perfil:** desenvolvedor iOS sênior, com mais de dez anos de experiência  
**Horizonte:** 12 meses / 52 semanas / 364 horas planejadas  
**Data de referência:** 16 de dezembro de 2026

**Atualização de execução — 17 de dezembro de 2026:** após a tentativa de criação de uma organização dedicada, o titular aprovou iniciar o portfólio diretamente no perfil público `marcusgrussner`. O repositório `engineering-roadmap` é a fonte de acompanhamento; os demais repositórios são planejados, não criados. A decisão 12 permanece como registro histórico, com esta alteração de namespace.

> Programa autodidata, não credenciado academicamente. O objetivo é desenvolver competências técnicas compatíveis com responsabilidades de Staff/Principal Engineer; não há garantia de cargo, contratação ou reconhecimento formal.

## 1. Direção e resultados

A formação parte de uma premissa: APIs são abstrações; um engenheiro experiente deve saber investigá-las, compreender suas restrições, medir seu comportamento e projetar soluções robustas. O iOS é o eixo principal, com macOS como laboratório de sistemas. iPadOS, watchOS, tvOS e visionOS compõem a exploração complementar de plataforma conforme disponibilidade.

Ao concluir, o estudante deverá conseguir:

- Explicar a relação entre código Swift, representação intermediária, binário, runtime, sistema operacional e hardware ARM64.
- Investigar problemas de memória, concorrência, inicialização, renderização, rede e desempenho com evidências reproduzíveis.
- Construir bibliotecas e ferramentas usando APIs públicas, criar contratos estáveis, testar e avaliar trade-offs de arquitetura.
- Planejar migrações técnicas de código legado, documentar decisões e comunicar resultados em inglês.
- Publicar um portfólio open source de laboratórios, ferramentas, benchmarks e um projeto final útil a outros desenvolvedores.

### Pré-requisitos e diagnóstico inicial

Conhecimento profissional de Swift, UIKit/SwiftUI, Git, testes e arquitetura de aplicativos. Não se exige experiência prévia com C, Assembly ARM64, compiladores ou kernels.

Na semana 01, registrar: versões disponíveis de macOS, Xcode, Swift e SDK, arquitetura do Mac, dispositivos físicos acessíveis, experiência por tópico (0–3: desconheço / explico / implemento / diagnostico) e horas realmente disponíveis. Fazer baseline com cinco exercícios curtos: ler assembly, explicar ARC, detectar estado mutável compartilhado, interpretar uma trace e justificar uma decisão arquitetural. Repetir os mesmos exercícios no final.

## 2. Carga horária e método

| Item | Horas |
|---|---:|
| 48 semanas de formação × 7 h | 336 |
| 4 semanas de contingência × 7 h | 28 |
| Total planejado | **364** |

Meta aproximada nas 336 horas efetivas: 168 h de experimentação (50%), 101 h de teoria (30%), 34 h de leitura de fontes (10%), 33 h de documentação (10%). As proporções são aproximadas, não limites rígidos.

| Dia | Tempo | Atividade predominante |
|---|---:|---|
| Segunda | 1 h | Teoria e objetivos |
| Terça | 1 h | Leitura de código-fonte e especificações |
| Quarta | 1 h | Laboratório |
| Quinta | 1 h | Laboratório e teste |
| Sexta | 1 h | Revisão, journal, recuperação ativa |
| Sábado | 2 h | Projeto, benchmark, avaliação |
| Domingo | — | Descanso |

Cada semana parte de uma pergunta investigável. Processo: hipótese → experimento mínimo → medição → análise → explicação → evidência publicada. Havendo desvio do plano, reduzir a extensão opcional antes de sacrificar fundamentos. Um projeto é um artefato pequeno e funcional, não um produto completo em quatro semanas. Publicações seguem o nível real alcançado.

## 3. Visão curricular

| Ciclo | Módulo | Semanas | Repositório principal |
|---|---|---|---|
| 1 | M01 Computer Science & ARM64 | 01–04 | arm64-playground |
| 1 | M02 Darwin & XNU | 05–08 | darwin-experiments |
| 1 | M03 Swift Internals | 09–12 | swift-internals |
| 1 | Reserva | 13 | engineering-journal |
| 2 | M04 Memory Management | 14–17 | memory-lab |
| 2 | M05 Advanced Concurrency | 18–21 | concurrency-lab |
| 2 | M06 Compiler & Toolchain | 22–25 | compiler-explorer; mach-o-inspector |
| 2 | Reserva | 26 | engineering-journal |
| 3 | M07 Networking & Security | 27–30 | networking-lab |
| 3 | M08 Rendering & UI Internals | 31–34 | rendering-engine |
| 3 | M09 Performance Engineering | 35–38 | performance-toolkit |
| 3 | Reserva e seleção do capstone | 39 | engineering-journal |
| 4 | M10 Advanced Software Architecture | 40–43 | architecture-lab |
| 4 | M11 Apple Platform Engineering | 44–47 | platform-lab |
| 4 | M12 Capstone Project | 48–51 | capstone-project (nome provisório) |
| 4 | Reserva e avaliação final | 52 | engineering-roadmap |

Cada módulo tem 28 h efetivas. As quatro reservas estão distribuídas por trimestre. O projeto de conclusão é selecionado após M09, conforme aprovado.

## 4. Currículo de 52 semanas

A coluna “evidência” define a entrega mínima; conteúdos opcionais e experimentais ficam no backlog. Identificadores [Rxx] remetem à bibliografia na seção 8.

### M01 — Computer Science & ARM64

**Pré-requisito:** Swift profissional; familiaridade inicial com terminal.  
**Objetivo:** associar estruturas de dados, representação binária e operações de máquina ao comportamento medido.  
**Diagnóstico:** prever custo de uma busca e identificar o papel de registradores e stack em uma chamada.  
**Projeto:** arm64-playground: pequenos programas C/Swift, compilação em assembly e benchmarks de acesso à memória.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 01 | Representação de inteiros, complemento de dois, bits, endianness, complexidade; setup e diagnóstico | Criar funções Swift/C de manipulação de bits e registrar ambiente | Testes para limites e overflow; baseline inicial [R01, R02] |
| 02 | ARM64/AArch64: registradores, instruções, branch, chamadas, stack e alinhamento | Compilar funções simples com clang, inspecionar assembly e acompanhar registradores no LLDB | Código anotado, stack diagram e explicação da ABI observada [R02, R09] |
| 03 | Hierarquia de memória, localidade, cache, layout de structs e custo algorítmico | Comparar acessos sequenciais/aleatórios, array de structs e struct de arrays com datasets equivalentes | Script, resultados com dispersão e discussão de limitações [R01, R02] |
| 04 | Algoritmos e estruturas: busca, hash, heap, amortização; síntese | Implementar heap binário mínimo e comparar com solução de referência | Projeto publicado, testes de invariantes e explicação de um trade-off [R01, R31] |

**Avaliação final:** explicar três trechos de assembly, comparar dois algoritmos com dados e reproduzir benchmark. Aprovação de acordo com a rubrica geral.

### M02 — Darwin & XNU

**Pré-requisito:** M01.  
**Objetivo:** compreender processos, threads, memória virtual, chamadas de sistema, I/O e limites de sandbox sem modificar o sistema.  
**Diagnóstico:** distinguir processo, thread, task e memória virtual; prever comportamento de um descritor de arquivo.  
**Projeto:** darwin-experiments: CLI de observação de processos e I/O próprios, experimentos com POSIX/Mach e documentação.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 05 | Darwin, Mach/BSD e XNU; user space/kernel space; processos e threads; leitura orientada do código | Criar subprocessos benignos no macOS, documentar PID, estado e saída | CLI de processos próprios, testes e mapa dos subsistemas [R03, R04, R05] |
| 06 | Memória virtual, páginas, proteção, mapping e page faults | Alocar/mapear arquivo de teste local, comparar memória residente e virtual por ferramentas públicas | Tabela de observações, explicação dos efeitos de acesso às páginas [R03, R05] |
| 07 | Agendamento, prioridade/QoS, syscalls, file descriptors, filesystem e I/O | Comparar leitura em blocos, concorrência controlada de I/O e tempo de resposta; inspecionar com Instruments/System Trace | CSV e hipótese validada ou rejeitada [R03, R04, R05, R19] |
| 08 | Sandbox, entitlements, IPC, limites macOS/iOS | Comparar uma CLI macOS e pequeno app sandboxed; experimentar comunicação permitida em experiência local | Projeto, diagrama de fronteiras e relatório de diferenças por plataforma [R05, R12] |

**Avaliação final:** explicar um trace de processo, diferença entre memória virtual e residente, e investigar um gargalo de I/O com ferramentas públicas.

### M03 — Swift Internals

**Pré-requisito:** M01–02.  
**Objetivo:** mapear abstrações Swift a layout, despacho, metadata e ABI; diferenciar comportamento documentado de detalhe do compilador.  
**Diagnóstico:** prever dispatch de protocolo/extension, tamanho/alinhamento de tipos e custo de uma abstração genérica.  
**Projeto:** swift-internals: catálogo executável de experimentos, mini-modelo didático de runtime (não uma implementação do runtime Swift).

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 09 | Value/reference semantics, generics, existential types, opaque types, MemoryLayout; leitura de Swift Evolution | Comparar MemoryLayout de structs/enums, reference types e existentials sem assumir layouts não garantidos | Matrizes de tipo e tamanho no ambiente registrado [R06, R07, R08] |
| 10 | Dispatch estático/dinâmico, witness tables, metadata e especialização | Comparar chamadas concretas, genéricas, existentials e classes com SIL/IR | Observações com e sem otimização e limites da inferência [R07, R08, R10, R23] |
| 11 | Runtime de Swift, ABI, module stability, resiliência; interoperabilidade Objective-C/C | Experimentar @objc, chamadas de C e uma biblioteca com interface pública; ler runtime e comparar símbolos | Diagramas e saída do inspetor de símbolos [R07, R08, R09] |
| 12 | Ownership, Copy-on-Write, parâmetros variádicos/noncopyable quando suportados; síntese | Implementar contêiner CoW didático e modelo simples de dispatch/metadata | Testes de value semantics e benchmark com limitações [R06, R07, R23] |

**Avaliação final:** explicar generic specialization e existential dispatch por observação de SIL, distinguir ABI de API e justificar uma representação de dados.

### Semana 13 — Reserva I

Recuperar atraso ou aprofundar OSTEP/ARM64. Repetir diagnóstico do ciclo, publicar comparação de progresso e corrigir issues críticas. Se não houver atraso, reproduzir um experimento em outro conjunto de dados.

### M04 — Memory Management

**Pré-requisito:** M03.  
**Objetivo:** detectar, medir e corrigir retenções, crescimento transitório, alocações e uso incorreto de memória.  
**Diagnóstico:** identificar ciclo de retenção em closure e distinguir leak de pico transitório.  
**Projeto:** memory-lab: app de cenários controlados, assertivas de deallocation e guia de diagnóstico (não detector universal).

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 14 | ARC, ownership, strong/weak/unowned, lifecycle, closures; Objective-C autorelease pools | Reproduzir ciclos e crescimento transitório em testes controlados, corrigir sem mascarar sintomas | Testes de fim de vida e diagrama de ownership [R06, R07, R23] |
| 15 | Stack/heap, alocações, CoW, exclusivity, buffers e ponteiros seguros; lifetime | Comparar variantes de buffers e diagnosticar um acesso inválido em processo de teste com Address Sanitizer quando disponível | Resultado dos testes e comparação de alocações [R06, R19, R23] |
| 16 | Allocations, Leaks, Memory Graph, imagens e caches, pressão de memória | Simular carregamento de imagens próprias; medir pico, retenção e evicção em cache limitado | Trace antes/depois, métricas e explicação [R19, R23] |
| 17 | CPU/memória trade-offs, estratégias de prevenção, budgets | Consolidar app de cenários + verificação de deallocation, automatizar regressão possível | Release v0.1 e relatório de incidente reproduzível [R19] |

**Avaliação final:** corrigir dois cenários desconhecidos (um ciclo, um crescimento não necessariamente leak), justificar diagnóstico com trace e adicionar teste de regressão.

### M05 — Advanced Concurrency

**Pré-requisito:** M02–04.  
**Objetivo:** projetar estado compartilhado, isolamento e cancelamento com invariantes explícitos.  
**Diagnóstico:** classificar data race, deadlock e problema de ordenação; explicar Task vs thread.  
**Projeto:** concurrency-lab: cache concorrente actor-based com coalescing de requisições e limites de trabalho.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 18 | Threads, lock, GCD, QoS, deadlock, priority inversion; paralelismo vs concorrência | Criar cenários benignos de ordenação e race em teste isolado, usar abordagens de sincronização | Testes determinísticos quando possível; Thread Sanitizer quando suportado [R03, R11, R19] |
| 19 | Structured concurrency, task groups, async/await, cancelamento, AsyncSequence | Construir pipeline que limita concorrência, propaga erro e cancela operações | Testes com clock/controladores injetáveis e diagrama de tasks [R06, R11, R23] |
| 20 | Actor isolation, reentrancy, Sendable, MainActor, executors; migração Swift 6 | Corrigir uma violação de invariante após suspensão; ativar verificações de concorrência apropriadas ao toolchain | Teste de reentrancy e relatório de migração [R06, R07, R11] |
| 21 | Cache actor-based, deduplicação, backpressure e cancelamento compartilhado | Entregar cache com política explícita de evicção e cancelamento; instrumentar carga | Testes de race lógica, cancelamento, falha e carga; release [R11, R19] |

**Avaliação final:** corrigir uma falha de concorrência em código inédito, explicar isolamento e invariantes, e comparar as soluções sem presumir ausência universal de races.

### M06 — Compiler & Toolchain

**Pré-requisito:** M01, M03–05.  
**Objetivo:** rastrear a transformação código → SIL → LLVM IR → assembly → binário, depurar e medir builds.  
**Diagnóstico:** distinguir frontend, otimizador, linker e loader; interpretar símbolo mangled.  
**Projetos:** compiler-explorer, scripts que geram artefatos; mach-o-inspector, parser mínimo de cabeçalho e load commands de binários próprios.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 22 | Frontend, parsing, AST, type checking, SILGen e SIL | Gerar SIL com swiftc e comparar genérico, protocolo e closure | Script versionado com saída anotada [R08, R10] |
| 23 | LLVM IR, SSA, otimizações, assembly, inlining e especialização; LLDB | Comparar -Onone e -O mantendo comportamento equivalente | Relatório de IR/disassembly, teste de resultado [R09, R10, R23] |
| 24 | Mach-O, seções, load commands, símbolos, linking, dyld e dSYM | Inspecionar binários próprios com otool, nm e LLDB; começar parser com checagem de limites | Fixtures próprias válidas/malformadas, parser defensivo [R05, R09, R13] |
| 25 | SPM, DAG de build, dependências, incremental/clean builds, module interfaces | Medir build de dois grafos de módulos; finalizar inspetor limitado a formatos explicitamente suportados | Tempo de build e memória, release dos dois projetos, testes de erro [R13, R14, R15, R23] |

**Avaliação final:** explicar alteração visível em SIL/IR, interpretar Mach-O de fixture própria e investigar por que um build está lento.

### Semana 26 — Reserva II

Reexecutar testes e benchmarks com toolchain registrado. Revisar convenções de CI. Recuperar módulos pendentes; opcionalmente estender o parser para fat binaries após validação da variante simples.

### M07 — Networking & Security

**Pré-requisito:** M02, M05.  
**Objetivo:** entender rede além da abstração REST e construir transporte resiliente com privacidade e segurança por padrão.  
**Diagnóstico:** explicar DNS/TCP/TLS/HTTP, distinguir timeout de falha de conectividade e avaliar se retry é seguro.  
**Projeto:** networking-lab: cliente HTTP didático sobre transporte público em ambiente local + camada resiliente de produção usando URLSession, sem criar TLS próprio.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 27 | DNS, TCP/UDP, TLS, HTTP/1.1, HTTP/2/3 como conceitos; latência/throughput | Usar servidor local próprio; observar requests, framing e falhas; estudar Network framework | Diagrama de protocolo e métricas, sem capturar tráfego de terceiros [R16, R17] |
| 28 | URLSession, cache, timeout, cancelamento, idempotência, retry com backoff/jitter, falhas parciais em sistemas distribuídos e upload retomável quando suportado | Injetar falhas controladas em servidor local; testar entrega/cancelamento e rede intermitente | Matriz de falhas, testes e política de retries [R11, R16, R30] |
| 29 | ATS, trust validation, Keychain, entitlements, proteção de dados, threat modeling | Configurar uso seguro de segredo de teste e validação TLS padrão; documentar ameaças | Modelo de ameaças e checklist; sem desativar validação de certificados [R12, R16, R18] |
| 30 | Observabilidade de rede, redaction, fluxo offline/online, confiabilidade e replay | Entregar cliente local didático (escopo explícito, sem uso em produção) e wrapper URLSession com métricas e testes | Release, fixtures, logs sanitizados e demonstração de recuperação [R16, R19, R32] |

**Avaliação final:** diagnosticar uma falha intermitente simulada e justificar a política de retries, proteção de dados e recuperação de uma operação.

### M08 — Rendering & UI Internals

**Pré-requisito:** M03–05.  
**Objetivo:** compreender pipeline de UI e efeitos observáveis de layout, composição e GPU, sem presumir que implementação proprietária seja pública.  
**Diagnóstico:** distinguir layout, drawing e composição; reconhecer invalidation excessiva.  
**Projeto:** rendering-engine: pipeline 2D didático com comparação UIKit/Core Animation e uma cena simples em Metal, ou Core Graphics quando GPU Metal não estiver disponível.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 31 | Run loop, eventos, responder chain, layout, UIView/CALayer e transações | Construir cena pequena; instrumentar layout/draw e mudanças de layer | Diagrama de fases, logs temporais, screenshot e trace [R19, R20] |
| 32 | Core Graphics, rasterização, compositing, alpha, clipping e custo de imagens | Comparar duas estratégias de desenho e caching para a mesma cena | Frames equivalentes, tempo e memória medidos [R19, R20] |
| 33 | SwiftUI: identity, lifetime, dependências, Observation, atualização e layout por comportamento observável | Produzir atualização desnecessária; reduzir dependências e medir no Instruments disponível | Experimento antes/depois e explicação sem inferir detalhes internos não evidenciados [R19, R21, R23] |
| 34 | GPU, pipeline Metal conceitual, shaders mínimos, frame budgets; acessibilidade e redução de movimento | Implementar mesma cena em renderer pequeno; incluir alternativa acessível e avaliar hitches | Demo, comparativo visual, trace e limitações [R20, R21, R22] |

**Avaliação final:** medir e corrigir hitch/atualização excessiva, explicar qual parte do pipeline é suportada pela evidência e validar interface acessível.

### M09 — Performance Engineering

**Pré-requisito:** M04–08.  
**Objetivo:** formar método de diagnóstico transversal e instituir regressões mensuráveis.  
**Diagnóstico:** interpretar trace de CPU, separar hang/hitch e formular hipótese testável.  
**Projeto:** performance-toolkit: app de cenários, harness de benchmarks, signposts e relatórios automatizáveis.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 35 | Baseline, Time Profiler, sampling, signposts, hot paths, p50/p95/p99 | Instrumentar fluxo sintético de startup, CPU e interação | Trace anotada, carga definida e baseline repetível [R19, R23] |
| 36 | Responsiveness, hangs, hitches, prioridade, bloqueios, concorrência | Reproduzir hang benigno em debug e resolver gargalo de main thread | Comparação antes/depois, regressão e trade-offs [R19, R21, R23] |
| 37 | Energia, thermal state, memória, MetricKit/Organizer e métricas de produção | Comparar workloads em dispositivo próprio quando disponível; coletar métricas locais e simular payloads sem dados reais | Relatório de limitações: simulador não substitui dispositivo para energia [R19, R24] |
| 38 | Performance budgets, benchmarking, variação, regressão e investigação end-to-end | Entregar harness + casos de CPU, memória e UI; comparar resultados com thresholds motivados | Release, scripts, dataset e relatório de investigação [R19, R23, R24] |

**Avaliação final:** conduzir do sintoma à causa e correção em caso desconhecido, indicar métrica, baseline, resultado e efeitos colaterais.

### Semana 39 — Reserva III e escolha do capstone

Revisar questões dos três ciclos. Escolher problema real de engenharia com base em evidências dos laboratórios: por exemplo, profiler de build, validador de regressão de performance, ferramenta de observabilidade de concorrência ou inspetor de binários. Não escolher por novidade. Produzir proposta de uma página com problema, usuários, alternativas existentes, escopo de 28 h, riscos, critérios de sucesso, licença e plano de validação. Se o escopo for excessivo, limitar a uma fatia funcional do problema.

### M10 — Advanced Software Architecture

**Pré-requisito:** M03–09.  
**Objetivo:** projetar sistemas iOS modulares com contratos, testes, persistência e migração evolutiva. Aproveitar experiência em MVVM/MVVMC, Design System e migração SPM para aprofundar trade-offs, não repetir introduções.  
**Diagnóstico:** explicar dependências de módulos, fronteira de domínio, efeito de um contrato instável e estratégia de migração.  
**Projeto:** architecture-lab: feature transacional simulada modular, com dependência injetada, persistência testável e ADRs.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 40 | Module boundaries, acoplamento, coesão, dependency inversion, composição, contracts | Implementar feature simulada em pacotes independentes; modelar domínio e interfaces | DAG, contratos, testes e ADR sobre fronteiras [R14, R15, R27] |
| 41 | State machine, unidirectional data flow, MVVMC e DI; effect isolation | Implementar fluxo transacional simulado com cancelamento, navegação e falhas | Testes de transições e ADR comparando abordagens [R06, R11, R27] |
| 42 | Persistência, transações, migrações e sincronização; SQLite, SwiftData/Core Data como alternativas | Criar adapter de armazenamento local e migration de fixtures; testar conflitos e invariantes | Contrato, teste de migração e comparação de trade-offs [R25, R28] |
| 43 | Evolução de APIs, versionamento, strangler incremental, contract tests, design system/acessibilidade | Substituir um adapter sem alterar domínio; simular mudança de API e compatibilidade | Release, ADRs, cobertura das invariantes e plano de rollout/rollback [R14, R22, R27] |

**Avaliação final:** propor arquitetura para uma feature crítica, explicar trade-offs (incluindo latência, risco e compatibilidade), demonstrar migração por testes.

### M11 — Apple Platform Engineering

**Pré-requisito:** M10; acesso a macOS e ao menos simulator iOS, dispositivo físico quando disponível.  
**Objetivo:** compreender integração e restrições específicas do ecossistema, distribuição, qualidade operacional e evolução de plataforma.  
**Diagnóstico:** explicar níveis de compartilhamento de código, performance em dispositivo versus simulator e efeitos de entitlements.  
**Projeto:** platform-lab: núcleo SPM multiplataforma, app iOS/macOS e uma extensão suportada; experiências adicionais de watchOS/tvOS/visionOS opcionais.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 44 | Lifecycle iOS/macOS, scene/foreground/background, distribuição de responsabilidades | Compartilhar núcleo Swift; comparar lifecycle e comportamento entre dois targets | Matriz de capacidades e teste do núcleo [R14, R15, R29] |
| 45 | Extensions, WidgetKit ou App Intents, background work, sandbox e availability | Construir extensão pequena em target compatível; demonstrar limites e fallback | Demo e testes dos contratos compartilhados [R12, R15, R29] |
| 46 | signing, provisioning, entitlements, privacy, accessibility; XCTest/Swift Testing/XCUITest | Configurar build local/CI e validar permissão, acessibilidade e testes da feature | Checklist de release, testes, sem certificados ou segredos no Git [R12, R15, R22, R26, R27] |
| 47 | TestFlight/App Store Connect e Xcode Cloud como estudo, SPM versionado, documentação DocC; diferenças entre iPadOS/watchOS/tvOS/visionOS | Preparar release open source do núcleo; testar targets disponíveis e registrar os não testados | Tag, release notes, documentação e matriz de disponibilidade; publicar app na loja não é requisito [R14, R15, R23, R29] |

**Avaliação final:** explicar estratégia multi-platform e de distribuição com segurança, demonstrar build/test reproduzível e uso de feature específica com fallback.

### M12 — Capstone Project

**Pré-requisito:** proposta aprovada na semana 39, objetivos e restrições registrados.  
**Objetivo:** resolver um problema delimitado de engenharia Apple usando competências da formação.  
**Diagnóstico:** revisão crítica da proposta e hipótese mensurável.  
**Projeto:** ferramenta open source útil, escopo escolhido pelo estudante após M09; nome provisório capstone-project.

| Semana | Conteúdo e objetivo | Laboratório | Evidência e referência |
|---|---|---|---|
| 48 | Problem discovery, revisão de alternativas, requisitos, métricas de sucesso, arquitetura | Criar casos de uso e vertical slice mínima | README, issues, ADR e baseline da alternativa [R14, R26, R27] |
| 49 | Implementação, contratos, integração/testes e documentação | Entregar funcionalidade central end-to-end; tratar falha e entrada inválida | Testes, demo funcional e CI [R14, R27] |
| 50 | Profiling, validação, segurança, regressão, revisão de código | Medir contra baseline, corrigir problema principal e solicitar feedback se possível | Relatório reproduzível, mudanças e limites [R12, R19, R23, R24] |
| 51 | Release engineering, manutenção e comunicação técnica | Criar tag v0.1, documentação, exemplos, vídeo curto opcional e apresentação técnica em inglês | Release, LICENSE, demo, benchmark e backlog transparente [R14, R26, R27] |

**Avaliação final:** apresentação de 15–20 minutos e defesa de decisões: problema, caso de uso, arquitetura, evidência de funcionamento, métricas, alternativas, riscos, limitações, próximos passos. O objetivo é entregar uma ferramenta pequena e correta, não maximizar features.

### Semana 52 — Reserva IV e conclusão

Repetir diagnóstico da semana 01, comparar evidências iniciais e finais, reavaliar pontos fracos, resolver pendências críticas, revisar licenças/dados e validar todos os releases. Publicar retrospectiva anual e plano de continuidade. Se necessário, declarar explicitamente módulos incompletos em vez de certificar domínio sem evidência.

## 5. Avaliação e critérios de conclusão

Cada módulo começa com diagnóstico (sem nota, 15–30 min) e termina com uma avaliação em cenário não ensaiado, usando o tempo da semana 4. O journal preserva o resultado, as hipóteses e a ação corretiva. Rubrica recomendada para cada módulo (adotada como padrão operacional, ajustável no primeiro ciclo):

| Dimensão | Peso | Evidência |
|---|---:|---|
| Explicação conceitual | 20 | Modelo correto, distinção entre contrato e observação |
| Implementação | 25 | Código executável e testes de invariantes |
| Mensuração | 25 | Benchmark ou trace, baseline e limites |
| Diagnóstico | 20 | Hipótese reproduzida, causa identificada, regressão |
| Comunicação e trade-offs | 10 | ADR ou relatório claro em inglês |

Alvo sugerido: 80/100, sem falhas críticas de segurança, correção ou reprodutibilidade. Se uma competência não foi demonstrada: registrar lacuna, repetir exercício com variante, usar a reserva e reavaliar. Não confundir nota autodidata com certificação formal.

### Roteiro de entrevista técnica (um exemplo por módulo)

1. Como o layout de dados e o padrão de acesso afetam o custo de uma função?
2. Por que memória virtual e residente podem divergir?
3. Quando existentials e generics introduzem diferenças observáveis de dispatch?
4. Como diferenciar leak, retenção intencional e pico de memória?
5. Como um actor pode preservar isolamento e ainda sofrer race lógica após um await?
6. Como rastrear um problema da fonte ao símbolo no binário?
7. Quando um retry é seguro? Como testar recuperação offline?
8. Como distinguir lentidão de atualização SwiftUI de custo de renderização?
9. Como provar que uma otimização melhorou a experiência sem piorar outro recurso?
10. Como migrar uma arquitetura acoplada sem interromper entregas?
11. O que precisa mudar ao compartilhar código entre iOS, macOS e extensões?
12. Qual evidência justifica o custo de manter a ferramenta final?

## 6. GitHub: portfólio público e padrões

Namespace inicial confirmado: `marcusgrussner` (perfil pessoal). Uma organização dedicada poderá ser adotada futuramente, mediante nova decisão. A seguinte estrutura representa repositórios planejados; apenas `engineering-roadmap` foi criado nesta etapa.

```text
marcusgrussner/
  engineering-roadmap/
  engineering-journal/
  arm64-playground/
  darwin-experiments/
  swift-internals/
  memory-lab/
  concurrency-lab/
  compiler-explorer/
  mach-o-inspector/
  networking-lab/
  rendering-engine/
  performance-toolkit/
  architecture-lab/
  platform-lab/
  capstone-project/
```

O roadmap agrega links, objetivos, progresso e mapa de competências. O journal centraliza artigos curtos, hipóteses e resultados. Os repositórios de módulo serão publicados assim que o MVP de laboratório passar pelos critérios; não esperar até o final. Manter escopo pequeno, com issue/backlog para extensão. Não copiar código de trabalho, screenshots, dados de clientes, chaves ou certificados.

### Estrutura preferencial de cada projeto (adaptar ao tipo de alvo)

```text
README.md
LICENSE
CHANGELOG.md
Package.swift                 # quando aplicável
Sources/
Tests/
Benchmarks/                  # quando aplicável
Examples/
docs/
  architecture.md
  experiments/
  adr/
.github/
  workflows/
```

- README em inglês: problema, pergunta investigada, suporte de plataforma, setup, execução, testes, exemplo, resultados, limites e licença.
- ADRs: contexto, decisão, alternativas, consequências e condições para revisitar.
- Testes: Swift Testing para testes apropriados; XCTest/XCUITest onde necessário; fixtures próprias e determinísticas. Cobertura de invariantes importa mais que percentual arbitrário.
- CI: build/test em macOS compatível com SDK; verificações de lint/format quando adotadas; scripts com versões e comandos. Benchmarks em ambientes partilhados não devem falhar PR por ruído sem calibração; medidas de hardware em host/dispositivo controlado.
- Release: tags semânticas quando aplicável, changelog, instruções e limitações. Licença permissiva sugerida (MIT ou Apache-2.0 conforme objetivos e dependências); conferir compatibilidade e avisos de terceiros antes de publicar.
- Qualidade: nomes claros, escopo modular, invariantes, revisão e histórico coerente; evitar abstrações artificiais. Documentar decisões de API pública; não divulgar dados sensíveis.
- Observabilidade: logs sem segredos, métricas com unidades, contexto, versões e cenários.
- Building in Public: publicação mensal opcional no LinkedIn/X, em inglês ou português: problema → hipótese → experimento → resultado → limite → link.
- IA: apoio à explicação, formulação de hipóteses, revisão e análise de testes. Verificar afirmações com fontes e execução local; nunca publicar algo que não consiga defender. Não enviar código ou dados empresariais sem autorização.

### Template de Engineering Journal

```markdown
# Experiment title
- Date / module / environment:
- Question:
- Hypothesis:
- References and commit/version:
- Reproduction steps:
- Baseline and experimental conditions:
- Results (units, sample size, summary, variability):
- Interpretation:
- Threats to validity / limitations:
- Next experiment:
```

### Padrão de benchmark

Fixar entrada e seed quando possível, especificar hardware/OS/toolchain/flags, usar configuração Release se medindo produção, aquecer quando apropriado, repetir e reportar número de amostras, mediana e dispersão; use p95/p99 somente com amostra suficiente. Comparar variantes equivalentes com teste de correção; informar tempo de execução, alocações, memória, hitches ou outra métrica relevante com unidade. Evitar conclusões universais baseadas em uma única máquina, simulator ou execução. Upload de traces somente após verificar ausência de informações pessoais. A meta é detectar e explicar diferenças, não inventar metas percentuais.

## 7. Ambiente, segurança e atualização

- Usar a versão estável mais recente que seja suportada pelo Mac e SDK alvo no início de cada ciclo; registrar versões de Xcode, Swift, SDK, macOS, tipos de dispositivo/simulator, arquiteturas e commits. Atualizar de forma controlada para proteger reprodutibilidade; experimentos com funcionalidades beta ou flags devem estar separados e assinalados.
- Ferramentas: Xcode, Command Line Tools, SwiftPM, swiftc, clang, LLDB, Instruments, otool, nm, xcodebuild, Swift SIL e LLVM IR, GitHub Actions. Xcode Cloud como extensão opcional. DTrace apenas quando permitido pelo sistema e sem desativar proteções.
- Usar dispositivos próprios/licenciados, apps e binários de teste próprios; dispositivos físicos são especialmente úteis para frame timing, thermal state, energia e memória. Sem acesso, marcar medições como limitadas e não apresentar inferências de hardware como resultados.
- Respeitar sandbox, assinatura, privacidade, licenças, termos aplicáveis e políticas de trabalho. Leitura de fonte de Swift/XNU e exame de código gerado são permitidos dentro de seus termos; não depender de APIs privadas, não contornar proteções do sistema, não modificar kernel, não investigar sistemas de terceiros.
- Revisão trimestral: consultar releases estáveis e propostas Swift Evolution, WWDC, mudanças dos SDKs e ferramentas; separar propostas aceitas de implementadas e experimentar mudanças somente com disponibilidade verificada. Manter decisões curriculares no roadmap e datar atualizações.
- Recursos preferencialmente gratuitos. Livros pagos abaixo são complementos seletivos; não existe necessidade prévia de comprar cursos, pagar certificações ou publicar na App Store. Certificado formal é secundário.

## 8. Bibliografia comentada e referências

Referências verificadas em pesquisa em dezembro de 2026; links são entradas para materiais de estudo, e não afirmações de que toda API é suportada em todos os alvos. Algumas páginas dinâmicas do Apple Developer requerem JavaScript ou a versão Markdown disponibilizada pelo próprio site. Fixar versão/commit quando citar detalhes de implementação. Ler os capítulos e sessões selecionados, não os livros inteiros em quatro semanas.

| ID | Material | Uso e acesso |
|---|---|---|
| R01 | [Computer Systems: A Programmer's Perspective — Bryant & O'Hallaron, 3a ed.](https://www.pearson.com/en-us/subject-catalog/p/computer-systems-a-programmer-s-perspective/P200000003479/9780134123837) | Representação, machine code, otimização, memória e linking. Livro pago/opcional; usa x86-64, portanto adaptar exercícios para ARM64, não transferir instruções literalmente. |
| R02 | [Armv8-A Instruction Set Architecture — Arm](https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Armv8-A%20Instruction%20Set%20Architecture.pdf?revision=818c7869-3849-4e5d-bde2-710e69defb57) | Guia AArch64: registradores e instruções; ler seções relevantes e conferir ABI da plataforma, não somente regras gerais Arm. |
| R03 | [Operating Systems: Three Easy Pieces — Arpaci-Dusseau & Arpaci-Dusseau](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Livro online: processos, scheduling, virtualização, memória, concorrência, persistência. Priorizar capítulos vinculados aos labs. |
| R04 | [Advanced Programming in the UNIX Environment — Stevens & Rago, 3a ed.](https://www.pearson.com/en-us/subject-catalog/p/advanced-programming-in-the-unix-environment/P200000000628) | POSIX, arquivos, processos, threads, IPC, sinalização. Pago/opcional; conferir diferenças Darwin e versão de APIs. |
| R05 | [XNU source tree — Apple](https://github.com/apple-oss-distributions/xnu) | Explorar README, Mach/BSD, componentes de memória virtual e arquivos públicos. Código de uma revisão não é descrição de todos os sistemas nem acesso completo às partes proprietárias. |
| R06 | [The Swift Programming Language](https://docs.swift.org/latest/documentation/the-swift-programming-language/) | Consulta de tipos, protocolos, memória, concorrência e segurança; evitar refazer módulos introdutórios. |
| R07 | [Swift Evolution](https://www.swift.org/swift-evolution/) | Propostas por tema (actors, Sendable, ownership, noncopyable etc.); confirmar status e versão real. |
| R08 | [Swift source](https://github.com/swiftlang/swift), [runtime ABI](https://github.com/swiftlang/swift/blob/main/docs/Runtime.md) e [documentação SIL](https://github.com/swiftlang/swift/blob/main/docs/SIL/SIL.md) | Ler estruturas e contratos específicos; relacionar trechos a compilação observada. |
| R09 | [LLDB Tutorial](https://lldb.llvm.org/use/tutorial.html) | Breakpoints, stack, registradores, memória e símbolos; prática em binários próprios. |
| R10 | [LLVM Language Reference](https://llvm.org/docs/LangRef.html) | IR, SSA, instruções e conceitos de otimização; consultar seções, não leitura linear integral. |
| R11 | [Migrating to Swift 6](https://www.swift.org/migration/documentation/migrationguide/) e [Embracing Swift concurrency — WWDC25](https://developer.apple.com/videos/play/wwdc2025/268/) | Modelo de isolamento, migração gradual, diagnóstico de concorrência. |
| R12 | [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) | Segurança de hardware/sistema, proteção de dados, segurança de aplicativos e autorização. |
| R13 | [Mach-O loader.h — fonte XNU](https://github.com/apple-oss-distributions/xnu/blob/main/EXTERNAL_HEADERS/mach-o/loader.h) | Constantes e estruturas de formato para parser limitado; conferir limites com fixtures. |
| R14 | [Swift Packages](https://www.swift.org/packages/) e [Swift Package Manager source](https://github.com/swiftlang/swift-package-manager) | Package manifests, build graph, distribuição, modularização e tooling. |
| R15 | [Xcode Documentation](https://developer.apple.com/documentation/xcode) | Build, signing, depuração, SwiftPM, testes e documentação; acompanhar SDK instalado. |
| R16 | [URLSession](https://developer.apple.com/documentation/foundation/urlsession), [App Transport Security](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity) | Ciclo de requisições, cache, segurança padrão, tarefas e recuperação. |
| R17 | [Network framework](https://developer.apple.com/documentation/network) | Experimentos locais de transporte público e conectividade. |
| R18 | [Keychain Services](https://developer.apple.com/documentation/security/keychain-services) | Proteção de credenciais e configuração de acesso; usar somente dados de teste. |
| R19 | [Performance and metrics](https://developer.apple.com/documentation/xcode/performance-and-metrics) e [Improving app responsiveness](https://developer.apple.com/documentation/xcode/improving-app-responsiveness/) | Instruments, hangs, diagnósticos de recursos, estratégia de medição. |
| R20 | [Core Animation](https://developer.apple.com/documentation/quartzcore), [Metal](https://developer.apple.com/documentation/metal) | Camadas, transformações, composição, GPU e pipeline didático. |
| R21 | [Understanding and improving SwiftUI performance](https://developer.apple.com/documentation/xcode/understanding-and-improving-swiftui-performance) | Dependências, análise de atualização e profiling; não presume acesso à implementação fechada. |
| R22 | [Accessibility](https://developer.apple.com/documentation/accessibility) | Acessibilidade e validação das experiências de UI. |
| R23 | [Apple WWDC Swift video catalog](https://developer.apple.com/videos/swift/) | Sessões selecionadas: Explore Swift performance, Analyze heap memory, ARC in Swift: Basics and beyond, Swift concurrency: Behind the scenes, Run, Break, Inspect: Explore effective debugging in LLDB, Behind the Scenes of the Xcode Build Process, Optimize SwiftUI performance with Instruments. Usar como complemento, não curso completo. |
| R24 | [MetricKit](https://developer.apple.com/documentation/metrickit) e [Profile, fix, and verify: Improve app responsiveness with Instruments — WWDC26](https://developer.apple.com/videos/play/wwdc2026/268/) | Métricas, profiling e verificação; nem toda métrica será coletável em simulator ou em uma sessão curta. |
| R25 | [SwiftData](https://developer.apple.com/documentation/swiftdata) | Modelagem e persistência, estudar alternativas e migrações. |
| R26 | [GitHub Actions documentation](https://docs.github.com/en/actions) | Workflows de build, test e release; runners compatíveis, limites e configuração. |
| R27 | [Apple Developer Swift video catalog](https://developer.apple.com/videos/swift/) e [Swift Language documentation](https://docs.swift.org/latest/documentation/the-swift-programming-language/) | Design de APIs/protocolos, XCTest/Swift Testing, DocC, interoperabilidade; sessões como Meet Swift Testing, Design protocol interfaces in Swift, Create rich documentation with Swift-DocC. |
| R28 | [SQLite Documentation](https://www.sqlite.org/docs.html) | Transações, schema, migração e locking em experimentos locais; conferir compatibilidade da versão embarcada. |
| R29 | [Apple Developer video catalog](https://developer.apple.com/videos/) e [Using background tasks to update your app](https://developer.apple.com/documentation/uikit/using-background-tasks-to-update-your-app) | Capacidades, lifecycle, integração e background; escolher sessões e frameworks conforme alvo e SDK. |
| R30 | [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) | Especificação de métodos, semântica e idempotência; fundamento para decisões de transporte. |
| R31 | [MIT OpenCourseWare — 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) | Curso aberto; utilizar exercícios de estruturas de dados e análise de custo como revisão seletiva. |
| R32 | [End-to-End Arguments in System Design — Saltzer, Reed & Clark](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf) | Artigo clássico sobre responsabilidade de componentes distribuídos; usar na análise do cliente resiliente e da entrega observável. |

### Trilha de leitura prioritária

1. M01–02: OSTEP (gratuito) e Arm (gratuito); CS:APP/APUE como consulta paga opcional.
2. M03–06: Swift fonte/Evolution/docs, runtime/SIL, LLDB e LLVM; WWDC sobre ARC, performance, concorrência e build.
3. M07–09: Apple Platform Security, Network/URLSession, Core Animation/Metal, Instruments, SwiftUI e MetricKit.
4. M10–12: SwiftPM, SwiftData/SQLite, Xcode, Apple Accessibility e GitHub Actions; documentação do projeto final.

## 9. Registro das 29 decisões validadas

| # | Decisão consolidada |
|---|---|
| 1 | Priorizar profundidade compatível com Staff/Principal, independentemente do cargo. |
| 2 | Estudar C, Objective-C, ARM64, compiladores e sistemas no nível necessário. |
| 3 | iOS como foco; macOS como laboratório complementar. |
| 4 | Formação experimental, documentação, fontes e benchmarks em vez de cursos convencionais. |
| 5 | 12 meses, 7 h/semana, 364 h planejadas. |
| 6 | Aprendizagem dos fundamentos às aplicações complexas, 12 módulos. |
| 7 | 50% projetos/experimentos, 30% teoria, 10% fontes, 10% documentação (aproximado). |
| 8 | Pequenos projetos de engenharia, específicos por módulo. |
| 9 | Investigar fontes abertas, disassembly, debugging e instrumentação; sem dependência de API privada. |
| 10 | Domínio exige explicar, demonstrar, mensurar, diagnosticar e defender trade-offs. |
| 11 | Bibliografia e registros técnicos predominantemente em inglês. |
| 12 | Portfólio público em organização GitHub dedicada (nome sugerido). |
| 13 | Padrão profissional open source: README, docs, testes, benchmarks aplicáveis, CI, ADRs e licença. |
| 14 | Building in Public durante a jornada, com descobertas técnicas. |
| 15 | IA como mentora/revisora, entendimento e validação próprios. |
| 16 | Capstone open source, problema real útil a outros desenvolvedores. |
| 17 | Toolchain estável atual, recursos experimentais claramente isolados. |
| 18 | Priorizar fontes primárias; Swift Evolution, docs, WWDC, livros, artigos e cursos. |
| 19 | Rotina semanal de segunda a sábado, domingo descanso. |
| 20 | Diagnóstico e avaliação prática mensal em nível avançado. |
| 21 | Recursos predominantemente gratuitos; pagos somente quando diferenciais. |
| 22 | Escolher capstone após o nono módulo. |
| 23 | Fundamentos transferíveis: algoritmos, hardware, memória, concorrência, redes, segurança, compilação e experimentação. |
| 24 | Programa Apple Platform Engineering Academy com estrutura acadêmica independente. |
| 25 | 48 semanas de formação, 4 de contingência. |
| 26 | Mac como laboratório, ferramentas de baixo nível, dispositivo físico conforme disponibilidade. |
| 27 | Engineering Journal público. |
| 28 | Certificados secundários em relação à demonstração de competência. |
| 29 | Currículo evolutivo com revisões da plataforma e proposta de atualização contínua. |

## 10. Próximas ações

- [x] Criar `engineering-roadmap` no perfil pessoal aprovado.
- [ ] Criar `engineering-journal` quando iniciar os registros; avaliar organização dedicada futuramente.
- [ ] Criar template mínimo de README, ADR, journal, CI e benchmark.
- [ ] Registrar ambiente e diagnóstico inicial no primeiro dia.
- [ ] Dividir módulo M01 em issues semanais e iniciar primeiro laboratório de C/Swift/ARM64.
- [ ] A cada semana, registrar hipótese, fontes, execução e evidência; atualizar status no roadmap.
- [ ] Ao final do primeiro ciclo, avaliar carga real, ajustar escopo dos projetos e formalizar a rubrica.

**Decisões operacionais derivadas:** semanas de reserva 13/26/39/52, rubrica ponderada e alvo 80/100, repositórios adicionais architecture-lab e platform-lab, capstone como release v0.1, referências escolhidas por módulo. Esses detalhes completam o plano, mas podem ser ajustados sem reabrir as premissas. O cronograma organiza estudos e projetos; nenhum laboratório, teste, benchmark ou curso foi efetivamente executado ainda; apenas o repositório central foi iniciado.
