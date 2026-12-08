# PDI: Projeto Final M3

Classificação de letras em Braille por matriz de pontos e CNN, com inferência por arquivo ou câmera. O código, as avaliações e a análise estão em [main.ipynb](main.ipynb).

Com Python 3.10 a 3.13, instale as dependências no ambiente do notebook:

```sh
python -m pip install -r requirements.txt
```

Mantenha `DatasetBraile/`, `DatasetExterno/` e `modelos/` ao lado do notebook. Abra `main.ipynb` no VS Code ou Jupyter, selecione o ambiente e execute as células em ordem. O padrão é `TREINAR_MODELO = False`, que carrega o modelo pronto. Para repetir o treino e salvar novos pesos, use `TREINAR_MODELO = True`.

O modelo está em [modelos/cnn_braille.keras](modelos/cnn_braille.keras), com cerca de 2,24 MiB ([download direto](https://raw.githubusercontent.com/Edu-0/PDI-M3/main/modelos/cnn_braille.keras)). O arquivo contém a arquitetura e os pesos da CNN treinada no trabalho. As informações do treino estão em [modelos/README.md](modelos/README.md) e [metadados.json](modelos/metadados.json).

A seção 5 do notebook, "Comprovação com imagens externas", testa três fotos da internet. São 11 recortes de letras, além de duas contrações e três fotos completas. As imagens, fontes e resultados estão em [DatasetExterno/](DatasetExterno/README.md). Essas fotos foram usadas apenas na avaliação.

No teste interno, as duas técnicas acertaram 311/312 imagens (99,68%). Nas letras externas, a CNN acertou 1/11 (9,09%) e a matriz de pontos, 9/11 (81,82%). O notebook discute essa diferença, a pouca variedade da base e os erros da CNN com score alto. Como várias letras vêm da mesma foto, esses resultados precisam ser avaliados com essa limitação.

Para a câmera, use um kernel local e defina `USAR_CAMERA = True` na última célula.

No Windows nativo, o TensorFlow roda em CPU. Para usar uma GPU própria no treino, use WSL2 com [TensorFlow e CUDA](https://www.tensorflow.org/install/pip#windows-wsl2).
