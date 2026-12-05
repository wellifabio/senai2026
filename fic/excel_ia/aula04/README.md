# Aula04 - Funções e Gráficos
Estimativas e desafios iniciais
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
<br>![Juros](./juros.png)

#### Prompt para o GPT
```txt
Faça uma simulação deixando 150 mil reias guardados por 30 anos em uma caixinha com 100% do CDI de hoje, qual seria o montante, mostre com gráfico
```


## Atividade 01 - Um gráfico
Digite ou transcreva com IA a seguinte planilha:
<br>![Graos](./graos.png)
## Atividade02
Selecione e crie o seguinte gráfico sugerido:
<br>![Gráfico](./grafico1.png)
- Crie outros gráficos
    - Gráfico de colunas
    - Gráfico de barras
    - Gráfico de linhas
- OBS: Os melhores gráficos são os de colunas ou barras, pois facilitam o entendimento ao ver os dados.

## Atividade 02 - Vários gráficos
A planilha a seguir está em formato de texto, pode copiar e colar diretamente no excel e calcular os totais.

|Produto|Janeiro|Fevereiro|Março|Abril|Maio|Junho|Total Semestral|
|-|-|-|-|-|-|-|-|
|Soja|10978|34685|33448|36249|18624|17480||
|Milho|27515|16966|23700|28597|29491|17801||
|Arroz|27055|39004|37134|25926|41547|23920||
|Feijão|16601|40283|10316|15269|12916|18128||
|Trigo|33125|21458|40149|23538|17283|23626||
|Total Mensal||||||||

Podemos também colar diretamente em uma IA
- Abra uma nova Aba do navegador (Google Chrome)
    - Digite: GPT
        - Acesse o GPT Brasil
        - Cole a planilha e escreva o seguinte prompt:
```
Calcule os totais e formate com o tema do agro negócio brasileiro criando um resumo e três gráficos comparando os totais
```
![Prompt](./prompt.png)
- Veja o retorno e análise da IA.

## Vamos fazer nossa análize manual
Criar vários gráficos com esta planilha
![Sem totais](./sem_totais.png)
- Selecionando somente os dados sem os totais
![Total Semestral](./total_semestral.png)
- Selecionando a coluna de produtos e com o CTRL pressionado a coluna total semestral
![Total mensal](./total_mensal.png)
- Selecionando a primeira linha e a última sem o total

## Tabela dinâmica
Tembém podemos selecionar utilizando tabela dinâmica
- Clique em algum dado da planilha
    - Inserir
        - **Tabela dinâmica**
        - Crie sua própria tabela dinâmica
        - Nova Folha
![Dinamica](./dinamica.png)