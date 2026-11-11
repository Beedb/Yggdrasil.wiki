## Não abre / "Não consigo acessar esse site"
O servidor não está rodando. Abra pelo atalho **Yggdrasil**, ou na pasta rode `python3 servidor.py --abrir`.

## "A porta 8090 já está em uso"
O Yggdrasil já está aberto, ou outro programa usa a porta. Abra `http://localhost:8090`. Para usar outra porta:
- Linux/macOS: `YGG_PORTA=8091 python3 servidor.py --abrir`
- Windows: `set YGG_PORTA=8091` e depois `py servidor.py --abrir`

## Como desligar
Feche a janela do servidor. Se ele foi iniciado junto com o sistema (sem janela):
- Linux: `fuser -k 8090/tcp`
- Windows: no Gerenciador de Tarefas, finalize o **pythonw.exe**.

## "Falta o Python"
- Windows: rode `windows\instalar.bat` de novo, ou instale em python.org marcando **Add python.exe to PATH**.
- Linux: `sudo apt install python3`
- macOS: python.org/downloads/macos

## Abri o index.html direto e os dados sumiram
Aberto sem o servidor, os dados ficam só naquele navegador. Use sempre `http://localhost:8090`.

## O celular não abre
Veja [Usar no celular](Usar-no-celular): todos os perfis com PIN, rede ligada em Ajustes > Endereços, Yggdrasil reiniciado, firewall liberado e o celular no mesmo wifi.

## "Pela rede, o email só abre em perfil com PIN"
Coloque um PIN no seu perfil em Ajustes > Perfis.

## "Muitas tentativas. Espere…"
O PIN foi errado 5 vezes ou mais. Espere o tempo indicado; a espera dobra a cada novo erro.

## Esqueci o PIN
- **De um perfil que não é o principal:** o perfil principal pode trocar ou tirar o PIN dele em Ajustes > Perfis.
- **Do perfil principal:** feche o Yggdrasil, abra o `perfis.json` num editor de texto, troque o `"pin": {…}` do perfil principal por `"pin": null` e abra de novo. Depois crie um PIN novo.

## Email: "o provedor recusou o login"
Você usou a senha normal no lugar da **senha de app**, ou a senha de app foi apagada. Veja [Como conectar o Gmail e outros emails](Como-conectar-o-Gmail-e-outros-emails).

## O botão "Conectar Outlook" não aparece
Falta o `email-config.json`. Veja [Como conectar o Outlook](Como-conectar-o-Outlook).

## Ainda com problema?
Escreva para **ded.beed@outlook.com** contando o sistema (Windows, Linux, macOS), o que fez e a mensagem que apareceu. Falhas de segurança: mande por email, sem publicar os detalhes antes.
