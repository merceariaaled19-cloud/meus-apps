# Meus Apps

Página de downloads grátis: **https://merceariaaled19-cloud.github.io/meus-apps/**

A página (`index.html`) não tem nenhum app escrito dentro dela. Ela lê o arquivo
`apps.json` toda vez que abre (sem cache) e monta os cartões sozinha.
**Para adicionar ou atualizar um app, mexa só no `apps.json` e nos arquivos — nunca no HTML.**

## Pastas

| Pasta      | O que vai nela                                  |
|------------|-------------------------------------------------|
| `apk/`     | APKs Android (nome fixo, sem versão: `MeuApp.apk`) |
| `windows/` | Programas Windows (.exe) e LEIA-ME               |
| `icons/`   | Ícones PNG quadrados (144–512 px)                |

Use nome de arquivo **fixo** (sem número da versão). Assim o link de download nunca muda:
para atualizar, troque o arquivo e mude só `"versao"` no `apps.json`.

## Formato do `apps.json`

```json
{
  "titulo": "Meus Apps",
  "subtitulo": "Texto embaixo do título",
  "atualizado": "AAAA-MM-DD",
  "secoes": [
    { "id": "apps",  "titulo": "Apps" },
    { "id": "donos", "titulo": "Para donos de loja / administradores" }
  ],
  "apps": [
    {
      "id": "meu-app",
      "secao": "apps",
      "nome": "Meu App",
      "versao": "1.0",
      "icone": "icons/meu-app.png",
      "emoji": "📱",
      "descricao": "Uma linha dizendo o que o app faz.",
      "apk": "apk/MeuApp.apk",
      "apk_nota": "Texto do botão Android quando não há APK",
      "web": "https://endereco-da-versao-web/",
      "iphone": "https://endereco-para-iphone/",
      "iphone_nota": "Texto do botão iPhone quando não há versão web",
      "windows": [ { "rotulo": "Windows (64 bits)", "arquivo": "windows/MeuApp.exe" } ],
      "oculto": false
    }
  ]
}
```

| Campo         | Obrigatório | O que faz |
|---------------|-------------|-----------|
| `id`          | sim | Identificador único (letras minúsculas e hífen). |
| `secao`       | sim | `id` de uma das `secoes` (ex.: `apps` ou `donos`). Desconhecida → vai para a 1ª seção. |
| `nome`        | sim | Nome mostrado no cartão. |
| `versao`      | sim | Ex.: `"1.5"`. Use `"web"` se for só site. |
| `descricao`   | sim | Uma linha curta. |
| `icone`       | não | Caminho do PNG em `icons/`. Sem ícone (ou se falhar) → usa `emoji`. |
| `emoji`       | não | Emoji reserva do ícone. |
| `apk`         | não | Caminho do APK em `apk/`. `null` → botão "Android / TV Box" fica cinza. O tamanho aparece sozinho. |
| `apk_nota`    | não | Texto do botão Android cinza (padrão "Sem APK para Android"). |
| `web`         | não | Versão web. Mostra "Abrir no navegador" e é usada no botão "iPhone". |
| `iphone`      | não | Link diferente para iPhone; `false` esconde o iPhone mesmo com `web`. Padrão = `web`. |
| `iphone_nota` | não | Texto do botão iPhone cinza (padrão "Não disponível para iPhone"). |
| `windows`     | não | Lista de downloads Windows: `{ "rotulo", "arquivo" }`. |
| `oculto`      | não | `true` esconde o app sem apagar a entrada. |

A ordem dos cartões é a ordem no `apps.json`.

## Como adicionar um app novo

1. Confira que o APK não tem dados pessoais (nome, telefone, endereço, e-mail) — inclusive no certificado de assinatura.
2. Envie o APK para `apk/NomeDoApp.apk` (e o ícone para `icons/nome-do-app.png`, opcional).
3. Adicione uma entrada em `apps.json` dentro de `"apps"` (copie uma existente) e mude `"atualizado"`.
4. Faça o commit na branch `main`. Em 1–2 minutos o GitHub Pages publica e a página já mostra o app.

## Como atualizar um app

1. Substitua o arquivo em `apk/` pelo novo (mesmo nome).
2. Mude `"versao"` (e `"atualizado"`) no `apps.json`. Commit. Pronto.

> O APK novo precisa ser assinado com a **mesma chave** da versão anterior para instalar por cima no aparelho.
