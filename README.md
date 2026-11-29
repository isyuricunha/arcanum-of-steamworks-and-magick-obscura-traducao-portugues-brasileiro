# Tradução em Português Brasileiro para Arcanum: Of Steamworks and Magick Obscura

> **Participe da comunidade no Discord:** <https://discord.gg/uFEwSMwUYb>

Tradução completa do Arcanum para PT-BR: diálogos, interface, regras e, a partir da
[v1.0.8](https://github.com/isyuricunha/arcanum-of-steamworks-and-magick-obscura-traducao-portugues-brasileiro/releases/tag/v1.0.8),
os textos de módulo que ficavam em inglês (livros, jornais, boatos, bilhetes, placas,
telegramas e diário de missões).

## O que está traduzido

- **Diálogos** (`dlg/`): todos os personagens do jogo
- **Interface e mensagens** (`mes/`): menus, combate, inventário, opções e telas do sistema
- **Regras** (`rules/`): descrições e mensagens dos sistemas do jogo
- **Textos de módulo** (`mes/`): livros, jornais de Tarant e Vendigroth, boatos entre NPCs
  (com concordância ajustada pelo gênero de quem fala e de quem ouve), bilhetes, placas de
  altar, telegramas, log de missões, bênçãos, maldições, descrições de área e efeitos de item

Os textos de módulo foram escritos sobre o Unofficial Arcanum Patch 2.0.2, com a mesma
terminologia da tradução base (Dama Prateada, Submundo dos Ladrões, Clã da Montanha Negra,
Mão Molocheana), e validados contra o original: prefixos de fonte e alinhamento, quebras de
linha, tokens `%s`/`%d` e entradas vazias de propósito batem com o inglês. Enigmas que
dependiam de trocadilhos em inglês foram reescritos como enigmas em português.

## Limitações conhecidas

- Alguns textos ainda exibem marcadores internos de tradução (por exemplo, `<<<PH1>>>` em
  reações de raça e alguns diálogos). A correção desses pontos está em avaliação.
- A tradução cobre o módulo principal (Arcanum). Os módulos extras que o UAP adiciona,
  como as mini-campanhas do DLC oficial, não estão incluídos.

## Requisitos

1. **Arcanum: Of Steamworks and Magick Obscura**, versão em inglês do jogo
2. **Recomendado:** [Unofficial Arcanum Patch (UAP) 2.0.2](https://terra-arcanum.com/drog/uap.html),
   do Drog Black Tooth. A tradução dos textos de módulo foi feita sobre essa versão
3. Um descompactador: [7-Zip](https://www.7-zip.org/) (recomendado), WinRAR ou o do Windows

## Instalação

### 1. Baixe a tradução

Baixe o `translated_ptbr.7z` (ou `translated_ptbr.zip`) na página de
[releases](https://github.com/isyuricunha/arcanum-of-steamworks-and-magick-obscura-traducao-portugues-brasileiro/releases).

### 2. Extraia o arquivo

Extraia com o 7-Zip ("Extrair aqui"). Vai aparecer uma pasta `translated_ptbr` com três
subpastas: `dlg`, `mes` e `rules`.

### 3. Localize a pasta do jogo

- **Steam:** `...\steamapps\common\Arcanum\Arcanum` (repare na segunda pasta `Arcanum`,
  a de dentro, que contém `data` e `modules`)
- **GOG:** a pasta escolhida na instalação, por exemplo `C:\GOG Games\Arcanum`

Pelo Steam: botão direito no jogo, Gerenciar, Procurar arquivos locais, e entre na pasta
`Arcanum` de dentro.

### 4. Copie as pastas para `data`

Copie o conteúdo de `translated_ptbr` para a pasta `data` do jogo:

- `translated_ptbr\dlg` para `<jogo>\data\dlg`
- `translated_ptbr\mes` para `<jogo>\data\mes`
- `translated_ptbr\rules` para `<jogo>\data\rules`

Quando o Windows perguntar sobre substituir arquivos, escolha substituir todos.

### 5. Usuários do UAP: passo extra para os textos de módulo

Com o UAP 2.0.2 instalado, o arquivo `modules\Arcanum.PATCH1` do patch tem prioridade sobre
`data\mes`, e os textos de módulo (livros, boatos, jornais e afins) podem continuar em
inglês. Nesse caso, copie o conteúdo de `translated_ptbr\mes` também para
`<jogo>\modules\Arcanum\mes`, criando a pasta se ela não existir.

Sem o UAP, esse passo não é necessário. Com o UAP, ele costuma ser obrigatório.

### 6. Limpe o cache se algo não mudar

O jogo guarda cache de textos e mapas. Se alguns textos continuarem em inglês depois da
instalação, execute o `CleanCache.bat` na pasta do jogo e abra o jogo de novo.

### 7. Jogue

Recomendado começar um jogo novo: o UAP avisa que saves antigos são incompatíveis, e os
textos de módulo aparecem conforme você avança no jogo.

Se a instalação deu certo, os menus do jogo já abrem em português.

## Solução de problemas

- **Alguns textos continuam em inglês** → faça o passo 5 (copiar `mes` também para
  `modules\Arcanum\mes`) e rode o `CleanCache.bat` antes de testar de novo
- **Um texto em português parece truncado ou com marcadores** → pode ser uma limitação
  conhecida (veja acima); para textos que não atualizaram, rode o `CleanCache.bat`
- **O jogo não abre pelo Steam depois do UAP** → comportamento documentado do patch: use o
  atalho criado pelo instalador do UAP, ou desative o overlay do Steam
- **Não encontro a pasta do jogo** → procure a pasta que contém `data` e `modules`; no
  Steam, é a pasta `Arcanum` de dentro de `steamapps\common\Arcanum`
- **Arquivo corrompido** → baixe novamente e extraia com o 7-Zip

## Créditos

- [Yuri Cunha](https://github.com/isyuricunha) (isyuricunha): tradução base
  (diálogos, interface e regras)
- [raphaborralho](https://github.com/raphaborralho): textos de módulo da v1.0.8
  ([PR #1](https://github.com/isyuricunha/arcanum-of-steamworks-and-magick-obscura-traducao-portugues-brasileiro/pull/1)),
  incluindo os enigmas reescritos em português
- [Drog Black Tooth](https://terra-arcanum.com/drog/uap.html) e a comunidade Terra-Arcanum
  pelo Unofficial Arcanum Patch

## Doações

Se a tradução te ajudou, você pode apoiar o projeto via PIX:

**Chave PIX:** `pix@yuricunha.com`

## Licença

Este projeto está licenciado sob a [AGPL-3.0](LICENSE). Você pode usar, modificar e
distribuir livremente, mantendo a mesma licença e os devidos créditos.

## Links

- [Releases](https://github.com/isyuricunha/arcanum-of-steamworks-and-magick-obscura-traducao-portugues-brasileiro/releases)
- [Repositório](https://github.com/isyuricunha/arcanum-of-steamworks-and-magick-obscura-traducao-portugues-brasileiro)
- [Discord da comunidade](https://discord.gg/uFEwSMwUYb)
- [Unofficial Arcanum Patch](https://terra-arcanum.com/drog/uap.html)
