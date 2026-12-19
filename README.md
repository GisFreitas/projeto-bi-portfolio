# Projeto BI · Portfólio técnico

Projeto de Business Intelligence para RH e Departamento Pessoal, em desenvolvimento. O foco é transformar dados de folha de pagamento em indicadores que possam ser conferidos por competência, empresa e filial, sem amarrar o painel a um único ERP.

## Visão Geral · demonstração

![Visão Geral de RH e Departamento Pessoal com indicadores, gráficos e alertas fictícios](Visao-Geral-RH-DP-Demo.png)

*Recriação visual com dados inteiramente fictícios. Nenhum nome de empresa, dado de folha ou identificador real é exibido.*

## Escopo gerencial e trabalhista

O Projeto BI foi pensado para apoiar a gestão de pessoas e o acompanhamento de obrigações trabalhistas. A proposta é sinalizar possíveis pendências e distinguir falta de dados de indícios de irregularidade, sem substituir a conferência do Departamento Pessoal. O acompanhamento de obrigações é uma frente em desenvolvimento; a demonstração não comprova conformidade legal nem cobertura de todas as obrigações.

## Arquitetura de dados

A primeira integração usa o ERP Domínio. O fluxo usa Python e SQL para extrair e transformar os dados, PostgreSQL para armazenar e modelar e Power BI para análise. O Power BI consome o modelo dimensional, não as tabelas originais do ERP.

![Arquitetura do Projeto BI: ERP de folha, três camadas no PostgreSQL e consumo no Power BI](Arquitetura-Projeto-BI.svg)

| Camada | Responsabilidade |
| --- | --- |
| **1. Dados brutos** | Preservar os registros de origem para rastrear a carga e permitir conferências posteriores. |
| **2. Integração por origem** | Interpretar códigos, formatos e regras específicos do ERP e traduzi-los para uma estrutura comum. |
| **3. Data warehouse dimensional** | Organizar fatos de folha e dimensões como competência e organização, com nomes e chaves independentes do fornecedor. |

**Por que separar?** Se uma regra do ERP mudar, o ajuste fica no adaptador daquela origem. A meta para um segundo ERP é alimentar o mesmo modelo sem reescrever as medidas do Power BI, desde que a nova origem forneça os dados necessários. A integração com um segundo ERP ainda precisa ser validada.

## Primeira integração: ERP Domínio

O Domínio é a primeira fonte de folha integrada ao Projeto BI. A extração usa **Python via ODBC**, e os dados passam por três etapas no **PostgreSQL**:

1. **Dados brutos:** os registros extraídos ficam preservados para rastreabilidade, conferência e reprocessamento.
2. **Adaptação ao modelo comum:** a integração traduz os códigos, formatos e particularidades do Domínio. As regras específicas do fornecedor ficam nesta camada.
3. **Modelo dimensional canônico:** fatos de folha e dimensões, como organização e competência, são disponibilizados em uma estrutura comum, consumida pelo Power BI.

A decisão central é fazer **o Domínio se adaptar ao modelo do produto, e não o contrário**. A proposta para um segundo ERP é escrever um novo adaptador e manter o modelo analítico e as medidas existentes, desde que a nova origem disponibilize os dados necessários. Essa segunda integração ainda não foi validada.

## Exemplo de conferência da folha

Cenário ilustrativo de décimo terceiro, com empresas, competências e valores inteiramente fictícios. A diferença é calculada como **total no painel − total na origem**.

| Competência | Unidade fictícia | Total na origem | Total no painel | Diferença |
| --- | --- | ---: | ---: | ---: |
| 11/2026 | Filial A | R$ 12.400,00 | R$ 12.400,00 | R$ 0,00 |
| 12/2026 | Filial A | R$ 18.750,00 | R$ 18.500,00 | −R$ 250,00 |

Na segunda linha, o total não foi conciliado. O caminho de investigação é localizar os lançamentos da competência no dado bruto, conferir a classificação no adaptador e verificar se o painel aplicou os mesmos filtros da origem. Esse exemplo demonstra o método, não um resultado de produção.

## O que está neste repositório

Este é um portfólio técnico, não o repositório de implementação. Aqui ficam a documentação e exemplos fictícios. Código proprietário, dados de folha reais, credenciais e detalhes do ambiente privado não fazem parte deste repositório.
