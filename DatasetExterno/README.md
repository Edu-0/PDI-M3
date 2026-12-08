# Comprovação com imagens externas

O teste está na seção 5 de [main.ipynb](../main.ipynb), "Comprovação com imagens externas". Para repetir, execute o notebook com `TREINAR_MODELO = False`. As fotos já estão no repositório.

Baixamos três fotos do Wikimedia Commons em 08/12/2026. Os arquivos originais estão em `originais/`, e as fontes, os autores e as licenças estão em [fontes.json](fontes.json). Os recortes ficam em `recortes/`. Suas coordenadas e seus rótulos estão em [amostras.json](amostras.json).

Como o modelo recebe uma cela por vez, recortamos 11 letras das duas placas, deixando espaço para as seis posições dos pontos. Os recortes e os rótulos foram definidos antes de executar a classificação. Usamos o mesmo pré-processamento do teste interno e mantivemos os pesos e parâmetros. O notebook também confere se alguma entrada é uma cópia exata de pixels do dataset interno. Nenhuma cópia foi encontrada, embora essa comparação não descarte versões modificadas de uma imagem.

As placas usam as contrações ST (pontos 3 e 4) e OU (pontos 1, 2, 5 e 6) do Braille inglês, descritas nesta [tabela de sinais](https://www.brailleart.org/braille-dot-combinations.html). Testamos os dois recortes e as três fotos completas para observar as respostas do modelo. Esses cinco casos não entram na acurácia, pois não representam letras isoladas de A a Z. Os rótulos das letras seguem as [configurações de pontos da Perkins](https://www.perkins.org/how-the-braille-alphabet-works/).

| Conjunto | CNN | Matriz de pontos |
|---|---:|---:|
| Teste interno | 311/312 (99,68%) | 311/312 (99,68%) |
| Letras da placa EXIT ROUTE | 1/7 (14,29%) | 6/7 (85,71%) |
| Letras da placa STAIRS | 0/4 (0,00%) | 3/4 (75,00%) |
| Total de letras externas | 1/11 (9,09%) | 9/11 (81,82%) |

A CNN acertou apenas o R de `saida_r`. Em oito das 11 letras, retornou Q. O X de `saida_x` foi classificado como Q com score acima de 99,99%, e o A de `escada_a` virou R com score também acima de 99,99%. Nesses casos, o score alto não garantiu o acerto.

Uma explicação provável é a pouca variedade da base. As 1.560 imagens internas vêm de 26 imagens-base, uma por letra, com alterações de brilho, rotação e deslocamento. A CNN ainda faz pequenas transformações durante o treino. Esse aumento de dados ajuda a criar variações, mas não traz exemplos de outros materiais ou condições de iluminação. Como treino e teste interno usam variações das mesmas bases, o resultado interno não mostra, por si só, que a rede reconhece fotos novas.

Nas fotos externas, os pontos têm relevo, reflexos e sombras sobre um fundo metálico. Essas diferenças continuam visíveis na entrada de 28 × 28 pixels. Elas podem ter contribuído para a queda da CNN, mas não fizemos testes separados para medir o efeito de cada uma.

A matriz de pontos reconheceu nove letras. Ela usa as posições dos pontos na cela, o que parece ter ajudado nesses recortes. Seus erros foram `saida_e_2` (E como I) e `escada_i` (I como L). Os reflexos podem ter atrapalhado o alinhamento da grade, mas essa causa não foi confirmada em um teste separado.

A CNN retornou Q para as duas contrações e para as duas placas completas, e R para a foto do papel. Na placa EXIT ROUTE inteira, o score de Q foi 99,66%, mesmo sem haver uma letra única para reconhecer. A rede só tem as 26 letras como saída e acaba escolhendo uma delas quando a imagem passa pelo filtro de contraste. Para ler a placa inteira, seria preciso localizar e separar as celas e tratar os sinais e as contrações.

A matriz teve o melhor resultado nas fotos escolhidas, mas são apenas 11 letras de duas fotos. Não dá para concluir que ela será melhor em qualquer imagem real. Para avaliar melhor a CNN, seria necessário reunir fotos de várias origens e separar treino e teste pela foto original. Também seria útil testar uma forma de rejeitar entradas desconhecidas, usando dados próprios de validação. Essas mudanças não foram aplicadas depois de observar os resultados.

Os resultados completos estão em [predicoes.csv](resultados/predicoes.csv) e [resumo.json](resultados/resumo.json). O JSON registra o SHA-256 do modelo, dos manifestos e das fotos originais para identificar os arquivos usados.

![Letras reais e entradas pré-processadas, com previsões das duas técnicas](resultados/letras.png)

![Contrações e fotografias completas, usadas apenas como testes qualitativos](resultados/fora_escopo.png)

As fotos e seus recortes seguem a licença [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), com os créditos abaixo. Os originais foram preservados. As figuras de resultados também mostram o pré-processamento.

| Original | Autor e página de origem |
|---|---|
| `originais/papel_braille.jpg` | Lrcg2012, [Braille closeup.jpg](https://commons.wikimedia.org/wiki/File:Braille_closeup.jpg) |
| `originais/placa_escada.jpg` | © BrokenSphere / Wikimedia Commons, [Metal stairs sign with braille.JPG](https://commons.wikimedia.org/wiki/File:Metal_stairs_sign_with_braille.JPG) |
| `originais/placa_saida.jpg` | © BrokenSphere / Wikimedia Commons, [Exit route sign with braille.JPG](https://commons.wikimedia.org/wiki/File:Exit_route_sign_with_braille.JPG) |
