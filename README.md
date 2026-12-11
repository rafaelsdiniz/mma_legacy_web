# MMA Legacy

Front-end de um jogo de navegador em que você monta um lutador de MMA no draft e simula a carreira dele até o cinturão.

## Sobre

O jogador cria um lutador (nome, apelido, nacionalidade, categoria de peso, idade, base de luta e dificuldade) e passa por um draft: a cada rodada aparece um atleta real do acervo e ele escolhe uma das oito habilidades desse atleta para o seu lutador (striking, potência, velocidade, wrestling, jiu-jítsu, cardio, resistência e inteligência de luta). Escolhida uma, as outras se perdem. No fim, o lutador montado é revelado com o overall, e começa a carreira: subir das etapas antes do UFC até o ranking da divisão, escolher ofertas de luta, definir o camp de treino, lidar com lesões e decidir quando se aposentar.

Este repositório é só a interface. Toda a regra do jogo e o estado das partidas ficam na API, no repositório `mma_legacy_api`. Não há login: as partidas deste navegador ficam salvas no `localStorage` para o jogador voltar à carreira.

## Funcionalidades

- Abertura do site e atalho para continuar a última partida
- Ficha de inscrição do lutador, com aquecimento da API em segundo plano (para o cold start do servidor)
- Draft rodada a rodada, com opção de pular atleta; no nível difícil o draft é "às cegas" (as notas dos atletas não chegam ao navegador)
- Revelação do lutador com overall animado e octógono de atributos
- Painel da carreira em três colunas: posição (escada pré-UFC ou ranking), ofertas de luta e decisão, atributos do lutador
- Escolha do camp de treino (foco e intensidade leve, padrão ou pesada)
- Lutas reveladas round a round
- Lesões com recuperação, recusa de ofertas, aposentadoria e "simular o resto"
- Tela de resultado da carreira, com cinturão para quem foi campeão
- Acervo de lutadores e ranking por divisão, com fotos dos atletas
- Cabeça 3D (modelo GLB com Draco) carregada sob demanda
- Erros da API (RFC 7807) mostrados direto em linguagem do jogo

## Tecnologias

- Next.js 16.3 (App Router) e React 19.2
- TypeScript 5
- TanStack Query 5
- React Hook Form e Zod 4
- Tailwind CSS 4 e shadcn/ui (Base UI)
- Three.js com React Three Fiber 9 e drei
- Vitest 4 e Testing Library

## Como rodar

O projeto usa npm. A API (`mma_legacy_api`) precisa estar rodando; por padrão o front procura em `http://localhost:5080/api`.

```bash
npm install
npm run dev            # http://localhost:3000
npm test               # testes
npm run test:assistir  # testes em modo watch
npm run build          # build de produção
```

## Variáveis de ambiente

| Nome | Para que serve |
|---|---|
| `NEXT_PUBLIC_API_URL` | Endereço da API do jogo (padrão `http://localhost:5080/api`) |

## Estrutura

```
src/
  app/                       rotas: início, criar, lutadores, ranking
    partida/[partidaId]/     draft, lutador, carreira e resultado de uma partida
  components/jogo/           telas e peças do jogo (draft, simulação, luta, ranking, 3D)
  components/ui/             componentes shadcn/ui
  lib/api/                   cliente HTTP, tipos da API e aquecimento
  lib/                       partidas salvas, fotos dos lutadores, rótulos
  teste/                     utilitários dos testes
public/
  fighters/                  fotos dos atletas por divisão
  marca/                     logo e cinturão
  draco/                     decodificador do modelo 3D
```

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
