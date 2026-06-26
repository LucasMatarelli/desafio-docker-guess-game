# 🐳 Guess Game - Infraestrutura com Docker Compose

**Nota:** *Este repositório é uma entrega acadêmica focada em orquestração de containers. O código-fonte original da aplicação (Node.js/Python) não foi alterado. O objetivo deste projeto foi exclusivamente implementar a infraestrutura com Docker Compose, englobando conteinerização, proxy reverso, resiliência e persistência de dados.*

---

## 🚀 Como instalar e rodar a aplicação (Via Docker)

Para iniciar todos os serviços automaticamente, é necessário ter o Docker e o Docker Compose instalados na máquina.

1. Abra o terminal na raiz do projeto.
2. Execute o comando de orquestração:
   ```bash
   docker-compose up --build -d
## 🔥 URL DE ACESSO: Após a construção, a aplicação estará totalmente disponível no endereço: http://localhost:3000

## 🏗️ Decisões de Design (Arquitetura Docker)
- Redes e Isolamento: Foi criada uma rede do tipo bridge (game_network) para garantir a comunicação segura e isolada unicamente entre os containers.

- Backend (Python 3.12): O Flask foi configurado com a propriedade deploy: replicas: 3, subindo três instâncias simultâneas para dividir o tráfego da API.

- Frontend e Proxy Reverso (Node 18 + NGINX): Utilizou-se o método multi-stage build. O NGINX opera na porta 80 (mapeada para a porta 3000 no host para evitar conflitos nativos do sistema operacional) servindo a interface gráfica e atuando nativamente como Proxy Reverso (Load Balancer) transparente para as múltiplas instâncias do backend.

- Persistência de Dados (Postgres): O banco de dados está salvo em um volume persistente do Docker (db_data), garantindo que o progresso não seja perdido caso algum container falhe.

- Resiliência e Atualizações: Os containers possuem a regra restart: always para reinício automático em caso de falha. Para atualizar a versão de qualquer serviço, basta alterar a tag da imagem no arquivo docker-compose.yml e reiniciar, sem necessidade de alterar o código-fonte original.

## ✨ Jogo de Adivinhação com Flask (Projeto Original)
# Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

# Funcionalidades
Criação de um novo jogo com uma senha fornecida pelo usuário.

Adivinhe a senha e receba feedback se as letras estão corretas e/ou em posições corretas.

As senhas são armazenadas utilizando base64.

As adivinhações incorretas retornam uma mensagem com dicas.

# Requisitos Originais do Código
Python 3.8+ - 3.12

Flask

Um banco de dados local

Node 18.17.0

## 🕹️ Como Jogar
1. Criar um novo jogo
Acesse a url do frontend http://localhost:3000  

Digite uma frase secreta  

Envie e Salve o game-id

2. Adivinhar a senha
Vá para o endpoint breaker na mesma URL.  

Entre com o game_id que foi gerado.  

Tente adivinhar.  

## 🧩 Estrutura do Código e Classes
# Rotas:  

/create: Cria um novo jogo. Armazena a senha codificada em base64 e retorna um game_id.  

/guess/<game_id>: Permite ao usuário adivinhar a senha. Compara a adivinhação com a senha armazenada e retorna o resultado.  

# Classes Importantes:  

Guess: Classe responsável por gerenciar a lógica de comparação entre a senha e a tentativa do jogador.  

WrongAttempt: Exceção personalizada que é levantada quando a tentativa está incorreta.

## 🚀 Melhorias Futuras
Implementar sistema de pontuação (Scoreboard) com ranking de jogadores.

Adicionar níveis de dificuldade (fácil, médio, difícil) com tamanhos de senhas diferentes.

Melhorar a interface gráfica (UI/UX) da tela de dicas e interações.  

# Licença
Este projeto está licenciado sob a MIT License.