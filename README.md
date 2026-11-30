# Resolução das Listas — 3ª Unidade (DCA-3701.0)

Notebook modular (`resolucao_listas_3a_unidade.ipynb`) em Python (`numpy` e `sympy`) com funções dedicadas a cada fórmula de controle em espaço de estados (tempo
contínuo e discreto).

## Módulos

| Módulo | Funções | Finalidade |
| :--- | :--- | :--- |
| **0. Utilitários** | `formatar_polinomio`, `formatar_polos`, `imprimir_matriz`, `validar_polos` | Formatação de saídas e verificação automática de polos |
| **1. Formas Canônicas** | `forma_canonica_controlavel`, `forma_canonica_observavel`, `verificar_funcao_transferencia` | Realização $G(s) \to (A, B, C)$ na FCC e
FCO e validação simbólica |
| **2. Estabilidade** | `polinomio_caracteristico`, `calcular_polos`, `verificar_estabilidade_continuo`, `verificar_estabilidade_discreto` | Cálculo de
$\det(\lambda I - A)$, polos e estabilidade ($\text{Re}(s_i)<0$ / $\|z_i\|<1$) |
| **3. Controlabilidade e Observabilidade** | `matriz_controlabilidade`, `verificar_controlabilidade`, `matriz_observabilidade`, `verificar_observabilidade` |
Construção de $U$/$W_c$ e $V$/$W_o$ com análise de posto e determinante |
| **4. Polinômio Desejado** | `polinomio_desejado`, `avaliar_polinomio_matricial` | Expansão de $\Delta(\lambda)$ e cálculo matricial $q(A)$ |
| **5. Ackermann** | `ackermann_realimentacao`, `ackermann_observador` | Cálculo dos ganhos de realimentação ($K$) e observador ($L$) |
| **6. Discretização ZOH** | `matriz_transicao_laplace`, `calcular_matriz_G`, `calcular_matriz_H`, `discretizar_sistema` | Conversão contínuo $\to$ discreto via
$e^{AT} = \mathcal{L}^{-1}\{(sI-A)^{-1}\}\big|_{t=T}$ e $(\int_0^T e^{At}dt)B$ |
| **7. Seguidores de Referência** | `sistema_aumentado_seguidor_continuo`, `projetar_seguidor_continuo`, `projetar_seguidor_continuo_tipo1`,
`sistema_aumentado_seguidor_discreto`, `matriz_transformacao_seguidor_discreto`, `projetar_seguidor_discreto` | Projeto de seguidores para entrada degrau em tempo
contínuo e discreto |
