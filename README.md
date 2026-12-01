# Raio X da Pesquisa da PUC-SP — Redes de Colaboração, Temas e Parcerias

Análise de redes sobre **8.924 trabalhos científicos** associados à PUC-SP no OpenAlex (2021–2025): coautoria interna, comunidades de pesquisa, temas, parcerias institucionais e predição de novas conexões com aprendizado em grafos.

**Principais resultados registrados:** rede de coautoria com 5.889 autores e 6.518 conexões; 657 comunidades (Louvain, modularidade ≈ 0,92); 133 conexões entre comunidades que sustentam a integração da rede (sem elas, o maior componente cai de 846 para 143 autores); 1.483 instituições parceiras em 85 países; 567 pares de pesquisadores com afinidade temática em IA e dados, mas sem coautoria. A GCN (F1 macro 0,35) não superou um baseline simples, e isso é discutido como limitação.

## Visualizações principais

<p align="center">
  <img src="images/embedding_comunidades.png" width="52%" alt="Embedding espectral colorido pelas comunidades Louvain">
  <img src="images/predicao_links_precisao_k.png" width="46%" alt="Precisão@k da predição temporal de coautoria">
</p>

*À esquerda, o embedding espectral da rede de coautoria, colorido pelas comunidades Louvain. À direita, a predição temporal de novas coautorias: o índice Adamic-Adar fica acima do baseline aleatório nos primeiros pares recomendados. A rede interativa completa está em `rede_interativa.html` (baixe e abra no navegador).*

**Tecnologias:** Python · Pandas · NetworkX · PyVis · Scikit-learn · PyTorch (GCN)

---

## Detalhes do projeto




**Leitor escolhido:** Pró-Reitoria de Pesquisa.  
**Base:** OpenAlex, trabalhos associados à PUC-SP entre 2021 e 2025.  
**Data de coleta do kit:** 15/10/2026.  
**Ambiente:** Python 3, Google Colab ou execução local.

### 1. Conteúdo desta pasta

- `P2_Notebook_01_Auditoria.ipynb` — auditoria, cobertura e decisões metodológicas.
- `P2_Notebook_02.ipynb` — coautoria interna, comunidades, coocorrência temática e rede interativa.
- `P2_Notebook_03.ipynb` — parcerias institucionais/geográficas e evolução 2021–2025.
- `P2_Notebook_04.ipynb` — rede autor–tema, conexões de IA/dados e predição temporal de links.
- `P2_Notebook_05.ipynb` — embedding espectral, agrupamento e GCN com validação temporal.
- `rede_interativa.html` — visualização PyVis gerada pelo Notebook 02; abrir diretamente no navegador.
- `resultados/01` a `resultados/05` — tabelas e figuras exportadas pelos notebooks, para consulta e elaboração do relatório.
- `requirements.txt` — dependências Python.   

**Atenção:** os CSVs originais do kit (`trabalhos.csv`, `autorias.csv`, `temas.csv`) não estão incluídos, conforme o enunciado. Eles devem ser obtidos no kit oficial do professor e disponibilizados em `dados/` ou como `P2_kit.zip` na raiz, ao lado dos notebooks. Os CSVs em `resultados/` são saídas analíticas, não substituem a base original.

### 2. Como executar no Google Colab

1. Baixe o kit oficial fornecido pelo professor. Separe os três arquivos `trabalhos.csv`, `autorias.csv` e `temas.csv`.
2. Faça upload desta pasta (ou dos cinco notebooks) no Google Drive/Colab.
3. Na mesma pasta dos notebooks, crie `dados/` e coloque dentro os três CSVs originais. Alternativamente, coloque o arquivo `P2_kit.zip` na raiz; os notebooks procuram esse nome e extraem os três CSVs.
4. Abra o Notebook 01 no Colab. Se necessário, instale as dependências de `requirements.txt` em uma célula com `!pip install -r requirements.txt`.
5. Execute **Ambiente de execução → Reiniciar sessão e executar tudo**. Aguarde o fim e confira se não há célula com erro.
6. Repita, nesta ordem, para os notebooks 02, 03, 04 e 05. Não altere os filtros entre notebooks: eles precisam permanecer coerentes com as decisões do Notebook 01.
7. Os resultados serão gravados em `resultados/01` ... `resultados/05`; o Notebook 02 também gera `rede_interativa.html` na raiz.
8. Para compartilhar os resultados, baixe a pasta `resultados/` e o `rede_interativa.html` após a execução. Os notebooks desta versão salvam os arquivos, mas não disparam download automático.

### 3. Como executar localmente

Recomendado: Python 3.12 ou 3.13 em ambiente virtual. Na raiz do projeto:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

Disponibilize os três CSVs em `dados/` e abra os notebooks pelo Jupyter. Execute cada notebook integralmente na ordem 01 → 02 → 03 → 04 → 05. Para reprodução estrita, use o mesmo kit oficial e não modifique os parâmetros metodológicos.

### 4. Decisões metodológicas compartilhadas

- Excluir `editorial` e `erratum` das análises principais.
- Excluir da rede principal trabalhos com mais de 50 autores; os efeitos do corte são auditados.
- Não fundir IDs OpenAlex com base apenas em semelhança de nomes.
- Não excluir automaticamente candidatos a duplicata; sinalizar e documentar.
- Manter os três temas, sem limiar mínimo de score (`SCORE_MIN_TEMA = None`).
- Tratar `puc` como atributo da autoria no trabalho, e não como atributo permanente da pessoa.
- Preservar dados ausentes, sem imputação automática.

### 5. Equipe e divisão de trabalho

| Integrante | Responsabilidades |
|---|---|
| **Beatriz Inoue Souza** | Organização inicial do projeto; desenvolvimento e revisão dos códigos dos cinco notebooks; conferência dos resultados e da consistência metodológica; revisão técnica do relatório; apoio à integração e organização dos materiais finais. |
| **Maria Gabriela Ferreira Santos Dumont** | Organização inicial do projeto em conjunto com Beatriz; desenvolvimento e revisão dos códigos dos cinco notebooks; conferência dos resultados e da consistência metodológica; revisão técnica do relatório; construção, atualização e conferência da rede interativa `rede_interativa.html`; apoio à integração e organização dos materiais finais. |
| **Giovanna Freitas da Silva** | Elaboração do relatório técnico em conjunto com João Pedro; organização e interpretação dos resultados; estruturação das recomendações e conclusões; desenvolvimento e organização dos slides da apresentação; revisão e consolidação dos materiais de comunicação do projeto. |
| **João Pedro Lima Coelho** | Elaboração do relatório técnico em conjunto com Giovanna; organização das evidências, referências e resultados; desenvolvimento e organização dos slides da apresentação; estruturação das recomendações e conclusões; revisão e consolidação dos materiais de comunicação do projeto. |

**Organização do trabalho:** Beatriz e Maria Gabriela ficaram responsáveis pela organização inicial, desenvolvimento, revisão e consistência técnica dos cinco notebooks. Giovanna e João Pedro ficaram responsáveis pela elaboração do relatório técnico e pela preparação da apresentação em slides, com a participação de toda a equipe na revisão final e validação dos materiais.

### 6. Referência obrigatória da base

PRIEM, J.; PIWOWAR, H.; ORR, R. **OpenAlex: A fully-open index of scholarly works, authors, venues, institutions, and concepts.** arXiv:2205.01833, 2022. https://arxiv.org/abs/2205.01833. A base do projeto foi coletada em 15/10/2026. Cite também os métodos efetivamente utilizados, conforme as referências do enunciado.


---

**Projeto acadêmico — Bacharelado em Ciência de Dados e Inteligência Artificial | PUC-SP**  
Autora do repositório: [Maria Gabriela Dumont](https://www.linkedin.com/in/maria-gabriela-ferreira-santos-dumont)
