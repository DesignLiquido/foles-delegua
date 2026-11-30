# FolEs em Delégua

Pacote Pacoteca em Delégua para traduzir folhas de estilo FolEs para CSS e converter CSS de volta para FolEs.

## Uso

O ponto de entrada do pacote é `fontes/foles.delegua`. As funções públicas são:

- `converter_texto_para_css(codigo_foles)`
- `converter_texto_para_foles(codigo_css)`

Exemplo:

```delegua
importar { converter_texto_para_css } de "foles"

var css = converter_texto_para_css("lmht { tamanho-fonte: 12px; }")
escreva(css)
```

O inventário de modificadores cobre os 364 nomes CSS da implementação original e suas 501 grafias FolEs. Também inclui as 207 traduções gerais de valores e os 1.466 valores aceitos específicos por modificador. Seletores e valores não mapeados são preservados.

A sintaxe atualmente traduz regras planas. Recursos de linguagem como importações, variáveis, aninhamento, métodos de cor, mapas de fonte, mapas de origem e a gramática completa ainda precisam ser portados.

## Organização do código

- `fontes/lexador.delegua`: separa regras de estilo em seletor e corpo.
- `fontes/mapas.delegua`: vocabulários de propriedades, seletores e valores nos dois sentidos.
- `fontes/dados_modificadores.delegua`: inventário das propriedades CSS/FolEs e valores aceitos.
- `fontes/tradutores/`: formata a tradução e converte declarações.
- `fontes/foles.delegua`: API pública declarada no manifesto Pacoteca.
- `testes/`: inventários de referência independentes e testes de tradução para cada modificador e valor aceito.

O tradutor é independente do sistema operacional e recebe texto. Aplicações Node podem cuidar da leitura e da gravação dos arquivos na camada de execução, usando a biblioteca `arquivos`; a mesma lógica de conversão também pode ser usada em outras realizações sem embutir APIs de sistema de arquivos no pacote.

## Metadados

`pacoteca.jsonc` descreve o ponto de entrada e as funções para publicação e importação via Pacoteca.
