## Dados e decisões

- MAESTRO local: 1.276 entradas e 1.276 MIDIs presentes. O catálogo inteiro é
  explorado, mas apenas um MIDI MAESTRO é aberto para a demonstração inicial.
- ASAP: download seletivo, com cache em `dados/asap`, fixado no commit
  `afc815c75c42e83a79c03feb6da8a35e77d4c6b8` (v1.2). O JSON de anotações ocupa
  aproximadamente 45 MB. Não é necessário baixar áudio nem clonar todo o dataset.
- Amostra padrão: 16 performances, oito obras, Haydn/Mozart/Chopin/Schumann.
  Os limites e compositores são editáveis na preparação.
- A auditoria de anotações encontrou 911 performances estruturalmente elegíveis,
  31 sem alinhamento válido e 125 com `bR`/tipo que requer revisão. Elegibilidade
  estrutural não substitui validação musical.
- NOMML segue a Heurística 2 do artigo GigaMIDI fornecido em `Referencias`, pp. 9–10.
  A definição distinta de NONML não foi localizada. NOMML mede alinhamento a grades
  de ticks e não é uma medida direta da quantidade de rubato.
- Beethoven, Schubert e outros casos de transição ficam sinalizados; arranjos e
  casos ambíguos são excluídos do recorte binário conservador.
- O split mantém cada obra inteira em treino ou teste. SVM e Random Forest são
  apenas preparados; nenhum modelo é treinado.

O leitor MIDI emite avisos sobre armaduras de clave fora da trilha 0 nos scores.
Os tipos de eventos são auditados, os avisos permanecem visíveis e eventos de tempo
fora dessa trilha bloqueiam a análise. Valores extremos nas curvas são localizados
em tabelas e gráficos, sem remoção automática.

## Reexecução e arquivos

Na raiz `TCC`, para validar as propriedades matemáticas e executar todas as células:

```powershell
.\.venv\Scripts\python.exe projeto\validar_notebook.py
```

`requirements.txt` declara as dependências; `requirements-lock.txt` registra as
versões do ambiente usado (inclui ferramentas auxiliares de leitura de PDF).
Para recriar o ambiente, use um Python instalado:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r projeto\requirements-lock.txt
```

Se o shim do pyenv ainda não estiver configurado, substitua `python` pelo caminho
do executável instalado. Não é necessário registrar um kernel global para usar
o interpretador `.venv` no VS Code.

O notebook já foi gerado. `gerar_notebook.py` é sua fonte de manutenção e
**reescreve o notebook, apagando edições manuais e saídas anteriores**. Use-o apenas
para aplicar mudanças nessa fonte; depois execute a validação novamente.

Em `resultados/` ficam features, classes, beats, curvas, intervalos da amostra,
auditorias, falhas explícitas, partição por obra e `execucao.json` com parâmetros,
hash do CSV MAESTRO e versões. URLs e hashes dos arquivos baixados estão em
`dados/asap/manifesto.json`. Após preencher o cache, altere `BAIXAR_ASAP=False`
na preparação para impedir novos downloads.

As verificações cobrem exemplos conhecidos de NOMML, invariância à escala de ticks,
conversão de beats compostos, referência temporal constante, invariância dos desvios
a deslocamento/dilatação global, rejeição de alinhamentos inválidos e ausência de
obras compartilhadas entre treino e teste. A execução integral verifica o fluxo real.

## Limites científicos

Os descritores ainda incluem fermatas e mudanças escritas de andamento. A pequena
amostra foi escolhida por conveniência, favorecendo obras curtas. NOMML saturou em
12 nas 16 performances analisadas. Nenhum resultado sustenta, nesta etapa, uma
conclusão geral sobre diferenças de rubato entre períodos. O próximo experimento
deve revisar musicalmente os extremos e ampliar a diversidade de obras.
Em particular, `Schumann/Kreisleriana/7/JohannsonP08.mid` contém um intervalo
anotado de uma semínima em 0,036058 s, que produz cerca de 1.664 semínimas/min.
O notebook localiza e preserva esse caso suspeito; ele precisa de revisão antes
de usar a tabela provisória em treinamento.


Fontes: [MAESTRO](https://magenta.withgoogle.com/datasets/maestro),
[ASAP v1.2](https://github.com/fosfrancesco/asap-dataset/tree/v1.2),
[GigaMIDI](https://doi.org/10.5334/tismir.203). O notebook inclui as referências
locais e as justificativas metodológicas junto às etapas correspondentes.
