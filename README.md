# smip-calculadora

Calculadora de risco de mortalidade na unidade, desenvolvida na dissertação «Identificação e caracterização de padrões e tendências no acesso a uma Unidade de Cuidados Intensivos» (Mestrado em Informática Médica, Universidade do Porto). Autor: Tiago Pereira e Silva.

Página: https://tiagoesilva-up.github.io/smip-calculadora/

A página é estática e não tem servidor. Os coeficientes do modelo e a matriz de covariâncias estão embebidos em `index.html`; não há dados de doentes. Para usar sem rede, descarregar `index.html` e abrir num browser.

Modelo: regressão logística com idade, sexo, tipo de admissão, APACHE II e SOFA, ajustada a 1826 estadias (227 óbitos) de 2023 a 2025. Devolve a probabilidade estimada de óbito na unidade e o intervalo de confiança a 95 % da probabilidade média para o perfil introduzido.

O código que gera a página está em https://github.com/tiagoesilva-up/smip-analise (`R/10_risk_calculator.R`).

## Aviso

Ferramenta exploratória e demonstrativa: deriva de dados retrospetivos de um único centro e não foi validada externamente. Não se destina ao apoio à decisão clínica.
