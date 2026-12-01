# Cálculo Numérico

Repositório com as atividades da disciplina de **Cálculo Numérico**, desenvolvidas em Python (Jupyter/Google Colab). Cada notebook pode ser aberto no Colab pelo botão no topo do próprio arquivo.
Acessando os collabs será possível visualizar saídas de código bem visuais com gifs e gráficos. Todas as resoluções tem esse teor visual.

**Bibliotecas usadas:** NumPy, Matplotlib, Pandas, SciPy e ImageIO (para os GIFs).

---

## Índice das atividades

| # | Arquivo | Tema |
|---|---------|------|
| 1 | `ATV1_CN.ipynb` | Erros numéricos, arredondamento/truncamento e vazão (Hagen–Poiseuille) |
| 2 | `Atv2_CN.ipynb` | Estabilidade de um método explícito (difusão de velocidade) |
| 3 | `Atividade_3_Calculo_Numerico.ipynb` | Zeros de funções: bisseção, Newton e secante |
| 4 | `Atividade_Explanatoria_Interpolacao_Polinomial.ipynb` | Interpolação polinomial (atividade guiada) |
| 5 | `Tarefa_Interpolacao_Erros_resposta.ipynb` | Comparação de erros em métodos de interpolação |
| 6 | `gauss_seidel_questoes_5_a_7.ipynb` | Método de Gauss–Seidel para sistemas lineares |

Também fazem parte do repositório o `manual breve python.pdf` e o arquivo `MINHA LITERATURA MATEMÁTICA` (veja a seção "Outros arquivos").

---

## 1. `ATV1_CN.ipynb` — Erros numéricos e vazão em tubos

Atividade em dupla, dividida em partes (A a E), sobre como a representação finita de números afeta cálculos.

- **Parte A — Truncamento e arredondamento:** aproximações de três valores (`3.14159265`, `98.76543` e `0.00498765`) com 0 a 4 casas decimais, cálculo dos erros absoluto, relativo e percentual, tabela de resultados e gráficos. Conclui que arredondar gera erro menor ou igual ao truncamento. Há também uma comparação de um desvio constante de +1,0 em valores de escalas diferentes (100, 10 e 0,1), mostrando que o mesmo erro absoluto pesa muito mais em números pequenos.
- **Parte B — Medidas de pressão arterial:** quatro séries de dados (originais, arredondadas e truncadas para inteiro), com média, mínimo, máximo, amplitude e desvio-padrão, erros das médias, gráficos e histogramas. Discute se a representação inteira preserva a média e a variabilidade da amostra, sem interpretação médica.
- **Parte C — Vazão em tubo de pequeno diâmetro:** cálculo da vazão pela equação de Hagen–Poiseuille (raio 0,80 mm, comprimento 0,20 m, viscosidade 3,5·10⁻³ Pa·s, ΔP = 1200 Pa), com análise de arredondamento e truncamento de cada variável. Estuda a sensibilidade da vazão ao raio (0,70 a 0,90 mm) e explica por que o erro no raio é amplificado: ele aparece elevado à quarta potência.
- **Parte D — Escoamento em um nanocateter:** raio de 50 nm e comprimento de 10 µm. Analisa o erro geométrico, compara com a aproximação linear, compara `float32` e `float64` e investiga perda de significância (cancelamento) para variações relativas de raio muito pequenas. Fecha com uma explicação física: a redução de escala aumenta a razão superfície/volume, e precisão numérica não é o mesmo que validade do modelo.
- **Parte E — Síntese visual:** quadro único de resultados e GIF demonstrativo do nanocateter.

---

## 2. `Atv2_CN.ipynb` — Estabilidade de um método explícito

Simulação numérica da difusão de velocidade entre placas (domínio H = 0,01 m, viscosidade cinemática ν = 10⁻⁴ m²/s) com um método explícito de diferenças finitas.

- **Condição de estabilidade:** com r = νΔt/Δy², o método é estável para r ≤ 1/2. Para 21 pontos, Δy = 0,0005 m e Δt máximo = 0,00125 s.
- **Casos A e B:** Δt = 0,001 s (r = 0,4, estável) e Δt = 0,002 s (r = 0,8, instável), cada um em `float32` e `float64`, com tabela de detecção de overflow. Os casos instáveis estouram: na iteração 121 em `float32` e na 917 em `float64`. Conclusão: maior precisão adia o overflow, mas **não corrige a instabilidade**.
- **Refinamento da malha:** passando de 21 para 41 pontos, Δy cai pela metade e o limite de Δt cai a um quarto.
- **Verificação do perfil:** compara o resultado simulado com a solução estacionária u(y) = U(1 − y/H) e calcula o erro máximo.

---

## 3. `Atividade_3_Calculo_Numerico.ipynb` — Zeros de funções

Implementação e comparação de três métodos para encontrar raízes, com tolerância 10⁻⁶ e máximo de 100 iterações:

- **Bisseção** (redução sucessiva do intervalo),
- **Newton** (usa a derivada),
- **Secante** (usa duas aproximações anteriores).

Funções analisadas: `x² − 2`, `x³ − x − 2`, `e⁻ˣ − x` e `x³ − 2x + 2`. O notebook gera uma tabela de resultados (raiz, iterações, resíduo e estado), gráficos das funções e **animações em GIF** da bisseção (f1), de Newton (f2) e da secante (f3). Os métodos tratam casos de falha, como intervalo inválido ou derivada próxima de zero.

---

## 4. `Atividade_Explanatoria_Interpolacao_Polinomial.ipynb` — Interpolação polinomial

Atividade guiada, com respostas do grupo ao longo do texto:

- diferença entre interpolar e extrapolar;
- construção do polinômio interpolador com `numpy.polynomial.Polynomial.fit` (exemplo com quatro pontos que resulta em (x − 1)²) e conferência nos nós;
- comparação com GeoGebra e WolframAlpha;
- segundo conjunto de dados (medições) e estimativa em x = 1,5;
- experimento alterando uma medição, mostrando que a curva muda em todo o intervalo;
- fenômeno de Runge com nós igualmente espaçados (5, 9 e 15 pontos);
- comparação entre interpolação e regressão e síntese final do grupo.

---

## 5. `Tarefa_Interpolacao_Erros_resposta.ipynb` — Erros em métodos de interpolação

Tarefa investigativa sobre sensores de temperatura ao longo de um tubo de 6 m, com perfil T(x) = 18 + 2,4·(x/L) + 2,5·sen(πx/L). Compara Lagrange global, spline linear, quadrática (implementada manualmente) e cúbica, medindo Emax, MAE e RMSE.

- **Etapa 1:** 7 sensores exatos equiespaçados.
- **Etapa 2:** número e posição dos sensores, nós equiespaçados × Chebyshev–Lobatto.
- **Etapa 3:** varredura de N = 4 a 40, com erro, tempo de execução e estabilidade numérica.
- **Etapa 4:** sensores ruidosos, bordas e extrapolação (simulação de Monte Carlo) e recomendação técnica.

O notebook termina com a discussão dos resultados. Entre as conclusões: Lagrange equiespaçado perde estabilidade para N grande, Chebyshev reduz o erro, a spline cúbica é estável, e com ruído interpolar não é filtrar, sendo preferível suavização ou mínimos quadrados.

---

## 6. `gauss_seidel_questoes_5_a_7.ipynb` — Método de Gauss–Seidel

Resolve o sistema linear

```
10x −  y + 2z =   6
 −x + 11y −  z =  22
 2x −  y + 10z = -10
```

com critério de parada de erro máximo entre iterações consecutivas menor que 10⁻⁵.

- **Questão 5:** implementação do método a partir de (0, 0, 0).
- **Questão 6:** tabela das iterações (x, y, z e norma infinito da diferença).
- **Questão 7:** gráficos da evolução das variáveis e do erro.

O método converge em **6 iterações** para x ≈ 1, y ≈ 2 e z ≈ −1.

---

## Outros arquivos

- **`manual breve python.pdf`**: resumo de consulta rápida da sintaxe de Python (`print`, `input`, listas, `for`, condicionais, operadores e conversões de tipo).
- **`MINHA LITERATURA MATEMÁTICA`**: texto curto que cita uma obra literária com conceito matemático, a sequência de Fibonacci em *O Código Da Vinci*, de Dan Brown.

## Como executar

Abra qualquer notebook no Google Colab (botão "Open in Colab" no topo de cada arquivo) ou localmente com Jupyter, instalando as dependências:

```bash
pip install numpy matplotlib pandas scipy imageio jupyter
```
