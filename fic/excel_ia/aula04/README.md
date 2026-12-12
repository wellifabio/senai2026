# Aula04 - Funções e Gráficos
Calculando investimentos
## Juros compostos
- Em uma nova aba do Excel calcule com juros compostos quanto alguém que guardou R$ 10000,00 em uma das famosas "Caixinhas" rendendo 100% do CDI terá após 1 ano.
- Agora calcule quanto terá após 5 anos
- Agora calcule quanto terá após 10 anos
- Por fim após 30 anos.

#### Juros simples
Vamos supor que temos estes valores
- Valor (C) = 10000
- Juros (i) = 1,07%
- Mêses (t) = 12
- Montante (M) = C + C * i * t
#### Juros compostos
Formula `M = C · (1 + i)ᵗ`

### Diferenças
A fórmulá dos juros compostos faz pouca diferença nos resultados para pouco tempo (poucos mêses), porém a partir de 120 mêses (10 anos) começa a fazer muita diferença
<br>![Juros](./juros01.png)

### Gráficos
Vamos fazer um gráfico da tabela com 12 mêses, selecione as colunas A e D.
- Para isso primeiro selecione a coluna dos Mêses(t) da linha 3 até a linha 14.
- Segure o botão **CTRL** pressionado e seleciona a segunda coluna **Juros R$** da linha 3 até a 14 também.
<br>![Juros](./juros02.png)
- Agora insira um gráfico a sua escolha
<br>![Juros](./juros03.png)

### Arraste os dados para a planilha simular 30 anos
Selecione a linha 15 e arraste a alça de preenchimento até a linha 363, totalizando 360 mêses.
- Confira que a fórmula dos **juros compostos** calcula com precisão sem a necessidade de uma planilha tão grande.
- Vamos fazer a planilha para aprendizado e para conferir os resultados.
<br>![Juros](./juros04.png)

### Tabela dinâmica
Quando temos muitas linhas de dados e queremos resumir, utilizanos a **tabela dinâmica**
- Clique em inserir **Tabela Dinâmica** e preencha a origem com as coordenadas da planilha: **Juros!A3:D363**, clique em *V* e em seguida inserir em **Nova folha**
<br>![Juros](./juros05.png)
- Na nova folha marque *[v]* apenas as colunas **Mêses(t)** e **Montante (M)**
<br>![Juros](./juros06.png)
- Insira um gráfico para observar melhor os dados
<br>![Juros](./juros07.png)
- Outra maneira de fazer este gráfico seria selecionar as colunas manualmente.
#### Prompt para o GPT
```txt
Faça uma simulação deixando 150 mil reias guardados por 30 anos em uma caixinha com 100% do CDI de hoje, qual seria o montante, mostre com gráfico
```