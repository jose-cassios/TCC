# TCC: rubato e expressividade temporal

## Primeira execução após clonar

Requisitos: Python 3.10–3.13, internet na primeira execução e aproximadamente
250 MB livres para os dados MIDI e o cache. A instalação do ambiente Python ocupa
espaço adicional.

Na raiz do repositório, crie um ambiente e instale as dependências:

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r projeto\requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab projeto\rubato_exploratorio.ipynb
```

**Linux ou macOS:**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r projeto/requirements.txt
.venv/bin/python -m jupyter lab projeto/rubato_exploratorio.ipynb
```

No VS Code, selecione `.venv` como kernel e abra o mesmo notebook. Ao executar
**todas as células, de cima para baixo**, a primeira célula instala dependências
de análise ausentes no kernel. Jupyter ou a extensão de notebooks do editor precisa
estar disponível para abrir e executar o `.ipynb`.

## Dados e downloads

- O notebook usa MAESTRO v3.0.0 em formato somente MIDI. Se os arquivos ainda não
  estiverem no projeto, baixa o arquivo oficial de aproximadamente 56 MB, verifica
  o SHA-256 publicado, extrai os 1.276 MIDIs e busca o CSV de metadados. Não baixa o
  arquivo completo com áudio, que tem cerca de 101 GB (120 GB extraído).
- Baixa metadados e anotações JSON do ASAP v1.2, fixados em um commit específico.
  Depois baixa apenas score, MusicXML e MIDI das performances selecionadas; não baixa
  áudio nem o corpus completo.
- Os arquivos baixados ficam em `projeto/dados/`; A cada execução, arquivos
  válidos no cache são reutilizados. `MAESTRO_DIR` pode apontar para outra cópia
  local do MAESTRO.
- Na primeira execução, acesso à internet, disponibilidade dos servidores upstream
  e espaço livre são necessários. Depois de preencher o cache, o notebook pode ser
  executado sem rede se todos os arquivos necessários à seleção continuarem no cache.

O MAESTRO é distribuído sob CC BY-NC-SA 4.0. Observe a licença, atribuição e
restrições de uso não comercial ao compartilhar dados ou resultados derivados.

Fontes: [MAESTRO](https://magenta.tensorflow.org/datasets/maestro),
[ASAP v1.2](https://github.com/fosfrancesco/asap-dataset/tree/v1.2) e
[artigo GigaMIDI](https://doi.org/10.5334/tismir.203).
