# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 28 de Fevereiro de 2026 
Empresa: Abstergo Industries (Divisão Farmacêutica B2B) 
Responsável: Rafael Medeiros

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Rafael Medeiros. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:

-   **Nome da ferramenta:** Amazon EC2 (Elastic Compute Cloud) com Auto Scaling
    
-   **Foco da ferramenta:** Processamento computacional sob demanda e escalabilidade elástica.
    
-   **Descrição de caso de uso:** A empresa hospedará o sistema do portal de vendas B2B na AWS. Em vez de comprar servidores físicos caros que ficam ociosos fora do horário comercial, o Auto Scaling ajusta a quantidade de instâncias EC2 ativas de acordo com os acessos das farmácias compradoras. Isso diminui os custos imediatamente, pois a empresa paga apenas pelo poder de computação utilizado, eliminando gastos com manutenção de hardware on-premise.
    

Etapa 2:

-   **Nome da ferramenta:** Amazon S3 (Simple Storage Service) com Intelligent-Tiering
    
-   **Foco da ferramenta:** Armazenamento de dados, documentos e backups de baixo custo.
    
-   **Descrição de caso de uso:** Como uma distribuidora farmacêutica, é necessário armazenar milhares de notas fiscais, contratos, registros de clientes e dados regulatórios de forma segura. O S3 permite armazenar um volume massivo de dados. O uso da classe de armazenamento "Intelligent-Tiering" move automaticamente arquivos antigos e pouco acessados para categorias de armazenamento mais baratas, reduzindo drasticamente os custos de retenção de dados a longo prazo sem esforço manual.
    

Etapa 3:

-   **Nome da ferramenta:** AWS Cost Explorer & AWS Budgets
    
-   **Foco da ferramenta:** Gestão financeira, monitoramento de gastos e prevenção de custos excessivos.
    
-   **Descrição de caso de uso:** Para atender diretamente à exigência do Gestor Financeiro, essas ferramentas permitem visualizar exatamente onde o dinheiro está sendo gasto na nuvem e criar alertas personalizados. Se o custo mensal projetado de um serviço ultrapassar um limite orçamentário estipulado, o gestor recebe um aviso imediato via e-mail. O principal ganho é a total previsibilidade e transparência financeira, evitando surpresas na fatura.
    

## Conclusão

A implementação de ferramentas na empresa Abstergo Industries tem como esperado a modernização da infraestrutura e a garantia de alta disponibilidade para o novo portal de vendas. Isso aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.
