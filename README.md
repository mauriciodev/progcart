# progcart: Programação aplicada à Engenharia Cartográfica

Professor: Maurício C. M. de Paulo - D.Sc.

**Para ver uma aula, clique no nome dela abaixo.** O GitHub abre o PDF no navegador; use o botão de download para salvar. Os laboratórios abrem direto no Google Colab, sem instalar nada.

## Aulas

### Introdução ao Python
- [Aula 1 - Ambiente de desenvolvimento](aulas/introducao.pdf) (ok)
- [Aula 2 - Git - Controle de versões de arquivos](aulas/GIT.pdf) (ok)
- [Aula X - Agentes no desenvolvimento de software](aulas/agentes_desenvolvimento.pdf) (Em trabalho)
- [Aula X - Metodologias ágeis com agentes](aulas/metodologias_ageis.pdf) (Em trabalho)
- [Aula 3 - Estruturas de dados em python](aulas/estruturas_dados_python.pdf) (ok)
- [Aula 4,5,6 - Python orientado a objetos](aulas/Python_oop.pdf) (ok)

### PyQt e PyQGIS
- [Aula 7 - Interfaces gráficas desktop com PyQt6](aulas/pyqt.pdf) (ok)
- [Aula 8 PyQGIS - Python no QGIS](aulas/pyqgis.pdf) (ok)
- [Aula 9 PyQGIS - plugins de interface](aulas/pyqgis_plugins.pdf) (ok)
- [Projeto 1 - Plugin Hello Map](https://github.com/mauriciodev/progcart/raw/refs/heads/main/projeto_1_pyqt_qgis/docs/projeto1.odp)

### Cadernos Jupyter e desenvolvimento Web
- [Aula 10 Geopandas com cadernos Jupyter com e Leafmap](aulas/geopandas_jupyter_leafmap.pdf) (ok)
- [Laboratório de Geopandas e Leafmap](https://colab.research.google.com/github/mauriciodev/progcart/blob/main/aulas/jupyter/geopandas_jupyter_leafmap.ipynb)
- [Aula 11 Interfaces web rápidas](aulas/interfaces_web_rapidas.pdf) (ok)
- [Aula Extra Estudo de caso: um jogo em Godot com Claude Code](aulas/jogo_godot_com_agentes.pdf) (ok)
- [Laboratório de IPyWidgets](https://colab.research.google.com/github/mauriciodev/progcart/blob/main/aulas/jupyter/widgets.ipynb) 
- [Projeto 2](https://github.com/mauriciodev/progcart/raw/refs/heads/main/projeto_2_geopandas/docs/projeto2.pptx): Desenvolver um aplicativo web que baixa os dados de um determinado endereço, mostra a tabela de atributos e um mapa.

### Bancos de dados e operações espaciais
- [Aula 12 Contêineres](aulas/containeres.pdf) (ok)
- [Aula 13 Bancos de dados relacionais](aulas/bancos_de_dados_relacionais.pdf) (ok)
- [Aula 14 Bancos de dados relacionais 2](aulas/banco_de_dados_relacionais_2.pdf) (ok)
- [ORM com SQLAlchemy e FastAPI](aulas/banco_de_dados_relacionais_ORM.pdf) (Iniciado)
- [Laboratório de SQL em DuckDB](https://colab.research.google.com/github/mauriciodev/progcart/blob/main/aulas/jupyter/duckdb_brasil.ipynb) (Iniciado)
- [Projeto 3](https://github.com/mauriciodev/progcart/raw/refs/heads/main/projeto_3_geoprocessamento/docs/projeto3.pptx): Desenvolver um plugin de QGIS que acessa tabelas em PostgreSQL e executa consultas.
- [Aula 15 Serviços web de geoinformação](aulas/servicos_web_geograficos.pdf) (ok)

### Geoprocessamento no PyQGIS
- [Aula Extra PyQGIS - Geometrias](aulas/pyqgis_geometries.pdf) (ok)
- [Aula Extra Operações espaciais no QGIS](aulas/operacoes_espaciais_qgis.pdf) (ok)
- [Aula Extra PyQGIS plugin de geoprocessamento](aulas/pyqgis_processing_plugin.pdf) (ok)
- [Projeto Extra](https://github.com/mauriciodev/progcart/raw/refs/heads/main/projeto_4/projeto4.pptx)


### Extras
- [Processamento paralelo em Python](aulas/concurrent_future.pdf) (ok)
- [Aula 9 Geoprocessamento](aulas/geoprocessamento.pdf) (Iniciado)
- [Comandos de terminal](aulas/comandos_de_terminal.pdf) (Iniciado)

#### Inteligência artificial
- [Aprendizado de máquina com scikit-learn](aulas/aprendizado_de_maquina.pdf)
- [Redes neurais - Introdução](aulas/redes_neurais.pdf) (Iniciado)
- [Séries temporais](aulas/series_temporais.pdf)
- [Previsão espaço-temporal com aprendizado profundo](aulas/spatiotemporal_forecast.pdf)
- [Modelos de linguagem locais](aulas/modelos_de_linguagem_locais.pdf)
- [Agentes de Inteligência Artificial](aulas/agents.pdf)
- [Agentes de IA para geoinformação](aulas/strands.pdf) (Iniciado)
- [Produção de conteúdo didático com latex e LLMs](aulas/latex_e_llms.pdf) (Iniciado)

## Contribuindo

Curso distribuído sob licença MIT para aprimorar a qualidade do conteúdo. Caso tenha sugestões de melhoria, faça um pull request. Não sabe como? [Aprenda aqui](aulas/GIT.pdf).

### Compilando os slides

O código LaTeX dos slides está em [aulas/modelo_latex](aulas/modelo_latex/). O script `aulas/modelo_latex/move_pdfs.py` move os PDFs compilados de `aulas/modelo_latex/build` para a pasta `aulas`.

```bash
cd aulas/modelo_latex/
python move_pdfs.py
```
