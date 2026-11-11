O Yggdrasil roda no PC, e o celular abre ele pelo **wifi de casa**. Fora de casa, só com uma VPN (veja no fim).

## 1. Preparar (no PC)
1. Coloque **PIN em todos os perfis** (Ajustes > Perfis). Sem isso, a rede não liga.
2. Vá em **Ajustes > Endereços** e ligue **Deixar outros aparelhos da rede abrirem o Yggdrasil**.
3. **Reinicie o Yggdrasil** (feche e abra de novo).
4. Em Ajustes > Endereços aparece o endereço **na rede**, por exemplo `http://192.168.0.10:8090/`.

> A conexão na rede é http, sem criptografia. Use só em rede de confiança (de casa), nunca em wifi público.

## 2. Abrir no navegador do celular
Com o celular no mesmo wifi, abra o endereço da rede. Escolha o seu perfil e digite o PIN.

Se não abrir:
- **Windows:** quando o Windows perguntar sobre o firewall, permita o Python em **redes privadas**.
- **Linux com firewall (ufw):** `sudo ufw allow 8090/tcp`
- Confira se o celular não está nos dados móveis.

## 3. App Android (opcional)
O app abre o Yggdrasil em tela cheia e **avisa mesmo fechado**: email novo, compromisso chegando e cada compilado das newsletters. Ele confere o PC a cada ~15 minutos.

1. Baixe o **Yggdrasil.apk** na página de Releases do repositório, ou abra o Yggdrasil no celular e vá em **Ajustes > App Android > Baixar o APK**.
2. Instale. O Android vai pedir para permitir instalar de fontes desconhecidas.
3. Ao abrir, digite o endereço do PC (pode ser só o número, como `192.168.0.10`).
4. Permita as notificações e, quando ele pedir, tire o app da **otimização de bateria**, senão o Android pode parar os avisos.

> **Brasil:** desde 30/09/2026, o Android só instala normalmente APK de desenvolvedor verificado. Se o celular bloquear, o caminho é o "fluxo avançado" do Android (opção nas Opções do desenvolvedor, com espera de 24 h) ou instalar pelo PC com `adb install Yggdrasil.apk`.

## Fora de casa
Não abra a porta no roteador. Use uma VPN como o [Tailscale](https://tailscale.com) (grátis para uso pessoal): instale no PC e no celular, e use o endereço do Tailscale do PC no lugar do IP do wifi.

## O IP mudou e o celular parou de achar
O roteador pode trocar o IP do PC depois de reiniciar. Confira o endereço novo em Ajustes > Endereços e atualize no app em **Ajustes > App Android > Endereço do servidor e bateria**.
