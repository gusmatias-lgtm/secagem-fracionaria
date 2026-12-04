# Secagem fracionária e física-informada

Repositório público de Gustavo de Souza Matias (Universidade Estadual do
Paraná, Unespar; Programa de Pós-Graduação em Ambientes Litorâneos e
Insulares, PALI; afiliação a confirmar). Licença: MIT. Versão: 1.0.0,
curadoria de 2026-12-04.

Este repositório reúne o código de secagem em camada fina e de secagem
intermitente de trigo, com ordens fracionárias, machine learning e modelos
física-informados (PINN e fPINN), mais um gêmeo digital de NO2 para a região
portuária de Paranaguá e Antonina.

## Para que serve

Para reproduzir e reutilizar a modelagem de curvas de secagem: ajustar
modelos empíricos e fracionários a dados experimentais de secagem, treinar
redes neurais física-informadas e estimar emissões de NO2 a partir de dados
de satélite. O uso principal previsto é acadêmico e de pesquisa aplicada
em secagem de grãos e em qualidade do ar em cidades portuárias.

## Conteúdo

| Arquivo | O que faz | Estado |
|---|---|---|
| `notebooks/artigo1_secagem.ipynb` | Código completo do artigo de secagem em camada fina: ordens fracionárias, machine learning e intermitência na janela de Fourier. Usa os dados abertos de Granella (Mendeley Data, doi:10.17632/zkvb73tn79.2, CC BY 4.0). 81 células. | Bom |
| `notebooks/PNN_Secagem_Trigo_Fracionaria.ipynb` | Pipeline auditado de secagem intermitente de trigo: modelos empíricos, fracionário paramétrico, rede neural artificial, PINN e fPINN. Todo o pipeline está em uma única célula de código. | Revisar: quebrar em células ou módulos e executar com saídas antes de publicar resultados |
| `notebooks/Artigo1_secagem_DT_Colab.ipynb` | Wrapper para Google Colab da análise completa, com cache e opção `RECALCULAR_TUDO`. Depende do arquivo zip `artigo1_codigo_dados_saidas_dt.zip` ou da variável `URL_DO_PROJETO`, hoje vazia. | Revisar: localizar o zip ou a URL antes de rodar |
| `notebooks/Digital_Twin_PINN_Emissoes_EDGAR.ipynb` | Gêmeo digital de NO2 com TROPOMI, ERA5 e EDGAR para Paranaguá e Antonina. Versão canônica escolhida: era o arquivo `(10)`, com 83 células e seções 21 e 22 (PAPILA v2.0). A cópia `completo`, com 79 células e só até a seção 20, foi arquivada localmente e não está neste repositório. | Revisar: pesado, depende de Google Earth Engine |
| `requirements.txt` | Dependências Python do repositório. | |
| `data/README.md` | Explica onde buscar cada conjunto de dados. Os dados não estão versionados. | |
| `CITATION.cff` | Como citar este código. | |
| `LICENSE` | Licença MIT. | |

## Como rodar

No Google Colab, faça upload do notebook e execute as células em ordem.
Os notebooks foram escritos para Colab, com caminhos do Google Drive.

Localmente:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/artigo1_secagem.ipynb
```

### Dependências

As dependências estão em `requirements.txt`: numpy, scipy, pandas,
matplotlib, scikit-learn, xgboost, joblib, torch e jupyter. O gêmeo
digital de NO2 precisa ainda de acesso ao Google Earth Engine, com
autenticação e um projeto GEE válido.

### Configurar o projeto do Google Earth Engine

Os notebooks de NO2 leem o projeto GEE da variável de ambiente
`GEE_PROJECT_ID`. Configure antes de rodar, por exemplo no Colab:

```python
import os
os.environ["GEE_PROJECT_ID"] = "seu-projeto-gee"
```

Nunca coloque o identificador do projeto, tokens ou credenciais dentro do
código versionado. As credenciais do Earth Engine ficam na conta do usuário
e não entram neste repositório.

## Dados necessários

Os dados brutos não estão versionados aqui. Veja `data/README.md`.

- Artigo 1, camada fina: dados abertos de Granella, Mendeley Data V2,
  doi:10.17632/zkvb73tn79.2, CC BY 4.0, arquivo "moisture ratio MR, drying
  kinetics, raw drying data revised.xlsx". O SHA-256 está indicado no
  notebook.
- PNN de trigo: arquivo CSV externo, com o caminho a confirmar no notebook
  antes de rodar.
- Gêmeo digital de NO2: TROPOMI, ERA5 e EDGAR, via Google Earth Engine,
  com projeto GEE e autenticação. As saídas podem ser guardadas em cache.

## Limitações conhecidas

- O notebook do PNN de trigo está todo em uma única célula de código.
  Funciona, mas é difícil de depurar e de reutilizar em partes.
- O wrapper Colab do artigo 1 depende de um zip
  (`artigo1_codigo_dados_saidas_dt.zip`) ou de `URL_DO_PROJETO` que não
  foram encontrados no Google Drive durante a curadoria. Sem eles, o
  wrapper não roda completo.
- O gêmeo digital de NO2 é pesado e depende de Google Earth Engine,
  incluindo autenticação e cota da API.
- Alguns notebooks usam caminhos fixos do Google Drive, como
  `/content/drive/MyDrive/...`. Ajuste esses caminhos para o seu ambiente
  antes de rodar.
- As saídas dos notebooks acima de 1 MB foram limpas na curadoria
  (artigo 1: 1,6 MB para 215 KB; gêmeo digital: 2,6 MB para 212 KB).
  O código e o texto estão intactos. Para reproduzir os resultados,
  execute os notebooks.

## Produto tecnológico

O maior potencial deste repositório é um preditor de curva de secagem:
a partir de temperatura e intermitência, prever a curva de razão de
umidade e a ordem fracionária. A base é o artigo Q1 em preparação, com
modelo fPIML e R² de 0,955 em validação leave-one-temperature-out.
Ainda falta extrair o pipeline para um arquivo `.py` testável, criar
testes, uma API ou interface, e validar fora do trigo.

## Como citar

Veja `CITATION.cff`. O registro no Zenodo, com DOI, ainda não foi feito.
Quando for feito, cite pelo DOI do Zenodo.

## Licença

MIT. Veja o arquivo `LICENSE`.
