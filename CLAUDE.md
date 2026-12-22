# Jogo Roblox

Um jogo de Roblox feito por uma criança de 10 anos com um adulto ao lado. Fale de um jeito simples, em português, e explique o que mudou com palavras fáceis.

## Como o projeto funciona

- `jogo.rbxlx` é o jogo inteiro, salvo pelo Roblox Studio em XML.
- As mudanças no jogo passam pelo servidor MCP `Roblox_Studio` (`execute_luau`, `multi_edit`, `script_read`, `save_place`...). O Studio precisa estar aberto com `jogo.rbxlx`.
- Para gravar no arquivo, use `save_place`. Nunca publique o jogo na Roblox.

## Git: sempre o do WSL

O Windows não tem Git instalado. Rode o Git do WSL (Arch) sempre assim:

```powershell
wsl -e git -C "/mnt/c/Users/Kevin Marangoni/source/jogo-roblox" status
```

No WSL, a pasta também aparece em `~/projects/jogo-roblox`.

## Ao terminar algo que a criança pediu

1. `save_place` para gravar `jogo.rbxlx`.
2. Commit pelo WSL com uma mensagem curta em português que diga o que mudou no jogo (ex.: "Adiciona plataforma que faz pular alto").
3. Não faça push sem o adulto pedir.

## Voltar atrás

- Uma mudança que ainda não foi salva: Ctrl+Z no Studio.
- Uma versão de um commit: feche o jogo no Studio (`close_place`), rode `git restore jogo.rbxlx` ou `git checkout <commit> -- jogo.rbxlx` e abra de novo (`open_place`).
