# Pixel to Real — Imagem sintética vs. captura real

![Pixel to Real — Imagem sintética vs. captura real](docs/thumbnail.webp)

Experimentos de Processamento Digital de Imagens que comparam um modelo sintético ideal com a fotografia da mesma cena, medindo diferença, ruído e desfoque introduzidos pela câmera.

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

> Contexto: desafio 2 da disciplina de Processamento de Imagens Digitais do mestrado em Visão Computacional (UNESP), desenvolvido em 2026.

## Sobre

O ponto de partida é uma imagem sintética de 256 × 256 px com 16 blocos em tons de cinza (`img4.ppm`, gerada por `recorte.py`). Essa imagem foi exibida e fotografada (`imgs/5-1Rec.JPG`), e o script `codigo_desafio_2.py` alinha as duas versões e quantifica o que mudou no caminho entre o pixel ideal e o sensor.

Cada etapa corresponde a um item do enunciado (`DesafiosPDI.pdf`): diferença absoluta entre as imagens, perfil de uma borda, estimativa estatística do ruído em uma região homogênea, simulação de degradação com ruído gaussiano e estimativa do desfoque pela largura de transição da borda (ESF/LSF).

## Funcionalidades

- **Experimento 1 — Diferença:** recorte central/redimensionamento para 256 × 256 e mapa |g − f|, com MAE e MSE.
- **Experimento 2 — Perfil de borda:** corte horizontal comparando o degrau ideal com a transição suavizada da foto.
- **Experimento 3 — Ruído:** histograma de g − f em uma região de 80 × 80 px.
- **Experimento 4 — Simulação:** ruído gaussiano com a média e o desvio estimados somado à imagem sintética; MSE e PSNR contra a captura.
- **Experimento 5 — Desfoque:** ESF, LSF (derivada) e largura Δx entre 10% e 90% da transição.
- **Gerador de modelos:** `recorte.py` cria cinco imagens PPM (P3) de calibração.

## Demonstração

| Diferença e alinhamento | Perfil de borda |
|---|---|
| ![Diferença](evidencias/exp1_diferenca_alinhamento.png) | ![Perfil](evidencias/exp2_perfil_borda.png) |

| Histograma do ruído | Simulação de degradação |
|---|---|
| ![Ruído](evidencias/exp3_histograma_ruido.png) | ![Simulação](evidencias/exp4_simulacao_ruido.png) |

![ESF e LSF](evidencias/exp5_desfoque_esf_lsf.png)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.13 |
| Processamento de imagens | OpenCV, Pillow |
| Computação numérica | NumPy |
| Gráficos | Matplotlib |

## Estrutura do projeto

```text
pixel-to-real/
├── codigo_desafio_2.py   # Experimentos 1 a 5
├── recorte.py            # Gera os modelos sintéticos img0.ppm … img4.ppm
├── img4.ppm              # Modelo sintético usado na comparação
├── imgs/5-1Rec.JPG       # Fotografia correspondente ao img4.ppm
├── temporario/           # Outras capturas recortadas usadas durante a disciplina
├── evidencias/           # Figuras e log da execução usada no relatório
├── DesafiosPDI.pdf       # Enunciado dos desafios
└── PID_Fundamentos_Relatorio_Publicacao.docx
```

## Como executar

### Pré-requisitos

- Python 3.10 ou superior (testado com 3.13)

### Instalação

```bash
git clone https://github.com/EduardoLazaroo/pixel-to-real.git
cd pixel-to-real
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Rodando

```bash
# (opcional) regera os modelos sintéticos; --mostrar abre cada imagem
python recorte.py

# compara o modelo com a foto e abre os gráficos em janelas
python codigo_desafio_2.py --synthetic img4.ppm --capture imgs/5-1Rec.JPG

# mesma execução salvando os PNGs em saida/ e com ruído reprodutível
python codigo_desafio_2.py --synthetic img4.ppm --capture imgs/5-1Rec.JPG --save-dir saida --seed 42
```

Sem `--synthetic`/`--capture`, o script pareia automaticamente os `.ppm` da raiz com as fotos de `imgs/` pelo primeiro número do nome.

## Resultados

Saída de `codigo_desafio_2.py` para `img4.ppm` × `imgs/5-1Rec.JPG` (`--seed 42`):

| Métrica | Valor |
|---|---|
| MAE entre sintética e captura | 55,79 |
| MSE entre sintética e captura | 4591,45 |
| Ruído estimado (média / desvio) | −99,56 / 22,99 |
| Simulação: MSE / PSNR | 1553,33 / 16,22 dB |
| Largura de transição da borda (Δx 10–90%) | 9 px |

MAE e MSE coincidem com `evidencias/log_execucao_real.txt`. A média do "ruído" muito negativa mostra que a diferença entre foto e modelo é dominada por mudança de brilho/exposição, e não só por ruído aleatório; por isso a simulação ainda fica em torno de 16 dB de PSNR.

As figuras de `evidencias/` e os valores de ruído e Δx do log (−107,64 / 22,27 e 29 px) vêm de uma execução com parâmetros diferentes (o gráfico de ESF, por exemplo, cobre 100 px). O script versionado usa a linha 128, colunas 100–150, e a região de ruído [20:100, 20:100].

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
