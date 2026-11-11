O Outlook (Outlook.com, Hotmail, Live e Microsoft 365) usa o login da Microsoft. Para isso, você precisa registrar **um app seu, de graça**, no Microsoft Entra. Isso é feito uma vez só.

> Se preferir algo mais simples e o seu Outlook aceitar IMAP, use [Gmail e outros](Como-conectar-o-Gmail-e-outros-emails) com o servidor `outlook.office365.com`.

## 1. Registrar o app no Microsoft Entra
1. Entre em [entra.microsoft.com](https://entra.microsoft.com) com a sua conta Microsoft.
2. Vá em **Applications > App registrations > New registration**.
3. **Name:** `Yggdrasil` (ou o que quiser).
4. **Supported account types:** escolha **contas em qualquer diretório organizacional e contas pessoais da Microsoft**.
5. Deixe **Redirect URI** vazio e clique em **Register**.
6. Na página do app, copie o **Application (client) ID**.
7. Em **Authentication**, ligue **Allow public client flows** e salve.
8. Em **API permissions > Add a permission > Microsoft Graph > Delegated permissions**, adicione:
   - `User.Read`
   - `Mail.ReadWrite`
   - `Mail.Send`
   - `offline_access`

## 2. Dizer ao Yggdrasil qual é o app
Na pasta do Yggdrasil, crie um arquivo chamado `email-config.json` com:
```json
{"client_id": "COLE-AQUI-O-CLIENT-ID", "tenant": "common"}
```
Reinicie o Yggdrasil (feche e abra de novo).

## 3. Conectar a conta
1. Vá em **Email** e clique em **Conectar Outlook**.
2. O Yggdrasil mostra um **código** e um link. Abra o link, digite o código e entre com a sua conta.
3. Aceite as permissões. A caixa de entrada aparece sozinha.

Para mais contas: Email > Contas > **+ Outlook**.

## Problemas
- **O botão "Conectar Outlook" não aparece:** o `email-config.json` está faltando, com outro nome (cuidado com `.json.txt` no Windows) ou com o client_id vazio.
- **Conta de trabalho ou escola não consegue entrar:** algumas empresas bloqueiam apps que não foram verificados. Fale com o TI ou use uma conta pessoal.
- **Conta aparece como "só leitura":** clique em **liberar envio** e entre de novo.
