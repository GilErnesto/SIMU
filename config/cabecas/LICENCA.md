# Cabeças de tipo (`.npz`)

Regressões logísticas treinadas sobre embeddings CLIP de recortes de imagens de rua. Cada ficheiro é uma cabeça que escolhe o tipo de um elemento detetado.

| Ficheiro | Categoria |
|---|---|
| `tipo_sinal.npz` | sinais (stop, cedência, proibição...) |
| `tipo_iluminacao.npz` | luz (candeeiro ou poste de luz) |
| `tipo_residuos.npz` | resíduos (contentor, ecoponto...) |

## Licença

**Uso não comercial.** Os dados de treino incluem recortes de:

- Mapillary Vistas v2.0, CC BY-NC-SA 4.0.
- Imagens e deteções do Mapillary, CC BY-SA 4.0.
- Open Images V7, imagens CC BY 2.0 e caixas CC BY 4.0.

Como o Vistas é não comercial e partilha igual, as cabeças herdam: uso não comercial, atribuição, mesma licença (CC BY-NC-SA 4.0). Cada ficheiro contém só pesos, sem imagens.

A atribuição de cada imagem de treino está no `atribuicao.csv` de cada dataset em `data/` (fora do git).

## Uso

O pipeline lê as cabeças de `models/`. Para usar estas: `cp config/cabecas/*.npz models/`.

Os pesos do detetor (`models/detetor.pt`, YOLO, AGPL-3.0) **não** vão para o git.
