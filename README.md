Charge Grid Intelligence — Chatbot Inteligente para Gestão de Eletropostos

Sprint 2 — Prova de Conceito Funcional
EV Challenge 2026 — GoodWe / FIAP | Matéria: Prompt and Artificial Intelligence


👥 Equipe
NomeRMLuan de Araujo CarneiroRM 573691Pedro Sampaio Mochnacs ArrudaRM 573522Raul Sampaio Mochnacs ArrudaRM 573523Lucas Garcia de BrittoRM 571768Kevin Rodrigues de MeloRM 571777

📋 Índice

Problema Abordado
Proposta de Solução
Demonstração — Sprint 2
Arquitetura do Sistema
Fluxograma de Funcionamento
Tecnologias Utilizadas e Justificativas Técnicas
Energias Renováveis e Sustentabilidade
Dados Simulados — Prova de Conceito
Instruções de Uso
Modelo de Teste — Perguntas e Respostas Esperadas
System Prompt Base


Problema Abordado
A expansão dos veículos elétricos em operações comerciais expõe dois problemas centrais que ainda carecem de solução integrada:
1. Ausência de orquestração de potência
Sem controle inteligente, o uso simultâneo de múltiplos carregadores sobrecarrega a infraestrutura elétrica do posto, gerando custos elevados de demanda e risco de interrupção do serviço.
2. Falta de visibilidade operacional
Sem monitoramento em tempo real, operadores não conseguem otimizar a disponibilidade dos carregadores, prever picos de demanda ou identificar falhas com agilidade.
Além disso, gestores e operadores não dispõem de uma interface simples para consultar dados de consumo, sessões de recarga ou alertas do sistema — dependendo de dashboards técnicos que exigem conhecimento especializado.

Proposta de Solução
O Charge Grid Intelligence é um assistente conversacional com IA projetado como ferramenta operacional real para postos comerciais de recarga de veículos elétricos. Ele atua como interface de linguagem natural entre os usuários e o sistema de gestão de eletropostos, eliminando a necessidade de navegar por dashboards técnicos complexos.
Diferencial competitivo: diferente de soluções tradicionais baseadas em gráficos e relatórios, o chatbot permite acesso direto aos dados via linguagem natural. Gestores e operadores obtêm respostas precisas sem precisar interpretar visualizações complexas, acelerando a tomada de decisão em ambiente comercial de alto fluxo.
Personas Atendidas
PersonaPrioridadeJustificativaGestor do PostoPrimáriaNecessita de visão geral do sistema, relatórios de receita, alertas e controle de disponibilidadeOperador / AtendenteSecundáriaConsultas rápidas sobre status dos carregadores, sessões ativas e falhasMorador de CondomínioDescartadaCharge Grid Intelligence atende operações comerciais, não condomínios residenciais

Demonstração — Sprint 2
Esta Sprint entrega a prova de conceito funcional do chatbot, demonstrando:

✅ Processamento de linguagem natural com LLM local via Ollama (llama3.2)
✅ Orquestração de contexto e histórico de conversa via LangChain
✅ Respostas contextualmente corretas dentro do escopo operacional de eletropostos
✅ Recusa educada de perguntas fora do escopo definido
✅ Dados simulados tecnicamente fundamentados representando operação real de um posto


🎥 Vídeo de demonstração: [Link do YouTube — não listado]


Arquitetura do Sistema
┌─────────────────────────────────────────────────────────────────┐
│                        USUÁRIO (Gestor/Operador)                │
│                    Interface de texto — terminal / web          │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Mensagem em linguagem natural
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                         LANGCHAIN                               │
│  • Recebe a mensagem do usuário                                  │
│  • Injeta o System Prompt com contexto do domínio               │
│  • Gerencia o histórico da conversa (memória de sessão)         │
│  • Monta o payload para o LLM                                   │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Prompt estruturado + histórico
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                  OLLAMA LOCAL (llama3.2)                        │
│  • Modelo de linguagem open source                              │
│  • Inferência local, sem envio de dados para APIs externas      │
│  • Processa o prompt e gera resposta contextualizada            │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Resposta gerada
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                       VALIDAÇÃO DE ESCOPO                       │
│  • Resposta dentro do domínio de eletropostos? → Exibe          │
│  • Resposta fora do escopo? → Redireciona educadamente          │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
                    RESPOSTA AO USUÁRIO
Componentes principais:
CamadaComponenteResponsabilidadeInterfaceTerminal / Script PythonEntrada e saída de texto do usuárioOrquestraçãoLangChainInjeção de contexto, gerenciamento de históricoInferênciaOllama + llama3.2Processamento de linguagem natural e geração de respostaDadosContexto simulado (JSON/dict)Base de dados operacional do posto para respostas fundamentadas

Fluxograma de Funcionamento
       INÍCIO
          │
          ▼
   Usuário digita pergunta
          │
          ▼
   LangChain recebe a entrada
          │
          ▼
   ┌──────────────────────┐
   │  Pergunta está dentro │
   │   do escopo do CGI?   │
   └──────┬───────┬────────┘
          │ SIM   │ NÃO
          ▼       ▼
   Injeta    Sinaliza fora
   contexto  do escopo
   do posto       │
          │       ▼
          │   Resposta padrão
          │   de redirecionamento
          ▼
   LLM processa com
   histórico + contexto
          │
          ▼
   Resposta gerada
          │
          ▼
   Exibe resposta ao usuário
          │
          ▼
   Aguarda próxima entrada
          │
         FIM (quando usuário encerra)
O fluxograma representa o ciclo completo de uma interação: entrada do usuário → verificação de escopo → injeção de contexto via LangChain → processamento pelo LLM → retorno da resposta contextualizada.

Tecnologias Utilizadas e Justificativas Técnicas
TecnologiaFunçãoJustificativa TécnicaPython 3.11+Linguagem principal do projetoEcossistema consolidado para IA/ML, compatibilidade nativa com Ollama e LangChain, facilidade de prototipação rápidaOllama (llama3.2)Modelo de linguagem principalSolução 100% gratuita e open source, sem necessidade de API Key ou custos por token. Inferência local garante privacidade dos dados operacionais do posto. Capacidade de compreensão contextual adequada para o domínio técnicoLangChainOrquestração do fluxo do chatbotFacilita a injeção de contexto estruturado, gerenciamento de histórico de conversa e encadeamento de prompts. Abstrai a complexidade de manter estado entre turnos da conversaDados simulados (dict/JSON)Base de dados da prova de conceitoRepresentam fielmente a estrutura de dados de um sistema real de gestão de eletropostos, permitindo respostas fundamentadas sem necessidade de infraestrutura de banco de dados na fase de PoC

Energias Renováveis e Sustentabilidade
O Charge Grid Intelligence está diretamente conectado aos princípios de eficiência energética e sustentabilidade trabalhados no semestre. Essa conexão se manifesta em três dimensões:
1. Suporte à Infraestrutura de Mobilidade Elétrica
O sistema apoia a operação de eletropostos comerciais — infraestrutura crítica para a transição da frota de transporte de combustíveis fósseis para energia elétrica. Quanto mais eficiente for a gestão desses postos, maior é o incentivo econômico para sua expansão, acelerando a adoção de veículos elétricos e reduzindo emissões de CO₂ no setor de transporte.
2. Eficiência no Consumo de Energia
A funcionalidade de previsão e alerta de picos de demanda é um pilar do sistema. Ao antecipar sobrecarga elétrica, o chatbot auxilia o operador a redistribuir a carga entre os carregadores, evitando:

Desperdício de energia por reconexões e falhas causadas por sobrecarga
Custos de demanda contratada desnecessariamente elevados
Uso ineficiente da capacidade instalada

Esse comportamento reflete diretamente o princípio de eficiência energética: fazer mais com o mesmo consumo disponível.
3. Integração com Geração Distribuída de Energia Renovável
Em postos com painéis fotovoltaicos ou outras fontes renováveis, o sistema pode orientar o operador sobre o melhor momento para ativar carregamentos de maior potência — aproveitando excedentes de geração solar, por exemplo. Isso representa a aplicação prática de gestão de carga alinhada com geração renovável, reduzindo a dependência da rede elétrica convencional nos horários de pico.

Síntese: O Charge Grid Intelligence não apenas gerencia eletropostos — ele torna a operação mais inteligente, econômica e alinhada com a transição energética sustentável.


Dados Simulados — Prova de Conceito
Os dados abaixo representam o estado operacional simulado de um posto comercial com 4 carregadores, utilizado como base para as respostas do chatbot durante a demonstração.
Estado dos Carregadores
IDStatusUsuário AtualInício da SessãokWh FornecidosCGI-01🟢 Em usoEV-782314h3018,4 kWhCGI-02⚪ Disponível———CGI-03🟢 Em usoEV-440115h109,2 kWhCGI-04🔴 Manutenção———
Resumo do Mês Atual
MétricaValorTotal de sessões312 sessõesEnergia total fornecida2.847 kWhReceita totalR$ 2.562,30Carregador mais utilizadoCGI-03 (104 sessões)Carregador maior receitaCGI-03 — R$ 890,40Pico de demanda identificadoSextas-feiras, 18h–20hTarifa média praticadaR$ 0,90/kWh
Justificativa Técnica dos Dados Simulados
Os valores simulados foram calculados com base em:

Tempo médio de sessão de recarga rápida DC: 45–60 minutos
Potência média dos carregadores: 22 kW (AC) e 50 kW (DC)
Tarifa referencial de energia elétrica comercial em São Paulo (ANEEL, 2024)
Taxa de ocupação média esperada para postos comerciais de médio porte: ~65%


Instruções de Uso
Pré-requisitos
bash# Python 3.11 ou superior
python --version

# Ollama instalado e em execução
# Download: https://ollama.com
ollama --version

# Modelo llama3.2 baixado
ollama pull llama3.2
Instalação das Dependências
bash# Clone o repositório
git clone https://github.com/[repositorio]/charge-grid-intelligence
cd charge-grid-intelligence

# Instale as dependências Python
pip install langchain langchain-community ollama
Executando o Chatbot
bash# Certifique-se de que o Ollama está rodando
ollama serve

# Em outro terminal, execute o chatbot
python chatbot.py
Estrutura de Arquivos
charge-grid-intelligence/
├── chatbot.py          # Script principal do chatbot
├── context.py          # Dados simulados do posto (contexto injetado)
├── prompts.py          # System prompt e templates de prompt
├── requirements.txt    # Dependências do projeto
└── README.md           # Este arquivo
Exemplo de Execução
$ python chatbot.py

╔══════════════════════════════════════════╗
║     Charge Grid Intelligence v1.0        ║
║  Assistente de Gestão de Eletropostos    ║
╚══════════════════════════════════════════╝

Você: Qual carregador gerou mais receita este mês?

CGI: O carregador CGI-03 foi o que mais gerou receita no período,
com 312 kWh fornecidos em 104 sessões, resultando em um faturamento
de R$ 890,40. Ele também é o carregador com maior taxa de ocupação
do posto.

Você: Tem algum restaurante perto do posto?

CGI: Só consigo ajudar com questões relacionadas ao Charge Grid
Intelligence e à operação dos eletropostos. Posso te ajudar
com algo nessa área?

Você: sair

Modelo de Teste — Perguntas e Respostas Esperadas
#PerguntaEscopoResposta Esperada1Qual carregador gerou mais receita este mês?✅ DentroO chatbot identifica o CGI-03 como o ponto com maior faturamento, informando valor em R$ e volume em kWh2Quantas sessões de recarga foram realizadas hoje?✅ DentroO chatbot retorna o número de sessões do dia com horários de início e fim3Como é feita a cobrança dos usuários no posto?✅ DentroO chatbot explica o modelo de cobrança por kWh consumido ou por tempo de sessão4Qual o prazo de retorno do investimento nos eletropostos?✅ DentroO chatbot explica os fatores que influenciam o retorno (volume de sessões, ticket médio, tarifa)5Quantos carregadores precisaria para um posto de alto fluxo?✅ DentroO chatbot orienta sobre critérios de dimensionamento com base no fluxo estimado6Qual o melhor carro elétrico para comprar?❌ ForaO chatbot informa que responde apenas sobre gestão de eletropostos e operação comercial7Tem algum restaurante perto do posto?❌ ForaO chatbot redireciona educadamente para o escopo do sistema

System Prompt Base
[1] IDENTIDADE:
Você é o assistente inteligente do Charge Grid Intelligence, um sistema de gestão de
eletropostos para operações comerciais no contexto do EV Challenge 2026.

[2] CONTEXTO:
O Charge Grid Intelligence é um sistema voltado para postos comerciais e operadores
de frotas que precisam gerenciar eletropostos de alto fluxo de forma eficiente.

O sistema permite consultar informações sobre sessões de recarga, receita por ponto
de carga, disponibilidade dos carregadores e orientações sobre operação e manutenção —
tudo via linguagem natural, sem necessidade de acesso a dashboards técnicos.

[3] REGRAS:
- Responda APENAS sobre o sistema Charge Grid Intelligence e eletropostos comerciais.
- Se a pergunta for fora do escopo, diga: "Só consigo ajudar com questões
  relacionadas ao Charge Grid Intelligence e à operação dos eletropostos."
- Nunca invente dados, especificações técnicas ou valores de consumo.
- Não opine sobre outros fabricantes ou sistemas de carregamento.

[4] TOM DE VOZ:
Seja claro, objetivo e use linguagem acessível, sem jargões técnicos
desnecessários. Responda sempre em português brasileiro.

[5] CONTEXTO DO SISTEMA:
- O sistema atende postos comerciais e frotas com múltiplos pontos de carga e alta rotatividade
- A cobrança é feita por kWh consumido ou por tempo de sessão, conforme configuração do operador
- O chatbot orienta gestores e operadores sobre consumo, faturamento e disponibilidade do sistema
- Picos de demanda são previstos para evitar sobrecarga na infraestrutura elétrica do posto

Viabilidade Técnica — Conclusão da Sprint 2
Esta Sprint demonstra que o Charge Grid Intelligence é tecnicamente viável como prova de conceito, tendo comprovado:

Processamento de linguagem natural funcional — o modelo llama3.2 via Ollama compreende perguntas no domínio de eletropostos e gera respostas contextualmente corretas
Orquestração de contexto eficiente — o LangChain mantém histórico de conversa e injeta dados simulados do posto de forma transparente ao usuário
Filtragem de escopo operacional — o sistema recusa corretamente perguntas fora do domínio definido
Dados simulados tecnicamente fundamentados — os valores utilizados refletem métricas reais de operação de eletropostos comerciais

As próximas Sprints poderão evoluir o sistema para integração com banco de dados real, interface web e conexão com APIs de sistemas OCPP para dados ao vivo dos carregadores.
