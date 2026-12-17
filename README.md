# HD Admin TvX — atualizações

Site estático e fonte pública do histórico de versões do HD Admin TvX. O site lê o mesmo JSON público que pode ser consumido por clientes externos.

## Endpoints e arquivos

- Site: https://tavoxxdev.github.io/hd-admin-tvx-atualizacoes/
- API JSON (arquivo estável): https://raw.githubusercontent.com/TavoxxDev/hd-admin-tvx-atualizacoes/main/data/releases.json
- Arquivo fonte: `data/releases.json`
- Interface: `index.html` (HTML, CSS e JavaScript nativos; sem bibliotecas externas)

O caminho `/data/releases.json` é a API pública estável. Leia por HTTP GET; clientes devem tolerar versões futuras de `schemaVersion` e campos adicionais.

## Esquema JSON v1

- `schemaVersion` (integer): versão do contrato do documento, atualmente `1`.
- `product` (object): `name` e `description` do produto.
- `versions` (array): versões em ordem mais recente primeiro.
  - `version` (string): identificador exibido, por exemplo `1.1`.
  - `date` (string): data civil ISO 8601 `YYYY-MM-DD`, sem horário/fuso.
  - `messages` (object): texto por idioma, com chaves de idioma ISO 639-1 (`pt`, `en`, `es`, `ru`, `de`).

## Como publicar uma atualização

Edite `data/releases.json` na branch `main` e adicione um objeto a `versions`. Mantenha `schemaVersion` em `1` enquanto a estrutura for compatível e coloque a atualização mais recente no início. Um commit na branch publicada atualiza o JSON e o site; o Pages pode levar alguns instantes para propagar. Para preservar o contrato da API, não renomeie o arquivo nem os campos documentados.
