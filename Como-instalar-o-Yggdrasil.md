O Yggdrasil só precisa do **Python 3.9 ou mais novo**. Não há mais nada para instalar.

## 1. Baixar
Na página do repositório, clique em **Releases** (coluna da direita) e baixe o **Yggdrasil-1.0.zip**. Extraia numa pasta sua, por exemplo `Documentos/Yggdrasil`.

> Escolha uma pasta definitiva: seus dados vão ficar nela.

## 2. Instalar

### Windows
1. Dê dois cliques em `windows\instalar.bat`.
2. Se faltar o Python, ele oferece instalar pelo winget ou abre o site python.org. Ao instalar pelo site, marque **"Add python.exe to PATH"**.
3. Ele cria o atalho **Yggdrasil** na Área de Trabalho e no Menu Iniciar e pergunta se o Yggdrasil deve iniciar junto com o Windows.

Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações > Executar assim mesmo**. O aviso aparece porque o programa não é assinado.

### Linux (Ubuntu, Mint, Zorin, Fedora…)
No terminal, dentro da pasta do Yggdrasil:
```
bash linux/instalar.sh
```
Procure **Yggdrasil** no menu de aplicativos. Para ele subir sozinho ao entrar no sistema:
```
bash linux/instalar.sh --iniciar-junto
```
Se faltar o Python: `sudo apt install python3` (Ubuntu, Mint, Zorin) ou `sudo dnf install python3` (Fedora).

### macOS
1. Instale o Python em [python.org/downloads/macos](https://www.python.org/downloads/macos/).
2. Dê dois cliques em `mac/Yggdrasil.command`. Na primeira vez, use **botão direito > Abrir**.

### Sem instalar (qualquer sistema)
```
python3 servidor.py --abrir
```

## 3. Abrir
Pelo atalho, abre uma janela (o servidor) e o painel no navegador, em **http://localhost:8090**. Fechar a janela desliga o Yggdrasil.

Dica: coloque `http://localhost:8090` como página inicial do navegador.

Próximo passo: [Primeiro acesso e perfis](Primeiro-acesso-e-perfis).

## Desinstalar
- Windows: `windows\instalar.bat -desinstalar`
- Linux: `bash linux/instalar.sh --desinstalar`

Isso tira só os atalhos. Para apagar tudo, apague a pasta. Se quiser guardar seus dados, copie antes `dados.json` e a pasta `perfis/`.
