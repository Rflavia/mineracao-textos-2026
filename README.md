# Mineração de Textos — Projeto Voz do Cliente

Trabalho da pós-graduação em Data Science e Inteligência Artificial. Analisamos avaliações de produtos para transformar textos em números, prever se um cliente recomendaria o produto e descobrir temas das reclamações.

## Como acompanhar o trabalho

1. Abra [01_do_texto_ao_vetor.ipynb](01_do_texto_ao_vetor.ipynb). Ele prepara e normaliza as avaliações e apresenta as representações TF-IDF e embeddings.
2. Em seguida, abra [02_classificar_e_agrupar.ipynb](02_classificar_e_agrupar.ipynb). Ele compara modelos de classificação, analisa métricas e erros, e explora temas com LDA e agrupamentos.
3. Para executar, abra cada notebook no Google Colab, na ordem acima, e use **Ambiente de execução → Executar tudo**. As células buscam o conjunto B2W-Reviews01 e podem instalar ou baixar dependências; aguarde cada etapa terminar.
4. Consulte a pasta [dados](dados/) para os arquivos produzidos ou reutilizados no projeto: amostra em CSV, embeddings, matriz TF-IDF e vetorizador. No Notebook 02, o cache de embeddings pode ser configurado pela variável `EMB_CACHE` (por exemplo, com um caminho no Google Drive).

Os notebooks contêm as explicações, decisões, visualizações e resultados de cada etapa. A execução integral pode demorar, sobretudo quando os embeddings precisam ser calculados.
