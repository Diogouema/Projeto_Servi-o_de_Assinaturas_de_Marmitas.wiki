# Como Compilar e Executar o Projeto pelo GitHub Codespaces

## 1. Abrindo o GitHub Codespaces

1. Acesse o repositório do projeto no GitHub.
2. Clique no botão verde **Code**.
3. Selecione a aba **Codespaces**.
4. Clique em **Create codespace on main**.
5. Aguarde o carregamento do ambiente de desenvolvimento.

O GitHub abrirá o Visual Studio Code diretamente no navegador, com os arquivos do projeto disponíveis.

## 2. Verificando a instalação do Java

Após abrir o Codespace:

1. Abra o terminal pelo menu **Terminal → New Terminal**.
2. Execute os comandos:

```bash
java -version
javac -version
```

O ambiente precisa ter o Java JDK 17 ou superior instalado.

Caso não esteja instalado, execute:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

Depois, confira novamente a versão:

```bash
java -version
javac -version
```

## 3. Compilando o projeto

No terminal, certifique-se de estar na pasta principal do projeto, onde está localizado o diretório `src`.

Execute:

```bash
mkdir -p out
```

Em seguida, compile os arquivos Java:

```bash
javac -encoding UTF-8 -d out $(find src -name "*.java")
```

Esse comando compila todos os arquivos Java encontrados dentro do diretório `src` e armazena os arquivos compilados na pasta `out`.

## 4. Executando o programa

Após a compilação ser concluída sem erros, execute:

```bash
java -cp out br.com.marmitas.app.Main
```

O programa será iniciado pelo método `main` da classe principal.

## Link do Vídeo do comparativo do código
[vídeo explicativo](https://youtu.be/8NA8YPKQc9g)