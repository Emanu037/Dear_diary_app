## Sobre o Projeto

O **Dear Diary** é um aplicativo de organização pessoal e bem-estar desenvolvido em Flutter. Reúne diário pessoal, lista de tarefas e um mascote virtual, incentivando o autocuidado e a produtividade de forma interativa.

Por meio de um sistema de pontos, o usuário ganha peixes ao concluir tarefas e pode utilizá-los para comprar acessórios e personalizar seu mascote.

O aplicativo também conta com uma tela inicial que exibe mensagens obtidas por meio da integração com uma API de frases. No diário, utiliza o recurso nativo de reconhecimento de voz do celular para transcrever a fala em texto, facilitando o registro de pensamentos.

## Funcionalidades

- **Diário Pessoal:** registro de memórias, pensamentos e humores, com recurso de transcrição de voz em texto.
- **Lista de Tarefas:** organização de atividades diárias com recompensas por conclusão.
- **Mascote Virtual 2D:** companheiro personalizável com acessórios disponíveis na loja.
- **Sistema de Pontos:** acumule peixes ao cumprir tarefas e utilize-os para adquirir itens.
- **Tela Inicial:** exibição de mensagens obtidas por meio de uma API de frases.

## Tecnologias Utilizadas

- **Linguagem:** Dart (v3.0.0+)
- **Framework:** Flutter (v3.10.0+)
- **Banco de Dados:** SQLite (armazenamento local das informações do aplicativo).
- **Gerenciamento de Estado:** Provider (biblioteca para conectar a lógica do AppViewModel à interface).

## Pré-requisitos do Sistema

Antes de tentar abrir o projeto, seu computador precisa ter:

- Flutter SDK: instalado e configurado no PATH do sistema.
- Android Studio.

## Configuração e Instalação

1. Extraia a pasta .zip do projeto.

### 2. Instalar Dependências

Dentro da pasta raiz do projeto, execute o comando para baixar a biblioteca Provider e outras dependências listadas no pubspec.yaml:

```bash
flutter pub get
```

## Como Rodar no Emulador (Android Studio)

**Abrir o Android Studio:** Vá em File > Open e selecione a pasta raiz do projeto Flutter.

**Criar Emulador (AVD):**

- Clique no ícone Device Manager (lado direito superior).
- Clique em Create Device.
- Escolha um dispositivo (ex: Pixel 7).

**Rodar o App:**

Com o emulador ligado, no terminal do VS Code ou do Android Studio, digite:

```bash
flutter run
```

Ou pressione F5 se estiver usando o VS Code com a extensão do Flutter instalada.
