# 🤖 Chatbot Inteligente Baseado em JSON

Um chatbot leve, rápido e 100% client-side desenvolvido com HTML5, CSS3 e JavaScript puro (Vanilla JS). Ele utiliza uma base de conhecimento estruturada em JSON e um algoritmo de pontuação por relevância para responder às perguntas dos usuários sem depender de servidores externos.

## ✨ Funcionalidades

* **Busca por Relevância:** Algoritmo próprio que normaliza textos (remove acentos, pontuações e diferenciação de maiúsculas/minúsculas) e calcula uma pontuação baseada em correspondências no **tema**, **palavras-chave** e **conteúdo**.
* **Suporte a Siglas Curtas:** Otimizado para reconhecer termos curtos essenciais como *"IA"* e *"ML"*.
* **Interface Moderna e Responsiva:** Design dark mode com balões de conversa diferenciados, animações suaves e rolagem automática.
* **Sugestões Rápidas:** Chips interativos com perguntas pré-definidas para facilitar os testes.
* **Feedback Visual:** Indicador de status da base de conhecimento em tempo real e simulação de digitação do bot.

## 🚀 Como Usar

Como o projeto não possui dependências externas ou etapas de build, executá-lo é muito simples:

1. Salve o código fonte em um arquivo chamado `index.html`.
2. Dê um duplo clique no arquivo para abri-lo em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. Digite sua pergunta no campo inferior ou clique em uma das sugestões rápidas.

## 🧠 Como Funciona o Algoritmo de Busca

Quando o usuário envia uma pergunta, o sistema executa três etapas principais:

1. **Normalização (`normalizar()`):** Remove acentos e caracteres especiais, transforma o texto em minúsculas e filtra palavras com 2 ou mais caracteres.
2. **Pontuação (`calcularRelevancia()`):** Compara os termos da pergunta com cada item da base JSON, atribuindo pesos diferentes:
   * **+4 pontos:** Correspondência no `tema` principal.
   * **+3 pontos:** Correspondência nas `palavras_chave`.
   * **+1 ponto:** Correspondência no `conteudo` explicativo.
3. **Filtragem e Ordenação (`buscarConhecimento()`):** Seleciona os até 3 tópicos mais relevantes (com pontuação maior que zero) e monta uma resposta consolidada.

## 📁 Personalizando a Base de Conhecimento

Para ensinar novos assuntos ao chatbot, edite o objeto `dados` dentro da tag `<script>` seguindo a estrutura abaixo:

```json
{
    "id": 4,
    "tema": "Nome do Novo Assunto",
    "palavras_chave": [
        "palavra 1",
        "palavra 2",
        "sigla"
    ],
    "conteudo": "Texto explicativo detalhado que será exibido como resposta ao usuário."
}
```

## 🛠️ Tecnologias Utilizadas

* **HTML5** — Estrutura semântica da aplicação.
* **CSS3** — Estilização com Flexbox, variáveis de cor e animações `@keyframes`.
* **JavaScript (ES6+)** — Manipulação do DOM, tratamento de strings com Regex/Unicode e lógica de busca.
