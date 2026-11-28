# Detector de Formas Geométricas

Projeto acadêmico desenvolvido em Python, com o objetivo de identificar e classificar formas geométricas em imagens digitais por meio de técnicas de processamento de imagens e visão computacional.

O sistema utiliza segmentação por cor, extração de contornos e classificação baseada em características geométricas, permitindo reconhecer oito tipos de formas: círculo, elipse, quadrado, retângulo, losango, paralelogramo, pentágono e octógono.

A aplicação conta com uma interface interativa desenvolvida com `ipywidgets`, na qual é possível carregar imagens, ajustar parâmetros de processamento e visualizar os resultados da identificação.

## Tecnologias utilizadas

- Python
- OpenCV
- NumPy
- Matplotlib
- ipywidgets
- Google Colab

## Funcionalidades

- Carregamento de imagens para análise.
- Segmentação da forma em relação ao fundo.
- Extração e identificação de contornos.
- Classificação automática de oito formas geométricas.
- Ajuste de parâmetros de processamento.
- Recorte manual de regiões da imagem.
- Visualização da imagem original, máscara de segmentação e resultado final.
- Indicadores de confiança e identificação de formas cortadas.

## Imagens utilizadas para testes

O projeto disponibiliza dois conjuntos adicionais de imagens para testes: formas geométricas sólidas, armazenadas em `formas_geometricas_desenho.zip`, e placas de trânsito, armazenadas em `formas_geometricas_placas.zip`.

Essas imagens podem ser extraídas no computador e carregadas individualmente pela opção **Escolher imagem** na interface do Google Colab.

## Resultados

Na avaliação preliminar documentada, o sistema apresentou 86,9% de acerto considerando apenas as imagens em que as formas estavam completas.

O resultado deve ser interpretado como experimental, pois não houve separação formal entre os conjuntos de ajuste e teste.

## Execução

O projeto foi desenvolvido no Google Colab. Para executá-lo, abra o notebook disponível neste repositório, disponibilize o dataset principal `formas_geometricas.zip` no ambiente ao lado esquerdo (arquivos) e execute todas as células.

Consulte as instruções detalhadas na seção **Como executar** deste README.

## Autoria

Desenvolvido como trabalho acadêmico da disciplina de Algoritmos de Processamento de Imagem, no curso de Ciência da Computação do Centro Universitário Estácio.

**Integrantes:**

- Arthur de Alencar Sousa
- Cássio Henrique Monteiro Ramos
- Henrique Alencar da Silva

**Professor:** Hériclys Borges

Teresina – PI | 2026
