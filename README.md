# Whisper Docker

API de transcrição de áudio (speech-to-text) local, rodando via Docker com aceleração de GPU
NVIDIA, expondo um endpoint HTTP compatível com a API da OpenAI para ser consumida por outras
aplicações — como plugins de transcrição do Obsidian.

## Descrição

Este projeto sobe um serviço único via Docker Compose, baseado na imagem pública
[`fedirz/faster-whisper-server`](https://github.com/fedirz/faster-whisper-server) (build `-cuda`),
que empacota o [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (implementação do Whisper
sobre CTranslate2) atrás de uma API REST compatível com o formato `/v1/audio/transcriptions` da
OpenAI. Não há código de aplicação neste repositório — apenas a configuração de infraestrutura
(Compose + variáveis de ambiente) necessária para servir o modelo localmente usando a GPU da máquina.

## Objetivo

Oferecer transcrição de áudio via Whisper **rodando 100% localmente** (sem depender da API paga da
OpenAI e sem enviar áudio para serviços externos), aproveitando uma GPU local (testado com uma
NVIDIA GTX 1060 6GB) para acelerar a inferência. O acesso é feito exclusivamente por API HTTP,
para ser consumido por outras aplicações na rede — o caso de uso principal é integração com
plugins de transcrição do Obsidian, mas qualquer cliente compatível com a API de áudio da OpenAI
funciona apontando a base URL para este serviço.

Modelos alvo para teste/uso: `small`, `medium` e `large-v3`.

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) e [Docker Compose](https://docs.docker.com/compose/) (plugin `docker compose`)
- GPU NVIDIA com driver instalado no host
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) configurado, para que o Docker consiga repassar a GPU ao container

## Como executar

1. Clone o repositório e entre na pasta:

   ```bash
   git clone <url-deste-repositorio>
   cd whisper-docker
   ```

2. Copie o arquivo de exemplo de variáveis de ambiente e ajuste se necessário:

   ```bash
   cp .env.example .env
   ```

   Variáveis disponíveis:

   | Variável                | Padrão                          | Descrição                                                                 |
   |--------------------------|----------------------------------|-----------------------------------------------------------------------------|
   | `WHISPER_PORT`           | `8001`                          | Porta exposta no host para a API. Ajuste se já houver algo usando a porta. |
   | `WHISPER_MODEL`          | `Systran/faster-whisper-small`  | Modelo (repositório HuggingFace CTranslate2). Também aceita `*-medium` e `*-large-v3`. |
   | `WHISPER_COMPUTE_TYPE`   | `float16`                       | Precisão de inferência: `float16` (recomendado em GPU), `int8` ou `float32`. |

   > Uma GPU de 6GB de VRAM (ex: GTX 1060) comporta bem os modelos `small` e `medium`. O modelo
   > `large-v3` pode ficar no limite ou não caber dependendo do `WHISPER_COMPUTE_TYPE` escolhido —
   > prefira `int8` para reduzir o uso de VRAM se for testá-lo.

3. Suba o serviço:

   ```bash
   docker compose up -d
   ```

   Na primeira execução, o modelo é baixado do HuggingFace e fica em cache no volume Docker
   `whisper-models` — subidas seguintes reaproveitam o cache.

4. Acompanhe os logs até o serviço ficar pronto:

   ```bash
   docker compose logs -f whisper
   ```

5. Verifique se a API está no ar:

   ```bash
   curl http://localhost:8001/health
   curl http://localhost:8001/v1/models
   ```

## Uso da API

A API segue o formato da OpenAI para transcrição de áudio. Exemplo com `curl`:

```bash
curl -s http://localhost:8001/v1/audio/transcriptions \
  -F "file=@audio.mp3" \
  -F "model=Systran/faster-whisper-small"
```

Qualquer cliente/plugin compatível com a API de áudio da OpenAI pode ser apontado para
`http://<host>:8001` (ajustando `<host>` e a porta conforme seu `.env`), sem necessidade de chave de
API válida — o servidor não faz validação de autenticação, mas alguns clientes exigem o campo
preenchido com qualquer valor não vazio.

## Parar o serviço

```bash
docker compose down
```

Para remover também o cache de modelos baixados:

```bash
docker compose down -v
```

## Estrutura do repositório

```
.
├── docker-compose.yml   # definição do serviço Whisper (imagem, GPU, env, volume)
├── .env.example          # template de variáveis de ambiente
└── CLAUDE.md              # guia de arquitetura para uso com Claude Code
```
