# Projeto Final – Arquitetura de Software (App de Delivery)

Documentação arquitetural completa (100% conceitual, sem código) para um **App de Delivery**, cobrindo análise de cenário, requisitos não-funcionais (RNFs) priorizados segundo a **ISO/IEC 25010**, **Diagrama de Componentes**, **Diagrama de Implantação**, roteiro de apresentação (*pitch*), rubrica de avaliação entre pares (*peer review*) e reflexão arquitetural.

## Organização do Repositório

* `README.md`: Visão consolidada da arquitetura, decisões, rubrica e reflexões.
* `docs/`: Documentação completa do projeto final em Markdown/PDF e rubrica de *peer review*.
* `diagramas/`: Imagens e PDFs em alta resolução dos **Diagramas de Componentes e Implantação**.
* `apresentacao/`: Slides da apresentação oral (*pitch* de 10 a 15 minutos) em PDF.

---

## Parte 1 – Análise do Cenário e Atributos de Qualidade (ISO/IEC 25010)

O sistema atende consumidores (busca de restaurantes, montagem de carrinho, pagamento e acompanhamento de entrega), restaurantes (gestão de cardápios e preparo) e entregadores (aceite de corridas e atualização de status), operando com picos de tráfego em horários de almoço e jantar, orçamento controlado e equipe reduzida.

| Prioridade | Atributo (ISO/IEC 25010) | RNF / Meta Mensurável | Justificativa de Priorização |
| :--- | :--- | :--- | :--- |
| **1º** | **Confiabilidade** (Disponibilidade e Tolerância a Falhas) | Disponibilidade $\ge 99,9\%$ nos horários de pico; falhas em módulos auxiliares não bloqueiam pedidos. | Indisponibilidade nos horários de pico derruba vendas e impacta clientes, restaurantes e entregadores. |
| **2º** | **Segurança** | Criptografia em trânsito e em repouso, autenticação forte e idempotência para evitar cobranças duplicadas. | Envolve dados pessoais, endereços e transações financeiras com alto impacto legal e financeiro. |
| **3º** | **Eficiência de Desempenho** | Consultas de catálogo e busca em até $200\text{ ms}$; atualização rápida de status de entrega. | Latência elevada durante a busca ou o *checkout* aumenta o abandono de pedidos. |
| **4º** | **Manutenibilidade** | Fronteiras de módulos claras e ambientes padronizados. | Equipe enxuta precisa evoluir funcionalidades e corrigir incidentes com baixo custo e risco. |

---

## Parte 2 – Documentação Arquitetural (Componentes e Implantação)

* **Diagrama de Componentes:** Representa os *Apps Cliente / Parceiro*, *API Gateway*, *Catálogo e Busca*, *Pedidos e Logística*, *Pagamentos*, *Notificações*, *Mensageria / Eventos*, *Cache em Memória* e *Banco de Dados Principal*.
* **Diagrama de Implantação:** Mapeia esses mesmos componentes na infraestrutura em nuvem (*Multi-AZ*): *CDN + WAF + Load Balancer*, *Cluster de Contêineres (Docker / Kubernetes)* executando o gateway e os serviços, *Serviço Gerenciado de Mensageria*, *Cluster de Cache Gerenciado* e *Banco Relacional (Primário + Réplica)*.
* **Justificativa da Escolha:** A combinação de borda protegida, balanceamento *Multi-AZ*, comunicação assíncrona por eventos e separação de leitura em cache/réplica atende aos picos de demanda e mantém o custo operacional compatível com uma equipe reduzida.

---

## Parte 3 – Apresentação (10–15 Min) e Peer Review

* **Pitch (10 a 15 minutos):** Estruturado para defender a arquitetura a clientes e *stakeholders*, cobrindo contexto, priorização ISO/IEC 25010, *Diagrama de Componentes*, *Diagrama de Implantação* e *trade-offs*.
* **Peer Review (Avaliação entre Pares):** Rubrica de 1 a 4 por critério com feedback técnico construtivo (pontos fortes e oportunidades de melhoria), simulando avaliação entre equipes.

---

## Parte 4 – Reflexão Final

* **Importância do Diagrama de Implantação para Infraestrutura / DevOps:** O Diagrama de Implantação traduz a visão lógica do software para recursos concretos (servidores, contêineres, redes/VPC, *load balancers*, bancos e camadas de segurança), permitindo planejar capacidade, alta disponibilidade, custos em nuvem e automação de *deploy*.
* **Por que o Peer Review é uma ferramenta poderosa de aprendizado:** Avaliar e receber análises de outros grupos desenvolve o senso crítico, revela pontos cegos e ajuda a reconhecer padrões adequados ou *anti-patterns* em diferentes contextos de negócio.
