# **Roteiro sobre o JSH**
 O projeto implementado é de uma interface de linha de comando (CLI) em Java , feita de uma maneira mais simples mas funcional voltadas para atividades básicas como : checar o relogio , manipular e navegar de arquivos; lançar novos processos rodando.
  
### **Requisitos do projeto**

1. Método exibirPrompt(), escreve o prompt de linha de comando do shell , indicando qual usuário está utilizando e qual diretório se encontral atualmente.

2. Método lerComando() , responsável por ler o comando digitado e criar uma instância da classe ComandoPrompt , que será utilizada pelo programa para interpretar e executar o comando.

3. Método executarComando , responsável por receber comandos lido e seus parâmetros para realizar uma ação , que pode ser o seguinte:
  - encerrar : termina o programa retornando 0.
  - relogio : exibe a data e a hora atual do sistema.
  - la : lista todos os nomes dos arquivos do diretório atual.
  - cd : cria um novo diretório com o nome definido.
  - ad : apaga o diretório especificado.
  - mdt : troca o atual diretório de trabalho pelo especificado.
