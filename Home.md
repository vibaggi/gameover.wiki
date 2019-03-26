Bem vindo à página de introdução do projeto **gameover**.

Siga as instruções abaixo para rodar o jogo.
### Pré requisitos
* Eclipse IDE
* [libgdx](https://libgdx.badlogicgames.com/download.html) Bibliotecas de jogos Java.

### Instalação
Clone o repositório. Abra o Eclipse IDE e clique em file->importar. Você deve selecionar o tipo de import como Gradle.

No seu Package Explorer irá aparecer 3 pastas: gameover, gameovercore e gameoverdesktop.

### Configuração
Temos que alterar na pasta gameoverdesktop o destino da pasta assets. Clique com o botão direito.
RunAs-> Run Config -> Arguments -> Working directory -> Other (radio button).
Depois de selecionar Other, clique no botão Workspace.
e mudar o file path para: gameovercore -> assets

### Executando
Clique com o botão direito na pasta gameoverdesktop -> run As -> javaApplication
Caso o Eclipse peça para selecionar uma classe, selecione DesktopLauncher.java

