## Configuração do JDK
O eclipse é feito em Java e para rodar a IDE utiliza uma versão da JVM, então ele utiliza essa mesma máquina virtual por padrão. Mas pode ser configurado a JDK que quiser e inclusive ter várias versões coexistindo.

### JDK do Workspace
1. Window > Preferences > Java > Installed JREs
2. Add...
3. StandardVM
4. Coloque o caminho que está a JDK no `JRE home` e vai aparecer a VM no `JRE system libraries`. No `JRE name` pode ser apelido a sua escolha. Após tudo isso, clique em **Finish**.
5. Selecione a JDK que deseja ser default e **Apply and Close**.

### JDK específico para o projeto
Primeiro defina a JDK que será utilizada:
1. Clique com o botão direito no projeto
2. Properties > Java Build Path
3. Em **Libraries**, selecione a **JRE System Library [JavaSE-X]**, que fica dentro de Modulepath, e clique em `Edit...`
4. Em `Execution evironment` escolha a JDK desejada. Caso não apareça adicione manualmente na lista clicando em Environments.

Agora defina a versão da compilação:
1. Clique com o botão direito no projeto
2. Properties > Java Compiler
3. Em JDK Compliance desmarque a opção **Use compliance frfom execution enviroment 'JavaSE-x' on the 'Java Build Path'**
4. Escolha a versão do compilador desejado para o projeto.
> Pode desenvolver utilizando o Java 20 e fazer testes de compilação nas versões anteriores.

## Atalhos

### Javadoc
É uma forma de documentar o método ou os seus atributos, assim auxiliando na informação quando for utilizar em outras partes do código. Para exibir a informação que foi documentada use o F2 sobre o método. E para escrever a documentação gerando automaticamente é **`ALT` + `SHIFT` + `J`**
```java
/**
 * Adiciona as transições
 * @param board Tabuleiro do jogo
 */
private vois add Transitions(Board board) { } 
```

### Buscando Elementos e Referências
* **`CTRL` + `O`** : busca elementos dentro da classe que você está, ou seja, é como se fosse percorrer a janela do _outline_
* **`CTRL` + `T`** : busca as classes dentro do projeto aberto
* **`CTRL` + `F`** : Find/Replace tradicional
* **`CTRL` + `H`** : o File Search busca elementos em todos os projetos do workspace
* **`CTRL` + `SHIFT` + `G`** : Para saber onde o método está sendo chamado. Também pode clicar com o botão esquerdo sobre o método e ir em _References_

### Histórico do Arquivo
Além do versionamento do Git, o Eclipse grava as modificação feitas quando salva. E para verificar as mudanças **clique com o botão direito sobre o arquivo, `Compare With > Local History`**. Vai abrir uma uma view chamada History com as datas em que o arquivo foi salvo e após escolher a data o código exibido do lado esquerdo é o atual e o do lado direito é como era na data escolhida.

## Erros e Warnings
### Erro de Gramática
O eclipse reconhece a língua inglesa como padrão e quando digitamos algo em português fica aparecendo o erro de gramática com o sublinhado vermelho. Para desativar:
1. Window > Preferences
2. Digite spelling
3. Desative o "Enable spell checking"
### Warning Serializable
Não é um Warning do Java, mas sim do Eclipse avisando que a implantação do _Serializable_ pode ser perigosa. Mas só é perigoso em casos muitos específicos e raros caso não utilizar o atributo `public static final long serial serialVersionUID = 1L;`. Porém, por se tratar de casos raros, pode-se retirar esse Warning de uma única vez ao invés de usar esse código em toda classe que tiver implementado o _Serializable_.
1. Window > Preferences
2. Digite Compiler
3. Erros/Warnings
4. Potencial programming and conflicts
5. Em _Serializable class without serialVersionUID_ **mude** a opção Warning **para Ignore**.
