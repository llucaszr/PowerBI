README - Desafio Estagiário de Dados Coco Bambu
Introdução

Este documento descreve o processo de desenvolvimento de um dashboard de Business Intelligence no Power BI para a rede de restaurantes Coco Bambu. O objetivo principal é acompanhar os resultados financeiros, comparando valores reais com o orçamento, e visualizar a variação entre anos.

1. Principais Decisões de Modelagem e Visuais

Modelagem de Dados: A estrutura de dados foi construída utilizando o modelo de esquema estrela. A tabela fato atua como a tabela central, conectando-se a três tabelas de dimensão: Lojas (para informações de lojas), Campos (para detalhes de itens) e Calendário (para dados temporais). Esta modelagem facilita a análise e o filtro dos dados, proporcionando desempenho e escalabilidade.

Decisões Visuais:

Métricas Principais: Foram utilizados visuais de Cartão no topo da página para destacar as principais métricas financeiras (Faturamento Real, Valor Orçamento, Variação %), garantindo que o usuário identifique os KPIs (Key Performance Indicators) rapidamente.

Comparação Temporal: Um Gráfico de Área (ou Gráfico de Linha, se você optou por essa alteração) foi empregado para visualizar a comparação de faturamento entre o ano atual e o ano anterior. Este visual permite identificar tendências e variações ao longo do tempo.

Filtros: Segmentadores de dados (Slicers) para Ano, Mês, Loja e Item foram posicionados na lateral esquerda para uma navegação e filtragem intuitiva dos dados.

Identidade Visual: O dashboard foi desenvolvido seguindo a identidade visual do Coco Bambu, utilizando sua paleta de cores (tons de marrom e bege) e incluindo o logotipo da marca no cabeçalho, proporcionando uma experiência visual coesa e profissional.

2. Medidas DAX Criadas

As seguintes medidas DAX (Data Analysis Expressions) foram desenvolvidas para possibilitar as análises apresentadas no dashboard:

Faturamento Real: Soma os valores da coluna valor da tabela fato.

Faturamento Real = SUM(fato[valor])

Valor Orçamento: Soma os valores da coluna valor_orcado da tabela fato.

Valor Orçamento = SUM(fato[valor_orcado])

Variação %: Calcula a variação percentual entre o faturamento real e o orçamento.

Variação % = DIVIDE([Faturamento Real] - [Valor Orçamento], [Valor Orçamento])

Faturamento Ano Anterior: Calcula o faturamento para o mesmo período do ano anterior, utilizando a coluna de data da tabela de calendário.

Faturamento Ano Anterior = CALCULATE([Faturamento Real], SAMEPERIODLASTYEAR('Calendário'[Date]))

3. Tratamento e Limpeza de Dados

Foi necessário realizar um tratamento na coluna mes_ano da tabela fato. Originalmente em formato de texto, esta coluna foi convertida para o tipo de dado "Data" no Power Query Editor. Essa transformação foi crucial para permitir o estabelecimento de uma relação adequada com a tabela Calendário e, consequentemente, habilitar as análises temporais, como a comparação ano a ano.

4. Análise dos Resultados

A partir da análise do dashboard, as seguintes conclusões e observações podem ser obtidas:

Pontos de Atenção: O dashboard aponta que o faturamento real está abaixo do orçamento. A "Variação %" negativa indica que as metas financeiras estabelecidas não foram atingidas no período analisado. Este é um ponto crucial que merece investigação aprofundada para identificar as causas e implementar ações corretivas.

Desempenho da Loja e Item (Opcional - se você adicionou esses visuais): [Se você adicionou gráficos de loja ou item, descreva aqui as principais observações. Por exemplo: "A Loja X apresentou o melhor desempenho, enquanto a Loja Y ficou abaixo da média. O item 'Restaurante' é o principal gerador de receita, mas a categoria 'Delivery' mostra crescimento significativo."]

Comparação Anual: A análise da evolução do faturamento em relação ao ano anterior permite identificar tendências. [Descreva se o faturamento está crescendo ou diminuindo em comparação com o ano anterior nos meses com dados, e se há alguma sazonalidade evidente.]

Suposições Adotadas: Dada a natureza fictícia dos dados fornecidos, notou-se que não havia informações para todos os meses do ano. A análise foi, portanto, focada nos meses com dados disponíveis no conjunto fornecido.