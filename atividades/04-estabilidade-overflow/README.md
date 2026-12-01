# 4. Estabilidade numérica e overflow

Difusão de velocidade em um fluido e limite de estabilidade do esquema explícito.

## Conteúdo

- Critério de estabilidade: r = ν·Δt/Δy² ≤ 0,5.
- Com r = 0,8 há overflow no passo 121 (`float32`) e no passo 917 (`float64`): mais precisão adia a falha, mas não elimina a instabilidade.
- Refinamento da malha de 21 para 41 pontos.
- No caso estável, a simulação se aproxima da solução estacionária (erro máximo de cerca de 3×10⁻¹⁵ m/s em 5 s).

## Arquivo

- [estabilidade_overflow.ipynb](estabilidade_overflow.ipynb)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jferreira04-cloud/Calculo_num-rico_lobosco/blob/main/Atividade_2_C%C3%A1lculo_Num%C3%A9rico_Estabilidade__overflow.ipynb)

## Material da professora

[Aula 4](https://github.com/rjlobosco/unifesp/blob/main/Aula_4_Base_Numerica_Calculo_Numerico.ipynb)

[← Voltar ao início](../../README.md)
