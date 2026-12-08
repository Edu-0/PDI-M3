# Modelo pré-treinado

[cnn_braille.keras](cnn_braille.keras) contém a arquitetura e os pesos da CNN usada em `main.ipynb`. O arquivo tem cerca de 2,24 MiB e cabe diretamente no GitHub, sem precisar de Git LFS, conforme os [limites de tamanho do GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

A CNN foi treinada do zero na Option1 de `DatasetBraile/`. O modelo é chamado de pré-treinado porque esse treino já foi feito e os pesos estão prontos para uso. Não usamos pesos de outro modelo.

Para usar, instale `requirements.txt`, abra `main.ipynb` e execute as células com `TREINAR_MODELO = False`, que é o padrão. O notebook confere o SHA-256 do arquivo antes de carregar os pesos. Use `TREINAR_MODELO = True` para repetir o treino e salvar uma nova versão.

Para carregar apenas a rede:

```python
from tensorflow import keras

modelo = keras.models.load_model("modelos/cnn_braille.keras", compile=False)
```

A entrada deve ter o tipo `float32`, formato `(N, 28, 28, 1)` e valores entre 0 e 1. Use a função `preprocessar` do notebook, que converte para cinza, redimensiona a imagem, aplica o filtro gaussiano e normaliza pelo histograma acumulado. Apenas dividir por 255 não reproduz esse processamento. As 26 saídas seguem a ordem de A a Z. O maior valor softmax indica a letra prevista, mas não garante que ela esteja correta.

O arquivo [metadados.json](metadados.json) registra as versões das bibliotecas, a semente, as imagens de cada divisão, o histórico e os resultados. Usamos TensorFlow 2.21.0 e semente 42. O treino durou 97 épocas, e os pesos escolhidos foram os da época 77, que teve a menor perda na validação. A CNN acertou 311/312 imagens (99,68%) no teste interno.

O dataset tem apenas uma imagem-base por letra, com várias transformações. Por isso, o teste interno mede o reconhecimento dessas variações. Nas fotos externas, a CNN acertou 1/11 letras (9,09%). A seção 5 do notebook e [DatasetExterno/README.md](../DatasetExterno/README.md) discutem esse resultado.
