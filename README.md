# Idiomai: os dados

O conteúdo que a IA gerou para o Idiomai, um app de prática de inglês para brasileiros: o banco e a mídia, para usar
com o código do [repositório do Idiomai](https://github.com/facinatecnologia/idiomai).

| | |
|---|---|
| Banco | um dump do Postgres 18 (109 MB): 271 aulas, 257 salas de aula, 262 livros, 342 episódios, 36 canções e 53 mil itens de treino |
| Mídia | 79.063 arquivos (3,83 GB): o áudio em WebM e Ogg (Opus) e as imagens em AVIF e WebP, com as chaves do bucket |

Os dois vêm num arquivo `.tar` cortado em 43 partes de 90 MB, em `partes/`, com o `SHA256SUMS` para conferir.

Não há dado de aluno: a única conta é o admin padrão, `admin@idiomai.local`, com a senha pública `admin12345`.

## Usar

Clone este repositório **dentro da pasta do código, com o nome `dados`**, e extraia de lá:

```bash
git clone https://github.com/facinatecnologia/idiomai-dados.git dados
(cd dados/partes && sha256sum -c --quiet SHA256SUMS) && echo "partes ok"
cat dados/partes/idiomai-dados.tar.* | tar -xf -
```

Saem `dados/idiomai.dump` e `dados/midia/`. No Windows, faça tudo no WSL 2: umas 7 mil imagens têm `:` no nome, que o
Windows não aceita no disco.

O resto está no [`guia/`](https://github.com/facinatecnologia/idiomai/tree/main/guia) do repositório do código:

- `guia/subir-o-projeto.md`: subir o app com Docker e carregar os dados;
- `guia/dados.md`: o que vem aqui e como carregar na máquina, no ambiente de desenvolvimento ou num servidor, com o
  banco num Postgres e a mídia num bucket S3 (R2, S3, B2…).

## Licença

CC0 (domínio público), menos as frases da Tatoeba e a lista de frequência do FrequencyWords, que seguem a licença de
origem. Os detalhes estão no `LICENSE-DADOS`.
