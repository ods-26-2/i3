# Como rodar o I3

## 1. Testes

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m unittest discover -s I3/tests -t I3 -v
```

A suíte cobre a homografia, os intrínsecos, o csv, o artefato e o registro, os dois contratos
(todos os exemplos de `schemas/examples/`), três instalações sintéticas (pátio do A8, galpão do
A5 e quadra do A4), o procedimento da quadra sobre a imagem real e a linha de comando, inclusive
a chamada exata da suíte do B4. Roda no GitHub Actions a cada envio.

## 2. Calibrar uma câmera

1. **Medir as correspondências na instalação.** Pontos do chão com posição conhecida em metros
   (cantos de vaga, marcas de piso, cruzamentos de linha) e onde cada um aparece na imagem da
   câmera, em pixels do quadro bruto. Pelo menos 4 de ajuste, espalhados, e 1 ou mais de holdout,
   que não entram no cálculo e medem o erro.
2. **Escrever o csv** `u,v,x,y,uso,ponto`.
3. **Rodar**, com o referencial da instalação:

```bash
.venv/bin/python main.py --source-id cam0 --versao cal-cam0-1 --largura 1920 --altura 1080 \
    --espaco patio-1 --origem "canto sudoeste do patio" --eixos "x ao longo da rua, y para o fundo" \
    < correspondencias.csv > calibracao.json
```

O stderr mostra o erro fora do ajuste e a focal. Refazer quando a câmera se mexer, com `--versao`
nova.

## 3. Publicar no barramento e no registro

```bash
.venv/bin/python main.py --source-id cam0 --versao cal-cam0-1 --registro /caminho/do/registro \
    --kafka localhost:9092 < correspondencias.csv
```

- O CALIBRATION vai para `<registro>/i3/calibration/<versao>/` (`content.json` e
  `descriptor.json`), no formato `registry://` que o S1 lê em `S1_REGISTRY_DIR`.
- O conteúdo sai em `ods.i3.calibration` e a versão é anunciada em `ods.artifact.published`.
  Os dois juntos, como no ciclo de vida da 6c (seção 3): `--kafka` sem `--registro` é recusado,
  porque quem sobe depois carrega a versão do registro, não do tópico.
- Se o broker falhar, rode de novo com o mesmo `--valido-desde`: o registro reconhece o mesmo
  conteúdo e só anuncia de novo. Conteúdo diferente com a mesma versão é recusado.
- **Kafka local:** `docker compose up -d` no repo do [A4](https://github.com/ods-26-2/a4).
  **Kafka da nuvem:** `34.66.235.91:9093`, o broker da homologação.
  **Kafka da Jetson:** `172.18.4.56:9092`, só dentro da rede do DCOMP.

### Na Jetson (homologação)

O I3 roda uma vez por calibração e termina. Não usa GPU, e a imagem é construída na própria
Jetson: `python:3.14-slim` e todas as dependências têm versão aarch64. O registro é uma pasta do
host montada no container; `dados/` entra por volume porque a imagem não a copia.

```bash
git clone https://github.com/ods-26-2/i3.git && cd i3
docker build -t inv-i3 .
docker run --rm -i --network host -v "$PWD/dados:/app/dados:ro" -v /caminho/do/registro:/registro \
    inv-i3 --kafka 34.66.235.91:9093 --registro /registro <argumentos da calibração> < /dev/null
```

## 4. Quadra de vôlei (A4)

O `source_id` é o nome com que a câmera chega do I1. Na homologação, o orquestrador do I1
publica com o nome da equipe, `INV1`. A `cal-INV1-1` já está publicada; para calibrar de novo,
use `--versao` nova (`cal-INV1-2`).

```bash
.venv/bin/python main.py --source-id INV1 --versao cal-INV1-1 --espaco quadra-volei-fivb \
    --origem "canto proximo esquerdo" --eixos "x ao longo dos 18 m, y afastando da camera" \
    --linhas dados/quadra_mediana.png --padrao padroes/quadra-volei-fivb.json --perto "lateral y=0" < /dev/null
.venv/bin/python I3/ferramentas/conferir_quadra.py        # desenha a quadra reprojetada em dados/
```

Sem clique: o I3 acha a quadra na imagem pelo desenho em `padroes/`. A quadra é simétrica, então
`--perto` diz qual lateral fica do lado da câmera; com ela e o referencial destro, a origem cai no
canto próximo esquerdo. Com `< dados/pontos_quadra.csv` no lugar de `< /dev/null`, os pontos
medidos no olho viram o ponto de partida.

O `space_id` e o referencial têm que ser esses: são os que as zonas do A4 e a regra de dentro e
fora usam.

## 5. Suíte de integração do B4

O B4 roda `python i3/main.py --camera-id cam0 --versao ... --valido-desde ... --espaco quadra-1`
com um csv no stdin, a partir da raiz deste repo. O `main.py` da raiz e o `--camera-id` (nome
antigo de `--source-id`) existem para manter essa chamada; `I3/tests/test_cli.py` a reproduz.
