# Contacts to Projects

[![Demonstração do Contacts to Projects](media/demo.gif)](https://raw.githubusercontent.com/a190468/contacts-to-projects/main/media/Contacts-to-Projects-demo-v2.20.7.mp4)

**▶ [Baixar o vídeo de demonstração (1 min 18 s)](https://raw.githubusercontent.com/a190468/contacts-to-projects/main/media/Contacts-to-Projects-demo-v2.20.7.mp4)** · *telas reais com dados fictícios*

App gratuito para macOS e Windows que **reúne os projetos dos seus clientes em um só lugar**: o que está atrasado, o que foi conversado, quais oportunidades estão abertas e qual é o próximo passo.

Feito para quem atende vários clientes ao mesmo tempo, como vendas, pré-vendas e consultoria, e quer acompanhar **o que fazer, com quem e até quando**.

> **Versão atual:** 2.20.7 · **Requisito:** macOS 11 ou mais novo (Apple Silicon) ou Windows 64 bits · **Idiomas:** português e inglês · **Licença:** Apache 2.0

---

## Baixar e instalar

Baixe o arquivo do seu sistema, na pasta [app](app).

**macOS**

1. Baixe **[Contacts-v2.20.7-macOS-arm64.zip](https://raw.githubusercontent.com/a190468/contacts-to-projects/main/app/Contacts-v2.20.7-macOS-arm64.zip)** e descompacte.
2. Mova o **Contacts.app** para uma pasta sua, onde o app possa gravar o banco de dados.
3. Abra o app. Como ele não é notarizado pela Apple (assinatura *ad-hoc*), o macOS pode bloquear a primeira abertura. Para liberar:
   - vá em **Ajustes do Sistema › Privacidade e Segurança** e clique em **Abrir Mesmo Assim**; **ou**
   - no Terminal, na pasta do app: `xattr -dr com.apple.quarantine Contacts.app`

**Windows**

1. Baixe **[Contacts-v2.20.7-Windows-x64.zip](https://raw.githubusercontent.com/a190468/contacts-to-projects/main/app/Contacts-v2.20.7-Windows-x64.zip)** e descompacte a pasta inteira.
2. Execute **`Contacts.exe`**. *A versão para Windows ainda não foi testada.*

**Conferir o download (SHA-256):**

```
e825391ddbd69b2cbd18ae75df7bac6f85239fdd06c184a0f665144818628268  Contacts-v2.20.7-macOS-arm64.zip
8536ffa9fdc99912156abd2d902bdce38715085ba2237b4b8e4c3bee5f655ff5  Contacts-v2.20.7-Windows-x64.zip
```

---

## O que o app faz

| Pergunta | Como o app responde |
|---|---|
| **O que preciso fazer agora?** | A **agenda** mostra as atividades vencidas, as de hoje e as da semana, de todos os projetos. |
| **O que já foi conversado?** | **Histórico** por projeto (reuniões, e-mails, ligações e notas) e uma **linha do tempo** geral, com filtros por período, projeto e tipo. |
| **Como estão os negócios?** | **Oportunidades** com situação, receita, etapa do funil e data prevista de fechamento. |
| **Quem decide e qual é o plano?** | **Plano de ação** com decisores, processo de decisão e próximas ações. |
| **Como está a carteira?** | A **Saúde da carteira** resume projetos por país e setor e oportunidades por situação. |

Outros recursos: **contatos** e **arquivos** por projeto, **próximos passos**, projetos **favoritos**, cadastro de países e setores e troca de idioma **PT/EN**.

### O que o app não faz

- Não sincroniza com a nuvem: os dados ficam no arquivo `projects2.sqlite`, na pasta do app. Faça backup desse arquivo.
- Não tem controle de usuários nem criptografa o banco de dados.

Se existir um `projects2.sqlite` na Mesa e nenhum na pasta do app, o aplicativo copia o da Mesa na primeira abertura.

---

## Documentação

| Documento | Arquivo |
|---|---|
| **Manual do usuário** (v2.20.7): como usar cada tela, backup e problemas comuns | [PDF](docs/Manual-do-usuario-v2.20.7.pdf) |

---

## Licença

Distribuído sob a [Licença Apache 2.0](LICENSE).
