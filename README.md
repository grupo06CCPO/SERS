# SERS
ChargeCore — Eficiência Computacional a Serviço da Mobilidade Elétrica

EV Challenge 2026 · FIAP + GoodWe · Sprint 1
Disciplina: Energias Renováveis e Sustentabilidade
Ana Julia Yumi - RM 569430 
Maria Fernanda - RM 569999
Julia Nunes - RM 569858
Rafael Rebello - RM 570642

Problema e Justificativa:
O Brasil projeta ultrapassar 1 milhão de veículos elétricos até 2030, o que exige uma infraestrutura de carregamento inteligente, escalável e eficiente. No entanto, existe um problema frequentemente ignorado: o software embarcado nos eletropostos também consome energia.
Todo eletroposto possui um processador responsável por autenticar usuários, controlar o fluxo de carga e registrar o consumo. A maioria desses sistemas utiliza linguagens de alto nível (como Python, Java ou C#), que compilam tarefas simples em dezenas de instruções extras desnecessárias.
Mais instruções → mais ciclos de processador → mais energia consumida.
Em uma rede com centenas de eletropostos operando 24 horas por dia, esse desperdício computacional representa um problema real de sustentabilidade — inclusive nos momentos em que nenhum veículo está sendo carregado. A justificativa do projeto é clara: eficiência energética não começa apenas no painel solar, começa no código

Proposta de Solução:
ChargeCore substitui a camada de autenticação dos eletropostos por código escrito em Assembly x86-64 — a linguagem de programação mais próxima do hardware existente.
Comparativo de Instruções
Abordagem -Instruções para Autenticação
Linguagens de alto nível (Python, Java…) - 80 a 120 instruções
ChargeCore-  (Assembly x86-64)15 a 20 instruções

A redução é de até 85% no número de instruções para realizar a mesma tarefa de autenticação.
A solução foi simulada e validada no ambiente OnlineGDB (Assembly x86-64), provando que a autenticação funciona corretamente com o mínimo de instruções possível.

Impactos Esperados:
1-) Ambiental
A energia solar gerada pelos inversores GoodWe é aproveitada com muito mais eficiência. Menos energia desperdiçada pelo processador significa que a mesma quantidade de energia renovável consegue carregar mais veículos elétricos.
Técnico
Sistemas com menor footprint computacional permitem o uso de hardware de menor consumo, reduzindo ainda mais a pegada energética da infraestrutura de carregamento.
2-) Econômico / Negócios
Eletropostos mais eficientes operam com menor custo operacional, tornando a mobilidade elétrica mais viável e acessível em larga escala.

Próximos Passos:
Controle completo de sessão de carregamento
Registro e auditoria de consumo energético
Integração com o ecossistema GoodWe
Testes em hardware embarcado real

Tecnologias Utilizadas
Tecnologia-Função no Projeto
Assembly x86-64Linguagem principal — autenticação de baixo nível
OnlineGDBAmbiente de simulação e validação do código
Inversores GoodWeFonte de energia solar integrada à solução

 Fundamentos de Energias Renováveis e Sustentabilidade

1. Eficiência energética como princípio de sustentabilidade: A disciplina de Energias Renováveis e Sustentabilidade ensina que tão importante quanto gerar energia limpa é consumi-la com responsabilidade.
 O ChargeCore aplica esse princípio diretamente no software: ao reduzir o número de instruções do processador, reduzimos o consumo elétrico da camada de controle dos eletropostos — tornando o sistema energeticamente mais justo e sustentável.

2. Maximização do aproveitamento de energia renovável : A energia fotovoltaica gerada pelos inversores GoodWe é um recurso finito e intermitente.
 Cada watt economizado no processamento interno é um watt disponível a mais para a carga dos veículos. O ChargeCore garante que a energia solar seja direcionada ao seu propósito principal — a mobilidade elétrica — em vez de ser dissipada em ciclos computacionais desnecessários.
