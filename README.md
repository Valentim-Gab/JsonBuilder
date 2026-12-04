<div align="center">

# JsonBuilder

Português | [English](README.en.md)

Serializador de objetos Java para **JSON feito à mão**, com Reflection, recursão e uma anotação `@Json` que define quais getters entram no resultado.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## Sobre

Projeto de estudo feito em exercício de faculdade. A ideia era gerar JSON a partir de qualquer classe sem usar bibliotecas como Jackson ou Gson, entendendo como elas funcionam por dentro.

## Como funciona

1. A anotação `@Json` (`@Retention(RUNTIME)`, `@Target(METHOD)`) marca os getters que devem ser serializados.
2. `jsonBuilder(objeto, tabs)` percorre os métodos declarados da classe e invoca os que são públicos, não recebem parâmetros e têm `@Json`. O nome da chave vem do getter (`getCity` vira `city`).
3. Cada valor é tratado conforme o tipo:

| Valor | Saída |
|---|---|
| Número, booleano ou `null` | sem aspas |
| Texto e outros tipos | entre aspas |
| Lista | array JSON, inclusive listas aninhadas |
| Objeto de uma classe do próprio projeto | novo objeto JSON gerado recursivamente, com indentação crescente |

4. O resultado é exibido em uma janela Swing com `JTextArea`.

O exemplo serializa um `User` com um `Address`, que por sua vez contém uma `City` e uma lista de números.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Java Reflection | `getDeclaredMethods`, `Method.invoke`, checagem de modificadores |
| Anotações personalizadas | `@Json` aplicada a métodos e lida em tempo de execução |
| Recursão | Objetos e listas aninhados com indentação |
| Swing | Janela simples para exibir o JSON gerado |
| Maven (assembly plugin) | Geração de JAR executável |

## Como executar

Abra o projeto em uma IDE com suporte a Maven e execute `org.example.Main`, ou gere o JAR com `mvn package`.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
