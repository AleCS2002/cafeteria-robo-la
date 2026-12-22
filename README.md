# Cafeteria com garçons robôs em Los Angeles: qual formato faz sentido?

Pesquisa de mercado sobre os restaurantes de Los Angeles para apoiar investidores na decisão de abrir uma cafeteria com garçons robôs. Projeto desenvolvido no bootcamp de Análise de Dados da TripleTen.

## Principais resultados

- **Formato recomendado:** cafeteria compacta, com 20 a 30 assentos.
- **Localização:** Wilshire Blvd, Hollywood Blvd ou W Sunset Blvd.
- **Expansão:** 61% dos cafés pertencem a redes, contra 38% do mercado em geral.

## Dados

`rest_data_us_upd.csv`: 9.651 estabelecimentos com nome, endereço, tipo, indicação de rede e número de assentos.

## Metodologia

1. **Preparação:** tratamento de 3 valores ausentes em `chain` e ajuste de tipos.
2. **Mercado:** proporção por tipo de estabelecimento e entre redes e independentes.
3. **Porte:** assentos por tipo e nas redes.
4. **Localização:** extração do nome da rua a partir do endereço e distribuição de assentos nas 10 ruas principais.

## Resultados

![Estabelecimentos e redes por tipo](images/mercado_por_tipo.png)

| Tipo | Estabelecimentos | Em rede | Média de assentos |
|---|---|---|---|
| Restaurante | 7.255 | 32% | 48 |
| Fast food | 1.066 | 57% | 32 |
| Café | 435 | 61% | 25 |
| Pizzaria | 320 | 48% | 28 |
| Bar | 292 | 26% | 45 |
| Padaria | 283 | 100% | 22 |

As ruas com mais estabelecimentos são Wilshire Blvd (362), W Sunset Blvd (354) e W Pico Blvd (336).

## Conclusão

Começar com uma cafeteria pequena em uma via movimentada. O formato compacto é comum entre cafés e redes de Los Angeles, o que favorece uma expansão futura.

[Apresentação em PDF](https://drive.google.com/file/d/1bayG9MmFwZmE_VcWwig6ttR0xPHqdSe0/view?usp=sharing)

## Limitações

- Os dados não trazem receita, fluxo de pessoas, aluguel nem concorrência por proximidade.
- Eles não medem a aceitação de garçons robôs.
- Unidades de uma mesma rede podem aparecer com nomes diferentes, e a extração das ruas é aproximada.

## Tecnologias

Python · Pandas · NumPy · Seaborn · Matplotlib · Plotly · Jupyter Notebook

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook analise_cafeteria_la.ipynb
```

## Autor

**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
