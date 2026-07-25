IVST — Índice de Vulnerabilidade Sísmica do Território
IVST Oliva&Oliveira é uma aplicação web para avaliação da vulnerabilidade sísmica de territórios em Portugal. Permite analisar, classificar e exportar o risco sísmico ao nível do distrito, concelho ou freguesia, com base num modelo multidimensional que integra 7 dimensões e cerca de 40 indicadores.
Funcionalidades
·	Seleção de território — escolha entre distrito, concelho ou freguesia (base de dados geográfica completa de Portugal continental, Açores e Madeira)
·	7 Dimensões de análise:
o	Perigosidade Sísmica
o	Exposição
o	Vulnerabilidade Física
o	Vulnerabilidade Social
o	Vulnerabilidade Funcional
o	Capacidade de Resposta
o	Variáveis Ambientais
·	Classificação automática de risco — cada indicador é convertido para uma escala de 1 (Muito Baixa) a 5 (Muito Alta)
·	Classificação manual — possibilidade de sobrepor o valor automático
·	Score IVST global — cálculo do índice composto de vulnerabilidade sísmica
·	Cruzamento IVS × IVST — importação de scores do IVS (Índice de Vulnerabilidade Sísmica) para cálculo de um índice composto
·	Relatório detalhado — visão geral com scores por dimensão, classificação final e matriz de risco 5×5, com suporte para impressão/PDF
·	Exportação Excel — ficheiro .xlsx com 4 folhas: Território, Indicadores, Score IVST e Cruzamento
·	Guardar/Carregar sessão — exportação e importação do estado da sessão em JSON
·	Auto-guardar — preservação automática no localStorage a cada 5 segundos
·	Modo escuro/claro — alternância entre temas com preferência persistida
·	Importação de ficheiro IVS — suporte para múltiplos formatos de exportação do IVS
Tecnologias
·	HTML5 + CSS3 (variáveis CSS, design responsivo, modo escuro/claro)
·	JavaScript (vanilla, sem dependências de frameworks)
·	SheetJS (xlsx) — exportação para Excel
·	Google Fonts (Syne, IBM Plex Mono, Inter)
·	Armazenamento local (localStorage)
Como usar
1.	Abre o ficheiro IVST.html num browser moderno.
2.	No separador Território, seleciona o nível (distrito/concelho/freguesia) e o território a analisar.
3.	No separador Indicadores, preenche os valores para cada indicador (ou usa os valores nacionais pré-definidos).
4.	No separador Score, consulta o índice global e os scores por dimensão.
5.	No separador Cruzamento, importa um ficheiro IVS para obter o índice composto.
6.	Exporta os resultados para Excel ou gera o relatório para impressão/PDF.
Estrutura
IVST.html          — aplicação completa (single-page)
README.md          — este documento

Referências
O modelo IVST baseia-se em metodologias híbridas de avaliação de risco, inspirado em:
·	Cutter (Índice de Vulnerabilidade Social)
·	Tierney (Vulnerabilidade e Capacidade de Resposta)
·	UNDRR — Quadro de Sendai para Redução do Risco de Desastres
·	OCDE — Indicadores de Risco e Resiliência
Licença
ISC
