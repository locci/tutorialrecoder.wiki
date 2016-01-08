Título: Ferramenta para automação de geração de JUnit.

Objetivo

Construir uma ferramenta que faça uma analise do código fonte de uma aplicação Java e, partindo desta análise, construa os Unit Test necessários para testar individualmente cada método da aplicação.

Introdução

O processo de construção de JUnit Tests é realizado de forma manual pelo desenvolvedor do código a ser verificado. Para automatizar este processo, é possível utilizar bibliotecas que permitem acessar a estrutura semântica de uma aplicação escrita em Java e com esta estrutura identificar para um dado método as seguintes propriedades:

classe a qual o método pertence,
assinatura do método e
retorno do método.
Uma vez recolhidos estes dados é possível escrever um JUnit Test adequado para o método pesquisado. Para exemplificar, veja o exemplo o código abaixo:

public class Main{

   public int addOne(int a) {

        return a + 1;

   } 

}

Suponha que a listagem seja varrida pela ferramenta proposta e como resultado tenhamos como saída um relatório como apresentado abaixo:

classe: Main
método: addOne
assinatura: int
retorno: int

Após a varredura, a ferramenta fornece a seguinte saída, abaixo apresentada:

@Test
public void addOneTest() {
    
      Main ma = new Main();
      int result ma.addOne(1);
      asserEquals(2, result);

} 

Para obter estes dados do relatório podemos usar a biblioteca recoder cujo código fonte aqui disponibilizado já realiza a identificação dos elementos de um método (classe, assinatura e retorno).

Especificação do Trabalho

1. A ferramenta deve ser construída usando linguagem  Java ou C#.
2. A interface com o usuário fica a critério da equipe que vai desenvolver a ferramenta.
3. A atividade pode ser feita em grupo.
4. Todos os nomes dos integrantes do grupo devem ser escritos em um arquivo LEIAME.
5. O manual de operação da ferramenta deve ser inserido no arquivo LEIAME
6. Parra receber as bibliotecas do recoder mande um email para alexandre.locci@gmail.com







