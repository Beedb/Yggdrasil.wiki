O compilado lê as newsletters e boletins que chegaram e o **Gemini** (IA do Google) junta tudo por assunto num texto curto. A mesma notícia em várias newsletters vira um item só, com as fontes clicáveis. Embaixo vem o que os outros emails pedem para você fazer.

## Antes de começar: a chave precisa ser paga
Os [termos da API do Gemini](https://ai.google.dev/gemini-api/terms) **proíbem mandar dados pessoais, como emails, no uso gratuito**, e no uso gratuito o Google pode ler o conteúdo para melhorar os produtos dele. Por isso, use uma chave de um projeto **com faturamento ativo**. Cada compilado custa centavos.

A assinatura do app Gemini (Google One) **não** inclui a API.

## 1. Criar a chave
1. Entre em [aistudio.google.com/apikey](https://aistudio.google.com/apikey) e crie uma chave.
2. Ative o **faturamento** no projeto dessa chave (o AI Studio mostra o botão para configurar).
3. Copie a chave.

## 2. Ligar no Yggdrasil
Só o **perfil principal** faz isso.

1. Vá em **Ajustes > Compilado das newsletters (IA)**.
2. Cole a chave.
3. Marque o aviso de que o texto dos emails vai para o Google.
4. Escolha **A cada** (por exemplo, 6 horas) e **A partir de** (por exemplo, 00:00, para sair às 00h, 06h, 12h e 18h).
5. Marque **Fazer o compilado sozinho nesses horários** e clique em **Salvar**.

Para testar na hora, clique em **Compilar agora**.

## Como funciona
- O compilado aparece na tela de **Email** e no cartão do início.
- Junta todas as contas de email do perfil.
- Se o PC estiver desligado num horário, ele faz assim que o Yggdrasil abrir, cobrindo o tempo que ficou de fora (até 2 dias).
- A chave fica só no arquivo `ia-config.json` do seu PC, e os compilados na pasta `resumos/`.
- A IA pode errar: clique na fonte para ler o original.

## Problemas
- **"O Google recusou a chave":** confira se copiou a chave inteira e se ela não foi apagada no AI Studio.
- **Compilado vazio:** não chegou newsletter no período.
- **Erro de cota ou limite:** confira o faturamento do projeto no AI Studio.
