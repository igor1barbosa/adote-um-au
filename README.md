# Adote um Au! 🐶

Jogo educativo e personalizável desenvolvido em React com apoio de inteligência artificial.

🎮 **[Jogar online](https://lilinha.netlify.app)**

## Sobre o projeto

O **Adote um Au!** nasceu como um presente personalizado, unindo cachorrinhos e estudos. O jogador percorre uma loja de adoção, coleta itens que fazem bem aos cães, evita objetos perigosos e responde perguntas para avançar.

As perguntas podem ser adaptadas ao conteúdo que o jogador precisa estudar. Elas podem ser editadas no próprio jogo ou importadas por um arquivo JSON.

## Funcionalidades

- 11 fases com dificuldade progressiva;
- labirintos procedurais com caminho garantido;
- sistema de vidas e pontuação por tentativa;
- itens educativos bons e perigosos para os cães;
- perguntas personalizáveis;
- importação e exportação em JSON;
- sincronização opcional por GitHub Gist;
- controles por teclado e tela sensível ao toque;
- galeria com os cachorros adotados;
- interface responsiva para computador e celular;
- efeitos sonoros gerados com Web Audio API.

## Tecnologias

- React
- Vite
- JavaScript
- GitHub Gist API
- Web Audio API
- LocalStorage
- Netlify

## Como executar no Windows

Instale o [Node.js](https://nodejs.org/) e abra o PowerShell dentro da pasta do projeto. Depois execute:

```powershell
npm install
npm run dev
```

O terminal mostrará o endereço local, normalmente `http://localhost:5173`.

Para gerar a versão de produção:

```powershell
npm run build
```

Os arquivos compilados serão criados na pasta `dist`.

## Personalização das perguntas

Use o editor disponível no próprio jogo ou importe um arquivo baseado em [`examples/questions_seed.json`](examples/questions_seed.json).

O projeto aceita exatamente 11 perguntas, uma para cada fase. O campo `correct` representa a posição da resposta correta, começando por zero.

```json
{
  "q": "Qual é a resposta correta?",
  "options": ["Alternativa A", "Alternativa B", "Alternativa C", "Alternativa D"],
  "correct": 1
}
```

## Sincronização pelo GitHub Gist

Qualquer jogador pode carregar as perguntas do Gist público configurado. Para salvar alterações remotamente, o editor solicita um token do GitHub, armazenado apenas no `localStorage` do navegador.

> Nunca escreva ou publique tokens diretamente no código-fonte, em commits, imagens ou arquivos de exemplo.

## Uso de inteligência artificial

A inteligência artificial foi utilizada como ferramenta de apoio na estruturação do código, implementação de mecânicas e resolução de problemas. A ideia, as regras, os testes e as decisões de experiência foram definidos de forma iterativa durante o desenvolvimento.

## Autor

Desenvolvido por **Igor Barbosa**.

## Licença

Este projeto está disponível sob a [licença MIT](LICENSE).
