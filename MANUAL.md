# Contacts to Projects: manual do usuário

Versão do aplicativo v2.20.6 · Dec 7, 2026

## Visão geral e primeiros passos

O Contacts to Projects reúne, em um só lugar, os seus projetos de clientes com atividades, histórico, oportunidades, contatos, arquivos e planos de ação.

1. Abra o aplicativo. Na primeira vez, o banco de dados é criado sozinho, com alguns registros de exemplo.
2. Clique em **+ Novo** na barra lateral e cadastre um projeto.
3. Selecione o projeto na lista e use as abas para registrar o andamento.
4. Volte à agenda com o botão **Resetar** para ver o que está pendente.

Regras que valem em todas as telas:

- Campos marcados com `*` são obrigatórios.
- Datas são digitadas no formato `aaaa/mm/dd`, por exemplo `2026/12/07`.

## Tela principal

A barra lateral à esquerda lista os projetos; a área central mostra a agenda ou o projeto selecionado.

### Barra lateral

- **Busca:** filtra a lista conforme você digita.
- **Todos / Favoritos:** alterna entre todos os projetos e os marcados como favoritos.
- **+ Novo:** cadastra um projeto.
- **● ao lado do nome:** atividade vencida ou oportunidade com status vermelho.
- **○ ao lado do nome:** o projeto pede atenção.

### Barra superior

Os ícones aparecem nesta ordem, da esquerda para a direita. Passe o mouse sobre um deles para ver o nome.

| Ícone | Abre |
| --- | --- |
| Visão geral | Resumo da carteira |
| Histórico de atividades | Linha do tempo de todos os projetos |
| Setores | Cadastro de setores |
| Países | Cadastro de países |
| Sobre o aplicativo | Versão e local do banco de dados |
| Informações de licença | Termos de uso |
| Enviar comentário | E-mail para relatar um problema ou sugerir melhoria |
| PT / EN | Troca o idioma |
| Sair | Fecha o aplicativo |

### Idioma

Clique em **PT/EN** para alternar entre português e inglês. A escolha fica gravada para a próxima abertura. Nomes cadastrados (projetos, países, setores) não são traduzidos.

## Projetos

Cada projeto representa um cliente ou iniciativa e reúne todos os registros das abas.

### Criar

1. Clique em **+ Novo**.
2. Preencha nome do projeto, cliente final, país, setor e resumo.
3. Clique em **Adicionar**.

E-mail e telefone não ficam no projeto: cadastre-os na aba **Contatos**.

### Consultar e atualizar

- Clique no projeto para ver os dados, a data de criação e a da última atualização.
- Use **Atualizar projeto** para mudar cliente final, país, setor ou resumo. O nome do projeto não é alterado.
- Marque **Favorito** e confirme para incluir o projeto no filtro de favoritos.

### Excluir

**Excluir projeto** pede confirmação e não pode ser desfeito. Ele apaga o projeto e tudo o que está ligado a ele: atividades, histórico, próximos passos, oportunidades, contatos, arquivos e planos de ação. Os arquivos do seu computador não são apagados, só o registro deles. Se houver outro projeto com o mesmo nome, os registros ligados são mantidos.

## Abas do projeto

Com um projeto selecionado, cada aba tem sua lista e os botões para incluir e remover registros. Excluir sempre pede confirmação.

| Aba | O que registrar | Ações |
| --- | --- | --- |
| Atividades | Tarefas com data | Adicionar, excluir, concluir atividade |
| Histórico | Reuniões, e-mails, ligações e notas | Adicionar, excluir, ver detalhes |
| Oportunidades | Negócios com receita e previsão de fechamento | Adicionar, atualizar, excluir |
| Próximos passos | O que fazer em seguida e quando | Adicionar, excluir |
| Contatos | Nome, cargo, e-mail e telefone | Adicionar, excluir, copiar e-mail |
| Arquivos | Links ou arquivos do computador | Adicionar, excluir, copiar endereço, abrir |
| Plano de ação | Estratégia de um negócio | Adicionar, atualizar, excluir |

### Histórico

Para ler uma interação, dê um clique duplo nela ou selecione-a e clique em **Detalhes**. A janela mostra data, tipo, oportunidade e o texto completo, com a opção **Copiar texto**.

### Oportunidades

- **Status** indica a saúde do negócio: Verde, Amarelo ou Vermelho.
- **Stage** indica a fase do funil: Prospecção, Qualificação, Proposta, Negociação, Ganha ou Perdida.

### Arquivos

Ao adicionar, escolha **Link** ou **Arquivo local**. No arquivo local, o aplicativo guarda apenas o caminho; se o arquivo for movido, ele não abrirá. Dê um clique duplo na linha para abrir.

### Plano de ação

A janela tem três abas: informações do negócio, processo de decisão e ações. Nas duas últimas, use **＋ Linha** e **− Linha** para montar a lista de decisores e de ações. O nome do negócio é obrigatório.

## Agenda, linha do tempo e resumo da carteira

Essas três visões juntam os registros de todos os projetos.

### Agenda

É a tela inicial. Os cartões mostram atividades vencidas, as da semana, oportunidades e as concluídas nos últimos 30 dias.

- Filtre por **Todas**, **Vencidas**, **Hoje** ou **Esta semana**.
- Selecione uma atividade e clique em **Concluir** ou **Abrir projeto**.
- Um clique duplo na linha também abre o projeto.
- **Resetar** volta da tela de um projeto para a agenda.

### Linha do tempo

1. Escolha o período: 7, 30 ou 90 dias, ou **Personalizado** com datas inicial e final.
2. Se quiser, filtre por projeto e por tipo de interação.
3. Clique em **Aplicar** depois de mudar as datas.
4. Use **Copiar** para levar o relatório a um e-mail ou documento.

### Resumo da carteira

Mostra o total de projetos, contatos, oportunidades e atividades abertas, além de projetos por país e oportunidades por status.

## Países e setores

As listas de países e setores alimentam os campos do cadastro de projetos.

- Abra pelo ícone **Países** ou **Setores** na barra superior.
- Cada linha mostra quantos projetos usam o item.
- Use **＋ Novo**, **Renomear** ou **Excluir**.
- Ao excluir um item em uso, o aplicativo avisa quantos projetos o utilizam antes de confirmar.

## Banco de dados, backup e problemas comuns

Todos os dados ficam no arquivo `projects2.sqlite`, na mesma pasta do aplicativo. Se essa pasta não permitir gravação, o arquivo fica em `Application Support/Contacts3`.

### Backup

1. Feche o aplicativo.
2. Copie o `projects2.sqlite` para outro local.

Para restaurar, feche o aplicativo e devolva a cópia à pasta original. Na atualização para a versão 2.20, um banco antigo ganha uma cópia automática chamada `projects2-before-v2.20.sqlite`.

### Problemas comuns

| Situação | O que verificar |
| --- | --- |
| Mensagem de data inválida | Digite no formato `aaaa/mm/dd` |
| Botão Adicionar desativado | Preencha todos os campos com `*` |
| Arquivo não abre | Confirme se ele continua no mesmo caminho |
| Projetos sumiram da lista | Limpe a busca e selecione **Todos** |
| Texto no idioma antigo | Feche e abra a janela, ou selecione o projeto de novo |
