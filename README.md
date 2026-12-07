# Contacts to Projects

Aplicativo desktop para acompanhar projetos de clientes: atividades, histórico, oportunidades, contatos, arquivos e planos de ação.

## Demonstração

![Demonstração do aplicativo com dados fictícios](video/demo.gif)

Para ver em alta resolução, [baixe o vídeo MP4](video/Contacts-to-Projects-demo.mp4?raw=true).

## Conteúdo

| Conteúdo | Arquivo |
|---|---|
| Manual do usuário | [MANUAL.md](MANUAL.md) |
| Vídeo de demonstração (dados fictícios) | [video/Contacts-to-Projects-demo.mp4](video/Contacts-to-Projects-demo.mp4) |
| Aplicativo v2.20.7 para macOS (Apple Silicon) | [app/Contacts-v2.20.7-macOS-arm64.zip](app/Contacts-v2.20.7-macOS-arm64.zip) |
| Aplicativo v2.20.7 para Windows 64 bits | [app/Contacts-v2.20.7-Windows-x64.zip](app/Contacts-v2.20.7-Windows-x64.zip) |

O banco de dados (`projects2.sqlite`) é criado pelo próprio aplicativo e não faz parte deste repositório.

## Instalação

**macOS:** descompacte e coloque o `Contacts.app` em uma pasta sua. O app não é assinado por um desenvolvedor identificado, então o macOS pode bloquear a primeira abertura; libere em Ajustes do Sistema > Privacidade e Segurança. Não funciona em Mac com processador Intel.

**Windows:** descompacte a pasta inteira e execute `Contacts.exe`. Esta versão não foi testada.

Se existir um `projects2.sqlite` na Mesa e nenhum na pasta do app, o aplicativo copia o da Mesa na primeira abertura.
