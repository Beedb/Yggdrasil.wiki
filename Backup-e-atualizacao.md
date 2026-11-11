## Onde ficam os dados
Tudo fica na pasta do Yggdrasil:

| Arquivo ou pasta | O que tem |
| --- | --- |
| `dados.json` | Links, grupos, agenda, tarefas, notas e ajustes do perfil principal |
| `perfis/` | Os dados dos outros perfis |
| `perfis.json` | A lista de perfis (o PIN só como hash) |
| `backups/` | Uma cópia por dia, dos últimos 14 dias |
| `email-contas/` | Logins do email (**segredo**) |
| `ia-config.json` | Chave do Gemini (**segredo**) |
| `resumos/` | Os compilados das newsletters |

## Backup
- **Automático:** o Yggdrasil guarda uma cópia por dia em `backups/`.
- **Manual:** **Ajustes > Onde fica salvo > Baixar backup** baixa um arquivo com links, agenda, tarefas e notas do seu perfil.
- **Restaurar:** **Ajustes > Onde fica salvo > Restaurar backup** e escolha o arquivo.

Para levar tudo para outro PC, copie a pasta inteira do Yggdrasil.

## Atualizar para uma versão nova
1. Feche o Yggdrasil.
2. Baixe o zip novo em **Releases**.
3. Copie os arquivos do zip **por cima** da sua pasta, aceitando substituir.
4. Abra de novo.

O zip não tem nenhum arquivo de dados, então seus links, perfis, emails e chave continuam lá. Por segurança, faça um backup antes.

## Zerar
**Ajustes > Zerar > Apagar tudo** apaga links, eventos, tarefas e notas do perfil. Não tem volta: baixe um backup antes.
